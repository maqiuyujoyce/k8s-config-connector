## Technical Design: Configurable List Ordering & Specified-Field Reconciliation in `CompareSpecifiedSpec`

### 1. Overview

[`CompareSpecifiedSpec`](../../pkg/controller/direct/common/compare.go) implements specified-field-only spec comparison for direct controllers. Today it has several gaps compared to KCC's newer [`CompareGreenfieldSpec`](../../pkg/controller/direct/common/greenfield.go) pipeline and brownfield controller requirements:

1. **Unconditional list sorting:** `CompareSpecifiedSpec` always sorts every repeated field on both desired and actual protos before diffing, which breaks resources where list order is semantically significant.
2. **In-place mutation of `MergedDesired`:** `normalize` and `SortRepeatedFields` mutate `desiredProtoMasked` in place before returning `MergedDesired`, causing callers that send `MergedDesired` in Update RPCs to lose the user's original slice order (or send diff-only cleared fields).
3. **Missing nested & KRM-edge-case protections:**
   - Explicit non-nil empty slices (`[]T{}`) and empty maps (`map[K]V{}`) are turned into `nil` by `json.Marshal`/`Unmarshal` (`omitempty`) and overwritten by `MergeUnsetFields`.
   - Protobuf `oneof` selections in `desiredKRM` can be overwritten when `MergeUnsetFields` copies sibling `oneof` branches from `actualKRM`.
   - Server-defaulted subfields omitted in `desired` inside struct-valued maps and ordered list elements are not adopted from `actual` before diffing, causing spurious diffs in `CompareSpecifiedSpec`.
   - Typed-nil / untyped-nil proto edge cases across the generic `ProtoT` / `protoreflect.Message` boundary are not uniformly guarded.
4. **No `*AndLabels` helper:** Brownfield resources that map `metadata.labels` to GCP `labels` lack a `CompareSpecifiedSpecAndLabels` wrapper.
5. **Undocumented `rawDesired` vs. `MergedDesired` convention:** Direct controllers and skills do not explicitly document when callers should send raw desired vs. `MergedDesired`.

---

### 2. Goals & Non-Goals

#### Goals
* Make list sorting in `CompareSpecifiedSpec` **configurable** via mutually exclusive `CompareOption`s, defaulting to **off** (preserving list order by default).
* Move `fineGrained` into `CompareOption` (`WithFineGrained()`) so `CompareSpecifiedSpec` shares the same 6 base positional parameters as `CompareBrownfieldSpec` and `CompareGreenfieldSpec`.
* Clone `MergedDesired` before diff-only normalization and sorting so Update RPCs preserve original slice ordering.
* Reuse existing helpers in `pkg/controller/direct/common/greenfield.go` (without modifying `greenfield.go`) to fix empty-collection cloning, `oneof` preservation, map/ordered-slice inner-default merging, KRM ref leaf matching, and typed-nil proto safety.
* Provide `CompareSpecifiedSpecAndLabels` for brownfield resources reconciling `metadata.labels`.
* Preserve existing behavior of all 4 current callers (`ContainerNodePool`, `RedisCluster`, `AppEngineStandardAppVersion`, `AppEngineServiceSplitTraffic`).

#### Non-Goals
* **Do not** silently strip `INPUT_ONLY` fields before diffing (if an `INPUT_ONLY` field is updated later in the lifecycle, it should surface declaratively unless the controller's `normalize` explicitly handles it).
* **Do not** add a special `OUTPUT_ONLY` stripping pass (`Spec_FromProto` → `Spec_ToProto` already excludes unmapped `OUTPUT_ONLY` fields).
* **Do not** reject `FieldBehavior_IMMUTABLE` diffs inside `CompareSpecifiedSpec` (keep returning changed paths in `FieldMask` so callers like `ContainerNodePool` or the GCP API handle immutability errors).
* **Do not** modify `MergeUnsetFields` behavior for `CompareBrownfieldSpec`.
* **Do not** merge inner subfields for **unordered** lists (since lists can contain duplicated items and lack positional identity without an explicit key).

---

### 3. Public API (`pkg/controller/direct/common/compare.go`)

```go
// CompareOption configures behavior of CompareSpecifiedSpec.
type CompareOption func(*compareConfig)

// WithFineGrained enables recursive subfield-level diffs and FieldMask paths
// (e.g., "automatic_scaling.min_idle_instances") instead of top-level field paths.
func WithFineGrained() CompareOption

// WithSortAllListFields enables deterministic sorting of all repeated fields during
// diffing (mutually exclusive with WithUnorderedListPaths and WithOrderedListPaths).
func WithSortAllListFields() CompareOption

// WithUnorderedListPaths enables deterministic sorting only for the specified proto
// field paths (e.g., "config.taints", "handlers.methods"); all other lists stay ordered.
// Mutually exclusive with WithSortAllListFields and WithOrderedListPaths.
func WithUnorderedListPaths(paths ...string) CompareOption

// WithOrderedListPaths keeps only the specified proto field paths ordered and enables
// deterministic sorting for all other repeated fields.
// Mutually exclusive with WithSortAllListFields and WithUnorderedListPaths.
func WithOrderedListPaths(paths ...string) CompareOption

func CompareSpecifiedSpec[SpecType any, ProtoT interface {
	proto.Message
}](
	ctx context.Context,
	desiredKRMSpec *SpecType,
	actualProto ProtoT,
	specFromProto func(mapCtx *direct.MapContext, in ProtoT) *SpecType,
	specToProto func(mapCtx *direct.MapContext, in *SpecType) ProtoT,
	normalizeProtoForDiff func(ctx context.Context, pb ProtoT) error,
	opts ...CompareOption,
) (*SpecDiffResult[ProtoT], error)

func CompareSpecifiedSpecAndLabels[SpecType any, ProtoT interface {
	proto.Message
}](
	ctx context.Context,
	u *unstructured.Unstructured,
	desiredKRMSpec *SpecType,
	actualProto ProtoT,
	labelsFieldName string,
	specFromProto func(mapCtx *direct.MapContext, in ProtoT) *SpecType,
	specToProto func(mapCtx *direct.MapContext, in *SpecType) ProtoT,
	normalizeProtoForDiff func(ctx context.Context, pb ProtoT) error,
	opts ...CompareOption,
) (*SpecDiffResult[ProtoT], error)
```

#### List-Ordering Modes & Mutual Exclusion Rules
There are four valid configurations:
1. **Default (no list option):** all lists are **ordered** (no sorting).
2. **`WithSortAllListFields()`:** all lists are **unordered** (all repeated fields sorted during diffing).
3. **`WithUnorderedListPaths(paths...)`:** only `paths` are **unordered**; all other lists are **ordered**.
4. **`WithOrderedListPaths(paths...)`:** only `paths` are **ordered**; all other lists are **unordered** (all repeated fields except `paths` sorted during diffing).

**Validation:** Passing more than one of `{WithSortAllListFields, WithUnorderedListPaths, WithOrderedListPaths}`, passing zero paths, or passing an empty path (`""`) returns an error from `CompareSpecifiedSpec`.

---

### 4. Comparison Pipeline Details

#### 4.1 `CompareSpecifiedSpec`

1. **Step 1 — Convert `actualProto` → `actualKRMSpec` → `actualProtoMasked`**
   - Convert `actualProto` → `actualKRMSpec` via `specFromProto`.
   - Convert `actualKRMSpec` → `actualProtoMasked` via `specToProto` (masking output-only and unmapped fields; Step 3 only reads `actualKRMSpec`).

2. **Step 2 — Preserve Original Input in `desiredProto`**
   - Convert `desiredKRMSpec` → `desiredProto` via `specToProto` before merging.

3. **Step 3 — Build `mergedDesiredKRMSpec` from `desiredKRMSpec` and `actualKRMSpec`**
   - Clone `desiredKRMSpec` → `mergedDesiredKRMSpec` using `cloneKRMSpec` (from `greenfield.go`), which runs `preserveNonNilEmptyCollections` after JSON round-trip so explicit `[]T{}` and `map[K]V{}` are not turned into `nil`.
   - Merge omitted fields from `actualKRMSpec` into `mergedDesiredKRMSpec`:
     - **Maps (`mergeUnsetMapFields`):** Always recurse into matching struct-valued map entries (`k` present in both `desired` and `actual`) to adopt server-defaulted subfields omitted in `desired`; primitive maps stay untouched unless `nil`.
     - **Slices (`mergeUnsetSliceFields` — ordered lists only, driven by `opts`):**
       - *All ordered (default) & Mixed (`WithUnorderedListPaths(...)` / `WithOrderedListPaths(...)`):* Run `mergeUnsetFieldsGreenfield` (merging omitted `nil` subfields on matching slice elements by index via `sliceElemHasNoConflicts`, and adopting `nil` lists). In mixed mode, unordered lists also get merged here because `mergeUnsetFieldsGreenfield` is KRM-level without proto-path awareness, so Step 4 restores populated unordered lists back to `desiredProto` to keep them atomic.
       - *All unordered (`WithSortAllListFields()`):* Run `mergeUnsetFieldsAtomicSlices` to keep all slices atomic (only copy `nil` slices).
     - **KRM References (`krmRefExternal`):** Treat KRM `*Ref` structs as atomic leaves and compare only `External` in `sliceElemHasNoConflicts`.

   > **Best-effort limitations of `sliceElemHasNoConflicts` (documented in `compare.go`):**
   > - *False negative:* Modifying any non-key field on an existing slice element skips merging omitted (`nil`) defaults for that element.
   > - *False positive:* Distinct elements that agree on all non-nil fields in `desired[i]` will merge `actual[i]`'s omitted fields.
   > - *`TODO`:* `sliceElemHasNoConflicts` runs in Step 3 before Step 5's `normalizeProtoForDiff`, so reference/URL canonicalization done only in `normalizeProtoForDiff` (e.g., project number vs. ID or full selfLink vs. short name inside slice elements) is not visible during the conflict check. If an ordered list element has such a non-canonical field *and* omits a sibling subfield that GCP populates with a server default, Step 3 skips merging that server default and can cause a spurious diff even on steady-state re-reconciliation (no user edits); catch in real-GCP tests and canonicalize on KRM/`actualProto` beforehand per controller if hit.

4. **Step 4 — Build `mergedDesiredProto` from `mergedDesiredKRMSpec` & Fix Up Merge Conflicts Against `desiredProto`**
   - Convert `mergedDesiredKRMSpec` → `mergedDesiredProto` via `specToProto`.
   - In mixed mode (`WithUnorderedListPaths(...)` or `WithOrderedListPaths(...)`), run `restoreUnorderedLists(mergedDesiredProto, desiredProto, "", cfg)` using exact proto paths (`cfg.shouldSortList(path)`): for any unordered repeated field where `desiredProto.Has(fd)` is `true`, replace `mergedDesiredProto`'s list with `desiredProto`'s unmerged list (keeping unordered lists atomic while preserving omitted `nil` lists—including omitted nested unordered lists inside ordered parents—that were adopted in Step 3, as well as explicit empty lists).
   - Call `preserveDesiredOneofs(protoReflectOrNil(desiredProto), protoReflectOrNil(mergedDesiredProto))` so the `oneof` branch explicitly chosen in `desiredProto` wins over any sibling `oneof` branch copied from `actualKRMSpec`.

5. **Step 5 — Prepare Diff Inputs Without Mutating `mergedDesiredProto`**
   - Guard generic `ProtoT` / `proto.Message` boundaries with `isNilProto` and `protoReflectOrNil`.
   - Clone `desiredProtoForDiff := proto.Clone(mergedDesiredProto).(ProtoT)` (when `!isNilProto(mergedDesiredProto)`) **before** diff-only `normalizeProtoForDiff` and list sorting so `SpecDiffResult.MergedDesired` (`mergedDesiredProto`) preserves the user's original slice ordering.
   - Run `normalizeProtoForDiff` on non-nil `desiredProtoForDiff` and `actualProtoMasked` if provided.
   - Run path-aware `sortRepeatedFields(msg, "", cfg)`:
     - Only sorts repeated fields where `cfg.shouldSortList(path)` is `true`.
     - Still recurses into nested messages, map message values, and ordered outer list elements so nested unordered paths (e.g., `"service.method"` inside an ordered `"service"` list) can be sorted when configured.
     - `SortRepeatedFields(msg)` delegates to `sortRepeatedFields(msg, "", &compareConfig{hasSortAllListFields: true})`.

6. **Step 6 — Diff & `FieldMask` (`DiffForFields`)**
   - Guard `nil` / `!IsValid()` messages at the top of `DiffForFields` (returning empty diff when both are nil/invalid, or substituting `other.Type().New()` when one side is nil/invalid).
   - Call `DiffForFields(ctx, protoReflectOrNil(desiredProtoForDiff), protoReflectOrNil(actualProtoMasked), cfg.fineGrained)`.

#### 4.2 `CompareSpecifiedSpecAndLabels`
- Calls `CompareSpecifiedSpec(ctx, desiredKRMSpec, actualProto, specFromProto, specToProto, normalizeProtoForDiff, opts...)` to get `diffRes`.
- Extracts `desiredLabels := label.GCPLabels(u)` and sets them onto `diffRes.MergedDesired` via `setProtoLabels(diffRes.MergedDesired, labelsFieldName, desiredLabels)`.
- Compares `extractProtoLabels(actualProto, labelsFieldName)` vs. `desiredLabels` and appends any label diff/path to `diffRes.Diff` and `diffRes.FieldMask` via `appendLabelDiffIfChanged`.

---

### 5. Documentation & Skill Updates

Document on `CompareSpecifiedSpec` / `SpecDiffResult.MergedDesired` in [`compare.go`](../../pkg/controller/direct/common/compare.go) and in [`.gemini/skills/kcc-direct-controller-logic-brownfield/SKILL.md`](../../.gemini/skills/kcc-direct-controller-logic-brownfield/SKILL.md):
- **Send raw desired by default** in Update RPCs when using fine-grained `FieldMask`s.
- **Only send `MergedDesired`** when the API requires full sub-trees, top-level `UpdateMask`s (to preserve sibling/server defaults), no `UpdateMask`, or server-computed/output-only values in the update payload (using resource-specific key matching if a mutated list element needs defaults preserved).

---

### 6. Caller Updates & Test Plan

#### Existing Callers (4 controllers + 2 test files)
* [`pkg/controller/direct/container/containernodepool_controller.go`](../../pkg/controller/direct/container/containernodepool_controller.go) & [`containernodepool_controller_test.go`](../../pkg/controller/direct/container/containernodepool_controller_test.go): pass `common.WithFineGrained(), common.WithSortAllListFields()`
* [`pkg/controller/direct/appengine/appenginestandardappversion_controller.go`](../../pkg/controller/direct/appengine/appenginestandardappversion_controller.go) & [`appenginestandardappversion_controller_test.go`](../../pkg/controller/direct/appengine/appenginestandardappversion_controller_test.go): pass `common.WithFineGrained(), common.WithSortAllListFields()`
* [`pkg/controller/direct/redis/rediscluster_controller.go`](../../pkg/controller/direct/redis/rediscluster_controller.go): pass `common.WithSortAllListFields()`
* [`pkg/controller/direct/appengine/appengineservicesplittraffic_controller.go`](../../pkg/controller/direct/appengine/appengineservicesplittraffic_controller.go): pass `common.WithSortAllListFields()`

#### Unit Tests (`pkg/controller/direct/common/compare_test.go`) & Validation
* Default behavior (no options): top-level `FieldMask` and ordered lists preserved (reordered list produces a diff).
* `WithFineGrained()`: nested subfield `FieldMask` paths.
* `WithSortAllListFields()`: reordered lists produce no diff; slice elements remain atomic (no inner-default merge).
* `WithUnorderedListPaths(...)`: only targeted paths sort and stay atomic; other lists remain ordered and merge inner defaults.
* `WithOrderedListPaths(...)`: only targeted paths stay ordered (and merge inner defaults); other lists sort and stay atomic.
* Nested unordered list inside an ordered outer list (e.g., `WithUnorderedListPaths("service.method")`): inner list sorts while outer list order still matters.
* Mutual-exclusion & empty-path option validation errors.
* `MergedDesired` preserves original slice order even when diff-time sorting is enabled.
* `preserveDesiredOneofs`, explicit empty slice/map preservation (`cloneKRMSpec`), `krmRefExternal` in ordered slices, typed-nil/untyped-nil proto safety, and `CompareSpecifiedSpecAndLabels`.
* Validate by running `go test` on `./pkg/controller/direct/common/...`, `./pkg/controller/direct/container/...`, `./pkg/controller/direct/appengine/...`, and `./pkg/controller/direct/redis/...`.

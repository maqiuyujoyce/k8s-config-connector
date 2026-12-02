# Direct Controller Resource Project Support

## 1. Problem Summary

When `ConfigConnectorContext.spec.requestProjectPolicy` is set to `RESOURCE_PROJECT`, legacy TF and DCL controllers dynamically attach `X-goog-user-project: <resource-project>`, but direct controllers mistakenly omit it framework-wide because `ControllerConfig` only sets `option.WithQuotaProject` when a static `billingProject` is configured. Consequently, GCP defaults API quota and billing to the central GSA project, leading to cross-tenant quota drain, `403 SERVICE_DISABLED` errors, and copy-pasted ad-hoc workarounds in ~16 controllers.

---

## 2. High-Level Design

The design establishes a clean separation of concerns across three core pillars: **quota project source evaluation** (in `ControllerConfig`), **resource project identification** (in `identity.Identity`), and **resource project plumbing** (in direct controllers):

1. **Quota Project Source Evaluation (`pkg/config/controllerconfig.go`):**
   `ControllerConfig` is the single source of truth for *how* the quota project source is determined based on `ConfigConnectorContext.spec.requestProjectPolicy`:
   - **`SERVICE_ACCOUNT_PROJECT`:** then the passed in flag `--user-project-override` is `false` (and `--billing-project` is empty/unset), and the client will omit the header in requests (falling back to the caller GSA project).
   - **`BILLING_PROJECT`:** then the passed in flag `--user-project-override` is `true` and `--billing-project` is populated, and the client will use that static billing project.
   - **`RESOURCE_PROJECT`:** then the passed in flag `--user-project-override` is `true` and `--billing-project` is empty (`""`), and the client will use the candidate resource project provided by the controller.
   Direct controllers never need to inspect flags like `UserProjectOverride` or `BillingProject`.

2. **Resource Project Identification (`apis/common/identity/identity.go`):**
   The core `identity.Identity` interface is extended with a new method:
   ```go
   ResourceProject() string
   ```
   - For project-scoped resources: returns the project ID (e.g. `"my-project"`).
   - For non-project resources (Folders, Organizations, Billing Accounts): returns `""`.
   This eliminates ugly type assertions (e.g., `id.(*JobIdentity).Parent().ProjectID`) across controller implementations.

3. **Resource Project Plumbing (`pkg/controller/direct/...`):**
   Controllers resolve `id.ResourceProject()` and pass only the candidate project string into `m.config.RESTClientOptions(...)` or `m.config.GRPCClientOptions(...)`:
   ```go
   opts, err := m.config.RESTClientOptions(config.WithResourceProject(id.ResourceProject()))
   ```

---

## 3. Detailed Design

### 3.1 Resource Project Identification: `apis/common/identity/identity.go`

Add `ResourceProject() string` to the base `Identity` interface:

```go
package identity

// Identity represents the identity of a GCP resource.
type Identity interface {
	// String returns the external format of the resource identity.
	String() string

	// FromExternal parses a string-formatted external reference into an identity.
	FromExternal(ref string) error

	// ResourceProject returns the GCP project where the resource resides.
	// Returns an empty string ("") if the resource is not project-scoped.
	ResourceProject() string
}
```

#### Struct Implementations:

* **Project-scoped resources** (e.g. `ComputeDiskIdentity`, `StorageBucketIdentity`):
  ```go
  func (i *ComputeDiskIdentity) ResourceProject() string {
      return i.Project
  }
  ```

* **Hierarchical / Parent-nested resources** (e.g. `JobIdentity` in `Batch`):
  ```go
  func (i *JobIdentity) ResourceProject() string {
      if i.Parent() != nil {
          return i.Parent().ProjectID
      }
      return ""
  }
  ```

* **Non-project-scoped resources** (e.g. `FolderIdentity`, `AccessPolicyIdentity`):
  ```go
  func (i *FolderIdentity) ResourceProject() string {
      return ""
  }
  ```

---

### 3.2 Quota Project Source Evaluation: `pkg/config/controllerconfig.go`

#### Client Options and Helpers

```go
package config

type ClientOption func(*clientOptions)

type clientOptions struct {
	resourceProject string
}

// WithResourceProject specifies the candidate resource's project ID directly.
func WithResourceProject(project string) ClientOption {
	return func(o *clientOptions) {
		o.resourceProject = project
	}
}
```

#### Central Policy Resolution Function

```go
// ResolveQuotaProject determines the final quota project according to KCC requestProjectPolicy.
func (c *ControllerConfig) ResolveQuotaProject(opts clientOptions) string {
	// 1. SERVICE_ACCOUNT_PROJECT: --user-project-override is false; omit header (use caller GSA project)
	if !c.UserProjectOverride {
		return ""
	}

	// 2. BILLING_PROJECT: --user-project-override is true and --billing-project is populated; use static CCC billing project
	if c.BillingProject != "" {
		return c.BillingProject
	}

	// 3. RESOURCE_PROJECT: --user-project-override is true and --billing-project is empty; use candidate from controller
	return opts.resourceProject
}
```

#### Updating Client Options Methods

`RESTClientOptions` and `GRPCClientOptions` accept `...ClientOption`, resolve the quota project, and attach it to both Google SDK client options and test roundtrippers:

```go
func (c *ControllerConfig) RESTClientOptions(options ...ClientOption) ([]option.ClientOption, error) {
	var opts clientOptions
	for _, opt := range options {
		opt(&opts)
	}

	quotaProject := c.ResolveQuotaProject(opts)

	var clientOpts []option.ClientOption
	if c.UserAgent != "" {
		clientOpts = append(clientOpts, option.WithUserAgent(c.UserAgent))
	}

	if c.HTTPClient != nil {
		httpClient := &http.Client{}
		*httpClient = *c.HTTPClient

		transport := c.HTTPClient.Transport
		if c.EnableMetricsTransport {
			transport = metricstransport.NewMetricsTransport(transport)
		}

		httpClient.Transport = &optionsRoundTripper{
			config:       *c,
			quotaProject: quotaProject,
			inner:        transport,
		}
		clientOpts = append(clientOpts, option.WithHTTPClient(httpClient))
		quotaProject = ""
	} else if c.GCPTokenSource != nil {
		clientOpts = append(clientOpts, option.WithTokenSource(c.GCPTokenSource))
	}

	if quotaProject != "" {
		clientOpts = append(clientOpts, option.WithQuotaProject(quotaProject))
	}
	return clientOpts, nil
}

func (c *ControllerConfig) GRPCClientOptions(options ...ClientOption) ([]option.ClientOption, error) {
	var opts clientOptions
	for _, opt := range options {
		opt(&opts)
	}

	quotaProject := c.ResolveQuotaProject(opts)

	var clientOpts []option.ClientOption
	if c.UserAgent != "" {
		clientOpts = append(clientOpts, option.WithUserAgent(c.UserAgent))
	}
	if quotaProject != "" {
		clientOpts = append(clientOpts, option.WithQuotaProject(quotaProject))
	}
	if c.GCPTokenSource != nil {
		clientOpts = append(clientOpts, option.WithTokenSource(c.GCPTokenSource))
	}
	if c.GRPCUnaryClientInterceptor != nil {
		clientOpts = append(clientOpts, option.WithGRPCDialOption(grpc.WithUnaryInterceptor(c.GRPCUnaryClientInterceptor)))
	}
	return clientOpts, nil
}
```

---

### 3.3 Resource Project Plumbing in Direct Controllers

#### Standard Direct Controllers (e.g. `ComputeDisk`, `MonitoringAlertPolicy`)
In `AdapterForObject`:
```go
func (m *computeDiskModel) AdapterForObject(ctx context.Context, op *directbase.AdapterForObjectOperation) (directbase.Adapter, error) {
    // ...
    id, err := obj.GetIdentity(ctx, reader)
    if err != nil {
        return nil, err
    }

    opts, err := m.config.RESTClientOptions(config.WithResourceProject(id.ResourceProject()))
    if err != nil {
        return nil, err
    }
    disksClient, err := compute.NewDisksRESTClient(ctx, opts...)
    // ...
}
```

#### Cleaning Up the ~16 Ad-Hoc Hacked Controllers (e.g. `BatchJob`, `EssentialContacts`)
The local mutation hack is eliminated completely:
```go
// BEFORE (HACK):
// if !config.UserProjectOverride || config.BillingProject == "" {
//     config.UserProjectOverride = true
//     config.BillingProject = projectID
// }
// opts, err := config.RESTClientOptions()

// AFTER (CLEAN):
opts, err := m.config.RESTClientOptions(config.WithResourceProject(id.ResourceProject()))
```

#### Controllers with Resource-Level Billing Fields (e.g. `NetworkSecurityFirewallEndpoint`)
For resources where the CR spec allows the user to specify a billing project (e.g. `spec.billingProjectID`), the controller selects its candidate project before passing it to `WithResourceProject`:
```go
project := id.ResourceProject()
if obj.Spec.BillingProjectID != nil {
    project = *obj.Spec.BillingProjectID
}
opts, err := m.config.RESTClientOptions(config.WithResourceProject(project))
```
This keeps `ControllerConfig` strictly focused on evaluating cluster/namespace policy (`requestProjectPolicy`), while leaving resource-specific spec overrides to the resource controller.

---

### 3.4 Test-Driven Rollout & Phasing Plan

#### Step 1: Characterization Unit Tests (TDD Bug Reproduction)
Before modifying any production code, add `pkg/config/controllerconfig_test.go` to characterize the existing behavior. The test table runs against the unmodified codebase today:
- Verifies existing working behaviors (e.g. `BILLING_PROJECT` setting static billing project).
- Characterizes existing bugs by asserting the *current* incorrect behavior, with the *desired* behavior shown side-by-side commented out:
  ```go
  {
      name: "requestProjectPolicy: RESOURCE_PROJECT (UserProjectOverride=true, BillingProject='')",
      config: ControllerConfig{
          UserProjectOverride: true,
          BillingProject:      "",
      },
      // Current behavior (the bug): returns empty quota project
      wantQuotaProject: "",
      // Desired behavior (after fix):
      // wantQuotaProject: "tenant-project-a",
  },
  {
      name: "requestProjectPolicy: SERVICE_ACCOUNT_PROJECT with WithDefaultQuotaProject",
      config: ControllerConfig{
          UserProjectOverride: false,
      },
      option: WithDefaultQuotaProject("default-proj"),
      // Current behavior (bug): line 106 mistakenly attaches defaultQuotaProject when UserProjectOverride is false
      wantQuotaProject: "default-proj",
      // Desired behavior (after fix):
      // wantQuotaProject: "",
  },
  ```
Confirm that `go test ./pkg/config/...` passes against the current codebase.

#### Step 2: Phase 1 — Interface Update & Identity Implementations
* Update `identity.Identity` in `apis/common/identity/identity.go` to add `ResourceProject() string`.
* Implement `ResourceProject() string` across all identity types under `apis/`.
* Run `go test ./apis/...` to verify full compilation.

#### Step 3: Phase 2 — Configuration Engine & TDD Assertion Flip
* Implement `ClientOption`, `WithResourceProject`, and `ResolveQuotaProject` in `pkg/config/controllerconfig.go`.
* In `pkg/config/controllerconfig_test.go`, flip the test assertions to the desired correct results.
* Confirm that all unit tests pass with the new implementation.

#### Step 4: Phase 3 — Controller Standardization & Regression Validation
* Standardize `NetworkSecurityFirewallEndpoint`.
* Clean up the ad-hoc hacks from the ~16 direct controllers (`batch`, `essentialcontacts`, `discoveryengine`, etc.) to pass `config.WithResourceProject(id.ResourceProject())`.
* Run existing mock tests to verify zero regressions:
  ```bash
  E2E_GCP_TARGET=mock go test -v ./tests/e2e -run TestAllInSeries/basic/batch/...
  E2E_GCP_TARGET=mock go test -v ./tests/e2e -run TestAllInSeries/basic/dataproc/...
  E2E_GCP_TARGET=mock go test -v ./tests/e2e -run TestAllInSeries/basic/essentialcontacts/...
  ```

---

## 4. Migration Test Verification & Header Diffing

To verify parity between Legacy (TF/DCL) and Direct controllers under `RESOURCE_PROJECT` policy, we enhance `TestMigrationToDirect` in `tests/e2e/migration_test.go`:

1. **Test Harness & CCC Configuration:**
   Existing tests default to `SERVICE_ACCOUNT_PROJECT` (`UserProjectOverride: false`), omitting the header entirely. To exercise `RESOURCE_PROJECT` in migration testing:
   - Configure the test `ConfigConnectorContext` with `ccc.Spec.RequestProjectPolicy = "RESOURCE_PROJECT"`.
   - Configure the test manager harness via a harness option (e.g. `create.WithUserProjectOverride(true)`) so `ControllerConfig.UserProjectOverride` is active during the test.

2. **Header Retention & Deterministic Normalization:**
   In `LegacyNormalize`, retain `X-Goog-User-Project` rather than stripping it. Dynamic project IDs are deterministically normalized using the existing project normalizers:
   ```go
   normalizers = append(normalizers, ReplaceString(project.ProjectID, "${projectId}"))
   ```
   - For resources in the primary test project, both Legacy and Direct logs record `X-Goog-User-Project: ${projectId}`.
   - For resources referencing secondary test projects, the value is normalized to a placeholder if registered in normalizers, or remains the raw project string; in either case, both Legacy and Direct run against the same project in the test and will produce identical values for diffing.
   - For non-project-scoped resources (e.g. `Folder` or `Organization`), `id.ResourceProject()` is empty (`""`), so the header is correctly omitted.

3. **Diff Generation on Parity Gaps:**
   `TestMigrationToDirect` compares golden traffic between Legacy (Phase 2) and Direct takeover (Phase 3). If a Direct controller omits `WithResourceProject`, the diff immediately surfaces the disparity:
   ```diff
   - X-Goog-User-Project: ${projectId}
   + (missing in Direct controller)
   ```
   Once properly plumbed, Direct matches Legacy 1:1 with zero diff.

4. **Programmatic Assertion Across All Phases:**
   Across all phases (Phase 1 legacy create, Phase 2 legacy re-reconciliation, Phase 3 direct takeover, and Phase 4 direct re-reconciliation), programmatically assert that every outgoing request of the target resource contains `X-Goog-User-Project: <expected-project>` when `RequestProjectPolicy: RESOURCE_PROJECT` is set on the `ConfigConnectorContext` if the target resource is project-scoped.

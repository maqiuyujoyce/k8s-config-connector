# Quota and Billing Project Support Gap in Direct Controllers

## 1. Summary

In Config Connector, `ConfigConnectorContext.spec.requestProjectPolicy` controls which GCP project is billed and provides quota for API calls. While legacy TF and DCL controllers dynamically attach each resource's project when `RESOURCE_PROJECT` is configured, direct controllers mistakenly drop this setting frameworkwide—currently they only support static billing projects.

### Feature Parity Comparison

| Quota / Billing Feature | Legacy (Terraform / DCL) | Direct Controllers | Status / Gap |
| :--- | :---: | :---: | :--- |
| **`requestProjectPolicy: SERVICE_ACCOUNT_PROJECT`** (Default) | Supported | Supported | **Parity:** No header sent; bills the GSA home project. |
| **`requestProjectPolicy: BILLING_PROJECT`** (`spec.billingProject`) | Supported | Supported | **Parity:** `option.WithQuotaProject` statically injected framework-wide. |
| **`requestProjectPolicy: RESOURCE_PROJECT`** (Dynamic per resource) | Supported | **Broken / Missing** | **Critical Gap:** Dropped framework-wide; ~16 controllers have ad-hoc local hacks. |
| **Resource-level Billing Spec Field** (e.g., `spec.billingProjectID`) | Supported | Supported | **Parity:** `NetworkSecurityFirewallEndpoint` is the only Direct CRD with this field today (and it is plumbed). |
| **Controller Manager CLI Flags** (`--user-project-override`, `--billing-project`) | Supported | Supported | **Parity:** Flags parsed in `main.go` and populated into configuration structs. |

---

## 2. Features to Configure Quota & Billing Projects

Config Connector provides the following mechanisms for users to configure which GCP project is billed and provides quota for API calls (`X-goog-user-project`):

1. **`ConfigConnectorContext.spec.requestProjectPolicy`**
   * Configured per namespace in namespaced mode on the `ConfigConnectorContext` CR.
   * Controls which project is billed for API calls and whose quota is consumed:
     * `SERVICE_ACCOUNT_PROJECT` (default): Attributed to the project where the Google Service Account (GSA) resides.
     * `RESOURCE_PROJECT`: Attributed dynamically to the GCP project where the managed resource is located.
     * `BILLING_PROJECT`: Attributed to an explicit static project defined in `spec.billingProject`.
2. **`ConfigConnectorContext.spec.billingProject`**
   * Specifies the exact GCP project ID to bill and meter quota against when `requestProjectPolicy: BILLING_PROJECT` is set.
   * Validated by preflight admission checks: must be specified if and only if `requestProjectPolicy` is `BILLING_PROJECT`.
3. **Resource-level Billing Project Fields (Service-Specific)**
   * Select resources define dedicated billing project fields directly in their `spec` to explicitly designate API enablement, Pub/Sub delivery identity, or execution billing:
     * `CloudAssetOrganizationFeed.spec.billingProject` & `CloudAssetFolderFeed.spec.billingProject` (required string).
     * `CloudAssetProjectFeed.spec.billingProject` (optional string).
     * `NetworkSecurityFirewallEndpoint.spec.billingProjectID` (optional string).
4. **Controller-Manager CLI Flags (Deployment-Level)**
   * `--user-project-override=true|false`: Low-level CLI flag passed by the operator to controller-manager containers.
   * `--billing-project=<project-id>`: Low-level CLI flag passed when a static billing project is configured.

---

## 3. How These Are Implemented in TF / DCL Controllers

### 1. `ConfigConnectorContext.spec.requestProjectPolicy`

* **`SERVICE_ACCOUNT_PROJECT` (Default):**
  * The operator passes `--user-project-override=false` (or omits the flag).
  * In `pkg/tf/provider/provider.go`, `config.UserProjectOverride` is `false`.
  * In `third_party/.../transport/transport.go` (`SendRequest`), the check `if opt.Config.UserProjectOverride && opt.Project != ""` evaluates to `false`. No `X-Goog-User-Project` header is added to the HTTP request.
  * In `pkg/dcl/clientconfig/config.go`, `dcl.WithUserProjectOverride()` is not appended.
  * Google Cloud API frontends default to billing the project that owns the GSA credentials.

* **`BILLING_PROJECT`:**
  * The operator passes `--user-project-override=true` and `--billing-project=<project-id>`.
  * In `pkg/tf/provider/provider.go`:
    ```go
    cfgMap["user_project_override"] = true
    cfgMap["billing_project"] = config.BillingProject
    ```
  * The Terraform provider uses `billing_project` as the default quota project for all API calls.
  * In `pkg/dcl/clientconfig/config.go`:
    ```go
    configOptions = append(configOptions, dcl.WithBillingProject(opt.BillingProject))
    ```
  * DCL attaches this static billing project to all client calls.

* **`RESOURCE_PROJECT`:**
  * The operator passes `--user-project-override=true` and leaves `--billing-project=""`.
  * In `pkg/tf/provider/provider.go`, `cfgMap["user_project_override"] = true` and `cfgMap["billing_project"] = ""`.
  * In `third_party/.../transport/transport.go` (`SendRequest`):
    ```go
    if opt.Config.UserProjectOverride && opt.Project != "" {
        reqHeaders.Set("X-Goog-User-Project", opt.Project)
    }
    ```
    Every Terraform resource definition dynamically extracts its target `project` attribute and passes it as `opt.Project` into `SendRequest`. The HTTP header `X-Goog-User-Project: <resource-project>` is attached on every request.
  * In `pkg/dcl/clientconfig/config.go`, `configOptions = append(configOptions, dcl.WithUserProjectOverride())` enables dynamic per-resource project extraction in the DCL client runtime.

### 2. `ConfigConnectorContext.spec.billingProject`
* Preflight checks in `operator/pkg/preflight/configconnectorcontextchecker.go` enforce that `spec.billingProject` is populated when `requestProjectPolicy` is `BILLING_PROJECT`.
* The operator injects the value into the StatefulSet container argument `--billing-project=<value>`.
* Plumbed directly into the Terraform provider config map (`billing_project`) and DCL options (`dcl.WithBillingProject(...)`).

### 3. Resource-level Billing Project Fields
* In Terraform schemas (`third_party/.../services/cloudasset/`), fields like `billing_project` are modeled as schema attributes on the resource.
* The resource implementation calls `tpgresource.GetBillingProject(d, config)`, which resolves the field from the resource spec (falling back to provider `billing_project`).
* **Both** payload and HTTP client header are updated:
  * The value is mapped into API request payloads and query parameters (such as `billingProject` on Cloud Asset feed creation requests).
  * The resource explicitly enables user project override (`config.UserProjectOverride = true`) and passes `Project: billingProject` to `transport_tpg.SendRequest(...)`, which injects `reqHeaders.Set("X-Goog-User-Project", opt.Project)` directly onto the outgoing HTTP request.

### 4. Controller-Manager CLI Flags
* Registered in `cmd/manager/main.go` via `flag.BoolVar(&userProjectOverride, "user-project-override", ...)` and `flag.StringVar(&billingProject, "billing-project", ...)`.
* Plumbed through `kccmanager.Config` into `pkg/config/controllerconfig.go`, `pkg/tf/provider/provider.go`, and `pkg/dcl/clientconfig/config.go`.

---

## 4. How These Are Implemented (/ Missed) in Direct Controllers

### 1. `ConfigConnectorContext.spec.requestProjectPolicy`

* **`SERVICE_ACCOUNT_PROJECT` (Default):**
  * **Status: Implemented.**
  * In `pkg/config/controllerconfig.go`:
    * `RESTClientOptions()`:
      ```go
      quotaProject := ""
      if c.UserProjectOverride && c.BillingProject != "" {
          quotaProject = c.BillingProject
      }
      // ...
      if quotaProject != "" {
          opts = append(opts, option.WithQuotaProject(quotaProject))
      }
      ```
    * `GRPCClientOptions()`:
      ```go
      if c.UserProjectOverride && c.BillingProject != "" {
          opts = append(opts, option.WithQuotaProject(c.BillingProject))
      }
      ```
  * In direct controller initialization:
    ```go
    opts, err := m.config.RESTClientOptions() // or m.config.GRPCClientOptions()
    // opts contains no option.WithQuotaProject
    client, err := service.NewService(ctx, opts...)
    ```
  * `c.UserProjectOverride` is `false` because the operator only injects `--user-project-override=true` for `RESOURCE_PROJECT` and `BILLING_PROJECT`. As a result, both `if` checks evaluate to `false`, leaving `quotaProject` empty and omitting `option.WithQuotaProject(...)` from `opts`.
  * With no `X-goog-user-project` header attached, GCP bills the GSA home project as expected (see [Appendix B: GSA Quota & Billing Resolution](#appendix-b-gsa-quota--billing-resolution)).

* **`BILLING_PROJECT`:**
  * **Status: Implemented.**
  * The operator passes `--user-project-override=true` and `--billing-project=<project-id>`.
  * In `pkg/config/controllerconfig.go`:
    * `RESTClientOptions()`:
      ```go
      if c.UserProjectOverride && c.BillingProject != "" {
          quotaProject = c.BillingProject
      }
      // ...
      if quotaProject != "" {
          opts = append(opts, option.WithQuotaProject(quotaProject))
      }
      ```
    * `GRPCClientOptions()`:
      ```go
      if c.UserProjectOverride && c.BillingProject != "" {
          opts = append(opts, option.WithQuotaProject(c.BillingProject))
      }
      ```
  * Every direct controller that constructs its client using standard `RESTClientOptions()` or `GRPCClientOptions()` automatically sends `X-goog-user-project: <billingProject>`.

* **`RESOURCE_PROJECT`:**
  * **Status: MISSED / BROKEN (Critical Gap).**
  * When `requestProjectPolicy: RESOURCE_PROJECT` is set:
    * `c.UserProjectOverride` is `true`.
    * `c.BillingProject` is `""`.
  * In `ControllerConfig`:
    * The condition `if c.UserProjectOverride && c.BillingProject != ""` evaluates to **false**.
    * Therefore, `quotaProject` is left empty `""`.
    * `option.WithQuotaProject(...)` is **never passed** to the Google Cloud SDK client.
  * Direct controllers have no framework-level mechanism to resolve the resource's project ID and inject it into outgoing requests.
  * Because `option.WithQuotaProject` is omitted, outgoing API calls lack the `X-goog-user-project` header. As a result, **GCP falls back to attributing quota and billing to the GSA's home project** (derived from the caller's OAuth2 credentials).
  * This breaks the intended behavior in two ways:
    1. **Unintended Billing & Quota Drain:** In multi-tenant clusters, API calls for all tenant resources silently consume quota and accumulate billing in the central GSA project, defeating the purpose of `RESOURCE_PROJECT`.
    2. **Cross-Project Failures:** In typical enterprise topologies where the GSA resides in a central admin project and resources reside in separate tenant projects, services may not be enabled on the GSA project or may require explicit consumer attribution for cross-project calls. GCP rejects these calls with `403 SERVICE_DISABLED` (e.g., API not enabled on the GSA project) or permission errors.
  * **Ad-Hoc Workarounds:** Around 16 direct controllers (e.g., DiscoveryEngine [11 controllers], EssentialContacts, CloudQuota, Batch, PubSubSnapshot, Dataproc, DataCatalog) hit this issue and hacked in local overrides:
    ```go
    // Local copy-pasted hack in ~16 controllers:
    if !config.UserProjectOverride || config.BillingProject == "" {
        config.UserProjectOverride = true
        config.BillingProject = projectID
    }
    ```
    Over 80% of direct controllers (Compute, IAM, Storage, Monitoring, CloudDeploy, SecretManager, etc.) lack this hack and completely drop the quota project.

### 2. `ConfigConnectorContext.spec.billingProject`
* **Status: Implemented.**
* Parsed from `--billing-project` and stored in `ControllerConfig.BillingProject`. Correctly appended to client options when `requestProjectPolicy: BILLING_PROJECT` is enabled.

### 3. Resource-level Billing Project Fields
* **Status: Supported in Direct where applicable.**
* Among all CRDs with a resource-level billing field (`CloudAsset` feeds and `NetworkSecurityFirewallEndpoint`), **`NetworkSecurityFirewallEndpoint` is the only one currently implemented as a Direct controller** (the `CloudAsset` feeds remain legacy TF).
* In `NetworkSecurityFirewallEndpoint` (`pkg/controller/direct/networksecurity/networksecurityfirewallendpoint_controller.go`), the author plumbed this by specializing `AdapterForObject`:
  ```go
  gcpClient, err := m.client(ctx, direct.ValueOf(obj.Spec.BillingProjectID))
  ```
  which passes `config.WithDefaultQuotaProject(project)` to `m.config.RESTClientOptions(...)`.
* When other resources with billing fields (such as `CloudAssetOrganizationFeed`) eventually migrate to Direct, their controllers will likewise need similar plumbing.

### 4. Controller-Manager CLI Flags
* **Status: Implemented.**
* Correctly defined and parsed in `cmd/manager/main.go`, and stored on `ControllerConfig`. The breakdown is not in flag ingestion, but in downstream propagation when `UserProjectOverride == true` and `BillingProject == ""`.

---

## Appendix A: Quota Project & Types of Quotas in Google Cloud

In Google Cloud, the term **"quota"** refers to two distinct concepts that operate at different layers:

| Quota Concept | What It Governs | Who Provides It | Can `X-Goog-User-Project` Change It? |
| :--- | :--- | :--- | :--- |
| **Resource Allocation Quota** | Limits on physical infrastructure capacity (e.g., number of Compute VMs, SSD storage GB, Cloud SQL instances). | **Always the resource project** (where the resource lives). | **No.** A resource in Project B cannot consume resource allocation quota from Project A. This is what Google Cloud documentation refers to when stating resource-based quotas cannot be overridden. |
| **API Request Quota & Billing (Rate Limits / QPS)** | Limits on API call volume (e.g., 1,000 read/write requests per minute), per-call billing, and API enablement checks (`serviceusage.services.use`). | **The Quota Project** (the consumer project making the API call). | **Yes.** This is explicitly overridden via the `X-Goog-User-Project` header (or `option.WithQuotaProject(...)` in Go client libraries). |

### Why This Matters for Config Connector
Even when managing "resource-based" resources (e.g., Compute, Storage, PubSub), Config Connector runs as a central controller managing resources across multiple tenant projects:
1. **API Rate Limiting (QPS):** Without `X-Goog-User-Project`, all tenant reconciliations share the central GSA project's API rate limits, risking cross-tenant starvation.
2. **Service Enablement:** If an API is enabled only in the workload project and not in the central GSA project, calls without `X-Goog-User-Project` fail with `403 SERVICE_DISABLED`.
3. **Non-Project-Scoped Resources:** Resources scoped at the Organization or Folder level (`organizations/{id}/...`) have no project in their URI; without `X-Goog-User-Project`, GCP cannot infer a project and falls back to billing the GSA project or fails.

---

## Appendix B: GSA Quota & Billing Resolution

When `requestProjectPolicy` is `SERVICE_ACCOUNT_PROJECT`, KCC relies on standard Google Cloud credential resolution rather than injecting custom headers:

1. **Identity Provisioning (KCC Operator):**
   * **Workload Identity (Namespaced & Cluster Mode):** Users manually grant `roles/iam.workloadIdentityUser` on the GSA to the controller's KSA via GCP IAM ([installation guide](https://docs.cloud.google.com/config-connector/docs/how-to/install-manually)). Once configured via `spec.googleServiceAccount` ([Namespaced](https://github.com/GoogleCloudPlatform/k8s-config-connector/blob/master/operator/pkg/apis/core/v1beta1/configconnectorcontext_types.go#L38) / [Cluster](https://github.com/GoogleCloudPlatform/k8s-config-connector/blob/master/operator/pkg/apis/core/v1beta1/configconnector_types.go#L29)), the operator annotates the KSA with `iam.gke.io/gcp-service-account: <gsa-email>`.
   * **Service Account Key (Cluster Mode Only):** Users can alternatively set `ConfigConnector.spec.credentialSecretName` ([`configconnector_types.go`](https://github.com/GoogleCloudPlatform/k8s-config-connector/blob/master/operator/pkg/apis/core/v1beta1/configconnector_types.go#L34)) to mount a key JSON file and set `GOOGLE_APPLICATION_CREDENTIALS`.

2. **Credential Injection (Application Default Credentials):**
   * When direct controllers initialize Go client libraries via `m.config.RESTClientOptions()` or `m.config.GRPCClientOptions()`, `c.GCPTokenSource` is `nil`.
   * The Google Cloud Go SDK uses **Application Default Credentials (ADC)** to obtain an OAuth2 access token for the GSA—either by querying the GKE metadata server (Workload Identity) or by reading the mounted key file (SA Key).
     * **Resolution Order:** ADC checks `GOOGLE_APPLICATION_CREDENTIALS` (SA Key file) first, and falls back to the GKE metadata server (Workload Identity) if unset (see more details at [Google Cloud ADC documentation](https://cloud.google.com/docs/authentication/application-default-credentials#order) and Go [`FindDefaultCredentialsWithParams`](https://pkg.go.dev/golang.org/x/oauth2/google#FindDefaultCredentialsWithParams)).
   * The SDK attaches `Authorization: Bearer <GSA-access-token>` to every HTTP and gRPC request.

3. **Backend Attribution (GCP API Gateway):**
   * When GCP APIs receive a request without an `X-Goog-User-Project` header, Google Cloud's API infrastructure extracts the authenticated caller identity from `Authorization: Bearer <token>`.
   * GCP maps the token to the GSA principal (`<name>@<gsa-home-project>.iam.gserviceaccount.com`) and charges API quota and billing directly to the **GSA's home project** (documented in [Set the quota project using authentication credentials](https://docs.cloud.google.com/docs/quotas/set-quota-project#set-project-credentials)).

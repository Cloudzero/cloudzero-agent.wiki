# CloudZero Agent Debugging Guide

This guide helps you diagnose and resolve CloudZero Agent issues. Start with what you see (the symptom), follow the diagnostic steps, and find the resolution.

## How to Use This Document

This document is organized around **symptoms** — what you actually observe when something goes wrong. You don't need to know the root cause to start; the guide will help you discover it.

**Two ways to find help:**

1. **Know what you're seeing?** Use Ctrl+F (or ⌘+F) to search for the error message or symptom, or browse [Section 3: Symptoms](#symptoms)
2. **Not sure what's wrong?** Start with `kubectl get all -n <namespace>` and follow the [General Debugging Workflow](#general-kubectl-workflow)

**Document structure:**

| Section                                       | Use When                                            |
| --------------------------------------------- | --------------------------------------------------- |
| [Helm Installation](#helm-installation)       | `helm install` or `helm upgrade` fails              |
| [Symptoms](#symptoms)                         | You see a specific error or behavior                |
| [Debugging Procedures](#debugging-procedures) | Step-by-step diagnostic workflows                   |
| [Appendices](#appendices)                     | Reference commands, component details, support info |

**Related Documentation:**

- [Operational Troubleshooting Guide](troubleshooting-guide.md) - For running agent issues
- [Certificate Troubleshooting](cert-trouble-shooting.md) - Detailed certificate debugging
- [Helm Chart README](../../helm/README.md) - Configuration reference

---

## Helm Installation

### Helm Commands Fail

#### Symptom: `helm install` or `helm upgrade` returns an error

**Common errors:**

**Schema validation error:**

```
Error: values don't meet the specifications of the schema(s) in the following chart(s):
```

This error occurs when your values file contains invalid configuration. The CloudZero Agent Helm chart uses JSON Schema validation to catch configuration errors early. The lines following this message identify which field failed and why.

**Type mismatch errors:**

```
cloudzero-agent:
- at '/defaults/autoscaling/maxReplicas': got string, want integer
```

This error shows:

- **Field path**: `/defaults/autoscaling/maxReplicas` — the YAML path to the invalid field
- **Problem**: `got string, want integer` — you provided a string but an integer is required

This typically happens when values are quoted in YAML. For example, `maxReplicas: "10"` is a string, while `maxReplicas: 10` is an integer. Remove the quotes to fix.

**Enum validation errors:**

```
cloudzero-agent:
- at '/components/agent/mode': 'oneOf' failed, none matched
  - at '/components/agent/mode': value must be one of 'federated', 'agent', 'server', 'clustered'
  - at '/components/agent/mode': got string, want null
```

This error shows:

- **Field path**: `/components/agent/mode`
- **Problem**: `'oneOf' failed` — the value didn't match any allowed option
- **Allowed values**: The nested line lists valid options: `federated`, `agent`, `server`, `clustered`
- **Alternative**: `got string, want null` — you can also leave it unset (null)

Set the field to one of the listed valid values, or remove it to use the default.

**Missing authentication configuration:**

```text
Error: UPGRADE FAILED: values don't meet the specifications of the schema(s) in the following chart(s):
cloudzero-agent:
- at '': 'oneOf' failed, none matched
  - at '/apiKey': got null, want string
  - at '/existingSecretName': got null, want string
```

This error shows the chart requires **either** `apiKey` or `existingSecretName`. You must provide one of:

```yaml
# Option 1: Direct API key
apiKey: "your-api-key-here"

# Option 2: Reference existing Kubernetes secret
existingSecretName: "my-cloudzero-secret"
```

**Invalid API key format:**

```text
Error: UPGRADE FAILED: values don't meet the specifications of the schema(s) in the following chart(s):
cloudzero-agent:
- at '': 'oneOf' failed, none matched
  - at '/apiKey': '' does not match pattern '^[a-zA-Z0-9-_.~!*\'();]+$'
```

The apiKey cannot be empty and must contain only allowed characters. Contact CloudZero support to obtain a valid API key.

**Resolution:**

- Check YAML syntax (quotes change types: `"10"` is string, `10` is integer, `"true"` is string, `true` is boolean)
- Use `helm show values cloudzero/cloudzero-agent` to see valid options
- Review the [values.yaml](../../helm/values.yaml) for field structure and documentation

**Chart not found:**

```
Error: failed to download "cloudzero/cloudzero-agent"
```

**Diagnostic:**

```bash
# Update helm repo
helm repo update cloudzero

# List available versions
helm search repo cloudzero/cloudzero-agent --versions
```

**Resolution:**

- Add CloudZero helm repository if not present
- Update repository index
- Check network access to chart repository

**Namespace or RBAC issues:**

```
Error: namespaces "cloudzero-agent" not found
```

**Diagnostic:**

```bash
# Check namespace
kubectl get namespace cloudzero-agent

# Check permissions
kubectl auth can-i create deployments -n cloudzero-agent
```

**Resolution:**

- Create namespace first: `kubectl create namespace cloudzero-agent`
- Verify RBAC permissions for Helm
- Use `--create-namespace` flag with helm install

### Helm Succeeds But Resources Not Created

#### Symptom: `helm install` succeeds but pods don't appear

**Diagnostic:**

```bash
# Check helm release status
helm list -n cloudzero-agent

# Check helm release details
helm status cloudzero-agent -n cloudzero-agent

# Check for pending resources
kubectl get all -n cloudzero-agent
```

**Common causes:**

- Deployment hooks failing (check jobs)
- Resource quotas exceeded
- Admission webhooks (other than CloudZero) blocking resources

**Resolution:**

```bash
# Check events for clues
kubectl get events -n <namespace> --sort-by='.lastTimestamp'

# Check resource quotas
kubectl get resourcequota -n cloudzero-agent
```

---

## Symptoms

Find your symptom below, then follow the link to the debugging procedure.

### Helm Command Errors

| What You See                                                   | Go To                                                                               |
| -------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| `Error: values don't meet the specifications of the schema(s)` | [Helm Commands Fail](#helm-commands-fail)                                           |
| `Error: failed to download`                                    | [Helm Commands Fail](#helm-commands-fail)                                           |
| `Error: namespaces "..." not found`                            | [Helm Commands Fail](#helm-commands-fail)                                           |
| Helm succeeds but no pods appear                               | [Helm Succeeds But Resources Not Created](#helm-succeeds-but-resources-not-created) |

### Pod Status Issues

| What You See                         | Go To                                                         |
| ------------------------------------ | ------------------------------------------------------------- |
| Pods stuck in `Pending`              | [Pending Pod Diagnostics](#pending-pod-diagnostics)           |
| `ImagePullBackOff` or `ErrImagePull` | [ImagePullBackOff Diagnostics](#imagepullbackoff-diagnostics) |
| `CrashLoopBackOff`                   | [CrashLoopBackOff Diagnostics](#crashloopbackoff-diagnostics) |
| `OOMKilled` or Exit Code 137         | [CrashLoopBackOff Diagnostics](#crashloopbackoff-diagnostics) |
| High memory usage                    | [Performance Diagnostics](#performance-diagnostics)           |

### Job Failures

| What You See                        | Go To                                               |
| ----------------------------------- | --------------------------------------------------- |
| `init-cert` job failed              | [Job Failure Diagnostics](#job-failure-diagnostics) |
| `backfill` job failed               | [Job Failure Diagnostics](#job-failure-diagnostics) |
| `confload` or `helmless` job failed | [Job Failure Diagnostics](#job-failure-diagnostics) |

### Webhook and Certificate Issues

| What You See                         | Go To                                                                                 |
| ------------------------------------ | ------------------------------------------------------------------------------------- |
| `no endpoints available for service` | [Webhook Diagnostics](#webhook-diagnostics)                                           |
| Webhook validation errors            | [Webhook Diagnostics](#webhook-diagnostics)                                           |
| `failed calling webhook`             | [Webhook Diagnostics](#webhook-diagnostics)                                           |
| Certificate errors in logs           | [Webhook Diagnostics](#webhook-diagnostics)                                           |
| Webhook flush count always 0         | [Webhook Not Receiving Admission Requests](#webhook-not-receiving-admission-requests) |
| No `Pushing records` in webhook logs | [Webhook Not Receiving Admission Requests](#webhook-not-receiving-admission-requests) |

### Network and Connectivity Issues

| What You See                | Go To                                       |
| --------------------------- | ------------------------------------------- |
| Connection timeouts in logs | [Network Diagnostics](#network-diagnostics) |
| `dial tcp: i/o timeout`     | [Network Diagnostics](#network-diagnostics) |
| Cannot reach CloudZero API  | [Network Diagnostics](#network-diagnostics) |
| S3 upload failures          | [Network Diagnostics](#network-diagnostics) |

### CloudZero UI Issues

| What You See                                | Go To                                                   |
| ------------------------------------------- | ------------------------------------------------------- |
| Data not appearing in CloudZero             | [Data Pipeline Diagnostics](#data-pipeline-diagnostics) |
| `MISSING_REQUIRED_CADVISOR_METRICS`         | [Data Pipeline Diagnostics](#data-pipeline-diagnostics) |
| `MISSING_REQUIRED_KSM_METRICS`              | [Data Pipeline Diagnostics](#data-pipeline-diagnostics) |
| `CLUSTER_DATA_NOT_INGESTED` or ERROR status | [Data Pipeline Diagnostics](#data-pipeline-diagnostics) |
| Data stopped flowing                        | [Data Pipeline Diagnostics](#data-pipeline-diagnostics) |
| Some metrics missing                        | [Data Pipeline Diagnostics](#data-pipeline-diagnostics) |
| Cluster status stuck on `unknown`           | [Cluster Status `unknown` / Agent Info `UNSPECIFIED`](#cluster-status-unknown--agent-info-unspecified) |
| Agent Info shows `UNSPECIFIED`              | [Cluster Status `unknown` / Agent Info `UNSPECIFIED`](#cluster-status-unknown--agent-info-unspecified) |

### Configuration Issues

| What You See                                             | Go To                                                                 |
| -------------------------------------------------------- | --------------------------------------------------------------------- |
| `provided region does not match detected region`         | [Configuration Diagnostics](#configuration-diagnostics)               |
| `provided account ID does not match detected account ID` | [Configuration Diagnostics](#configuration-diagnostics)               |
| Duplicate deployments or stale resources                 | [Deployment Integrity Diagnostics](#deployment-integrity-diagnostics) |

### Service Mesh Issues

| What You See                | Go To                                                 |
| --------------------------- | ----------------------------------------------------- |
| Istio/Linkerd interference  | [Service Mesh Diagnostics](#service-mesh-diagnostics) |
| mTLS blocking communication | [Service Mesh Diagnostics](#service-mesh-diagnostics) |

---

## Debugging Procedures

### General kubectl Workflow

If you're not sure what's wrong, start here with a comprehensive view of all resources.

#### Resource Naming Convention

CloudZero Agent resources follow this naming pattern: `<release>-cz-<component>`

| Component    | Resource Name Pattern       | Example (release=cloudzero-agent) |
| ------------ | --------------------------- | --------------------------------- |
| Aggregator   | `<release>-cz-aggregator`   | `cloudzero-agent-cz-aggregator`   |
| Server       | `<release>-cz-server`       | `cloudzero-agent-cz-server`       |
| Webhook      | `<release>-cz-webhook`      | `cloudzero-agent-cz-webhook`      |
| KSM          | `<release>-cz-ksm`          | `cloudzero-agent-cz-ksm`          |
| Backfill Job | `<release>-backfill-<hash>` | `cloudzero-agent-backfill-abc123` |
| Confload Job | `<release>-confload-<hash>` | `cloudzero-agent-confload-abc123` |
| Helmless Job | `<release>-helmless-<hash>` | `cloudzero-agent-helmless-abc123` |

Throughout this guide, examples use `cloudzero-agent` as the release name. Replace with your actual release name.

#### Expected Healthy State

```bash
kubectl get all -n <namespace>
```

**Expected output for a healthy installation:**

```
NAME                                                    READY   STATUS      RESTARTS   AGE
pod/cloudzero-agent-cz-aggregator-xxxxx-yyyyy           2/2     Running     0          10m
pod/cloudzero-agent-cz-aggregator-xxxxx-zzzzz           2/2     Running     0          10m
pod/cloudzero-agent-cz-aggregator-xxxxx-aaaaa           2/2     Running     0          10m
pod/cloudzero-agent-cz-server-xxxxx-yyyyy               2/2     Running     0          10m
pod/cloudzero-agent-cz-webhook-xxxxx-yyyyy              1/1     Running     0          10m
pod/cloudzero-agent-cz-webhook-xxxxx-zzzzz              1/1     Running     0          10m
pod/cloudzero-agent-cz-webhook-xxxxx-aaaaa              1/1     Running     0          10m
pod/cloudzero-agent-cz-ksm-xxxxx                        1/1     Running     0          10m
pod/cloudzero-agent-backfill-xxxxx                      0/1     Completed   0          10m
pod/cloudzero-agent-confload-xxxxx                      0/1     Completed   0          10m
pod/cloudzero-agent-helmless-xxxxx                      0/1     Completed   0          10m

NAME                                          TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)    AGE
service/cloudzero-agent-cz-aggregator         ClusterIP   10.100.x.x      <none>        80/TCP     10m
service/cloudzero-agent-cz-server             ClusterIP   10.100.x.x      <none>        80/TCP     10m
service/cloudzero-agent-cz-webhook            ClusterIP   10.100.x.x      <none>        443/TCP    10m
service/cloudzero-agent-cz-ksm                ClusterIP   10.100.x.x      <none>        8080/TCP   10m

NAME                                                  READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/cloudzero-agent-cz-aggregator         3/3     3            3           10m
deployment.apps/cloudzero-agent-cz-server             1/1     1            1           10m
deployment.apps/cloudzero-agent-cz-webhook            3/3     3            3           10m
deployment.apps/cloudzero-agent-cz-ksm                1/1     1            1           10m
```

**Key indicators of health:**

✅ **All deployments:** READY matches expected replicas (e.g., 3/3, 1/1)
✅ **All long-running pods:** STATUS = `Running`, READY shows all containers (e.g., 2/2, 1/1)
✅ **All job pods:** STATUS = `Completed`
✅ **No restarts:** RESTARTS column = 0 (some restarts during startup are normal)

#### Quick Diagnostic Commands

**Get detailed pod status:**

```bash
kubectl get pods -n <namespace>-o wide
```

**Check for problems:**

```bash
# Pods not running or not ready
kubectl get pods -n <namespace> --field-selector=status.phase!=Running

# Recent events
kubectl get events -n <namespace> --sort-by='.lastTimestamp' | tail -20

# Pod resource usage
kubectl top pods -n cloudzero-agent
```

**Check logs for errors:**

```bash
# Aggregator collector
kubectl logs -n <namespace> deployment/<release>-cz-aggregator -c collector --tail=50

# Aggregator shipper
kubectl logs -n <namespace> deployment/<release>-cz-aggregator -c shipper --tail=50

# Server collector
kubectl logs -n <namespace> deployment/<release>-cz-server -c collector --tail=50

# Webhook server
kubectl logs -n <namespace> deployment/<release>-cz-webhook --tail=50
```

**If you see problems, go to the relevant section:**

- Pods not `Running` → [Pod Status Issues](#pod-status-issues)
- Jobs not `Completed` → [Job Failure Diagnostics](#job-failure-diagnostics)
- Connection errors in logs → [Network Diagnostics](#network-diagnostics)
- Certificate errors → [Webhook Diagnostics](#webhook-diagnostics)

---

### Pending Pod Diagnostics

**Symptom:** Pods show `STATUS: Pending` for more than 2 minutes

```text
NAME                                             READY   STATUS    RESTARTS   AGE
cloudzero-agent-cz-aggregator-b56948b9b-vvcgs    0/2     Pending   0          5m
```

**Diagnostic:**

```bash
# Get detailed pod info
kubectl describe pod -n <namespace><pod-name>

# Look for events at the bottom:
# - "FailedScheduling" indicates scheduling issues
# - Check "Conditions" section for specific blockers
```

Key indicators in `kubectl describe pod` output:

```
Node:             <none>
Conditions:
  Type           Status
  PodScheduled   False
```

**Common causes and resolutions:**

**A. Insufficient resources (CPU/Memory)**

Event message:

```
Warning  FailedScheduling  18s (x7 over 21s)  default-scheduler  0/1 nodes are available: 1 Insufficient cpu. preemption: 0/1 nodes are available: 1 No preemption victims found for incoming pod.
```

Or for memory:

```
Warning  FailedScheduling  5s  default-scheduler  0/3 nodes are available: 3 Insufficient memory. preemption: 0/3 nodes are available: 3 No preemption victims found for incoming pod.
```

Resolution - reduce resource requests for the specific container:

```yaml
# values-override.yaml - for collector container
components:
  aggregator:
    collector:
      resources:
        requests:
          memory: "512Mi"  # Reduce if cluster is constrained
          cpu: "100m"

# For shipper container
components:
  aggregator:
    shipper:
      resources:
        requests:
          memory: "64Mi"
          cpu: "100m"
```

Or scale cluster to add more nodes.

**B. Node selector / affinity mismatch**

Event message:

```
0/3 nodes are available: 3 node(s) didn't match Pod's node affinity/selector
```

Resolution:

```bash
# Check node labels
kubectl get nodes --show-labels

# Adjust node selector in values
# Or remove nodeSelector if not needed
```

**C. PVC binding failures**

Event message:

```
persistentvolumeclaim "cloudzero-data" not found
```

Resolution:

```bash
# Check PVC status
kubectl get pvc -n cloudzero-agent

# Check storage class
kubectl get storageclass

# Verify storage provisioner is running
```

**D. Taints preventing scheduling**

Event message:

```
0/3 nodes are available: 3 node(s) had taints that the pod didn't tolerate
```

Resolution:

```yaml
# values-override.yaml
components:
  aggregator:
    tolerations:
      - key: "your-taint-key"
        operator: "Equal"
        value: "your-taint-value"
        effect: "NoSchedule"
```

### ImagePullBackOff Diagnostics

**Symptom:** Pods show `STATUS: ImagePullBackOff` or `ErrImagePull`

`kubectl get pods` shows `ErrImagePull` initially, then transitions to `ImagePullBackOff`:

```text
NAME                                             READY   STATUS              RESTARTS   AGE
<release>-cz-aggregator-644b8f6bd7-2fzfz         1/3     ImagePullBackOff    0          29s
<release>-cz-server-798645d7df-w85hx             1/3     Init:ErrImagePull   0          30s
```

Note: `Init:ErrImagePull` appears when the error occurs during init container execution.

**CloudZero agent uses:** `ghcr.io/cloudzero/cloudzero-agent/cloudzero-agent`

**Diagnostic:**

```bash
# Check pod status
kubectl get pods -n <namespace>

# Describe pod to see error details - look at State section
kubectl describe pod <pod-name> -n <namespace>

# Container State shows the error:
#     State:          Waiting
#       Reason:       ErrImagePull

# Check events for detailed error messages
kubectl get events -n <namespace> --field-selector reason=Failed
```

**Common causes and resolutions:**

**A. Image doesn't exist or wrong tag**

`kubectl get events` shows warning events with the full error. Look for `code = NotFound`:

```text
Warning   Failed   pod/<pod-name>   Failed to pull image "ghcr.io/cloudzero/cloudzero-agent/cloudzero-agent:wrong-tag": rpc error: code = NotFound desc = failed to pull and unpack image "ghcr.io/cloudzero/cloudzero-agent/cloudzero-agent:wrong-tag": failed to resolve reference "ghcr.io/cloudzero/cloudzero-agent/cloudzero-agent:wrong-tag": ghcr.io/cloudzero/cloudzero-agent/cloudzero-agent:wrong-tag: not found
```

Events progress from pull attempt to backoff:

```text
19s   Warning   Failed   pod/<pod-name>   Failed to pull image "...": rpc error: code = NotFound desc = ...
19s   Warning   Failed   pod/<pod-name>   Error: ErrImagePull
7s    Warning   Failed   pod/<pod-name>   Error: ImagePullBackOff
```

Resolution:

```yaml
# Verify and correct image tag in values-override.yaml
image:
  repository: ghcr.io/cloudzero/cloudzero-agent
  tag: "1.2.5" # Use a valid version tag
```

**B. Private registry requires authentication**

Many organizations require all container images to be pulled from private mirrors for compliance and security reasons. When images aren't available in the configured registry, events show:

```text
Warning  Failed  2m (x4 over 4m)  kubelet  Failed to pull image "your-registry/cloudzero-agent:1.2.5": rpc error: code = Unknown desc = failed to pull and unpack image "your-registry/cloudzero-agent:1.2.5": failed to resolve reference "your-registry/cloudzero-agent:1.2.5": pull access denied, repository does not exist or may require authorization
Warning  Failed  2m (x4 over 4m)  kubelet  Error: ErrImagePull
```

Resolution: The CloudZero Agent chart supports comprehensive image configuration for private registry environments. See the **[Managing Images](Managing-Images.md)** guide for:

- Configuring custom image repositories
- Setting up image pull secrets
- Mirroring all required images to your private registry

**C. Network policy blocks registry access**

Events show:

```
Warning  Failed  2m (x4 over 4m)  kubelet  Failed to pull image "ghcr.io/cloudzero/cloudzero-agent:1.2.5": rpc error: code = Unknown desc = failed to pull and unpack image "ghcr.io/cloudzero/cloudzero-agent:1.2.5": failed to copy: httpReadSeeker: failed open: failed to do request: dial tcp: i/o timeout
```

Resolution:

```bash
# Test connectivity to registry
kubectl run test-registry --image=curlimages/curl --rm -it -- \
  curl -v https://ghcr.io/v2/

# Check network policies
kubectl get networkpolicies -n cloudzero-agent
```

Allow egress to `ghcr.io` (GitHub Container Registry) in network policy.

**D. Rate limiting from registry**

Events show:

```
Warning  Failed  2m (x4 over 4m)  kubelet  Failed to pull image: rpc error: code = Unknown desc = toomanyrequests: You have reached your pull rate limit
```

Resolution:

- Authenticate with GitHub Container Registry to increase rate limits
- Consider mirroring images to private registry
- Wait for rate limit to reset

### CrashLoopBackOff Diagnostics

**Symptom:** Pods show `STATUS: CrashLoopBackOff` with increasing restart count

```text
NAME                                             READY   STATUS             RESTARTS      AGE
cloudzero-agent-cz-aggregator-b9bf649f6-v2scs    1/2     CrashLoopBackOff   3 (23s ago)   68s
```

**Diagnostic:**

```bash
# Check current logs
kubectl logs -n <namespace><pod-name> -c <container-name> --tail=100

# Check previous container logs (before crash)
kubectl logs -n <namespace><pod-name> -c <container-name> --previous

# Describe pod for exit codes
kubectl describe pod -n <namespace><pod-name>
# Look for "Last State" showing exit code and reason
```

**Common causes and resolutions:**

**A. OOMKilled (Out of Memory)**

`kubectl get pods` typically shows `CrashLoopBackOff` in STATUS column (OOMKilled is rarely visible directly in STATUS as it transitions quickly to CrashLoopBackOff after restart):

```text
NAME                                              READY   STATUS             RESTARTS      AGE
cloudzero-agent-cz-server-7d4f8b9c6-rlwdm         0/1     CrashLoopBackOff   3 (50s ago)   3m21s
```

**To confirm OOMKilled**, use `kubectl describe pod/$POD_NAME` to check the termination reason. Look for **Exit Code 137** which indicates SIGKILL (128 + 9), typically from the OOM killer.

The Reason field may show `OOMKilled` explicitly, or simply `Error`, depending on the container runtime:

```text
    State:          Waiting
      Reason:       CrashLoopBackOff
    Last State:     Terminated
      Reason:       OOMKilled
      Exit Code:    137
      Started:      Fri, 12 Dec 2025 09:46:29 -0500
      Finished:     Fri, 12 Dec 2025 09:46:29 -0500
```

**Key indicator:** Exit Code 137 confirms OOMKilled even if Reason shows "Error" instead of "OOMKilled".

`kubectl get events` may show additional context:

**Example:** The agent-server is the most common component to experience OOMKilled due to large cluster size or low memory limits.

Resolution - increase memory limits for the agent-server container:

```yaml
# values-override.yaml - for agent-server container
components:
  agent:
    resources:
      # Increase memory request and limit
      requests:
        memory: "1Gi"
      limits:
        memory: "2Gi"
```

For very large clusters, consider [federated mode](#high-memory-usage).

**B. Liveness probe failing**

Event message:

```
Liveness probe failed: HTTP probe failed
```

Resolution:

```yaml
# Adjust probe timing
components:
  aggregator:
    livenessProbe:
      initialDelaySeconds: 60 # Increase if slow startup
      timeoutSeconds: 10
```

**D. Dependency not available**

Log pattern:

```
Error: failed to connect to dependency
Error: timeout waiting for service
```

Resolution:

- Check that dependent services are running (e.g., webhook-server for backfill)
- Verify service DNS resolution
- Check network policies allow internal communication

### Job Failure Diagnostics

The agent uses one-time jobs for initialization. If these fail, the agent may not function correctly.

**Common causes of job failures:**

- **RBAC permissions insufficient** - Jobs need permissions to create resources
- **Policy engines blocking** - OPA Gatekeeper, Kyverno policies denying job creation
- **Image pull issues** - Cannot access job images
- **Resource constraints** - Insufficient cluster resources

**Check for policy engines:**

```bash
# OPA Gatekeeper
kubectl get pods -n gatekeeper-system
kubectl get constraints

# Kyverno
kubectl get pods -n kyverno
kubectl get cpol,pol

# Check if policies are blocking jobs
kubectl get events -n <namespace>| grep -i "denied\|blocked\|policy"
```

#### init-cert Job Failed

**Note:** Current chart versions use cert-manager for certificate management. This section applies to older installations using init-cert jobs.

**Symptom:** `<release>-init-cert-*` pod shows `STATUS: Error` or `Failed`

**Purpose:** Generates TLS certificates for webhook server

**Diagnostic:**

```bash
# Check job status
kubectl get job -n <namespace> | grep init-cert

# Get pod logs
kubectl logs -n <namespace> job/<release>-init-cert

# Describe job for events
kubectl describe job -n <namespace> <release>-init-cert
```

**Common causes and resolutions:**

**A. Image pull failure**

Jobs may fail if images cannot be pulled. This commonly occurs in environments that require images from private registries.

Resolution: See the **[Managing Images](Managing-Images.md)** guide for configuring image repositories and pull secrets for all components including jobs.

**B. RBAC permissions insufficient**

The agent requires cluster-level read access to various Kubernetes resources.

Log pattern:

```
Error: failed to create secret: forbidden
```

Resolution:

```bash
# Verify service account permissions
kubectl auth can-i create secrets -n <namespace> \
  --as=system:serviceaccount:<namespace>:<release>-init-cert

# Check if ClusterRole/ClusterRoleBinding were created
kubectl get clusterrole <release>-init-cert
kubectl get clusterrolebinding <release>-init-cert

# Verify general agent permissions
kubectl auth can-i get nodes --as=system:serviceaccount:<namespace>:<release>
kubectl auth can-i list pods --all-namespaces --as=system:serviceaccount:<namespace>:<release>
```

**C. Policy engine denying job**

OPA Gatekeeper, Kyverno, or other policy engines may block job creation based on security policies.

Log pattern:

```
Error: admission webhook denied the request
```

Resolution:

- Check policy engine logs for specific denial reason
- Review constraints/policies to understand requirements
- Verify the chart's default security context meets policy requirements (runs as non-root user 65534)
- Create policy exception if needed

**D. Certificate generation error**

Log pattern:

```
Error: failed to generate certificate
openssl: error while loading shared libraries
```

Resolution:

- Check init-cert image is correct and available
- Verify image is not corrupted
- Try re-running: `kubectl delete job -n <namespace> <release>-init-cert`
- Helm will recreate the job on next upgrade

#### backfill Job Failed

**Symptom:** `<release>-backfill-*` pod shows `STATUS: Error` or `Failed`

**Purpose:** Backfills existing Kubernetes resources into CloudZero's tracking system

**Diagnostic:**

```bash
# Check job status
kubectl get job -n <namespace> | grep backfill

# Get pod logs (replace <hash> with actual job hash)
kubectl logs -n <namespace> job/<release>-backfill-<hash> --tail=100

# Check previous attempts if job restarted
kubectl logs -n <namespace> job/<release>-backfill-<hash> --previous
```

**Common causes and resolutions:**

**A. Cannot reach webhook server**

The backfill job waits for the webhook to become available before proceeding. If the webhook is not ready, you'll see repeated warning messages with exponential backoff:

```json
{"level":"warn","attempt":1,"url":"https://<release>-cz-webhook.<namespace>.svc.cluster.local/validate","error":"webhook request failed: Post \"https://<release>-cz-webhook.<namespace>.svc.cluster.local/validate\": dial tcp 10.96.215.159:443: connect: connection refused","time":1765306948,"message":"still awaiting webhook API availability, next attempt in 1.285167021 seconds"}
{"level":"warn","attempt":2,"url":"https://<release>-cz-webhook.<namespace>.svc.cluster.local/validate","error":"webhook request failed: Post \"https://<release>-cz-webhook.<namespace>.svc.cluster.local/validate\": dial tcp 10.96.215.159:443: connect: connection refused","time":1765306949,"message":"still awaiting webhook API availability, next attempt in 2.22874385 seconds"}
```

**Note:** This is normal behavior during initial deployment - the backfill job will retry until the webhook is ready. Only investigate if the warnings persist for more than 5 minutes.

Resolution:

1. Verify webhook pods are running and ready:

```bash
kubectl get pods -n <namespace> -l app.kubernetes.io/part-of=cloudzero-agent,app.kubernetes.io/name=webhook-server
# Expect: All pods show READY 1/1 (or 2/2 with Istio sidecar), STATUS Running
```

2. Check webhook service endpoints:

```bash
kubectl get endpoints -n <namespace> <release>-cz-webhook
# Should show IP addresses of webhook pods - if empty, webhook pods aren't ready
```

3. Check webhook pod logs for startup errors:

```bash
kubectl logs -n <namespace> -l app.kubernetes.io/part-of=cloudzero-agent,app.kubernetes.io/name=webhook-server --tail=50
```

4. Test connectivity from within the cluster:

```bash
kubectl run test-webhook --image=curlimages/curl --rm -it -n <namespace> -- \
  curl -k https://<release>-cz-webhook.<namespace>.svc.cluster.local:443/healthz
```

**B. Istio/service mesh interference**

**Example:** Backfill or webhook may fail due to Istio mTLS issues.

**Note:** By default, the chart disables Istio sidecar injection on webhook pods to avoid mTLS interference with Kubernetes API admission requests. However, this also prevents the webhook from using mTLS to communicate with other services.

**Recommended configuration for Istio environments with STRICT mTLS:**

For full Istio integration where webhook pods have sidecars but can still receive admission requests:

```yaml
# values-override.yaml
insightsController:
  server:
    # Remove the default sidecar.istio.io/inject: "false" annotation
    suppressIstioAnnotations: true

components:
  webhookServer:
    podAnnotations:
      # Exclude inbound port 8443 from sidecar - allows K8s API admission requests
      traffic.sidecar.istio.io/excludeInboundPorts: "8443"
    backfill:
      podAnnotations:
        # Exclude outbound port 443 from sidecar - allows direct HTTPS to webhook
        traffic.sidecar.istio.io/excludeOutboundPorts: "443"
```

This configuration:

- Allows webhook pods to have Istio sidecars for outbound mTLS
- Excludes inbound port 8443 so K8s API can send admission requests with custom TLS
- Excludes outbound port 443 on backfill so it can reach the webhook directly

**Diagnostic commands:**

```bash
# Verify webhook pod container count (2/2 = has sidecar, 1/1 = no sidecar)
kubectl get pods -n <namespace> -l app.kubernetes.io/part-of=cloudzero-agent,app.kubernetes.io/name=webhook-server

# Check if namespace has Istio injection enabled
kubectl get namespace cloudzero-agent -o jsonpath='{.metadata.labels.istio-injection}'

# Check PeerAuthentication mode
kubectl get peerauthentication -n cloudzero-agent
```

See also: [Service Mesh Diagnostics](#service-mesh-diagnostics)

**C. RBAC/API access insufficient**

Log pattern:

```
Error: failed to list pods: forbidden
Error: failed to get namespace: forbidden
```

Resolution:

```bash
# Verify ClusterRole includes necessary permissions
kubectl describe clusterrole <release>-backfill

# Check ClusterRoleBinding
kubectl get clusterrolebinding <release>-backfill
```

**D. OOMKilled during processing**

Last State shows:

```
Reason: OOMKilled
Exit Code: 137
```

**Example:** Backfill jobs may be OOMKilled in large cluster.

Resolution:

```yaml
# values-override.yaml
components:
  webhookServer:
    backfill:
      resources:
        limits:
          memory: "4Gi"
        requests:
          memory: "2Gi"
```

**E. Policy engine denying job**

OPA Gatekeeper, Kyverno, or other policy engines may block job creation.

Log pattern:

```
Error: admission webhook denied the request
```

Resolution:

- Check policy engine logs for specific denial reason
- Review the chart's default security context (runs as non-root user 65534)
- Verify job configuration meets policy requirements
- Create policy exception if needed

#### confload/helmless Job Failed

**Symptom:** `<release>-confload-*` or `<release>-helmless-*` pod shows `STATUS: Error` or `Failed`

**Purpose:** Load configuration and perform Helm-less setup tasks

**Diagnostic:**

```bash
# Check job status
kubectl get job -n <namespace> | grep -E 'confload|helmless'

# Get logs (replace <hash> with actual job hash)
kubectl logs -n <namespace> job/<release>-confload-<hash>
kubectl logs -n <namespace> job/<release>-helmless-<hash>
```

**Common causes and resolutions:**

**A. Configuration errors**

Log pattern:

```
Error: invalid configuration
Error: failed to parse config
```

Resolution:

- Review values-override.yaml for syntax errors
- Verify all required configuration fields present
- Check logs for specific validation errors

**B. Cannot reach CloudZero API**

Log pattern:

```
Error: failed to connect to api.cloudzero.com
Error: timeout connecting to API
```

Resolution:

- Verify network egress to `api.cloudzero.com`
- Check network policies allow API access
- Test connectivity: see [Cannot Reach CloudZero API](#cannot-reach-cloudzero-api)

**C. Invalid API key**

Log pattern:

```
Error: authentication failed
Error: invalid API key
Error: 401 Unauthorized
```

Resolution:

- Verify API key is correct in secret
- Check secret exists and is mounted correctly:

```bash
kubectl get secret -n <namespace>cloudzero-agent-api-key
kubectl describe pod -n <namespace><confload-pod> | grep -A5 Mounts
```

**D. Policy engine blocking job**

OPA Gatekeeper, Kyverno, or other policy engines may block job creation.

Resolution:

- Check policy engine logs for specific denial reason
- Review the chart's default security context (runs as non-root user 65534)
- Verify job configuration meets policy requirements
- Create policy exception if needed

### Webhook Diagnostics

#### Webhook Validation Failures

**Symptom:** Webhook not validating resources, or validation errors in pod creation

**Diagnostic:**

```bash
# Check ValidatingWebhookConfiguration (name matches release)
kubectl get validatingwebhookconfiguration <release>-cz-webhook

# Describe for details
kubectl describe validatingwebhookconfiguration <release>-cz-webhook

# Check webhook service
kubectl get svc -n <namespace> <release>-cz-webhook

# Test webhook endpoint
kubectl run test-webhook --image=curlimages/curl --rm -it -n <namespace> -- \
  curl -k https://<release>-cz-webhook.<namespace>.svc.cluster.local:443/healthz
```

**Common causes and resolutions:**

**A. Certificate not issued or expired**

Webhook configuration shows:

```yaml
caBundle: "" # Empty or missing
```

Resolution:

```bash
# Current chart uses cert-manager - check certificate status
kubectl get certificate -n <namespace>

# Check if TLS secret was created
kubectl get secret -n <namespace> <release>-cz-webhook-tls

# For older installations using init-cert job:
kubectl get job -n <namespace> | grep init-cert
```

If the secret exists, always verify the actual certificate dates rather than
assuming whether it's expired. The agent's self-signed certificates default to
a 100-year validity period, but this is configurable and could be set to
something much shorter:

```bash
# Check the certificate's validity dates, issuer, and subject
kubectl get secret -n <namespace> <release>-cz-webhook-tls \
  -o jsonpath='{.data.tls\.crt}' | base64 -d | \
  openssl x509 -noout -subject -issuer -dates -fingerprint

# Example output for a healthy certificate:
#   subject=O=CloudZero, CN=<release>-cz-webhook-ca
#   issuer=O=CloudZero, CN=<release>-cz-webhook-ca
#   notBefore=Mar 24 14:13:50 2026 GMT
#   notAfter=Feb 28 14:13:50 2126 GMT    <-- 100-year validity
#   SHA1 Fingerprint=91:E6:11:67:...

# Also check the CA certificate if present
kubectl get secret -n <namespace> <release>-cz-webhook-tls \
  -o jsonpath='{.data.ca\.crt}' | base64 -d | \
  openssl x509 -noout -subject -issuer -dates -fingerprint
```

If the certificate has expired, the fix depends on how it was created:

- **cert-manager**: Check the Certificate resource (`kubectl get certificate -n <namespace>`) -- cert-manager should renew automatically. If it hasn't, check cert-manager pod logs.
- **init-cert job** (older installations): Delete the TLS secret and trigger a Helm upgrade to regenerate it.

If the `notAfter` date shows an unusually short validity (days or weeks instead
of years), someone may have configured a short certificate lifetime without
setting up automatic rotation. The agent does not rotate certificates
automatically -- either enable cert-manager or increase the validity period.

**B. CA bundle mismatch**

Log pattern in webhook pods:

```
Error: TLS handshake error
Error: certificate signed by unknown authority
```

Resolution:

- Verify caBundle in ValidatingWebhookConfiguration matches the CA used to sign certificate
- Check that init-cert job completed successfully and updated the configuration

You can verify whether the caBundle matches the secret by comparing fingerprints:

```bash
# Get the fingerprint from the VWC's caBundle
kubectl get validatingwebhookconfiguration <release>-cz-webhook \
  -o jsonpath='{.webhooks[0].clientConfig.caBundle}' | base64 -d | \
  openssl x509 -noout -fingerprint

# Get the fingerprint from the secret's ca.crt
kubectl get secret -n <namespace> <release>-cz-webhook-tls \
  -o jsonpath='{.data.ca\.crt}' | base64 -d | \
  openssl x509 -noout -fingerprint

# These fingerprints should match. If they don't, the VWC is using a
# stale CA bundle that doesn't correspond to the current certificate.
```

**C. Service mesh creating TLS conflicts**

**Example:** TLS handshake errors may occur due to Istio mTLS interference.

See: [Service Mesh Diagnostics](#service-mesh-diagnostics)

**D. Webhook pods not ready**

Check webhook pod status:

```bash
kubectl get pods -n <namespace>| grep webhook-server

# If not Running, investigate pod issues
kubectl describe pod -n <namespace><webhook-pod>
```

**E. Webhook not receiving requests**

Test webhook directly:

```bash
# Create test AdmissionReview request file
cat > /tmp/admission-review.json <<EOF
{
  "apiVersion": "admission.k8s.io/v1",
  "kind": "AdmissionReview",
  "request": {
    "uid": "test-12345",
    "kind": {"group": "", "version": "v1", "kind": "Pod"},
    "resource": {"group": "", "version": "v1", "resource": "pods"},
    "namespace": "default",
    "operation": "CREATE",
    "object": {
      "apiVersion": "v1",
      "kind": "Pod",
      "metadata": {"name": "test-pod"},
      "spec": {"containers": [{"name": "test", "image": "nginx"}]}
    }
  }
}
EOF

# Port-forward and test
kubectl port-forward -n <namespace> svc/<release>-cz-webhook 8443:443

# In another terminal
curl -k -X POST https://localhost:8443/validate \
  -H "Content-Type: application/json" \
  -d @/tmp/admission-review.json
```

**For detailed certificate troubleshooting**, see: [cert-trouble-shooting.md](cert-trouble-shooting.md)

#### Webhook Unreachable / API Server Latency

**Symptom:** Slow pod operations, API server timeouts, degraded cluster performance

The CloudZero agent uses `failurePolicy: Ignore`, which means an unreachable webhook **will not block** pod operations. However, each operation must wait for the webhook timeout before proceeding, causing latency.

**What happens when webhook is unreachable:**

1. API server sends admission request to webhook
2. Webhook is unreachable (no endpoints, network policy blocking, etc.)
3. API server waits for timeout (default: 10 seconds)
4. After timeout, API server **ignores the failure** and allows the operation
5. Result: Every pod create/update/delete takes 10+ seconds

**Real-world impact:** In clusters with frequent pod churn, this can cause significant API server latency and degraded cluster performance.

**Diagnostic:**

```bash
# Check webhook pod status
kubectl get pods -n <namespace> -l app.kubernetes.io/part-of=cloudzero-agent,app.kubernetes.io/name=webhook-server

# Check webhook endpoints
kubectl get endpoints -n <namespace>| grep webhook

# Test webhook connectivity from API server perspective
kubectl get --raw "/readyz/poststarthook/generic-apiserver-start-informers"

# Check for network policies blocking webhook
kubectl get networkpolicies -n cloudzero-agent
kubectl get networkpolicies --all-namespaces -o yaml | grep -A20 "webhook"
```

**Common Causes:**

| Cause                   | Symptom                        | Resolution                                |
| ----------------------- | ------------------------------ | ----------------------------------------- |
| Webhook scaled to 0     | No pods running                | Scale deployment to 1+ replicas           |
| OOMKilled webhook       | Pod restarts, CrashLoopBackOff | Increase memory limits                    |
| Network policy blocking | Pods running but unreachable   | Allow API server ingress (see below)      |
| Node failure            | Pods evicted, pending          | Wait for node recovery or reschedule      |
| Image pull failure      | ImagePullBackOff               | Fix image pull secrets or registry access |

**Resolution for Network Policy blocking:**

If a NetworkPolicy is blocking API server → webhook traffic:

```yaml
# Allow API server to reach webhook
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-apiserver-to-webhook
  namespace: cloudzero-agent
spec:
  podSelector:
    matchLabels:
      app.kubernetes.io/name: webhook-server
  policyTypes:
    - Ingress
  ingress:
    - from:
        - namespaceSelector: {} # API server can come from any namespace
      ports:
        - protocol: TCP
          port: 443
```

**Note:** The CloudZero agent is designed to be non-blocking. The webhook only observes resources for cost allocation - it never denies requests. If the webhook is unavailable, cost allocation data may be incomplete but cluster operations continue normally.

#### Webhook Storage Write Failures

**Symptom:** Webhook pods restarting, or `"failed to write data to storage"` messages in webhook logs

**Error message patterns:**

```json
{
  "level": "error",
  "error": "context canceled",
  "message": "failed to write data to storage"
}
```

At fatal level (triggers pod restart):

```json
{
  "level": "fatal",
  "message": "storage write create failure"
}
```

TLS handshake timeouts on inbound connections:

```
TLS handshake error from 10.0.0.1:12345: read tcp 10.0.0.2:8443->10.0.0.1:12345: i/o timeout
```

**What's happening:** The webhook receives Kubernetes admission requests (resource create/update/delete events), extracts metadata, and writes it to its internal storage. When this write fails, the webhook logs an error and discards the event. If the failure occurs at a critical point during initialization or persistence, the webhook logs a fatal error and the container restarts.

A small number of these errors (a few per day) is usually transient and not concerning -- network hiccups, API server load spikes, or brief connectivity interruptions can all cause isolated failures. The webhook will process the next event normally.

**When to investigate:**

- Fatal-level `"storage write create failure"` messages causing repeated restarts
- Persistent `"context canceled"` errors on every write attempt
- TLS handshake timeouts appearing in bursts

**Common causes and resolutions:**

**A. Network policy or firewall interference**

If a NetworkPolicy is blocking traffic to the webhook on port 8443, legitimate admission requests will time out during the TLS handshake.

Resolution: Verify network policies allow the Kubernetes API server to reach the webhook service on port 8443. See [Webhook Unreachable / API Server Latency](#webhook-unreachable--api-server-latency) for a NetworkPolicy example.

**B. API server under heavy load**

When the cluster's API server is overloaded, it may send admission requests but then cancel the context before the webhook can respond, resulting in `"context canceled"` errors.

Resolution: This is a cluster-wide issue, not specific to the CloudZero Agent. Check API server health and latency metrics. Consider spreading admission webhooks across fewer resources if the cluster has many mutating/validating webhooks.

**C. Webhook resource limits too low**

If the webhook is CPU-throttled or nearing its memory limit, it may not process requests quickly enough, leading to timeouts.

Resolution:

```yaml
# values-override.yaml
components:
  webhookServer:
    resources:
      limits:
        cpu: "1000m"
        memory: "512Mi"
      requests:
        cpu: "250m"
        memory: "128Mi"
```

### Webhook Not Receiving Admission Requests

#### Symptom: Webhook pods are running and healthy but flush operations consistently report zero records

**What you'll see in the logs:**

The webhook's pusher flushes every 60 seconds (configurable via `insightsController.server.send_interval`, default `1m`). When there are records to push, the webhook logs at **info** level:

```json
{
  "level": "info",
  "recordCount": 14,
  "message": "Pushing records to remote write endpoint"
}
```

**On any active cluster, you should see this line approximately every 60 seconds.** If you do not see a single `"Pushing records"` line within 2-3 minutes of the webhook starting up, the webhook is not receiving admission requests. Do not wait longer to confirm -- the 60-second flush interval means this is diagnostic, not ambiguous. Forty-nine minutes of silence is forty-nine consecutive empty flushes, not "it might need more time."

This symptom is particularly insidious because it is **completely silent at the default info log level**. When there are zero records, the flush cycle only logs at debug level:

```json
{
  "level": "debug",
  "message": "Starting flush operation"
}
{
  "count": 0,
  "level": "debug",
  "message": "Found records to send"
}
```

At info level, there is no "count: 0" message, no error, no warning -- just silence. The webhook appears healthy (probes pass, pod is Running, TLS is initialized) and nothing in the logs suggests a problem. You must recognize the _absence_ of `"Pushing records"` as the symptom.

**Impact:** Without admission requests, the webhook cannot capture labels and annotations on Kubernetes resources in real time. Short-lived resources (Jobs, Pods) that come and go between backfill runs will be missed entirely. The backfill cronjob (runs every 12 hours by default) partially compensates by scanning existing resources, but coverage will have gaps.

**What's happening:** The flow works like this:

1. The Kubernetes API server consults the `ValidatingWebhookConfiguration` to decide whether to send admission review requests to the webhook
2. If the VWC exists and the API server trusts the webhook's TLS certificate (via the `caBundle` field), it sends a POST request to the webhook's `/validate` endpoint
3. The webhook handler (`app/handlers/webhook.go`) deserializes the admission review, calls the domain controller's `Review` method, which writes the resource metadata to the in-memory store (`app/domain/webhook/handler/generic.go`)
4. The pusher (`app/domain/pusher/pusher.go`) periodically queries the store for records where `sent_at IS NULL` and ships them to the aggregator

If step 1 or 2 breaks, the webhook pods never receive any HTTP requests, the store stays empty, and every flush reports `count: 0`. The webhook itself is perfectly healthy -- it's just never contacted.

**Diagnostic steps:**

```bash
# 1. Check if the ValidatingWebhookConfiguration exists
kubectl get validatingwebhookconfigurations -l app.kubernetes.io/part-of=cloudzero-agent

# 2. If it exists, check the caBundle
kubectl get validatingwebhookconfiguration <name> -o jsonpath='{.webhooks[0].clientConfig.caBundle}' | wc -c
# A valid caBundle is typically 1000-2000 characters. Empty or very short = broken.

# 3. Verify the caBundle matches the CA in the webhook TLS secret
kubectl get secret <release>-cz-webhook-tls -n <namespace> -o jsonpath='{.data.ca\.crt}' | wc -c
# These should be the same value.

# 4. Check that the webhook service resolves to healthy endpoints
kubectl get endpoints -n <namespace> -l app.kubernetes.io/name=webhook-server
```

**Common causes and resolutions:**

**A. ValidatingWebhookConfiguration missing entirely**

If `kubectl get validatingwebhookconfigurations` returns nothing matching the agent, the webhook was never registered with the API server.

Possible reasons:

- The `insightsController.labels.enabled` or `insightsController.annotations.enabled` values are both `false` (the VWC template requires at least one to be `true`)
- A policy engine (OPA Gatekeeper, Kyverno) is blocking creation of ValidatingWebhookConfigurations
- A GitOps tool excluded the VWC resource from sync

Resolution: Verify your Helm values include label or annotation collection enabled, and check that no cluster policy is blocking webhook registration.

**B. caBundle empty or invalid**

The VWC exists but the `caBundle` field is empty or doesn't match the CA that signed the webhook's TLS certificate. The Kubernetes API server won't send requests to a webhook whose certificate it can't verify. Because the webhook's `failurePolicy` is `Ignore`, the API server silently skips the webhook -- no errors appear in the webhook logs, the API server logs, or anywhere visible to the user. The webhook just never receives any traffic.

This typically happens when:

- The `init-cert` job that generates the self-signed certificate ran but failed to write the CA bundle back to the VWC (e.g., RBAC issue, API server timeout during job execution)
- The VWC was recreated by a GitOps tool after the init-cert job ran, without the caBundle
- Certificate rotation invalidated the original CA

Resolution: The most robust fix is to enable cert-manager integration, which continuously manages the CA bundle through the `cert-manager.io/inject-ca-from` annotation:

```yaml
# values-override.yaml
insightsController:
  tls:
    useCertManager: true
```

This requires cert-manager to be installed in the cluster. With cert-manager, the CA bundle is automatically injected and kept current -- there is no one-shot job that can silently fail.

If cert-manager is not available, you can manually restore the caBundle from the webhook TLS secret:

```bash
CA_BUNDLE=$(kubectl get secret <release>-cz-webhook-tls -n <namespace> -o jsonpath='{.data.ca\.crt}')
kubectl patch validatingwebhookconfiguration <name> \
  --type='json' \
  -p="[{\"op\": \"replace\", \"path\": \"/webhooks/0/clientConfig/caBundle\", \"value\": \"$CA_BUNDLE\"}]"
```

Admission requests should start flowing immediately after the caBundle is restored -- no pod restart is required.

**C. Istio or service mesh intercepting webhook traffic**

If Istio sidecar injection is enabled on webhook pods, Envoy intercepts inbound TLS traffic on port 8443 and presents its own mTLS certificate instead of the webhook's self-signed certificate. The Kubernetes API server doesn't trust Istio's certificate, so the admission request fails. With `failurePolicy: Ignore`, this failure is silent.

Symptoms: The webhook logs may show TLS handshake errors (`"tls: bad certificate"`) from the Istio sidecar, or no errors at all if Istio terminates the connection before it reaches the webhook.

Resolution: Upgrade to the latest version of the Helm chart, which made several improvements to harden the webhook's TLS configuration against service mesh interference. The chart now automatically detects Istio and applies the appropriate port exclusion annotations so that admission webhook traffic bypasses the service mesh proxy. For environments with cert-manager and Istio's cert-manager integration (istio-csr), enable `insightsController.tls.useCertManager` for seamless mTLS compatibility.

### Configuration Diagnostics

#### Region or Account ID Mismatch

**Symptom:** Webhook and shipper pods log warnings about mismatched region or account ID on every startup

**Error message patterns:**

```json
{
  "level": "warn",
  "provided": "US East 1",
  "detected": "us-east-1",
  "message": "provided region does not match detected region"
}
```

```json
{
  "level": "warn",
  "provided": "1234567890",
  "detected": "0987654321",
  "message": "provided account ID does not match detected account ID"
}
```

**What's happening:** The agent includes a component called the Scout that automatically detects the cloud region and account ID from the cluster environment (AWS instance metadata, Azure IMDS, GCP metadata server, etc.). When you also provide these values in the Helm configuration, the agent compares them against what the Scout detects. If they don't match, it logs a warning.

This matters because the region and account ID are attached to every metric the agent ships. If they're wrong, the downstream pipeline can't match metrics to the correct billing records, which means cost attribution won't work properly. The agent will continue to run -- it uses the provided values, not the detected ones -- but the data it sends may be unusable.

**Common causes:**

**A. Region naming format mismatch**

Cloud providers use multiple naming conventions for regions. A typical example is Azure, which has display names (`Germany West Central`), programmatic names (`germanywestcentral`), and short names (`gwc`). The agent expects the programmatic name.

For Azure regions, a full list of programmatic names is available at: https://learn.microsoft.com/en-us/azure/reliability/regions-list

For AWS, the programmatic name is what you see in the console URL or `aws configure` (e.g., `us-east-1`).

**B. Wrong account/subscription ID**

The configured ID doesn't match the account the cluster actually runs in. This can happen when configuration is copied between environments (e.g., staging values applied to production, or one subscription's ID used for a cluster in a different subscription).

**Resolution: Use the Scout**

The simplest fix is to remove the `cloudAccountId` and `region` values from your configuration entirely and let the Scout detect them automatically:

```yaml
# values-override.yaml
# Just provide the cluster name -- the Scout handles the rest
clusterName: "my-cluster"
# cloudAccountId: <removed>
# region: <removed>
```

The Scout works in most cloud environments (AWS, Azure, GCP). If the Scout cannot detect these values -- for example, in an on-premises cluster or an environment where the metadata service is blocked -- the agent will fail to start and enter `CrashLoopBackOff`. There is no silent failure mode where the agent runs with bad values. This makes it safe to try: if it works, you're done; if it doesn't, you'll know immediately and can add the values back.

If you prefer to set the values explicitly, verify them against what the Scout detects (visible in the warning logs) and ensure you're using the cloud provider's programmatic region name.

### Deployment Integrity Diagnostics

#### Dual or Stale Deployments

**Symptom:** Two sets of pods for the same component, or old resources coexisting with new ones

```text
NAME                                             READY   STATUS    RESTARTS   AGE
cz-agent-cz-aggregator-xxxxx-yyyyy               2/2     Running   0          2d
cz-agent-cz-aggregator-xxxxx-zzzzz               2/2     Running   0          2d
my-release-cz-aggregator-aaaaa-bbbbb              2/2     Running   0          1h
my-release-cz-aggregator-aaaaa-ccccc              2/2     Running   0          1h
```

**What's happening:** The cluster has resources from two different Helm releases (or two different deployment methods) for the same agent. This typically happens when:

- The Helm release name was changed during an upgrade
- The deployment method changed (e.g., from direct `helm install` to ArgoCD) without cleaning up the old release
- A migration was started but not completed

Running two copies of the agent against the same cluster wastes resources and can cause metric duplication.

**Diagnostic:**

```bash
# Check for multiple Helm releases
helm list -n <namespace>

# Check for resources with different release labels
kubectl get deployments -n <namespace> --show-labels

# Look for deployments with different release name prefixes
kubectl get deployments -n <namespace>
```

**Resolution:**

1. Identify which deployment is the current/intended one (usually the newer one)
2. Remove the stale deployment:

```bash
# If it's a Helm release
helm uninstall <old-release-name> -n <namespace>

# If resources were applied directly (e.g., kubectl apply)
kubectl delete deployment -n <namespace> <old-deployment-name>
kubectl delete service -n <namespace> <old-service-name>
# ... repeat for all stale resources
```

3. Verify only one set of agent resources remains:

```bash
kubectl get all -n <namespace>
```

### Network Diagnostics

#### Cannot Reach CloudZero API

**Symptom:** Connection timeouts or failures to `api.cloudzero.com` in logs

**Error message patterns in shipper logs (JSON format):**

```json
{
  "level": "error",
  "error": "giving up after 10 attempt(s): Post \"https://api.cloudzero.com/v1/...\": dial tcp 52.x.x.x:443: i/o timeout: the http request failed",
  "message": "failed to allocate presigned URLs"
}
```

```json
{
  "level": "error",
  "error": "giving up after 10 attempt(s): Post \"https://api.cloudzero.com/v1/...\": dial tcp: lookup api.cloudzero.com: no such host: the http request failed",
  "message": "failed to allocate presigned URLs"
}
```

```json
{
  "level": "error",
  "error": "giving up after 10 attempt(s): Post \"https://api.cloudzero.com/v1/...\": net/http: TLS handshake timeout: the http request failed",
  "message": "failed to allocate presigned URLs"
}
```

**Required endpoints:**

- `api.cloudzero.com` - CloudZero API
- `https://cz-live-container-analysis-<ORGID>.s3.amazonaws.com` - Customer S3 bucket
- `*.s3.amazonaws.com` - S3 service endpoints (if using VPC endpoints)

**Diagnostic:**

```bash
# Test from within cluster (creates temporary pod)
kubectl run test-api --image=curlimages/curl --rm -it -- \
  curl -v https://api.cloudzero.com/healthz

# Check logs for connection errors
kubectl logs -n <namespace> deployment/<release>-cz-aggregator -c shipper | grep -i "api.cloudzero"
kubectl logs -n <namespace>job/<release>-confload-<hash> | grep -i error

# Check for network policies that might block egress
kubectl get networkpolicies -n cloudzero-agent
kubectl get networkpolicies --all-namespaces | grep cloudzero
```

**Common causes and resolutions:**

**A. Network policy blocking egress**

**Example:** Organizations with restrictive default-deny egress policies requiring explicit whitelist.

Resolution:

```yaml
# Create NetworkPolicy allowing CloudZero API access
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: cloudzero-agent-egress
  namespace: cloudzero-agent
spec:
  podSelector:
    matchLabels:
      app.kubernetes.io/name: cloudzero-agent
  policyTypes:
    - Egress
  egress:
    - to:
        - namespaceSelector: {}
      ports:
        - protocol: TCP
          port: 443
    - to: # Allow DNS
        - namespaceSelector: {}
          podSelector:
            matchLabels:
              k8s-app: kube-dns
      ports:
        - protocol: UDP
          port: 53
```

Or update existing network policies to allow egress to external HTTPS (port 443).

**B. Firewall or security group blocking**

Resolution:

- Work with network team to whitelist `api.cloudzero.com` (IP: check current)
- Allow outbound HTTPS (port 443) from cluster nodes/pods
- If using proxy, configure proxy settings

**C. DNS resolution failure**

Diagnostic:

```bash
kubectl run test-dns --image=busybox --rm -it -- nslookup api.cloudzero.com
```

Resolution:

- Verify CoreDNS/kube-dns is running
- Check DNS configuration in cluster
- Verify DNS egress is allowed in network policies

**D. Proxy authentication required**

Log pattern:

```
Error: Proxy Authentication Required (407)
```

Resolution:

```yaml
# values-override.yaml
components:
  aggregator:
    env:
      - name: HTTP_PROXY
        value: "http://proxy.example.com:8080"
      - name: HTTPS_PROXY
        value: "http://proxy.example.com:8080"
      - name: NO_PROXY
        value: "localhost,127.0.0.1,.svc,.cluster.local"
```

#### Cluster Status `unknown` / Agent Info `UNSPECIFIED`

**Symptom:** A cluster reports workload-hours / usage data, but its status stays `unknown` and the cluster detail page shows Agent Info as `UNSPECIFIED`.

Usage and status travel different paths on `api.cloudzero.com`: the **aggregator** sends requests to `/v1/container-metrics/upload`, while cluster status/config is reported via `/v1/container-metrics/status` by the **agent-server** pod and the **confload** job. If egress is scoped per-pod (Security Groups for Pods, `NetworkPolicy`, service mesh) and only the aggregator is allowed, usage flows but status never arrives. (A proxy that allow-lists `/upload` but not `/status` has the same effect.)

**Diagnostic:** launch a throwaway pod carrying the same label your per-pod egress rule selects on, so it inherits that component's egress (Security Groups for Pods / `NetworkPolicy` match by label):

```bash
NS=cloudzero-agent  # your CloudZero namespace
kubectl run egress-test -n "$NS" --rm -it --restart=Never \
  --labels="app.kubernetes.io/part-of=cloudzero-agent,app.kubernetes.io/name=server" \
  --image=curlimages/curl:8.10.1 --command -- sh -c '
for P in /v1/container-metrics/upload /v1/container-metrics/status; do
  echo "=== $P ==="
  curl -sS -m 15 -o /dev/null -X POST "https://api.cloudzero.com$P" \
    -w "HTTP %{http_code}\n" || echo "FAILED (exit $?) -> blocked for this label"
done'
```

A returned HTTP code (`401`/`403` is expected without credentials) means the endpoint was reached; a timeout or connection failure means it's blocked. If `/upload` succeeds but `/status` fails, status egress is the problem. (The agent pods themselves don't ship `curl`, so this uses a throwaway image; if the cluster can't pull `curlimages/curl`, mirror it to your registry first.)

**Resolution:** allow egress to `api.cloudzero.com` for every component that reports — not just the aggregator. Each is selectable by its `app.kubernetes.io/name` label (all also carry `app.kubernetes.io/part-of=cloudzero-agent`), so add these to your Security Groups for Pods / `NetworkPolicy` selector:

| Component    | Pod label selector                   | Endpoint                          |
| ------------ | ------------------------------------ | --------------------------------- |
| Aggregator   | `app.kubernetes.io/name=aggregator`  | `/v1/container-metrics/upload` + S3 |
| Agent server | `app.kubernetes.io/name=server`      | `/v1/container-metrics/status`    |
| Confload job | `app.kubernetes.io/name=validator`   | `/v1/container-metrics/status`    |

`webhook-server` needs no external egress. See [Prerequisites](../../helm/README.md#prerequisites).

#### Cannot Reach S3 Buckets

**Symptom:** S3 upload failures, connection timeouts to S3 endpoints

**Error message patterns in shipper logs (JSON format):**

```json
{
  "level": "error",
  "error": "giving up after 10 attempt(s): Put \"https://cz-live-container-analysis-<ORGID>.s3.amazonaws.com/...\": dial tcp: i/o timeout: the http request failed",
  "message": "failed to upload file"
}
```

```json
{
  "level": "error",
  "error": "giving up after 10 attempt(s): Put \"https://cz-live-container-analysis-<ORGID>.s3.amazonaws.com/...\": 403 Forbidden: the http request failed",
  "message": "failed to upload file"
}
```

```json
{
  "level": "error",
  "error": "unauthorized request - possible invalid API key",
  "message": "failed to allocate presigned URLs"
}
```

**Diagnostic:**

```bash
# Check shipper logs for S3 errors
kubectl logs -n <namespace> deployment/<release>-cz-aggregator -c shipper | grep -i s3

# Test S3 connectivity
kubectl run test-s3 --image=amazon/aws-cli --rm -it -- \
  aws s3 ls s3://cz-live-container-analysis-<ORGID>/ --region us-east-1
```

**Common causes and resolutions:**

**A. Network policy blocking S3 access**

**Example:** VPC policies may be blocking S3 service endpoints.

Resolution:

```yaml
# Allow egress to S3 (may need specific IP ranges)
# Option 1: Allow all HTTPS egress
# Option 2: Use VPC endpoints for S3
```

Work with network team to:

- Whitelist `*.s3.amazonaws.com`
- Configure VPC endpoints for S3 access
- Allow outbound HTTPS to S3 IP ranges

**B. IAM/IRSA permissions incorrect**

Log pattern:

```
Error: Access Denied (403)
Error: InvalidAccessKeyId
```

Resolution:

- Verify IAM role has S3 PutObject permissions for customer bucket
- Check IRSA (IAM Roles for Service Accounts) configuration
- Verify service account annotations match IAM role

**C. Bucket doesn't exist or wrong region**

Log pattern:

```
Error: NoSuchBucket
Error: PermanentRedirect
```

Resolution:

- Verify bucket name matches `cz-live-container-analysis-<ORGID>`
- Check bucket exists in correct region (us-east-1)
- Verify organization ID is correct

**D. Pre-signed URL issues**

Resolution:

- Check CloudZero Service Side DB for S3 bucket configuration
- Verify API key has access to generate presigned URLs
- Contact CloudZero support if bucket configuration issue

**E. Transient connection resets**

Log pattern (single occurrence, followed by successful uploads):

```json
{
  "level": "error",
  "error": "Put \"https://cz-live-container-analysis-<ORGID>.s3.amazonaws.com/...\": use of closed network connection",
  "message": "failed to upload file"
}
```

A single `"use of closed network connection"` or `"connection reset by peer"` error that self-resolves on the next shipper cycle (typically 10 minutes later) is almost always a transient network issue -- a NAT gateway resetting an idle connection, a load balancer timeout, or a brief connectivity interruption.

**How to distinguish transient from persistent:** Check whether the shipper's subsequent upload cycles succeeded. In the shipper logs, each cycle logs the number of files processed. If the very next cycle after the error shows successful uploads, the issue was transient and no action is needed.

If the errors are persistent (appearing on every cycle or multiple consecutive cycles), the issue is likely a network policy, firewall rule, or proxy configuration problem. See causes A-D above.

#### Internal Component Communication Failures

**Symptom:** Components cannot reach each other within cluster

**Diagnostic:**

```bash
# Test agent-server -> aggregator
kubectl run test-internal --image=curlimages/curl --rm -it -n <namespace> -- \
  curl -v http://<release>-cz-aggregator.<namespace>.svc.cluster.local:80/healthz

# Check service endpoints
kubectl get endpoints -n cloudzero-agent

# Check for network policies
kubectl get networkpolicies -n cloudzero-agent
kubectl describe networkpolicy -n cloudzero-agent
```

**Common causes and resolutions:**

**A. Network policy blocking internal traffic**

Resolution:

```yaml
# Ensure NetworkPolicy allows internal communication
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: cloudzero-agent-internal
  namespace: cloudzero-agent
spec:
  podSelector:
    matchLabels:
      app.kubernetes.io/name: cloudzero-agent
  policyTypes:
    - Ingress
    - Egress
  ingress:
    - from:
        - namespaceSelector:
            matchLabels:
              name: cloudzero-agent
        - podSelector: {}
  egress:
    - to:
        - namespaceSelector:
            matchLabels:
              name: cloudzero-agent
        - podSelector: {}
```

**B. Service misconfiguration**

Resolution:

```bash
# Verify services have endpoints
kubectl get endpoints -n cloudzero-agent

# If no endpoints, check pod labels match service selector
kubectl get svc -n <namespace> <release>-cz-aggregator -o yaml | grep -A5 selector
kubectl get pods -n <namespace> --show-labels | grep aggregator
```

**C. Service mesh routing issues**

**Example:** Some environments encounter Istio multi-cluster routing problems affecting internal communication.

Resolution:

- Check service mesh configuration
- Verify VirtualServices and DestinationRules
- Consider excluding certain services from mesh

### Data Pipeline Diagnostics

#### All Pods Healthy But No Data

**Symptom:** All pods running, no errors, but data not appearing in CloudZero dashboard

**Expected timeline:** Data should appear within **10-15 minutes** after installation.

**Diagnostic:**

```bash
# Check all pods are healthy
kubectl get pods -n cloudzero-agent

# Check shipper is uploading files
kubectl logs -n <namespace> deployment/<release>-cz-aggregator -c shipper --tail=50 | grep -i upload

# Check for errors
kubectl logs -n <namespace> deployment/<release>-cz-aggregator -c collector --tail=50 | grep -i error
kubectl logs -n <namespace> deployment/<release>-cz-aggregator -c shipper --tail=50 | grep -i error
```

**Common causes and resolutions:**

**A. Waiting period normal (< 15 minutes)**

Resolution: **Wait** - Initial data ingestion takes 10-15 minutes.

**B. Validator detected issues**

**Example:** Clusters may enter ERROR state detected by validator.

Resolution:

- Check CloudZero Service Side DB for validator output
- Contact CloudZero support with cluster name and organization ID
- Review validator findings

**C. S3 upload failures**

Log pattern:

```
Error uploading to S3
Failed to upload file
```

Resolution: See [Cannot Reach S3 Buckets](#cannot-reach-s3-buckets)

**D. API key invalid or revoked**

Log pattern:

```
Authentication failed
401 Unauthorized
Invalid API key
```

Resolution:

```bash
# Verify secret exists and has correct key
kubectl get secret -n <namespace>cloudzero-agent-api-key

# If needed, update secret
kubectl delete secret -n <namespace>cloudzero-agent-api-key
kubectl create secret generic cloudzero-agent-api-key \
  --from-literal=api-key=<your-api-key> \
  -n cloudzero-agent
```

**E. Data being collected but not shipped**

Resolution:

```bash
# Check aggregator disk space
kubectl exec -n <namespace> deployment/<release>-cz-aggregator -c shipper -- df -h /data

# Check for stuck files
kubectl exec -n <namespace> deployment/<release>-cz-aggregator -c shipper -- ls -lh /data
```

#### Some Metrics Missing

**Symptom:** Some data appears, but specific metrics or labels missing

**Diagnostic:**

```bash
# Check kube-state-metrics pod
kubectl get pods -n <namespace>| grep state-metrics
kubectl logs -n <namespace> deployment/<release>-cz-ksm

# Check agent-server targets
kubectl logs -n <namespace> deployment/<release>-cz-server -c collector | grep -i target

# Check webhook is processing resources
kubectl logs -n <namespace> deployment/<release>-cz-webhook | grep -i "processing"
```

**Common causes and resolutions:**

**A. KSM metrics not being scraped**

**Example:** Missing kube-state-metrics data.

Resolution:

```bash
# Verify KSM endpoint is reachable
kubectl run test-ksm --image=curlimages/curl --rm -it -n <namespace> -- \
  curl http://<release>-cz-ksm.<namespace>.svc.cluster.local:8080/metrics

# Check if agent-server is configured to scrape KSM
kubectl get configmap -n <namespace> <release>-cz-server -o yaml | grep -i kube-state
```

**B. Webhook not capturing resource metadata**

**Example:** Annotations may not appear in CloudZero.

Resolution:

- Verify webhook is running and receiving admission requests
- Check webhook logs for processing errors
- Verify webhook configuration includes relevant resource types
- Check that resources have expected annotations/labels

```bash
# Test webhook is receiving requests
kubectl logs -n <namespace> deployment/<release>-cz-webhook --tail=100 | grep -i admission
```

**C. Label/annotation filtering**

Resolution:

```yaml
# Adjust label selectors if needed
# Check values for any exclusions or filters
```

**D. Specific resource types not monitored**

Resolution:

```bash
# Verify resource types are included in scrape configuration
kubectl get configmap -n <namespace> <release>-cz-server -o yaml
```

#### Data Stopped Flowing

**Symptom:** Data was appearing, but has stopped

**Diagnostic:**

```bash
# Check for pod restarts
kubectl get pods -n <namespace>-o wide

# Check recent events
kubectl get events -n <namespace> --sort-by='.lastTimestamp' | tail -20

# Check logs for new errors
kubectl logs -n <namespace> deployment/<release>-cz-aggregator -c shipper --tail=100 | grep -i error
```

**Common causes and resolutions:**

**A. Pod restarts due to resource issues**

Resolution: See [High Memory Usage](#high-memory-usage)

**B. Network connectivity changed**

**Example:** Clusters may enter error state after network changes.

Resolution:

- Check recent network policy changes
- Verify egress rules still allow CloudZero API and S3
- Test connectivity: See [Network Diagnostics](#network-diagnostics)

**C. API key rotated**

Resolution:

- Update secret with new API key
- Shipper supports dynamic secret rotation (no restart needed)
- Verify new key is valid

**D. Storage full**

Resolution:

```bash
# Check disk space
kubectl exec -n <namespace> deployment/<release>-cz-aggregator -c shipper -- df -h

# If full, check for stuck files or shipping issues
```

#### Missing cAdvisor Metrics

**Symptom:** `MISSING_REQUIRED_CADVISOR_METRICS` error in the Kubernetes Integration page, or missing container-level metrics:

- `container_cpu_usage_seconds_total`
- `container_memory_working_set_bytes`
- `container_network_receive_bytes_total`
- `container_network_transmit_bytes_total`

The CloudZero agent requires access to the Kubernetes cAdvisor API endpoint via the kubelet proxy. If this communication fails, container metrics will be missing.

**Diagnostic Steps:**

**Step 1: Get a Node Name**

```bash
NODE=$(kubectl get nodes -o jsonpath='{.items[0].metadata.name}')
echo $NODE
```

Expected output: A node name (e.g., `ip-10-3-100-234.ec2.internal` or `gke-cluster-name-pool-abc123`)

If this fails, the cluster is not accessible or you don't have proper credentials.

**Step 2: Test Basic Kubelet Health**

Test if the API server can reach the kubelet health endpoint:

```bash
kubectl get --raw "/api/v1/nodes/$NODE/proxy/healthz"
```

Expected output: `ok`

If you see "NotFound" error: The API server cannot proxy to kubelet. Proceed to Step 3.

If you see timeout: Network connectivity issue between API server and node.

**Step 3: Test cAdvisor Endpoint**

```bash
kubectl get --raw "/api/v1/nodes/$NODE/proxy/metrics/cadvisor" | head -5
```

Expected output: Prometheus-style metrics starting with:

```
# HELP cadvisor_version_info...
# TYPE cadvisor_version_info gauge
```

If you see "NotFound" error: Confirms kubelet proxy issue (not cAdvisor-specific).

**Step 4: Verify Kubelet Port**

```bash
kubectl get nodes $NODE -o yaml | grep -A10 "daemonEndpoint"
```

Expected output:

```yaml
daemonEndpoints:
  kubeletEndpoint:
    Port: 10250
```

If port is not 10250, document the actual port for escalation.

**Step 5: Test Multiple Nodes**

```bash
# List all nodes
kubectl get nodes

# Test another node
kubectl get --raw "/api/v1/nodes/<different-node-name>/proxy/healthz"
```

Document how many nodes fail (one, some, or all).

**Step 6: Check Network Policies**

```bash
kubectl get networkpolicies --all-namespaces
```

**Step 7: Check for Management Platforms**

Some cluster management platforms (Rancher, Flux) can interfere with kubelet proxy:

```bash
# Check for Rancher
kubectl get namespaces | grep -E "(cattle|fleet)"

# Check for other management tools
kubectl get namespaces | grep -E "(rancher|flux|argocd)"
```

**Common Patterns:**

| Pattern              | Symptoms                                                        | Likely Cause                                               |
| -------------------- | --------------------------------------------------------------- | ---------------------------------------------------------- |
| Single Node Failure  | Only one node fails tests                                       | Node-specific issue (resource contention, kubelet crash)   |
| Cluster-Wide Failure | All nodes fail, port 10250 correct, management platform present | Cluster management platform interfering with kubelet proxy |
| VPN/Network Issues   | Commands timeout rather than return "NotFound"                  | Firewall or network policy restrictions                    |

**Resolution:**

- Work with infrastructure team to resolve kubelet proxy issues
- Verify network policies allow API server to kubelet communication (port 10250)
- Check cluster management platform configurations
- Ensure port 10250 is properly configured and accessible

#### cAdvisor Metrics Present But Container Labels Empty

**Symptom:** cAdvisor metrics are being scraped successfully, but the `container`, `image`, and `name` labels are empty on all metrics. Cost attribution to individual containers doesn't work.

When querying cAdvisor metrics directly, you see:

```
# Labels empty -- no container attribution possible:
container_cpu_usage_seconds_total{container="",image="",name="",...} 1.234

# What healthy labels look like:
container_cpu_usage_seconds_total{container="collector",image="ghcr.io/cloudzero/cloudzero-agent:1.2.10",name="k8s_collector_...",...} 1.234
```

**What's happening:** Kubernetes removed built-in Docker support (Dockershim) in version 1.24. The kubelet's embedded cAdvisor relies on the container runtime's CRI interface to populate container metadata labels. When Docker is the runtime and Dockershim is gone, cAdvisor can still collect CPU/memory/network metrics from cgroups, but it can't query Docker for the container name, image, and other metadata. The result is metrics with empty identity labels.

This only affects clusters where:

- The container runtime is Docker (`docker://` in `kubectl get nodes -o wide`)
- The Kubernetes version is 1.24 or later

Clusters running **containerd** or **CRI-O** are not affected.

**Diagnostic:**

```bash
# Check container runtime
kubectl get nodes -o wide
# Look at the CONTAINER-RUNTIME column
# docker://20.10.x  = affected
# containerd://1.x.x = not affected
# cri-o://1.x.x      = not affected

# Verify labels are empty by querying one node's cAdvisor endpoint
NODE=$(kubectl get nodes -o jsonpath='{.items[0].metadata.name}')
kubectl get --raw "/api/v1/nodes/$NODE/proxy/metrics/cadvisor" | grep container_cpu_usage_seconds_total | head -5
# Check whether container="" and image="" in the output
```

**Resolution:**

Two options, in order of preference:

1. **Migrate the container runtime to containerd** (recommended long-term). This is the direction the Kubernetes ecosystem has moved. Most managed Kubernetes services (EKS, AKS, GKE) have already defaulted to containerd for new clusters.

2. **Deploy a standalone cAdvisor DaemonSet** (quickest fix). A standalone cAdvisor can query Docker directly and populate the labels. This is a reasonable workaround while planning a runtime migration.

#### Missing KSM Metrics

**Symptom:** `MISSING_REQUIRED_KSM_METRICS` error in the Kubernetes Integration page, or missing pod-level metadata:

- `kube_node_info`
- `kube_node_status_capacity`
- `kube_pod_info`
- `kube_pod_labels`
- `kube_pod_container_resource_limits`
- `kube_pod_container_resource_requests`

The CloudZero agent requires kube-state-metrics (KSM) to provide cluster-level metadata about Kubernetes resources.

**Diagnostic Steps:**

**Step 1: Verify KSM Pod is Running**

```bash
kubectl get pods -n <namespace> -l app.kubernetes.io/name=ksm
```

Expected output: One pod named similar to `<release>-cz-ksm-*` with status `Running`

If no pods found: The internal KSM may not be deployed. Check if customer is using their own KSM deployment.

If pod is not Running:

```bash
kubectl describe pod -n <namespace> <ksm-pod-name>
kubectl logs -n <namespace> <ksm-pod-name>
```

**Step 2: Test KSM Endpoint Accessibility**

```bash
# Get the KSM service name
KSM_SVC=$(kubectl get svc -n <namespace> -l app.kubernetes.io/name=ksm -o jsonpath='{.items[0].metadata.name}')
echo "KSM Service: $KSM_SVC"

# Port-forward to test locally
kubectl port-forward -n <namespace> svc/$KSM_SVC 8080:8080 &

# Test the endpoint
curl localhost:8080/metrics | grep kube_node_info
```

Expected output: Prometheus-style metrics including `kube_node_info`

If you see connection errors: Network policy or service configuration issue.

**Step 3: Verify Agent Can Reach KSM**

```bash
# Get server pod name (use release name to filter)
SERVER_POD=$(kubectl get pod -n <namespace> -l app.kubernetes.io/part-of=cloudzero-agent,app.kubernetes.io/name=server -o jsonpath='{.items[0].metadata.name}')

# Get KSM service name
KSM_SVC=$(kubectl get svc -n <namespace> -l app.kubernetes.io/name=ksm -o jsonpath='{.items[0].metadata.name}')

# Test connectivity from server pod to KSM
kubectl exec -n <namespace> $SERVER_POD -c cloudzero-agent-alloy -- \
  wget -O - "http://$KSM_SVC.<namespace>.svc.cluster.local:8080/metrics" 2>/dev/null | wc -l
```

Expected output: A large number (several thousand lines of metrics)

If you see errors: Network policy blocking communication between agent and KSM, or DNS resolution issue.

**Step 4: Check for External KSM Configuration**

Verify if customer is using their own KSM deployment:

```bash
# Look for external KSM deployments
kubectl get deployments --all-namespaces | grep -i kube-state-metrics

# Check agent configuration for external KSM target
kubectl get configmap -n <namespace> <release>-cz-server -o yaml | grep -A 10 "job_name.*kube-state-metrics"
```

Document any external KSM deployments found and their namespaces.

**Step 5: Verify Service Selector Matches Only KSM Pod**

This is critical - a misconfigured selector can route traffic to wrong pods:

```bash
# Get the KSM service selector
kubectl get svc -n <namespace> -l app.kubernetes.io/name=ksm -o yaml | grep -A5 selector

# Verify endpoints point to KSM pod only
kubectl get endpoints -n cloudzero-agent
```

**Common issue:** Kustomize deployments can break label selectors, causing the KSM service to route traffic to wrong pods (agent-server, aggregator, etc.) instead of just KSM.

**Step 6: Check Network Policies**

```bash
kubectl get networkpolicies -n cloudzero-agent
kubectl describe networkpolicy -n cloudzero-agent
```

**Common Patterns:**

| Pattern                 | Symptoms                                                              | Likely Cause                                                   |
| ----------------------- | --------------------------------------------------------------------- | -------------------------------------------------------------- |
| Using External KSM      | Customer has own KSM deployment, CloudZero internal KSM not running   | Reconfigure agent to use CloudZero internal KSM (recommended)  |
| Network Policy Blocking | KSM pod running but not reachable                                     | Update network policies to allow intra-namespace communication |
| RBAC Permissions        | KSM pod running but not collecting metrics, permission denied in logs | Verify KSM service account has proper ClusterRole permissions  |
| Selector Mismatch       | KSM pod running, endpoints show wrong pods                            | Fix service selector to match only KSM pod labels              |

**Resolution:**

- Ensure CloudZero internal KSM is deployed and running
- Verify network policies allow communication between agent and KSM
- Confirm agent scrape configuration targets the correct KSM endpoint
- Check RBAC permissions for KSM service account
- Verify service selector matches only the KSM pod

#### Cluster Data Not Ingested (Billing Connection)

**Symptom:** `CLUSTER_DATA_NOT_INGESTED` error in the Kubernetes Integration page, or:

- Agent successfully deployed and sending metrics
- Cluster shows "ERROR" status (not "PROVISIONING")
- No cost data appearing for cluster resources
- Cluster visible in backend but not in Explorer

For cluster data to appear in CloudZero, metrics must be combined with billing data from your cloud provider. This requires a billing connection to the cloud account where the cluster runs.

**Important distinction:**

- **PROVISIONING status** = Normal for new clusters (wait 24-48 hours)
- **ERROR status** = Billing connection issue that requires attention

**Diagnostic Steps:**

**Step 1: Verify Agent is Sending Data**

First, confirm the agent is working correctly:

```bash
# Check agent pods are running
kubectl get pods -n cloudzero-agent

# Check shipper logs for successful uploads
kubectl logs -n <namespace> deployment/<release>-cz-aggregator -c shipper --tail=50 | grep -i upload
```

If pods are not healthy, resolve agent issues first (see other sections).

**Step 2: Identify Cloud Provider and Account**

```bash
# For AWS EKS clusters
kubectl get nodes -o jsonpath='{.items[0].spec.providerID}' | cut -d'/' -f5
# Returns AWS account ID

# For GCP GKE clusters
kubectl get nodes -o jsonpath='{.items[0].spec.providerID}'
# Contains GCP project ID

# For Azure AKS clusters
kubectl get nodes -o jsonpath='{.items[0].spec.providerID}'
# Contains Azure subscription ID
```

Document:

- Cloud provider (AWS, GCP, or Azure)
- Cloud account/project/subscription ID
- Cluster name

**Step 3: Check Billing Connection Status**

1. Navigate to **https://app.cloudzero.com/organization/connections**
2. Verify billing connection exists for your cloud provider:
   - **AWS**: Look for "AWS Billing" or "AWS CUR" connection
   - **GCP**: Look for "Google Cloud Billing" connection
   - **Azure**: Look for "Azure Billing" connection
3. Check connection status shows "Active" or "Healthy"
4. Verify the cloud account ID from Step 2 is included in the connection

**Common Scenarios:**

| Scenario               | Symptoms                                                                 | Resolution                                                              |
| ---------------------- | ------------------------------------------------------------------------ | ----------------------------------------------------------------------- |
| No Billing Connection  | New customer, ERROR status, no cost data for any resources               | Set up billing connection at app.cloudzero.com/organization/connections |
| Wrong Cloud Provider   | Other clusters work, new cluster in different cloud provider shows ERROR | Set up billing connection for the additional cloud provider             |
| Account Not Associated | Billing connection exists, new cluster in different account shows ERROR  | Add cloud account to existing billing connection                        |
| Normal Billing Lag     | New cluster (< 48 hours), PROVISIONING status                            | Wait 24-48 hours - this is expected behavior                            |

**Resolution:**

For **ERROR** status:

1. Navigate to https://app.cloudzero.com/organization/connections
2. Set up or update billing connection for your cloud provider
3. Ensure the specific cloud account ID is included
4. Contact CloudZero Customer Success if you need assistance

For **PROVISIONING** status:

- This is normal for new clusters
- Cloud providers have 24-48 hour billing data lag
- No action needed - cluster will automatically become healthy
- Contact support only if PROVISIONING persists beyond 72 hours

**Information to Provide to Support:**

When contacting support about ingestion issues:

1. CloudZero organization name/ID
2. Cluster name
3. Cloud provider and account ID
4. Current cluster status (ERROR or PROVISIONING)
5. Agent pod status and confirmation metrics are being sent
6. Whether this is a new cloud provider/account for your organization

### Service Mesh Diagnostics

**Symptom:** Connection reset errors, webhook data not reaching aggregator, TLS handshake failures

**Default Mesh Configuration:**

The CloudZero agent chart is pre-configured for service mesh compatibility:

- ✅ Webhook pods have `sidecar.istio.io/inject: "false"` by default
- ✅ Webhook service has `appProtocol: https` configured
- ✅ All components run as non-root user (65534)

**Most service mesh issues should not occur with default configuration.** However, issues can occur when:

- STRICT mTLS mode is enforced at the namespace or mesh level
- Istio multi-cluster routing sends requests to wrong cluster
- Namespace-level injection overrides pod-level exclusions

**Diagnostic:**

```bash
# Check for service mesh
kubectl get pods -n istio-system  # Istio
kubectl get pods -n linkerd        # Linkerd

# Check if STRICT mTLS is enforced
kubectl get peerauthentication -n cloudzero-agent
kubectl get peerauthentication -n istio-system  # Mesh-wide policy

# Check if namespace has mesh injection enabled
kubectl get namespace cloudzero-agent -o jsonpath='{.metadata.labels}' | grep -E "istio-injection|linkerd"

# Look for extra containers (should be 1/1 for webhook, 2/2+ for aggregator/server with sidecars)
kubectl get pods -n <namespace> -o wide
```

**Common issues and resolutions:**

**A. STRICT mTLS blocking webhook → aggregator communication**

When Istio enforces STRICT mTLS, the webhook (which has no sidecar by design) cannot communicate with components that have sidecars (aggregator, server).

**Error in webhook logs:**

```json
{
  "error": "Post \"http://<release>-cz-aggregator.<namespace>.svc.cluster.local/collector...\": read tcp 10.36.1.13:37926->34.118.228.42:80: read: connection reset by peer",
  "level": "error",
  "message": "post metric failure"
}
```

After retries:

```json
{
  "error": "failed to push metrics to remote write: received non-2xx response: Post \"http://<release>-cz-aggregator.<namespace>.svc.cluster.local/collector...\": read tcp ...: read: connection reset by peer after 3 retries",
  "level": "error",
  "message": "Failed to send partial batch"
}
```

**Error in aggregator's istio-proxy logs:**

```text
"- - -" 0 NR filter_chain_not_found - "-" 0 0 0 - "-" "-" "-" "-" "-"
```

The `NR filter_chain_not_found` indicates Istio rejected the connection because it expected mTLS but received plain HTTP.

**Resolution - Option 1: Use PERMISSIVE mTLS for the namespace:**

```yaml
apiVersion: security.istio.io/v1
kind: PeerAuthentication
metadata:
  name: cloudzero-permissive
  namespace: cloudzero-agent
spec:
  mtls:
    mode: PERMISSIVE # Allows both mTLS and plain text
```

**Resolution - Option 2: Exclude aggregator port from mTLS:**

```yaml
apiVersion: security.istio.io/v1
kind: PeerAuthentication
metadata:
  name: cloudzero-aggregator-exception
  namespace: <namespace> # Your CloudZero agent namespace
spec:
  selector:
    matchLabels:
      app.kubernetes.io/instance: <release> # Your Helm release name
  portLevelMtls:
    8080: # Aggregator container port (service port is 80)
      mode: PERMISSIVE
```

**B. Istio multi-cluster routing to wrong cluster**

In multi-cluster Istio setups, requests may be routed to a different cluster, causing failures when the target cluster doesn't have the expected service or has different configuration.

**Symptom:** Intermittent connection failures, requests succeeding sometimes but failing other times

**Resolution - Keep CloudZero traffic cluster-local:**

This requires configuring Istio's mesh-wide settings. The `clusterLocal` setting is configured in the `istio-system` namespace and **cannot be set via the CloudZero Helm chart** since it's a mesh-level configuration.

**Option 1: Using IstioOperator (recommended for IstioOperator-managed installations)**

```yaml
apiVersion: install.istio.io/v1alpha1
kind: IstioOperator
metadata:
  name: istio
  namespace: istio-system
spec:
  meshConfig:
    serviceSettings:
      - settings:
          clusterLocal: true
        hosts:
          - "*.cloudzero-agent.svc.cluster.local"
```

**Option 2: Using istio ConfigMap (for non-IstioOperator installations)**

```bash
kubectl edit configmap istio -n istio-system
```

Add to the `mesh` section:

```yaml
serviceSettings:
  - settings:
      clusterLocal: true
    hosts:
      - "*.cloudzero-agent.svc.cluster.local"
```

This ensures all CloudZero agent traffic stays within the local cluster and is not routed to other clusters in the mesh.

**Documentation:** [Istio Multi-cluster Traffic Management](https://istio.io/latest/docs/ops/configuration/traffic-management/multicluster/)

**C. Automatic sidecar injection on webhook pods**

Symptom: Webhook pods show 2/2 containers instead of 1/1

**Note:** The chart already disables Istio sidecar injection by default (`sidecar.istio.io/inject: "false"`).

If you still see sidecars:

```bash
# Verify webhook pod doesn't have sidecars
kubectl get pods -n <namespace> | grep webhook
# Should show 1/1, not 2/2

# Check if namespace has mesh injection enabled
kubectl get namespace cloudzero-agent -o jsonpath='{.metadata.labels}' | grep istio-injection
```

If namespace-level injection is overriding pod-level exclusion, work with your platform team to exclude the cloudzero-agent namespace or verify the pod annotation is present.

**D. Service appProtocol configuration**

**Note:** The chart already sets `appProtocol: https` on the webhook service by default for proper Istio routing.

If you still experience issues, verify the configuration:

```bash
# Check webhook service configuration
kubectl get svc -n <namespace> <release>-cz-webhook -o yaml | grep appProtocol
# Should show: appProtocol: https
```

**E. Additional port exclusion (rare)**

If issues persist with complex Istio configurations, you may need to exclude specific ports:

```yaml
# values-override.yaml
insightsController:
  server:
    service:
      annotations:
        # Exclude webhook port from Istio interception
        traffic.sidecar.istio.io/excludeInboundPorts: "443"
        traffic.sidecar.istio.io/excludeOutboundPorts: "443"
```

### Performance Diagnostics

#### High Memory Usage

**Symptom:** Agent pods consuming excessive memory, OOMKilled events

**Diagnostic:**

```bash
# Check current memory usage
kubectl top pods -n cloudzero-agent

# Check for OOMKilled events
kubectl get events -n <namespace> --field-selector reason=OOMKilled

# Check pod memory limits
kubectl get pods -n <namespace>-o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{.spec.containers[*].resources.limits.memory}{"\n"}{end}'
```

**Example:** Backfill jobs may be OOMKilled in large cluster.

**Common causes and resolutions:**

**A. Cluster too large for default resources**

Resolution:

```yaml
# values-override.yaml
components:
  aggregator:
    resources:
      limits:
        memory: "4Gi" # Increase based on cluster size
      requests:
        memory: "2Gi"

  server:
    resources:
      limits:
        memory: "4Gi"
      requests:
        memory: "2Gi"
```

**B. Consider federated/daemonset mode for large clusters**

For clusters with:

- 1000+ nodes
- 10000+ pods
- High cardinality metrics

Enable federated mode:

```yaml
# values-override.yaml
federated:
  enabled: true
```

This deploys agent as DaemonSet with local sampling, reducing centralized processing load.

**C. Backfill job memory insufficient**

Resolution:

```yaml
# values-override.yaml
components:
  webhookServer:
    backfill:
      resources:
        limits:
          memory: "4Gi"
        requests:
          memory: "2Gi"
```

**For detailed sizing guidance**, see the [Sizing Guide](../../helm/docs/sizing-guide.md), which provides recommendations based on cluster size and workload characteristics. As a general rule, set memory limits to at least **1.2x the observed peak usage** to handle spikes during garbage collection and metric ingestion bursts. In highly dynamic environments -- clusters with frequent autoscaling, heavy job scheduling, or rapid pod churn -- you may want to set this even higher, as the server's memory usage can spike significantly above its steady-state baseline.

**D. KSM connection resets as a secondary indicator**

When the Prometheus server is under memory pressure, it may drop connections from kube-state-metrics during garbage collection pauses or when approaching its memory limit. This shows up in KSM logs as:

```json
{
  "level": "error",
  "error": "write tcp 10.0.0.5:8080->10.0.0.3:54321: write: connection reset by peer",
  "message": "Failed to write metrics"
}
```

The server IP in the error (the remote end resetting the connection) will match the agent-server pod's IP. KSM itself is healthy -- it's the server that's dropping the connection.

If you see these errors in KSM logs, check the server's memory usage. Resolving the server's memory pressure (by increasing its limits) will also resolve the KSM connection resets. There's no need to adjust KSM's configuration separately.

#### Slow Webhook Response Times

**Symptom:** Webhook latency high, admission timeouts

**Example:** Some environments experience slow webhook response times.

**Diagnostic:**

```bash
# Check webhook pod resource usage
kubectl top pods -n <namespace>| grep webhook

# Check webhook logs for slow requests
kubectl logs -n <namespace> deployment/<release>-cz-webhook | grep -i latency

# Check for resource throttling
kubectl describe pod -n <namespace><webhook-pod> | grep -i throttl
```

**Common causes and resolutions:**

**A. Insufficient webhook replicas**

Resolution:

```yaml
# values-override.yaml
components:
  webhookServer:
    replicas: 5 # Increase based on cluster activity
```

**B. Resource limits too low**

Resolution:

```yaml
# values-override.yaml
components:
  webhookServer:
    resources:
      limits:
        cpu: "1000m"
        memory: "512Mi"
      requests:
        cpu: "500m"
        memory: "256Mi"
```

**C. Network latency**

Resolution:

- Ensure webhook pods are on same nodes/zones as API server if possible
- Check for network policies adding latency
- Consider service mesh overhead

#### Data Processing Delays

**Symptom:** Aggregator falling behind, queue depth increasing

**Diagnostic:**

```bash
# Check aggregator logs for queue depth
kubectl logs -n <namespace> deployment/<release>-cz-aggregator -c collector | grep -i queue

# Check aggregator resource usage
kubectl top pods -n <namespace>| grep aggregator

# Check remote write metrics
kubectl logs -n <namespace> deployment/<release>-cz-server -c collector | grep -i "remote write"
```

**Resolution:**

**A. Scale aggregator horizontally**

```yaml
# values-override.yaml
components:
  aggregator:
    replicas: 5 # Increase based on cluster size
```

**B. Increase aggregator resources**

```yaml
# values-override.yaml
components:
  aggregator:
    resources:
      limits:
        cpu: "2000m"
        memory: "4Gi"
      requests:
        cpu: "1000m"
        memory: "2Gi"
```

**C. Adjust retention/buffer settings**

Consult sizing guide and CloudZero support for advanced tuning.

---

## Appendices

### Appendix A: Configuration and Deployment Reference

### Deployment Automation Challenges

#### Common Problems

- Using raw template files instead of helm template rendering
- Copying entire values.yaml instead of minimal overrides
- Upgrade difficulties due to excessive customization
- Schema validation errors

#### Symptoms

- Frequent deployment failures during updates
- "Template changes broke our deployment" complaints
- Schema validation errors
- Upgrade issues between versions

#### Best Practices

**For Karpenter Users:**

❌ **Avoid:** Using raw template files directly (subject to change)

✅ **Recommended:** Use `helm template` to generate single rendered file:

```bash
helm template cloudzero-agent cloudzero/cloudzero-agent \
  -f values-override.yaml > cloudzero-agent-rendered.yaml
```

Abstract the required variables in values-override.yaml:

- `apiKey` (or `existingSecretName` for existing secrets)
- `clusterName` (required on AWS; auto-detected on GKE; may be needed on Azure)

**For ArgoCD/Flux Users:**

❌ **Avoid:** Copying entire values.yaml file

✅ **Recommended:** Only override necessary values in values-override.yaml

Example minimal override:

```yaml
# values-override.yaml
apiKey: "your-api-key"
clusterName: "production-cluster"

# cloudAccountId and region are usually auto-detected
# Only override if auto-detection fails or you need specific values
# cloudAccountId: "123456789012"
# region: "us-east-1"

# Only override what you need to change
components:
  aggregator:
    replicas: 5
```

#### Schema Validation Benefits

The chart includes JSON schema validation to prevent deployment errors:

```bash
# Validate your values before deploying
helm template cloudzero-agent cloudzero/cloudzero-agent \
  -f values-override.yaml \
  --validate
```

Schema validation catches:

- Invalid field names
- Wrong data types
- Missing required fields
- Out-of-range values

#### Resolution

1. **Switch to minimal overrides** - Only specify values you need to change
2. **Use helm template** - Generate static manifests for GitOps workflows
3. **Leverage schema validation** - Catch errors before deployment
4. **Test upgrades** - Always test chart upgrades in non-production first

### Secret Management Issues

#### Supported Methods

1. **Kubernetes Native Secrets** (default)
2. **Direct Values** - API key as direct value in configuration
3. **External Secret Managers** - AWS Secrets Manager, HashiCorp Vault, etc.

#### Common Problems

**A. API key validation failures**

Symptom: Validator fails install immediately if secret is bad

Diagnostic:

```bash
# Check validator logs from confload job
kubectl logs -n <namespace>job/<release>-confload-<hash>

# Check if secret exists
kubectl get secret -n <namespace>cloudzero-agent-api-key
```

Resolution:

- Verify API key is correct
- Check secret format matches expected structure
- Validator will report test failure in logs if secret is invalid

**B. External secret manager configuration**

For external secret management, ensure correct:

- Pre-existing secret name
- Secret file path
- Provider-specific settings

Example using existing Kubernetes secret:

```yaml
# values-override.yaml
existingSecretName: "cloudzero-api-key"
clusterName: "production-cluster"
```

**Note:** When using `existingSecretName`, do not set `apiKey`. The secret must contain the API key data.

**C. Secret rotation**

The shipper component supports **dynamic secret rotation** - no pod restart needed.

Process:

1. Update secret in Kubernetes or external manager
2. Shipper detects new secret automatically
3. Starts using new secret for uploads

Diagnostic:

```bash
# Monitor shipper logs for secret reload
kubectl logs -n <namespace> deployment/<release>-cz-aggregator -c shipper -f
```

#### Resolution

- Validator provides immediate feedback on secret validity
- Shipper handles rotation gracefully without restarts
- Refer to `docs/aws-secrets-manager-guide.md` for AWS Secrets Manager setup
- For other secret managers, ensure proper configuration per vendor docs

### Image Management

#### Private Registry Configuration

**Capability:** Customers can mirror CloudZero agent image to private registries

**Configuration:**

```yaml
# values-override.yaml
image:
  repository: your-registry.example.com/cloudzero-agent
  tag: "1.2.3"
  pullPolicy: IfNotPresent

imagePullSecrets:
  - name: your-registry-secret
```

#### Single Image Design

All agent utilities use a **single image** for simplified management:

- collector
- shipper
- webhook
- validator
- utility jobs (backfill, confload, etc.)

This means only one image needs to be mirrored and managed.

#### Image Pull Secrets for Jobs

Jobs may fail if images cannot be pulled from private registries. See the **[Managing Images](Managing-Images.md)** guide for configuring image repositories and pull secrets for all components including jobs.

#### Air-Gapped Limitations

**Not supported:** Air-gapped systems without external connectivity

**Required:** Agent must have external connectivity to:

- CloudZero API (`api.cloudzero.com`)
- Customer S3 bucket

**Support scope:** Limited support for air-gapped environments

#### Resolution

1. Mirror image to private registry if needed
2. Configure image repository and pull secrets
3. Ensure external connectivity requirements are met
4. Contact support if special requirements exist

### Compliance and Security Requirements

#### Customer Requirements

Organizations often need to review agent security before deployment:

- **Source Code Review**: Inspect agent code before installation
- **Security Scanning**: CVE scanning and security compliance validation
- **Testing Transparency**: Understanding of testing practices

#### CloudZero Agent Security

The CloudZero Agent is designed with security and transparency in mind:

- **Open Source**: Complete source code available at [github.com/Cloudzero/cloudzero-agent](https://github.com/Cloudzero/cloudzero-agent)
- **Automated Security**: Security scans and compliance checks are automated in CI/CD
- **Non-Root Execution**: All components run as non-root user (UID 65534)
- **Minimal Permissions**: RBAC permissions limited to read-only cluster access plus write access to its own namespace

#### Customer Guidance

Direct customers to the GitHub repository for:

- Complete source code review
- Security scanning results (GitHub Security tab)
- Testing methodologies (see `tests/` directory)
- Compliance documentation

#### Resolution

If customers have specific security requirements:

1. Point them to the public GitHub repository
2. Provide access to security scanning results
3. Review RBAC permissions in the Helm chart
4. Discuss any specific compliance needs with CloudZero support

---

### Appendix B: Component-Specific Deep Dives

### Agent Server (Prometheus)

**Purpose:** Collects metrics via Prometheus scraping and remote write to aggregator

**Common issues:**

**A. Targets not discovered**

Diagnostic:

```bash
kubectl logs -n <namespace> deployment/<release>-cz-server -c collector | grep -i "target"
```

Resolution:

- Verify RBAC permissions for discovery
- Check ServiceMonitor/PodMonitor configurations
- Verify network policies allow scraping

**B. Scrape failures**

Log pattern:

```
Error scraping target
Context deadline exceeded
```

Resolution:

- Check target endpoints are reachable
- Verify target pods are running
- Increase scrape timeout if needed

**C. Remote write errors**

Log pattern:

```
Error sending remote write
Failed to write to aggregator
```

Resolution:

- Verify aggregator is reachable
- Check aggregator capacity
- Review network policies

### Webhook Server

**Purpose:** Captures resource metadata during creation/update for cost allocation

**Common issues:**

**A. Not receiving admission requests**

Diagnostic:

```bash
# Check ValidatingWebhookConfiguration
kubectl get validatingwebhookconfiguration <release>-cz-webhook

# Check webhook logs
kubectl logs -n <namespace> deployment/<release>-cz-webhook
```

Resolution:

- Verify ValidatingWebhookConfiguration exists and is correct
- Check caBundle is populated
- See: [Webhook Diagnostics](#webhook-diagnostics)

**B. Certificate issues**

See: [Webhook Validation Failures](#webhook-validation-failures)

**C. Resource filtering problems**

Diagnostic:

```bash
# Check webhook configuration for filters
kubectl get validatingwebhookconfiguration <release>-cz-webhook -o yaml | grep -A10 rules
```

Resolution:

- Verify webhook configuration includes desired resource types
- Check namespace selectors
- Review object selectors

### Aggregator (Collector + Shipper)

**Purpose:** Receives remote write metrics, stores locally, and ships to S3

**Common issues:**

**A. Collector not receiving metrics**

Diagnostic:

```bash
kubectl logs -n <namespace> deployment/<release>-cz-aggregator -c collector | grep -i "received"
```

Resolution:

- Verify agent-server is sending remote write
- Check aggregator service endpoints
- Review network policies

**B. Disk space issues**

Diagnostic:

```bash
kubectl exec -n <namespace> deployment/<release>-cz-aggregator -c shipper -- df -h /data
```

Resolution:

- Increase PVC size if using persistent storage
- Check for stuck files not being shipped
- Review retention settings

**C. Shipper upload failures**

See: [Cannot Reach S3 Buckets](#cannot-reach-s3-buckets)

**D. File processing errors**

Log pattern:

```
Error processing file
Failed to compress
Failed to encrypt
```

Resolution:

- Check disk space
- Verify file permissions
- Review shipper configuration

**E. `brotli: Writer is closed` on collector (fixed in 1.2.11)**

Log pattern (aggregator collector logs, or Prometheus-side `Failed to send batch` errors):

```
failed to close compressor: brotli: Writer is closed
failed to rename active parquet file
```

Cause: a flush-time filesystem hiccup (for example, a transient rename failure) on versions prior to **1.2.11** left the DiskStore in a state where it could not complete subsequent flushes.

Impact: affects a single replica of a single aggregator. Data loss is bounded to at most one in-flight aggregator file — up to the configured `max_records` (default **1,500,000** cost-metric samples) or `cost_max_interval` (default **30 minutes**) of accumulated cost metrics for that replica, whichever threshold would have fired the flush first. With the default three aggregator replicas, this corresponds to roughly **one-third of cost-metric ingest for that window**. The other replicas continue operating normally.

Resolution:

- **No manual action required** on versions 1.2.11 or later — the store self-heals on the next request.
- On versions prior to 1.2.11, the issue still typically self-heals within minutes to about an hour via connection rotation, without intervention. If it doesn't, a `kubectl rollout restart` of the aggregator clears the affected replica. **Upgrading to 1.2.11 or later is the permanent fix.**

### Supporting Components

**A. kube-state-metrics issues**

Diagnostic:

```bash
kubectl get pods -n <namespace>| grep state-metrics
kubectl logs -n <namespace> deployment/<release>-cz-ksm
```

Resolution:

- Verify KSM pod is running
- Check RBAC permissions
- Verify agent-server is scraping KSM endpoint

**B. Job failures**

See: [Job Failure Diagnostics](#job-failure-diagnostics)

---

### Appendix C: Information Collection for Support

When contacting CloudZero Support, gather this information to expedite resolution:

### Essential Customer Information

**Cluster details:**

```bash
# Cluster info
kubectl cluster-info
kubectl get nodes -o wide
kubectl version --short

# Resource usage
kubectl top nodes
kubectl top pods -n cloudzero-agent
```

**Issue description:**

- What exactly is not working?
- When did the issue start?
- Any recent changes (deployments, network, configuration)?
- What functionality is affected?
- Exact error messages from logs or UI

**Chart and configuration:**

```bash
# Chart version
helm list -n cloudzero-agent

# Current values (sanitize API keys!)
helm get values cloudzero-agent -n cloudzero-agent

# Chart history
helm history cloudzero-agent -n cloudzero-agent
```

Provide your values-override.yaml (with API keys redacted).

**Screenshots:**

- CloudZero dashboard showing missing data
- kubectl output showing errors
- Error messages from deployment tools
- Network policy or security tool alerts

### Pod and Container Information

**List all resources:**

```bash
kubectl get all -n cloudzero-agent
kubectl get pods -n <namespace>-o wide
kubectl describe pods -n cloudzero-agent
```

**Container logs:**

```bash
# Aggregator
kubectl logs -n <namespace> deployment/<release>-cz-aggregator -c collector --tail=100
kubectl logs -n <namespace> deployment/<release>-cz-aggregator -c shipper --tail=100

# Server
kubectl logs -n <namespace> deployment/<release>-cz-server -c collector --tail=100
kubectl logs -n <namespace> deployment/<release>-cz-server -c shipper --tail=100

# Webhook
kubectl logs -n <namespace> deployment/<release>-cz-webhook --tail=100

# KSM
kubectl logs -n <namespace> deployment/<release>-cz-ksm --tail=100

# Jobs (if failed)
kubectl logs -n <namespace>job/<release>-init-cert --tail=100
kubectl logs -n <namespace>job/<release>-backfill-<hash> --tail=100
kubectl logs -n <namespace>job/<release>-confload-<hash> --tail=100
```

**Previous logs (if pods restarted):**

```bash
kubectl logs -n <namespace> deployment/<release>-cz-aggregator -c collector --previous
kubectl logs -n <namespace> deployment/<release>-cz-aggregator -c shipper --previous
```

### Infrastructure Investigation

**Secrets (don't expose values!):**

```bash
kubectl get secrets -n cloudzero-agent
kubectl describe secret -n <namespace>cloudzero-agent-api-key
```

**Network policies:**

```bash
kubectl get networkpolicies -n cloudzero-agent
kubectl get networkpolicies --all-namespaces | grep cloudzero
kubectl describe networkpolicy -n cloudzero-agent
```

**Service mesh and policy engines:**

```bash
# Istio
kubectl get pods -n istio-system
kubectl get sidecar --all-namespaces

# Linkerd
kubectl get pods -n linkerd
kubectl get pods -n <namespace>-o jsonpath='{.items[*].spec.containers[*].name}' | grep linkerd

# OPA Gatekeeper
kubectl get pods -n gatekeeper-system
kubectl get constraints

# Kyverno
kubectl get pods -n kyverno
kubectl get cpol,pol
```

**Connectivity tests:**

```bash
# CloudZero API
kubectl run test-api --image=curlimages/curl --rm -it -- \
  curl -v https://api.cloudzero.com/healthz

# DNS
kubectl run test-dns --image=busybox --rm -it -- \
  nslookup api.cloudzero.com

# Internal services
kubectl run test-internal --image=curlimages/curl --rm -it -n <namespace> -- \
  curl -v http://<release>-cz-aggregator.<namespace>.svc.cluster.local:80/healthz
```

**Events:**

```bash
kubectl get events -n <namespace> --sort-by='.lastTimestamp'
```

### Anaximander Diagnostic Collection Tool

The CloudZero Agent includes a comprehensive diagnostic collection script called **Anaximander** that gathers all necessary information for troubleshooting.

**Location:** `scripts/anaximander.sh` in the [cloudzero-agent repository](https://github.com/Cloudzero/cloudzero-agent)

**Usage:**

```bash
# Basic usage
./scripts/anaximander.sh <kube-context> <namespace>

# Example
./scripts/anaximander.sh my-cluster cloudzero-agent

# Specify output directory
./scripts/anaximander.sh prod-cluster cloudzero-agent /tmp/diagnostics
```

**What it collects:**

- Helm release information and values
- Kubernetes resource listings and descriptions
- Container logs from all pods (current and previous)
- Job logs
- Events
- ConfigMaps
- Network policies
- Pod resource usage (`kubectl top`)
- Service mesh detection (Istio, Linkerd, Consul)
- Scrape configuration (Prometheus or Alloy)
- cAdvisor metrics sample (for configuration verification)
- Secret size information (for troubleshooting large secrets)

**Output:**

The script creates a timestamped directory with all collected data and automatically generates a `.tar.gz` archive suitable for sharing with CloudZero support.

```text
cloudzero-diagnostics-20240115-103000/
├── metadata.txt                          # Cluster context, namespace, collection time
├── command-results.txt                   # Success/failure of each collection command
├── nodes.txt                             # Node list with runtime, version, roles
├── helm-list.txt                         # Helm release info (empty for GitOps deployments)
├── get-all.txt                           # kubectl get all (quick status overview)
├── describe-all.txt                      # kubectl describe all (detailed pod info)
├── top-pods.txt                          # Current resource usage
├── events.txt                            # Recent cluster events
├── get-secrets.txt                       # Secret names (not contents)
├── secret-sizes.txt                      # Secret byte sizes
├── get-configmaps.txt                    # ConfigMap names
├── network-policies.yaml                 # Network policies in namespace
├── service-mesh-detection.txt            # Istio/Linkerd/Consul detection
├── scrape-config-info.txt                # Prometheus or Alloy scrape configuration
├── cadvisor-metrics.txt                  # Raw cAdvisor metrics from one node
├── <pod>-<container>-logs.txt            # Current and previous logs per container
└── <job-pod>-<container>-logs.txt        # Job container logs (helmless, backfill, etc.)
```

**Recommended analysis order:** When reviewing Anaximander output, work through the files in this order -- each step builds context for the next:

1. **`metadata.txt`** -- Establish the basics: which cluster, which namespace, when the data was collected
2. **`command-results.txt`** -- Check if any collection commands failed; `[FAILED]` entries mean incomplete data
3. **`nodes.txt`** -- Understand the cluster: node count, Kubernetes version, container runtime (containerd vs Docker), cloud provider
4. **`get-all.txt`** -- Quick health check: are all pods Running, all containers ready, restart counts reasonable?
5. **`describe-all.txt`** -- Detailed inspection: resource limits, container states, OOMKilled history, events per pod
6. **`top-pods.txt`** -- Compare actual usage against limits; check the [Sizing Guide](../../helm/docs/sizing-guide.md) for expected ranges
7. **`events.txt`** -- Look for OOMKilled, FailedScheduling, Unhealthy, BackOff, FailedMount events
8. **`helm-list.txt`** -- Chart version and release status (empty is normal for ArgoCD/FluxCD deployments)
9. **Pod log files** -- Error and fatal messages; check server, webhook, aggregator (both collector and shipper containers), and init container (validator) logs
10. **Everything else** -- Secrets, network policies, service mesh, scrape config, cAdvisor metrics

**The helmless job log** (`<release>-helmless-*-helmless-logs.txt`) is particularly useful for diagnostics. It outputs the effective Helm values that were applied to the installation, including:

- `cloudAccountId` and `region` -- the configured values (compare against Scout-detected values in webhook/shipper logs)
- `clusterName` -- the configured cluster name
- Resource requests and limits for each component
- `existingSecretName` -- where the API key comes from
- Node affinity rules and tolerations
- Any custom configuration

This makes it possible to understand the full configuration even when `helm get values` isn't available (e.g., GitOps deployments).

**Important:** Review the archive contents before sharing to ensure no sensitive information is included. The script collects Helm values which may contain configuration details.

### Escalation Checklist

Before escalating to CloudZero Support:

- [ ] Verified all pods are running (or identified which are not)
- [ ] Collected logs from all components
- [ ] Checked recent events for errors
- [ ] Tested network connectivity to CloudZero API and S3
- [ ] Verified API key is correct and valid
- [ ] Reviewed values-override.yaml for issues
- [ ] Checked for service mesh interference
- [ ] Reviewed network policies
- [ ] Waited at least 15 minutes for initial data to appear (if applicable)
- [ ] Ran Anaximander to collect diagnostic bundle

**Contact Support with:**

- Organization ID
- Cluster name
- Agent chart version
- Anaximander diagnostic archive (`.tar.gz`)
- Clear description of issue and symptoms

---

### Appendix D: Quick Reference Commands

```bash
# Installation
helm repo add cloudzero https://cloudzero.github.io/cloudzero-charts/
helm repo update
helm install cloudzero-agent cloudzero/cloudzero-agent -n <namespace> --create-namespace -f values-override.yaml

# Health check
kubectl get all -n cloudzero-agent
kubectl get pods -n <namespace>-o wide

# Logs
kubectl logs -n <namespace> deployment/<release>-cz-aggregator -c collector --tail=50
kubectl logs -n <namespace> deployment/<release>-cz-aggregator -c shipper --tail=50
kubectl logs -n <namespace> deployment/<release>-cz-server -c collector --tail=50
kubectl logs -n <namespace> deployment/<release>-cz-webhook --tail=50

# Troubleshooting
kubectl describe pod -n <namespace><pod-name>
kubectl get events -n <namespace> --sort-by='.lastTimestamp'
kubectl top pods -n cloudzero-agent

# Connectivity tests
kubectl run test-api --image=curlimages/curl --rm -it -- curl -v https://api.cloudzero.com/healthz
kubectl run test-internal --image=curlimages/curl --rm -it -n <namespace> -- curl http://<release>-cz-aggregator.<namespace>.svc.cluster.local:80/healthz

# Upgrade
helm upgrade cloudzero-agent cloudzero/cloudzero-agent -n <namespace>-f values-override.yaml

# Uninstall
helm uninstall cloudzero-agent -n cloudzero-agent
```

### Appendix E: Common Error Patterns

| Error Pattern                          | Likely Cause                              | Section                                                                               |
| -------------------------------------- | ----------------------------------------- | ------------------------------------------------------------------------------------- |
| `ImagePullBackOff`                     | Registry access or authentication         | [ImagePullBackOff](#imagepullbackoff-diagnostics)                                     |
| `CrashLoopBackOff`                     | Application error or OOMKilled            | [CrashLoopBackOff](#crashloopbackoff-diagnostics)                                     |
| `OOMKilled`                            | Insufficient memory limits                | [High Memory Usage](#high-memory-usage)                                               |
| `no endpoints available for service`   | Webhook unreachable / API server latency  | [Webhook Unreachable](#webhook-unreachable--api-server-latency)                       |
| `Connection refused`                   | Service not ready or network policy       | [Internal Communication](#internal-component-communication-failures)                  |
| `TLS handshake`                        | Certificate issue or service mesh         | [Webhook Diagnostics](#webhook-diagnostics)                                           |
| `dial tcp: i/o timeout`                | Network policy or firewall blocking       | [Network Diagnostics](#network-diagnostics)                                           |
| `no such host`                         | DNS resolution failure                    | [Cannot Reach CloudZero API](#cannot-reach-cloudzero-api)                             |
| `giving up after X attempt(s)`         | Connection failure after retries          | [Network Diagnostics](#network-diagnostics)                                           |
| `401 Unauthorized`                     | Invalid API key                           | [A.2 Secret Management](#secret-management-issues)                                    |
| `403 Forbidden`                        | RBAC permissions or S3 access denied      | [Cannot Reach S3 Buckets](#cannot-reach-s3-buckets)                                   |
| `admission webhook denied`             | Policy engine blocking                    | [Job Failure Diagnostics](#job-failure-diagnostics)                                   |
| `FailedScheduling`                     | Resource constraints or node selector     | [Pending Pod Diagnostics](#pending-pod-diagnostics)                                   |
| `connection reset by peer`             | Istio STRICT mTLS blocking non-mesh pod   | [Service Mesh Diagnostics](#service-mesh-diagnostics)                                 |
| `NR filter_chain_not_found`            | Istio rejecting plain HTTP (expects mTLS) | [Service Mesh Diagnostics](#service-mesh-diagnostics)                                 |
| `provided region does not match`       | Region misconfigured in Helm values       | [Configuration Diagnostics](#configuration-diagnostics)                               |
| `provided account ID does not match`   | Account ID misconfigured in Helm values   | [Configuration Diagnostics](#configuration-diagnostics)                               |
| `failed to write data to storage`      | Webhook storage persistence failure       | [Webhook Storage Write Failures](#webhook-storage-write-failures)                     |
| `storage write create failure`         | Fatal webhook error (causes restart)      | [Webhook Storage Write Failures](#webhook-storage-write-failures)                     |
| `use of closed network connection`     | Transient S3 upload failure               | [Cannot Reach S3 Buckets](#cannot-reach-s3-buckets)                                   |
| `Failed to write metrics`              | KSM connection reset (server memory)      | [High Memory Usage](#high-memory-usage)                                               |
| `Found records to send` count always 0 | Webhook not receiving admission requests  | [Webhook Not Receiving Admission Requests](#webhook-not-receiving-admission-requests) |
| `brotli: Writer is closed`             | DiskStore bug (fixed in agent 1.2.11)     | [Aggregator (Collector + Shipper)](#aggregator-collector--shipper)                    |

### Appendix F: Network Requirements

**Required egress endpoints:**

- `api.cloudzero.com` (443/TCP) - CloudZero API
- `cz-live-container-analysis-<ORGID>.s3.amazonaws.com` (443/TCP) - Customer S3 bucket
- `*.s3.amazonaws.com` (443/TCP) - S3 service endpoints (if using VPC endpoints)

**Per-component egress** (selectable by `app.kubernetes.io/name`, all under `app.kubernetes.io/part-of=cloudzero-agent`): `aggregator` → `api.cloudzero.com` (`/v1/container-metrics/upload`) + S3; `server` (agent-server) and `validator` (confload job) → `api.cloudzero.com` (`/v1/container-metrics/status`). If egress is scoped per-pod, allow all three — not just the aggregator. `webhook-server` needs no external egress.

**Required internal communication:**

- agent-server → aggregator (8080/TCP) - Remote write
- agent-server → kube-state-metrics (8080/TCP) - Metrics scraping
- backfill/webhook → webhook-server (443/TCP) - Resource validation

**DNS requirements:**

- Must be able to resolve external DNS (api.cloudzero.com, S3 endpoints)
- Must be able to resolve cluster internal DNS (.svc.cluster.local)

### Appendix G: Compatible Technologies

**Supported:**

- **Deployment Tools:** Helm, ArgoCD, Flux, Karpenter
- **Service Meshes:** Istio, Linkerd (with configuration)
- **Secret Managers:** Kubernetes Secrets, AWS Secrets Manager, HashiCorp Vault, others
- **Policy Engines:** OPA Gatekeeper, Kyverno (with configuration)
- **CNI:** Calico, Cilium, Flannel, others

**Limitations:**

- **Air-gapped:** Not supported - requires external connectivity
- **Service mesh:** May require exclusion annotations and appProtocol configuration
- **Policy engines:** May require security context adjustments or exceptions

### Appendix H: Related Documentation

**CloudZero Agent Documentation:**

- [Operational Troubleshooting Guide](troubleshooting-guide.md)
- [Certificate Troubleshooting](cert-trouble-shooting.md)
- [Helm Chart README](../../helm/README.md)
- [Sizing Guide](sizing-guide.md)
- [AWS Secrets Manager Guide](aws-secrets-manager-guide.md)

**External Resources:**

- [CloudZero Agent GitHub](https://github.com/Cloudzero/cloudzero-agent)
- [CloudZero Charts Repository](https://github.com/Cloudzero/cloudzero-charts)
- [CloudZero Documentation](https://docs.cloudzero.com)

**Kubernetes Resources:**

- [Kubernetes Debugging Pods](https://kubernetes.io/docs/tasks/debug/debug-application/debug-pods/)
- [Troubleshoot Applications](https://kubernetes.io/docs/tasks/debug/debug-application/)
- [Debug Services](https://kubernetes.io/docs/tasks/debug/debug-application/debug-service/)

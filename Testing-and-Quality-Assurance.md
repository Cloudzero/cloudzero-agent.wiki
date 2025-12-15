The CloudZero Agent undergoes extensive automated testing before every release. This document explains the testing procedures we use to ensure releases are reliable and safe to deploy.

# Why This Matters

When you deploy our software to your production clusters, you're placing trust in us. We don't take that lightly.

No amount of testing can guarantee bug-free software, but we can promise that we take it seriously. Our multi-layered testing approach—far beyond what you'll find in most Helm charts—is designed to catch problems before they reach you. Some of our approaches, like committing generated manifests and comparing them in CI, are practices we haven't seen elsewhere. We built them because we believe you deserve that level of diligence.

We're proud of what we've built, but we recognize there's always room for improvement. As we learn more about how our software behaves across diverse environments, we continually add tests to both new and existing code to ensure every release is an improvement in quality with no regressions.

# Testing Overview

| Test Layer                                                                | Purpose                                | When Run              |
| ------------------------------------------------------------------------- | -------------------------------------- | --------------------- |
| [Go Unit Tests](#go-application-testing)                                  | Business logic validation              | Every commit          |
| [Static Analysis (golangci-lint)](#static-analysis)                       | Code quality (dozens of linters)       | Every commit          |
| [JSON Schema Validation](#json-schema-validation)                         | Client-side configuration validation   | Every install/upgrade |
| [Schema Validation Tests](#schema-validation-tests)                       | Ensures schema correctness             | Every commit          |
| [Kubeconform Validation](#kubeconform-validation)                         | Kubernetes API compliance              | Every commit          |
| [Template Baseline Tests](#template-baseline-tests)                       | Catches unintended manifest changes    | Every commit          |
| [Helm Unit Tests](#helm-unit-tests)                                       | Chart logic validation                 | Every commit          |
| [KinD Cluster Installation](#kind-cluster-testing)                        | Real deployment testing                | Every commit          |
| [KUTTL Integration Tests](#kuttl-end-to-end-tests)                        | End-to-end Kubernetes scenarios        | Every commit          |
| [Multi-Version K8s Matrix](#multi-version-kubernetes-matrix)              | v1.21 through v1.34 compatibility      | Every commit          |
| [Cloud Provider Testing (Replicated)](#cloud-provider-testing-replicated) | EKS, AKS, GKE, RKE2 validation         | Every commit          |
| [Container Security Scanning](#container-images)                          | Vulnerability detection (Trivy, Grype) | Every build           |
| [Dependabot](#dependency-management)                                      | Automated dependency updates           | Weekly                |

# Go Application Testing

The CloudZero Agent is written in Go, and the application code is covered by comprehensive unit tests (`make test`).

- **Unit tests** with a >90% coverage target ensure business logic works correctly
- **Table-driven tests** cover multiple scenarios systematically, including edge cases and error conditions
- **Mock-based isolation** tests components independently without external dependencies
- **Integration tests** validate that components work together correctly (`make test-integration`)
- **Smoke tests** run end-to-end scenarios in containerized environments (`make test-smoke`)

# Helm Chart Testing

The Helm chart is the primary artifact you install. Because configuration errors can cause deployment failures, we apply multiple layers of validation to catch problems early (`make helm-test` runs all Helm validations).

## JSON Schema Validation

The chart includes a comprehensive JSON schema that validates your configuration every time you run `helm install` or `helm upgrade`. This schema:

- **Disallows unknown properties** - Catches typos and non-existent configuration options before they cause silent failures
- **Enforces type constraints** - Ensures values are the correct type (strings, numbers, booleans, etc.)
- **Validates formats** - Checks that cron expressions, URLs, and other structured values are properly formed
- **Detects conflicting settings** - Catches mutually exclusive options that shouldn't both be set (e.g., you can't specify both an inline API key and a reference to an existing secret)

Think of this as a test that runs on your side every time you deploy. Before any resources are created, Helm validates your configuration against our schema and rejects invalid values with clear error messages. This ensures the configuration you intend to apply is properly formatted and will have the desired effect.

## Schema Validation Tests

To ensure the JSON schema itself is correct and complete, we maintain **100+ test files** that validate both valid and invalid configurations (`make helm-test-schema`).

Tests follow a naming convention that makes their purpose clear:

```text
<component>.<field>.<condition>.<pass|fail>.yaml
```

For example:

- `cloudAccountId.invalid.fail.yaml` - verifies that invalid cloud account IDs are rejected
- `components.webhookServer.backfill.schedule.valid.pass.yaml` - verifies that valid cron schedules are accepted
- `image.digest.invalid.fail.yaml` - verifies that malformed image digests are rejected

These tests ensure that configuration mistakes are caught at `helm install` time with clear error messages, rather than causing silent failures at runtime.

See [tests/helm/schema/](https://github.com/Cloudzero/cloudzero-agent/tree/develop/tests/helm/schema) for the full test suite.

## Kubeconform Validation

Every schema test that should pass is also run through **[kubeconform](https://github.com/yannh/kubeconform)**, which validates the generated Kubernetes manifests against the official Kubernetes API schemas.

This catches:

- Invalid resource types or API versions
- Incorrect field types (string vs integer, etc.)
- Missing required Kubernetes fields
- Malformed resource specifications

The combination of schema validation and kubeconform ensures that the chart produces valid Kubernetes resources for any valid configuration.

## Template Baseline Tests

This is a testing approach that may be unique to the CloudZero Agent (`make helm-test-template`).

We commit the **generated Kubernetes manifests** to the repository. When CI runs, it regenerates these manifests from override files and compares them against the committed versions. Any difference fails the build.

Why this matters:

- **Catches unintended side effects** - A change to one template might accidentally affect another resource
- **Makes changes visible in PRs** - Reviewers can see exactly what will change in customer deployments
- **Prevents accidental regressions** - If a manifest changes unexpectedly, the build fails and requires explicit review

For example, if a developer modifies how labels are inherited and it accidentally changes the selector on a Deployment, the template baseline test will fail. The developer must then either fix the bug or explicitly update the baseline if the change is intentional.

See [tests/helm/template/](https://github.com/Cloudzero/cloudzero-agent/tree/develop/tests/helm/template) for the baseline manifests and their override files.

## Helm Unit Tests

The chart includes unit tests using the **[helm-unittest](https://github.com/helm-unittest/helm-unittest)** plugin (`make helm-test-unittest`). These tests validate chart logic and conditional rendering - ensuring that enabling or disabling features produces the expected resources.

See [helm/tests/](https://github.com/Cloudzero/cloudzero-agent/tree/develop/helm/tests) for the unit test suite.

## Subchart Tests

The CloudZero Agent can be deployed as a subchart within umbrella charts (`make helm-test-subchart`). We test that:

- Chart dependencies resolve correctly
- Global values are inherited properly
- The chart integrates correctly with parent charts

See [tests/helm/subchart/](https://github.com/Cloudzero/cloudzero-agent/tree/develop/tests/helm/subchart) for subchart integration tests.

# Kubernetes Integration Testing

Testing templates is necessary but not sufficient - we also deploy the chart to real Kubernetes clusters.

## KinD Cluster Testing

Every commit installs the chart on a real Kubernetes cluster using **[KinD](https://kind.sigs.k8s.io/)** (Kubernetes in Docker). `make kind-test` runs the full workflow: cluster creation, chart installation, tests, and cleanup. This validates that:

- The chart installs without errors
- All resources are created correctly
- Pods start up and reach ready state
- Services are accessible

## KUTTL End-to-End Tests

**[KUTTL](https://kuttl.dev/)** (Kubernetes Test TooL) runs real deployment scenarios in actual clusters (`make helm-test-kuttl`). These tests exercise the full resource lifecycle:

- Creating and configuring resources
- Validating that components deploy correctly and function as expected
- Testing updates and configuration changes
- Verifying cleanup on uninstall

See [tests/kuttl/](https://github.com/Cloudzero/cloudzero-agent/tree/develop/tests/kuttl) for the KUTTL test suites.

## Multi-Version Kubernetes Matrix

Kubernetes evolves rapidly, and different customers run different versions. We test against multiple Kubernetes versions spanning v1.21 through v1.34 (see the [test-matrix-k8s workflow](https://github.com/Cloudzero/cloudzero-agent/blob/develop/.github/workflows/test-matrix-k8s.yaml) for the current list).

This matrix testing:

- Validates on both **amd64** and **arm64** architectures
- Ensures the chart installs and operates correctly across the full supported version range
- Catches version-specific API deprecations and behavioral differences early
- Provides confidence that upgrades work regardless of which Kubernetes version you're running

## Cloud Provider Testing (Replicated)

KinD provides fast, consistent testing, but it's not identical to real cloud provider environments. We also test on actual managed Kubernetes clusters using **[Replicated Compatibility Matrix](https://www.replicated.com/compatibility-matrix)** (see the [replicated workflow](https://github.com/Cloudzero/cloudzero-agent/blob/develop/.github/workflows/test-matrix-replicated-k8s-clusters.yaml)):

- **Amazon EKS** - both amd64 and arm64 instances
- **Azure AKS** - both amd64 and arm64 instances
- **Google GKE** - both amd64 and arm64 instances
- **RKE2** - Rancher Kubernetes Engine

This ensures the chart works correctly on the managed Kubernetes services our customers actually use, catching provider-specific behaviors, storage class differences, networking quirks, and platform-specific scheduling constraints.

# Static Analysis

- **[golangci-lint](https://golangci-lint.run/)** runs dozens of linters on every commit, including:
  - **[gosec](https://github.com/securego/gosec)** - Security-focused linter that detects hardcoded credentials, SQL injection risks, and other vulnerabilities
  - **[revive](https://github.com/mgechev/revive)** - Extensible linter with rules for data races, confusing naming, constant expressions, and proper context usage
  - **[govet](https://pkg.go.dev/cmd/vet)** - Official Go tool with shadow variable detection enabled
  - **[errcheck](https://github.com/kisielk/errcheck)** - Ensures error return values are properly handled
  - **[sqlclosecheck](https://github.com/ryanrolds/sqlclosecheck)** - Detects unclosed SQL connections
- **[staticcheck](https://staticcheck.io/)** performs additional static analysis for correctness issues
- **[markdownlint](https://github.com/DavidAnson/markdownlint)** validates documentation formatting and consistency

# Security

For our complete security policy, including vulnerability reporting and disclosure practices, see [SECURITY.md](https://github.com/Cloudzero/cloudzero-agent/blob/develop/SECURITY.md).

## Code and Infrastructure

- **[govulncheck](https://pkg.go.dev/golang.org/x/vuln/cmd/govulncheck)** runs on every commit to detect known vulnerabilities in Go dependencies
- **[CodeQL](https://codeql.github.com/)** performs deep security analysis of the source code
- **[Checkov](https://www.checkov.io/)** scans Helm templates against CIS Benchmarks and security best practices, validating security contexts, RBAC configurations, and network policies

## Container Images

- **[Trivy](https://trivy.dev/)** and **[Grype](https://github.com/anchore/grype)** scan container images for vulnerabilities
- **High and Critical vulnerabilities block releases** - we don't ship images with known serious vulnerabilities
- Scans run on every build plus monthly scheduled scans to catch newly discovered vulnerabilities

## Dependency Management

- **[Dependabot](https://docs.github.com/en/code-security/dependabot)** automatically proposes dependency updates weekly
- Covers Go modules, Docker base images, Helm chart dependencies, GitHub Actions, and Node.js tooling
- All dependency updates run through the full test suite before merging

# Key Takeaways

- **Every release passes 100+ automated tests** before it can ship
- **Helm chart changes are validated at multiple levels** - schema, kubeconform, template baselines, and unit tests
- **Template baseline tests catch unintended changes** - you can see exactly what will change in your deployment
- **Kubernetes compatibility is tested across multiple versions** - from v1.21 through v1.34
- **Security scanning blocks vulnerable releases** - High and Critical vulnerabilities prevent shipping

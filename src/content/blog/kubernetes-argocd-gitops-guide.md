---
title: "Kubernetes GitOps with ArgoCD: Zero-Downtime Guide | Brevrix"
description: "Learn how to deploy zero-downtime GitOps pipelines on Kubernetes with ArgoCD, automated sync policies, Trivy security scanning, and blue/green rollouts."
aiSummary: "To achieve zero-downtime Kubernetes deployments using ArgoCD, declare cluster state in Git, configure ArgoCD Application CRDs with automated sync (prune and selfHeal enabled), enforce Trivy container image scanning in CI before tag promotion, and configure rollingUpdate with readinessProbes to prevent traffic drops."
pubDate: 2026-11-02
updatedDate: 2026-11-04
author: "Sadia Afrin Lubna"
authorRole: "Founder & Principal Systems/DevOps Engineer"
category: "DevOps & Kubernetes"
faq:
  - question: "What is the difference between ArgoCD and Flux?"
    answer: "Both are CNCF graduated GitOps engines. ArgoCD provides a full web UI, granular RBAC, SSO integration, and visual cluster synchronization trees. Flux is a collection of decoupled, lightweight Kubernetes controllers managed purely via CLI and CRDs. For small teams requiring visual observability, ArgoCD is overwhelmingly preferred."
  - question: "How do you handle database migrations in a GitOps workflow?"
    answer: "Never run schema migrations inside your primary web container's entrypoint script. Instead, execute schema migrations as a Kubernetes Job orchestrated through an ArgoCD PreSync Hook: This guarantees that the database migration completes successfully before ArgoCD begins rolling out the new application pods."
  - question: "How do you keep Kubernetes secrets safe in a public Git repository?"
    answer: "Never commit unencrypted secrets to Git. We recommend either: Sealed Secrets (Bitnami): Public-key encryption where only your Kubernetes cluster can decrypt the secret. External Secrets Operator (ESO): Synchronizes secrets directly from AWS Secrets Manager, HashiCorp Vault, or Google Secret Manager into standard Kubernetes secrets. ---"
---

With a traditional push-based CI/CD pipeline, a runner like GitLab CI or Jenkins executes `kubectl apply` directly against the cluster. That works until someone hotfixes a pod during an incident, or a deploy goes sideways. Then you get configuration drift, orphaned resources, and outages that take hours to untangle.

GitOps works the other way round. An in-cluster controller, ArgoCD, watches your Git repository as the single source of truth and pulls the desired state into the cluster. Nothing gets applied unless it is in Git.

This guide covers the architecture, YAML manifests, security hardening, and troubleshooting we use at [Brevrix](/services) for high-availability Kubernetes environments.

## 1. Why traditional push-based CI/CD fails in production

In a classic push-based pipeline, your CI runner needs broad cluster-admin credentials stored inside your CI provider (GitLab, GitHub, or Jenkins). If the runner environment is breached, the whole cluster control plane is exposed.

Traditional pipelines also have three flaws that show up again and again:

1. Configuration drift: When an on-call engineer runs `kubectl edit` or hotfixes a pod during an incident, that change never makes it back into Git. Later pipeline runs either overwrite the fix or break completely.
2. Missing rollback fidelity: Rolling back a botched push deployment often means re-running historical CI pipelines, waiting for container images to rebuild, and hoping transitive dependencies have not changed.
3. Audit blindspots: Compliance standards (SOC2, ISO 27001) demand clear audit logs of who changed which environment variable, replica count, or secret. In push deployments, tracking drift means scraping thousands of lines of CI console logs.

With GitOps, every change is a Git commit. A `git revert` rolls the cluster back to a known good state.

## 2. GitOps architecture overview

Separate application source code from Kubernetes configuration (the config repo):

![Diagram of the GitOps loop: a commit triggers CI, the image tag updates by pull request, and ArgoCD reconciles the cluster from Git](/images/blog/argocd-gitops-loop.svg)

*CI builds and scans the image, then opens a pull request to update the tag in the GitOps repo. ArgoCD watches that repo and reconciles the cluster.*

```
[ Developer Commit ] 
       │
       ▼
┌────────────────────────┐
│ App Code Repo (GitLab) │
└──────────┬─────────────┘
           │ (CI Pipeline)
           ├─ 1. Unit & Integration Tests
           ├─ 2. Build Docker Container
           ├─ 3. Trivy Container Vulnerability Scan
           └─ 4. Push Image to Harbor / OCI Registry
           │
           ▼
┌───────────────────────────┐
│ Update Image Tag via PR   │
└──────────┬────────────────┘
           │
           ▼
┌───────────────────────────┐
│ K8s Manifest Repo (GitOps)│ ◄─────┐
└──────────┬────────────────┘       │
           │                        │ Watches Git every 3m
           │                        │ or via Webhook
           ▼                        │
┌───────────────────────────────────────┴──┐
│ ArgoCD Controller (Inside K8s Cluster)   │
└──────────┬───────────────────────────────┘
           │ Reconciles Drift (selfHeal: true)
           ▼
┌──────────────────────────────────────────┐
│ Production Workloads (Pods, Services)   │
└──────────────────────────────────────────┘
```

## 3. Step 1: pre-deployment security scanning with Trivy

No image tag should reach your GitOps repository without a security scan in CI. If Trivy finds high or critical vulnerabilities, the pipeline fails before the deployment manifest is updated.

A GitLab CI stage using Aqua Security's Trivy:

```yaml
# .gitlab-ci.yml - Container Build & Vulnerability Gate
stages:
  - build
  - security-scan
  - gitops-promote

build_container:
  stage: build
  image: docker:24.0.5
  services:
    - docker:24.0.5-dind
  script:
    - docker build -t registry.brevrix.com/production/core-api:${CI_COMMIT_SHORT_SHA} .
    - docker push registry.brevrix.com/production/core-api:${CI_COMMIT_SHORT_SHA}

trivy_security_gate:
  stage: security-scan
  image:
    name: aquasec/trivy:latest
    entrypoint: [""]
  script:
    # Scan for High and Critical CVEs; fail exit code 1 if found
    - trivy image --exit-code 1 --severity HIGH,CRITICAL --no-progress registry.brevrix.com/production/core-api:${CI_COMMIT_SHORT_SHA}
  rules:
    - if: '$CI_COMMIT_BRANCH == "main"'

promote_to_gitops:
  stage: gitops-promote
  needs: ["trivy_security_gate"]
  image: alpine/git:latest
  script:
    - git config user.name "GitOps Bot"
    - git config user.email "bot@brevrix.com"
    - git clone https://oauth2:${GITOPS_TOKEN}@gitlab.brevrix.com/infra/k8s-manifests.git
    - cd k8s-manifests/overlays/production
    - sed -i "s|newTag:.*|newTag: ${CI_COMMIT_SHORT_SHA}|g" kustomization.yaml
    - git commit -am "chore(deploy): bump core-api to ${CI_COMMIT_SHORT_SHA} [skip ci]"
    - git push origin main
```

## 4. Step 2: the production ArgoCD Application CRD

In GitOps, applications are defined declaratively as Custom Resource Definitions (CRDs). Here is the production manifest for a zero-downtime ArgoCD Application:

```yaml
# argocd-production-app.yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: core-api-production
  namespace: argocd
  finalizers:
    # Ensures cascading deletion of Kubernetes resources if the App is deleted
    - resources-finalizer.argocd.argoproj.io
  labels:
    environment: production
    managed-by: brevrix-devops
spec:
  project: default
  source:
    repoURL: 'https://github.com/PiperAtGates/brevrix-infrastructure.git'
    targetRevision: main
    path: overlays/production
  destination:
    server: 'https://kubernetes.default.svc'
    namespace: production
  syncPolicy:
    automated:
      prune: true       # Automatically deletes resources removed from Git
      selfHeal: true    # Reverts manual 'kubectl' edits within seconds
      allowEmpty: false # Prevents wiping the namespace if repo is empty
    syncOptions:
      - CreateNamespace=true
      - PruneLast=true              # Prunes resources after new ones are healthy
      - ApplyOutOfSyncOnly=true     # Only touches resources that have drifted
      - RespectIgnoreDifferences=true
    retry:
      limit: 5
      backoff:
        duration: 5s
        factor: 2
        maxDuration: 3m
```

### Critical sync policy options explained:
* `selfHeal: true`: If an engineer logs into the cluster and manually deletes a pod or modifies a ConfigMap, ArgoCD detects the difference in its reconciliation loop and reverts the cluster to the Git state.
* `prune: true`: When you delete a Kubernetes manifest file in Git, ArgoCD automatically destroys the orphaned resource in the cluster.
* `ApplyOutOfSyncOnly=true`: Prevents wasteful Kubernetes API load by applying updates only to manifests whose live state does not match the desired Git state.

## 5. Step 3: zero-downtime deployment and probes manifest

ArgoCD alone cannot deliver zero downtime. If the workload drops connections during container restarts, deploys still drop traffic, so pair ArgoCD with a rolling update strategy and lifecycle probes:

```yaml
# deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: core-api
  namespace: production
  labels:
    app.kubernetes.io/name: core-api
spec:
  replicas: 4
  revisionHistoryLimit: 10
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 25%         # Spins up 1 new pod before killing any old pods
      maxUnavailable: 0     # ZERO dropped traffic guarantee during deploys
  selector:
    matchLabels:
      app.kubernetes.io/name: core-api
  template:
    metadata:
      labels:
        app.kubernetes.io/name: core-api
    spec:
      terminationGracePeriodSeconds: 30
      containers:
        - name: core-api
          image: registry.brevrix.com/production/core-api:v2.4.1
          imagePullPolicy: IfNotPresent
          ports:
            - containerPort: 8080
          resources:
            requests:
              cpu: "100m"
              memory: "128Mi"
            limits:
              cpu: "500m"
              memory: "512Mi"
          # Liveness Probe: Restarts deadlocked containers
          livenessProbe:
            httpGet:
              path: /healthz
              port: 8080
            initialDelaySeconds: 15
            periodSeconds: 10
            failureThreshold: 3
          # Readiness Probe: Only routes Ingress traffic when warm
          readinessProbe:
            httpGet:
              path: /ready
              port: 8080
            initialDelaySeconds: 5
            periodSeconds: 5
            successThreshold: 1
            failureThreshold: 2
          lifecycle:
            preStop:
              exec:
                # Sleep gives existing ingress connections time to drain gracefully
                command: ["/bin/sh", "-c", "sleep 10"]
```

## 6. Real-world troubleshooting: fixing 4 common ArgoCD sync failures

The four failures below cover most of what shows up in production:

### 1. `OutOfSync` infinite loop caused by mutating webhooks
* Symptom: ArgoCD stays permanently yellow (`OutOfSync`), syncing repeatedly every 3 minutes even though no commits occurred.
* Root cause: A mutating webhook (such as an Istio sidecar injector, Kyverno policy, or HashiCorp Vault agent) modifies the pod spec on creation. ArgoCD compares the live spec with Git, sees the injected sidecar or annotation, and attempts to wipe it.
* Fix: Tell ArgoCD to ignore the specific mutated field via `ignoreDifferences`:

```yaml
spec:
  ignoreDifferences:
    - group: apps
      kind: Deployment
      jsonPointers:
        - /spec/template/metadata/annotations/sidecar.istio.io~1status
```

### 2. `ComparisonError: unknown field in spec`
* Symptom: ArgoCD throws a `ComparisonError` immediately upon reading the Git repository.
* Root cause: Your Kubernetes manifest uses an API version or field not supported by the cluster's API server (e.g. using `networking.k8s.io/v1beta1` on Kubernetes 1.25+).
* Fix: Run `kubectl explain <resource>` on your target cluster or upgrade your Kustomize/Helm templates to align with the current Kubernetes minor release.

### 3. `FailedSync: dry-run failed: admission webhook denied the request`
* Symptom: Sync fails during the server-side dry-run evaluation.
* Root cause: A Kubernetes ValidatingWebhookConfiguration (like an OPA Gatekeeper constraint or cert-manager admission controller) rejected the resource for violating cluster policies (e.g., missing resource limits or running as root).
* Fix: Review the admission webhook event logs:
```bash
kubectl get events -n production --sort-by='.metadata.creationTimestamp'
```
Adjust the resource definition in Git to fulfill your cluster's security policy.

### 4. ArgoCD repository webhook certificate expired
* Symptom: Changes pushed to Git take up to 3 minutes to reflect in ArgoCD because webhook delivery fails.
* Root cause: The TLS certificate on your ArgoCD server or your self-hosted Git server has expired, causing the GitHub/GitLab webhook HTTP request to fail silently.
* Fix: Verify webhook health in your Git repository's Webhook settings and check cert-manager status:
```bash
kubectl describe certificate argocd-server-tls -n argocd
```

## 7. Frequently asked questions (FAQ)

### What is the difference between ArgoCD and Flux?
Both are CNCF graduated GitOps engines. ArgoCD provides a full web UI, granular RBAC, SSO integration, and visual cluster synchronization trees. Flux is a collection of decoupled, lightweight Kubernetes controllers managed purely via CLI and CRDs. For small teams requiring visual observability, ArgoCD is overwhelmingly preferred.

### How do you handle database migrations in a GitOps workflow?
Never run schema migrations inside your primary web container's entrypoint script. Instead, execute schema migrations as a Kubernetes `Job` orchestrated through an ArgoCD PreSync Hook:
```yaml
metadata:
  annotations:
    argocd.argoproj.io/hook: PreSync
    argocd.argoproj.io/hook-delete-policy: HookSucceeded
```
This guarantees that the database migration completes successfully before ArgoCD begins rolling out the new application pods.

### How do you keep Kubernetes secrets safe in a public Git repository?
Never commit unencrypted secrets to Git. We recommend either:
1. Sealed Secrets (Bitnami): Public-key encryption where only your Kubernetes cluster can decrypt the secret.
2. External Secrets Operator (ESO): Synchronizes secrets directly from AWS Secrets Manager, HashiCorp Vault, or Google Secret Manager into standard Kubernetes secrets.

## 8. Summary and next steps

GitOps with ArgoCD turns deploys into Git commits: reviewable, reversible, and auditable.

### Key rules for production:
1. Strict separation: Keep application source code and deployment manifests in separate Git repositories.
2. Security gates: Run container vulnerability scanners (like Trivy) in CI before committing updated image tags to Git.
3. Graceful shutdowns: Always configure `readinessProbe` and `preStop` sleep commands in your Deployment specs so rolling updates do not drop traffic.
4. Automate drift correction: Keep `selfHeal: true` and `prune: true` enabled in your ArgoCD Application CRDs.

---

### Need help setting up production Kubernetes or GitOps?

At Brevrix, we architect, harden, and manage Linux and Kubernetes clusters for growing businesses. 

* Explore our [Kubernetes & DevOps Services](/services#cloud-devops) for full-scope sprint packages.
* Book our [$249 Server & Speed Audit](/pricing) for a thorough 72-hour review of your existing infrastructure.
* Or [contact our engineering team](/contact) to discuss your cloud roadmap directly.

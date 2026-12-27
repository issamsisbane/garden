```yaml
---
title: "An Argo CD ApplicationSet Preview Tool Without a Cluster"
description: "Exploring the creation of a tool to preview Argo CD ApplicationSets without needing a full Kubernetes cluster or Argo CD installation."
lang: en
---
# An Argo CD ApplicationSet Preview Tool Without a Cluster

_Journey notes. Written for myself and for the next person who picks up the topic. The bulk of the digging into Argo CD's source code and the first draft of the tool were done in pairs with Claude; I kept control over the choices (pinned version, scope, packaging) and double-checked everything in a container._

## 1. What I Wanted

A safeguard in CI (and locally before pushing) that answers **a single question**: _which `Application` will this `ApplicationSet` generate?_ Name, `project`, `repoURL`, `path`/`chart`, `targetRevision`, `destination`, clusters targeted by the selector, values interpolated in `template:`.

Constraints I set for myself:

- **no real Kubernetes cluster**;
- **no full Argo CD installation**;
- **no Docker-in-Docker** in the CI runner;
- fast, one binary, one image.

I am **not** looking for the final rendering of Helm/Kustomize manifests — that necessarily goes through `argocd-repo-server`. Just the list of Applications and their fields.

It is very easy to make mistakes with ApplicationSet generators. The idea is therefore to limit these errors as much as possible by having the generation visible directly in CI.

## 2. First Approach: kwok + `argocd appset generate --core`

The initial plan: simulate the Kubernetes API with **kwok** (Kubernetes WithOut Kubelet, using `--runtime=binary`, without Docker), inject fake cluster `Secret`s into it, and run `argocd appset generate --core` on it. `--core` runs the Argo CD API server as a process, without deployment. This is the `test-appset.sh` script + the `Dockerfile` at the root.

### 2.1 Obstacles Overcome

In order, each resolved:

1. Missing CRDs → I apply `application-crd`, `applicationset-crd`, `appproject-crd` pinned to the Argo CD version.
2. `--core` looks for ConfigMaps/Secrets → I create minimal `argocd-cm` and `argocd-secret` in the `argocd` namespace.
3. Historical bug in `--core`: `no kind is registered for the type v1alpha1.AppProject in scheme`. Fixed in Argo CD by PRs **#20717** and **#21170**, present since **v2.13**. Therefore, a recent CLI is required. Necessary but **not sufficient**.

### 2.2 The Wall

Once all that was in place, a fatal error, **even before any generator ran**:

```
{"level":"fatal","msg":"cannot find ready pod with selector: [app.kubernetes.io/name=argocd-repo-server] - use the --{component}-name flag ..."}
```

### 2.3 Why Exactly (Trace in Argo CD Code, v3.5.1 ≈ `master` as of 2026-09)

It is **neither** the ApplicationSet generation **nor** the `git` generator that requires the repo-server here. It is the **in-process API server bootstrap**:

1. `argocd appset generate --core`
   → `headless.NewClientOrDie` → `MaybeStartLocalServer` → `server.NewServer(...)`
   (`cmd/argocd/commands/headless/headless.go`).
2. `server.NewServer` **unconditionally** builds the **notifications** service:
   `argocdService, err := service.NewArgoCDService(..., opts.RepoClientset)`
   then `errorsutil.CheckError(err)` (`server/server.go`, ~line 375).
3. `util/notification/argocd/service.go` → `NewArgoCDService` opens the repo-server connection **in its constructor, eagerly**:
   `closer, repoClient, err := repoClientset.NewRepoServerClient()`.
4. In `--core`, `RepoClientset` is a `forwardRepoClientset` whose `NewRepoServerClient()` does
   `kubeutil.PortForward(8081, ns, ..., "app.kubernetes.io/name=argocd-repo-server")`.
5. `PortForward` → `selectPodForPortForward` (`util/kube/portforwarder.go`) requires a **`Running` and `Ready`** `Pod` with this label. kwok runs **no containers** → no pod matches → the error propagates as is, `errorsutil.CheckError` passes it to `log.Fatal`, the process dies.

This path has existed since at least Argo CD **v2.11**. It is not specific to `appset generate`: **any `argocd <cmd> --core` that starts the local server requires a `argocd-repo-server` pod that is actually reachable by port-forward**. There is no flag to point to a repo-server address in `--core` (unlike `--server=host:port` outside of `--core`), and `--repo-server-name` only changes the label being searched for.

A detail that cost me time: on GitHub issues, people say `list` / `clusters` / `matrix` work in `--core`. Yes — but **against a real Argo CD installation**, with a real repo-server behind it. Not on kwok.

### 2.4 Conclusion on kwok

A dead end for my needs. `argocd-diff-preview` (the reference tool for this use case) mounts the Docker socket to create a kind cluster on the fly precisely for this reason — which is what I wanted to avoid. The root `Dockerfile` and `test-appset.sh` are **kept as a trace**; they do not lead to a solution.

## 3. The Pivot: Directly Calling Argo CD's Generator Code

### 3.1 The Idea

The part that interests me (`list`, `clusters`, `matrix`, `merge` + rendering of `template:`) is pure parameter substitution. The `clusters` generator only reads `Secret`s via the K8s API. None of these generators touch Git or the repo-server.

So: a small Go binary that **imports Argo CD's internal packages** and runs them against **in-memory fake Kubernetes clients** pre-loaded with fake cluster `Secret`s. It's literally the same code as Argo CD → no risk of divergence on `goTemplate`, Sprig, key normalization, etc.

This is in `generator/` (`argocd-appset-render`).

Given the project's idea and not having tons of free evenings, I asked Claude to code this for me.

### 3.2 Sticking Points

- **Stubbing `services.Repos`**. `GetGenerators` wants a `services.Repos` (the repo-server client). The `NewArgoCDService` constructor panics if passed `nil` (it calls `db.GetRepository` on a nil interface). I wrote a stub with two methods that **explicitly fails** with a message mentioning `repo-server` as soon as a `git`/`files` generator calls it.

- **Seeding AppProjects**. The `git` generator looks for the template's `AppProject` (for commit verification settings) **before** calling the repo-server. Without a project → `appprojects.argoproj.io "default" not found` error that masks the real limitation. So I seed `default` + the project referenced by the template in the fake client.

- **Exact Secret Format**. Like `argocd cluster add`: labels = `{argocd.argoproj.io/secret-type: cluster}` + mock labels; `Data` = `name`, `server`, `config: "{}"`.

- **Clean Output**. The fake client empties `apiVersion`/`kind` → I restore them (`argoproj.io/v1alpha1` / `Application`). I also remove the always-empty `status:` block, for YAML that is directly `kubectl apply`-able (like `argocd appset generate`).

### 3.3 Packaging

`generator/Dockerfile`, multi-stage:

1. `golang:1.25-bookworm`: `go vet` + `go test` + `go build -trimpath` (build fails if tests fail);
2. `gcr.io/distroless/static-debian12:nonroot`: just the binary.

Final image ~102 MB (Argo CD pulls a large dependency tree, the binary is large). **No** kwok, API server, repo-server, cluster, or Docker inside.

## 4. Verification

In a `golang:1.25` container, then via `podman build ./generator`:

- `go vet` OK, `go test ./...` → **`ok`** (4 tests: `clusters`, `list`, `matrix` + `goTemplate`, `git` rejected).
- On `myappset.yaml` + `mock-clusters.yaml`: produced exactly `staging-eu-guestbook` and `staging-us-guestbook` (the `prod-eu` cluster is excluded by the `env: staging` selector), with the correct `server` and `targetRevision` resolved from the cluster labels.
- `git-appset.yaml`: clean failure, `... needs a real argocd-repo-server ...`, exit code 1.

### Usage

```bash
podman build -t argocd-appset-render ./generator
podman run --rm -v "$PWD:/work:z" argocd-appset-render \
  --clusters /work/mock-clusters.yaml -o yaml /work/myappset.yaml
```

`--clusters` takes a file in the **same schema** as `mock-clusters.yaml` (`{clusters: [{name, server, labels, annotations, project}]}`). Several ApplicationSets are accepted as arguments. `-o yaml|json`, `-n` for the controller namespace (default `argocd`).

## 5. What I Learned About Generators by Testing

While iterating on `myappset.yaml`, a few generic Argo CD pitfalls (the tool merely faithfully reproduces its errors):

- **`goTemplate` required for Go syntax**. `{{ index .metadata.labels "..." }}` is only interpreted if `spec.goTemplate: true`. Otherwise, it's the fasttemplate engine (`{{key}}` simple), which **leaves the expression as is** → identical value everywhere. In goTemplate mode, you also need to pass the `template:` placeholders as `{{.name}}`, `{{.server}}`.

- **`merge` = 1:1 join**. With `mergeKeys`, the key must be **unique in each child generator**, including the "base" generator (`clusters`). Two clusters on the same k8s version → `parameters ... were not unique by the given mergeKeys`. If clusters can share a value, `merge` is not the right tool.

- **`index` vs `missingkey=error`**. `index m "missing-key"` returns `nil` silently (serialized as `null`). However, `.missingField` on a map **with** `goTemplateOptions: ["missingkey=error"]` raises a hard error (`map has no entry for key "..."`).

- **`matrix` = Cartesian product**. Number of Applications = |params genA| × |params genB|. Sub-generators run independently (the 2nd can just interpolate its fields with the 1st's params). Consequence: **any key used in the `template:` must exist on ALL produced param sets** → transverse data (version tables, common config) goes into **a single** `list` item, never spread across multiple items (otherwise each param set only gets half of it → `map has no entry for key`).

- The number of **sources** for an Application comes from `template.spec.sources`, not the matrix. For "1 Application per (cluster × chart)", you need to put the charts as the 2nd dimension of the matrix (self-sufficient `list` items) and a single-source template.

## 6. Limitations and Next Steps

- **`git` / `pullRequest` / `scmProvider`**: real network access required (repo-server for `git`; GitHub/GitLab API for the other two). Not covered. Approach: feed the `git` generator via a **direct HTTP call** to the forge's API (repo tree), independently of `generator/`.
- **Following an Argo CD version > v3.2.0**: requires vendoring `gitops-engine` (see §3.2).
- **`clusterDecisionResource` / `plugin`**: not wired (third-party CRD / external plugin).

This is not at all a tool that can be used easily. It will be necessary to follow Argo CD's development and update it every time there is an update. This is far too much work for the little I want to do and need.

It was fun to test what was possible and especially to "vibecode" as I don't necessarily have the habit of doing it.
```
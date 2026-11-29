# aiml-deployment

> A hands-on deployment lab: GitHub Actions CI on GitHub-hosted and self-hosted runners, Kubernetes manifests running on minikube, and the Docker, CI/CD and Kubernetes notes behind them.

![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-CI-2088FF?logo=githubactions&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-22.x-339933?logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-5.3.0-000000?logo=express&logoColor=white)
![Jest](https://img.shields.io/badge/Jest-30.5.2-C21325?logo=jest&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-minikube-326CE5?logo=kubernetes&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-mongo_image-47A248?logo=mongodb&logoColor=white)
![NGINX](https://img.shields.io/badge/NGINX-1.24-009639?logo=nginx&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-29.9.2-2496ED?logo=docker&logoColor=white)
[![Node.js CI](https://github.com/KARTHIKAKRISHNA123/github-actions-demo/actions/workflows/ci.yml/badge.svg)](https://github.com/KARTHIKAKRISHNA123/github-actions-demo/actions/workflows/ci.yml)

Maintained by **Karthika Krishna M** ([@KARTHIKAKRISHNA123](https://github.com/KARTHIKAKRISHNA123))

---

## Table of Contents

- [Screenshots](#screenshots)
- [Problem Statement](#problem-statement)
- [Solution Overview](#solution-overview)
- [Key Features](#key-features)
- [Overall Architecture](#overall-architecture)
- [System Architecture](#system-architecture)
- [Technology Stack](#technology-stack)
- [Request Lifecycle](#request-lifecycle)
- [Data Flow](#data-flow)
- [UML Diagrams](#uml-diagrams)
- [Data Flow Diagrams](#data-flow-diagrams)
- [Folder Structure](#folder-structure)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Environment Variables](#environment-variables)
- [Configuration Guide](#configuration-guide)
- [API Documentation](#api-documentation)
- [Database Schema Overview](#database-schema-overview)
- [Authentication and Access Flow](#authentication-and-access-flow)
- [State Management](#state-management)
- [Backend Architecture](#backend-architecture)
- [CI/CD Workflow](#cicd-workflow)
- [Kubernetes Manifests](#kubernetes-manifests)
- [Learning Notes](#learning-notes)
- [Security Considerations](#security-considerations)
- [Performance Optimizations](#performance-optimizations)
- [Scalability Design](#scalability-design)
- [Deployment Guide](#deployment-guide)
- [Testing Strategy](#testing-strategy)
- [Error Handling Strategy](#error-handling-strategy)
- [Logging Strategy](#logging-strategy)
- [Engineering Decisions and Tradeoffs](#engineering-decisions-and-tradeoffs)
- [Troubleshooting](#troubleshooting)
- [FAQ](#faq)

---

## Screenshots

> *Add screenshots to `docs/images/` and reference them here. Suggested captures:*
>
> 1. *`github-actions-demo` Actions tab showing the failed run from the "intentional bug" commit followed by the green run from the fix*
> 2. *Settings > Actions > Runners showing the self-hosted runner as Idle with the labels `self-hosted`, `Windows`, `X64`*
> 3. *A "Trusted Windows CI" run log, expanded at the "Check Windows Environment" step*
> 4. *`kubectl get all` in the `kk` namespace with the MongoDB and Mongo Express pods Running*
> 5. *The Mongo Express UI opened through `minikube service mongo-express-service`*
> 6. *The terminal output of `curl -H "Host: hello.com" http://localhost:8080`*

---

## Problem Statement

A trained model, or any service, is only useful once it runs somewhere reliably. That needs three things notebooks and local scripts skip:

- **Reproducible environments** so code does not only "work on my machine"
- **Automated checks on every change** so a broken commit never reaches users unnoticed
- **An orchestrator** that starts containers, keeps them alive, wires them together and exposes them safely

This repository is where I learn and practise that deployment layer in small, isolated experiments before applying it to my AI/ML projects.

## Solution Overview

`aiml-deployment` is a parent repository that groups three tracks:

| Track | Location | What it demonstrates |
|---|---|---|
| CI on a GitHub-hosted runner | `github-actions-demo/` (submodule) | Node.js CI on `ubuntu-latest` with a Node version matrix and npm caching, triggered on push and pull request to `main` |
| CI on a self-hosted runner | `github-actions-self-hosted-runner/` (submodule) | A hardened "Trusted Windows CI" workflow running on my own Windows laptop as a registered self-hosted runner |
| Kubernetes | `kubernetes/` | Deployments, Services, ConfigMap, Secret and Ingress for an nginx web server, a MongoDB plus Mongo Express stack, and a host-based Ingress test |
| Docker | Notes (see [Learning Notes](#learning-notes)) | Images, containers, port mapping, volumes, networks, Compose and Dockerfiles. No Dockerfile is committed in this repo yet |

Each CI experiment lives in its own repository because GitHub Actions only runs workflows from the root `.github/workflows/` folder of the repository that receives the event. Workflows inside a submodule never run in the parent. The parent tracks each experiment as a submodule pinned to a specific commit.

## Key Features

| Feature | Where | Key detail |
|---|---|---|
| Push and PR triggered CI | `github-actions-demo/.github/workflows/ci.yml` | `on.push` and `on.pull_request` filtered to `main` |
| Node version matrix | `ci.yml` | `strategy.matrix.node-version: [22.x]`, ready to extend |
| Dependency caching | `ci.yml` | `actions/setup-node@v4` with `cache: 'npm'` |
| Self-hosted Windows runner | `github-actions-self-hosted-runner/.github/workflows/cicd.yml` | `runs-on: [self-hosted, Windows, X64]` |
| Least-privilege token | `cicd.yml` | `permissions: contents: read` |
| Supply-chain pinning | `cicd.yml` | `actions/checkout` pinned to a full commit SHA |
| No credential persistence | `cicd.yml` | `persist-credentials: false` on checkout |
| Run de-duplication | `cicd.yml` | `concurrency` group `windows-self-hosted-ci` with `cancel-in-progress: true` |
| Runaway protection | `cicd.yml` | `timeout-minutes: 20` |
| Runner toolchain guard | `cicd.yml` | PowerShell step fails the job unless Node.js is v22 |
| Unit tests | `sum.test.js` | Three Jest cases: positive, negative and zero |
| Config and secret injection | `kubernetes/mongo-configmap.yaml`, `mongo-secret.yaml` | `configMapKeyRef` and `secretKeyRef` env vars |
| Service discovery | `kubernetes/mongo-express.yaml` | Mongo Express reaches MongoDB by Service DNS name `mongodb-service` |
| Host-based Ingress routing | `kubernetes/ingress-test/` | `hello.com` routed to an `http-echo` pod through the NGINX Ingress Controller |
| Runner secrets kept out of Git | `github-actions-self-hosted-runner/.gitignore` | `.credentials`, `.runner`, `_work/`, `_diag/`, runner scripts ignored |

---

## Overall Architecture

```mermaid
graph TD
  subgraph WS["Developer Workstation - Dell G15, Windows 11 x64"]
    DEV["Developer"]
    GITCLI["Git CLI"]
    KCTL["kubectl, kubens, minikube CLI"]
    SHRUN["Self-hosted runner v2.338.2"]
  end
  subgraph GH["GitHub"]
    PARENT["aiml-deployment (parent)"]
    DEMO["github-actions-demo"]
    SELF["github-actions-self-hosted-runner"]
    GHA["GitHub Actions service"]
    HOSTED["GitHub-hosted runner ubuntu-latest"]
  end
  subgraph MK["Local Kubernetes cluster - minikube"]
    API["kube-apiserver"]
    ING["NGINX Ingress Controller"]
    MEXP["mongo-express Pod, port 8081"]
    MDB["mongodb Pod, port 27017"]
    NGX["nginx Pod"]
    ECHO["hello-world Pod, http-echo 5678"]
  end
  DEV --> GITCLI
  GITCLI -->|"git push over HTTPS"| PARENT
  GITCLI -->|"git push over HTTPS"| DEMO
  GITCLI -->|"git push over HTTPS"| SELF
  PARENT -.->|"gitlink pinned to a commit"| DEMO
  PARENT -.->|"gitlink pinned to a commit"| SELF
  DEMO -->|"push or pull_request event"| GHA
  SELF -->|"push event"| GHA
  GHA -->|"assigns job"| HOSTED
  SHRUN -->|"outbound HTTPS long-poll for jobs"| GHA
  DEV --> KCTL
  KCTL -->|"REST over HTTPS"| API
  API -->|"schedules"| MEXP
  API -->|"schedules"| MDB
  API -->|"schedules"| NGX
  API -->|"schedules"| ECHO
  ING -->|"Host hello.com"| ECHO
  ING -->|"Host app.com"| MEXP
  MEXP -->|"MongoDB wire protocol"| MDB
```

## System Architecture

```mermaid
flowchart LR
  subgraph SA_DEMO["github-actions-demo"]
    SA_CI["ci.yml - Node.js CI"]
    SA_PKG1["package.json and package-lock.json"]
    SA_SRV1["server.js - Express app"]
    SA_SUM1["sum.js"]
    SA_TEST1["sum.test.js"]
    SA_JCFG1["jest.config.js"]
    SA_CI -->|"npm ci"| SA_PKG1
    SA_CI -->|"npm test"| SA_TEST1
    SA_TEST1 --> SA_SUM1
    SA_TEST1 -.-> SA_JCFG1
    SA_SRV1 -->|"import"| SA_SUM1
  end
  subgraph SA_SELF["github-actions-self-hosted-runner"]
    SA_CICD["cicd.yml - Trusted Windows CI"]
    SA_PKG2["package.json and package-lock.json"]
    SA_SRV2["server.js - Express app"]
    SA_SUM2["sum.js"]
    SA_TEST2["sum.test.js"]
    SA_CICD -->|"npm ci"| SA_PKG2
    SA_CICD -->|"npm test"| SA_TEST2
    SA_TEST2 --> SA_SUM2
    SA_SRV2 -->|"import"| SA_SUM2
  end
  subgraph SA_K8S["kubernetes"]
    SA_SEC["mongo-secret.yaml - Secret mongodb-secret"]
    SA_CM["mongo-configmap.yaml - ConfigMap mongodb-configmap"]
    SA_MDB["mongo.yaml - mongodb-deployment and mongodb-service"]
    SA_ME["mongo-express.yaml - mongo-express and mongo-express-service"]
    SA_MING["mongo-ingress.yaml - mongo-express-ingress"]
    SA_NGD["nginx-deployment.yaml"]
    SA_NGS["nginx-service.yaml"]
    SA_HELLO["hello.yaml in ingress-test"]
    SA_HING["hello-ingress.yaml in ingress-test"]
    SA_SEC -->|"secretKeyRef"| SA_MDB
    SA_SEC -->|"secretKeyRef"| SA_ME
    SA_CM -->|"configMapKeyRef"| SA_ME
    SA_ME -->|"mongodb-service port 27017"| SA_MDB
    SA_MING -->|"app.com"| SA_ME
    SA_NGS -->|"selector app nginx"| SA_NGD
    SA_HING -->|"hello.com"| SA_HELLO
  end
```

---

## Technology Stack

> Every tool, action, image and package found in the workflows, manifests and `package.json` files. Versions are shown only where a file pins them or my practical notes recorded them.

### CI/CD

| Technology / Package | Version | Category | Purpose in Project | Why Chosen | Key Features Used |
|---|---|---|---|---|---|
| GitHub Actions | — | CI platform | Runs `ci.yml` and `cicd.yml` on repository events | Built into GitHub, so no separate CI server to host (unlike Jenkins, covered in my notes) | `on.push` and `on.pull_request` branch filters, `jobs`, `steps`, `strategy.matrix`, `concurrency`, `permissions`, `timeout-minutes` |
| `actions/checkout` | `v4` (demo), commit `11bd71901bbe5b1630ceea73d27597364c9af683` (self-hosted) | Reusable action | Clones the triggering commit into the runner workspace | Official action; the SHA pin satisfies the repo's full-length SHA requirement | `persist-credentials: false` in `cicd.yml` |
| `actions/setup-node` | `v4` | Reusable action | Installs Node.js on the hosted VM | Official action with built-in dependency caching | `node-version` from the matrix, `cache: 'npm'` |
| GitHub-hosted runner | `ubuntu-latest` | Runner | Fresh Linux VM for each `ci.yml` job | No maintenance, clean environment every run | Destroyed after the job |
| GitHub Actions self-hosted runner | 2.338.2 | Runner | Executes `cicd.yml` on my Dell G15 (Windows 11, x64) | Learn runner registration and run CI on my own hardware with a preinstalled toolchain | Labels `self-hosted`, `Windows`, `X64`; `_work` working directory; `config.cmd` and `run.cmd` |
| PowerShell 7 (`pwsh`) | — | Shell | Runs the "Check Windows Environment" step | Native scripting on Windows runners | `Write-Host`, `-notmatch` regex, `throw` to fail the job |

### Runtime and Application

| Technology / Package | Version | Category | Purpose in Project | Why Chosen | Key Features Used |
|---|---|---|---|---|---|
| Node.js | 22.x | Runtime | Runs the Express app and Jest | Current LTS line; enforced on the self-hosted runner | ES modules (`"type": "module"`), `--experimental-vm-modules` flag for Jest |
| npm | bundled with Node.js | Package manager | Installs and runs scripts in CI | Ships with Node.js | `npm ci` (lockfile-exact install), `npm test`, `npm run build --if-present` |
| Express | 5.3.0 | Web framework | `server.js` with two GET routes | Minimal and familiar from my MERN work, so the focus stays on CI | `app.get`, route params via `req.params`, `res.json`, `app.listen` |

### Testing and Developer Tooling

| Technology / Package | Version | Category | Purpose in Project | Why Chosen | Key Features Used |
|---|---|---|---|---|---|
| Jest | 30.5.2 | Test framework | Unit tests for `sum()` in `sum.test.js` | Zero-config Node testing with a clear pass or fail exit code for CI | `describe`, `test`, `expect().toBe()`; `jest.config.js` sets `testEnvironment: "node"` and `transform: {}` (native ESM, no Babel) |
| Nodemon | 3.1.14 | Dev tool | Auto-restarts the server during local development | Faster edit-run loop | `npx nodemon server.js` |
| Git submodules | — | Repository structure | Links the two CI repos into this parent at pinned commits | Keeps each workflow in its own repo while grouping the lab in one place | `.gitmodules`, `git submodule update --init --recursive` |

### Containers and Orchestration

| Technology / Package | Version | Category | Purpose in Project | Why Chosen | Key Features Used |
|---|---|---|---|---|---|
| Kubernetes | API groups `apps/v1`, `v1`, `networking.k8s.io/v1` | Orchestrator | Runs every workload in `kubernetes/` | Industry standard, cloud agnostic | Deployment, Service, ConfigMap, Secret, Ingress, namespaces |
| minikube | — | Local cluster | Single-node cluster on my laptop | Free local practice without a cloud account | `minikube start`, `minikube service`, `minikube stop` |
| kubectl | — | CLI | Applies and inspects manifests | Official client for the API server | `apply -f`, `get`, `describe`, `logs`, `delete -f`, `config set-context` |
| kubens and kubectx | — | CLI helpers | Switch namespace (`kk`) and context quickly | Shorter than `kubectl config` commands | Installed with `winget install --id ahmetb.kubens` and `ahmetb.kubectx` |
| NGINX Ingress Controller | — | Ingress controller | Implements the `hello-ingress` rules | The controller `ingressClassName: nginx` selects | Host-based routing |
| Docker Desktop | 29.9.2 (CLI, local) | Container runtime | Runs images in my Docker practicals | Standard local container tooling on Windows | `run`, `ps`, `exec`, `logs`, `build`, `push`, volumes, networks |
| Docker Compose | 5.6.1 (local) | Multi-container tool | Multi-container practicals in my notes | Declarative multi-container setup with an automatic network | `up`, `down` |

### Container Images

| Image | Version | Category | Purpose in Project | Why Chosen | Key Features Used |
|---|---|---|---|---|---|
| `mongo` | untagged (resolves to `latest`) | Database | MongoDB server on port 27017 | Official image | `MONGO_INITDB_ROOT_USERNAME` and `MONGO_INITDB_ROOT_PASSWORD` from the Secret |
| `mongo-express` | untagged (resolves to `latest`) | Admin UI | Web UI for MongoDB on port 8081 | Lightweight browser view of the database | `ME_CONFIG_MONGODB_SERVER`, `ME_CONFIG_MONGODB_ADMINUSERNAME`, `ME_CONFIG_MONGODB_ADMINPASSWORD` |
| `nginx` | 1.24 | Web server | Deployment and Service practice | Pinned tag, so every replica runs the same version | Single replica behind `nginx-service` |
| `hashicorp/http-echo` | untagged (resolves to `latest`) | Test server | Returns fixed text for the Ingress test | Tiny image, makes routing results obvious | `--text=Hello from ApnaCollege!`, listens on 5678 |

### Covered in Notes, Not Committed Here

| Technology | Category | Context |
|---|---|---|
| AWS EC2 | Cloud compute | Continuous deployment of a separate MERN frontend and backend; reached through the instance's public DNS |
| AWS security groups | Network security | Opening the instance ports for the frontend and backend |
| Self-hosted runner on Linux as a service | Runner | Installed with `svc.sh install` and `svc.sh start` so it survives logouts |
| Nginx reverse proxy | Web server | Serves the Vite `dist` build and forwards traffic, so the app is reachable without a port number |
| Jenkins | CI server | Compared with GitHub Actions as a job orchestrator |

---

## Request Lifecycle

### 1. Push to `main` in `github-actions-demo` (write path, hosted runner)

```
1. DEVELOPER ACTION
   └── Edit sum.js → git commit → git push origin main

2. GITHUB EVENT MATCHING
   └── push to refs/heads/main matches on.push.branches ["main"] in .github/workflows/ci.yml
       → Workflow "Node.js CI" queued
       → Job "build" expanded once per matrix entry (node-version 22.x)

3. RUNNER ALLOCATION
   └── runs-on: ubuntu-latest → GitHub provisions a fresh Linux VM

4. CHECKOUT
   └── actions/checkout@v4 clones the pushed commit into the workspace

5. TOOLCHAIN
   └── actions/setup-node@v4 installs Node 22.x
       → cache: 'npm' restores the npm cache keyed on package-lock.json

6. INSTALL
   └── npm ci → deletes node_modules, installs exactly what package-lock.json lists

7. BUILD
   └── npm run build --if-present → package.json has no build script → step passes as a no-op

8. TEST
   └── npm test → node --experimental-vm-modules ./node_modules/jest/bin/jest.js
       → jest.config.js: testEnvironment node, transform {} (native ES modules)
       → sum.test.js imports sum.js and runs 3 assertions

9. RESULT
   └── Jest exits 0 → job green → commit status and README badge update → VM destroyed

ERROR PATH
   └── A failing expect() → Jest exits 1 → "npm test" step fails → job red
       → The commit history shows exactly this: "feat: intentional bug to test github actions"
         produced a failed run, and "feat: fix the func to get the success in the job" turned it green
   └── package.json and package-lock.json out of sync → npm ci exits non-zero at step 6
```

### 2. Push to `main` in `github-actions-self-hosted-runner` (write path, self-hosted runner)

```
1. DEVELOPER ACTION
   └── git push origin main

2. GITHUB EVENT MATCHING
   └── on.push.branches [main] in .github/workflows/cicd.yml → "Trusted Windows CI" queued
       → Pull requests never trigger it (no pull_request trigger)

3. CONCURRENCY
   └── concurrency.group windows-self-hosted-ci, cancel-in-progress true
       → any older run still queued or running in the group is cancelled

4. TOKEN SCOPE
   └── permissions.contents read → the job's GITHUB_TOKEN can only read repository contents

5. RUNNER MATCHING
   └── runs-on [self-hosted, Windows, X64] → only my registered laptop runner qualifies
       → run.cmd on the laptop long-polls GitHub over outbound HTTPS and picks up the job
       → timeout-minutes 20 starts counting

6. CHECKOUT
   └── actions/checkout@11bd719... (full SHA) with persist-credentials false
       → source lands in the runner's _work directory; the token is not left in .git/config

7. ENVIRONMENT GUARD (shell: pwsh)
   └── prints hostname, node --version, npm --version
       → if node --version does not match ^v22\. → throw "Node.js 22 is required on this runner."

8. INSTALL, BUILD, TEST
   └── npm ci → npm run build --if-present → npm test (same Jest flow as above)

9. RESULT
   └── runner reports the outcome → commit status updated → runner returns to Idle

ERROR PATHS
   └── Runner offline or run.cmd not running → job waits in the queue for a matching runner
   └── Wrong Node version on the laptop → fails at step 7, before any dependency is installed
   └── A newer push arrives → this run is cancelled by the concurrency group
   └── Job exceeds 20 minutes → GitHub terminates it
```

### 3. `GET /getSum/2/3` against the Express app (read path)

```
1. CLIENT
   └── curl http://localhost:8000/getSum/2/3

2. ENTRY POINT
   └── server.js → app.listen(PORT) where PORT = process.env.PORT || 8000
       → no middleware is registered

3. ROUTING
   └── app.get("/getSum/:a/:b") matches → req.params = { a: "2", b: "3" }

4. HANDLER
   └── sum(Number(a), Number(b)) from sum.js → 5

5. RESPONSE
   └── res.json({ ans: 5 }) → 200 OK, Content-Type application/json

ERROR PATHS
   └── /getSum/x/y → Number("x") is NaN → NaN + NaN = NaN → JSON serialises NaN as null
       → 200 OK with { "ans": null } (no input validation)
   └── Unknown route (for example /sum) → Express default 404 "Cannot GET /sum"
```

### 4. Browser request to Mongo Express on Kubernetes (read path through the cluster)

```
1. CLIENT
   └── minikube service mongo-express-service → opens the node URL in the browser

2. SERVICE
   └── mongo-express-service (type LoadBalancer, nodePort 30000)
       → port 8081 → targetPort 8081 on pods labelled app: mongo-express

3. POD STARTUP (happened earlier, when the pod was created)
   └── kubelet resolved the env vars:
       ME_CONFIG_MONGODB_SERVER        ← ConfigMap mongodb-configmap, key database-url = mongodb-service
       ME_CONFIG_MONGODB_ADMINUSERNAME ← Secret mongodb-secret, key mongo-root-username
       ME_CONFIG_MONGODB_ADMINPASSWORD ← Secret mongodb-secret, key mongo-root-password

4. SERVICE DISCOVERY
   └── Mongo Express connects to host "mongodb-service"
       → cluster DNS returns the ClusterIP of mongodb-service

5. DATABASE
   └── mongodb-service port 27017 → mongodb-deployment pod port 27017
       → MongoDB authenticates with the root user created from the same Secret

6. RESPONSE
   └── Mongo Express renders the database list as HTML → back through the Service to the browser

ERROR PATH
   └── ConfigMap pointing at the wrong host → Mongo Express retries the connection in a loop.
       My logs once showed it trying mongo:27017 while the Service was named mongodb-service;
       the ConfigMap now uses the real Service name.
```

---

## Data Flow

### CI Data Flow

```
Local commit → git push → GitHub repository
  → push event → workflow file parsed (.github/workflows/*.yml)
  → job assigned to a runner (hosted VM or self-hosted laptop)
  → source checked out into the workspace
  → package-lock.json → npm ci → node_modules
  → node_modules + sum.test.js → Jest → pass or fail exit code
  → exit code → step status → job status → commit status and badge
```

Transformations: source text becomes an installed dependency tree (`npm ci`), which becomes a test result (Jest), which becomes a single status signal on the commit. Nothing is deployed by these two workflows; they stop at continuous integration.

### Configuration and Secret Flow on Kubernetes

```
mongo-secret.yaml (base64 values) ──┐
mongo-configmap.yaml (plain text) ──┤
                                    ▼
kubectl apply → kube-apiserver → etcd (cluster state)
                                    │
kubelet on the node reads the Pod spec and resolves secretKeyRef and configMapKeyRef
                                    ▼
Container environment variables (decoded) → MongoDB and Mongo Express read them at startup
```

Environment variables are resolved once, when the container starts. Changing the ConfigMap or Secret later does not change a running pod; the Deployment needs a restart (`kubectl rollout restart deployment mongo-express`).

### Ingress Routing Flow

```
curl -H "Host: hello.com" http://localhost:8080
  → local port 8080 forwarded to the NGINX Ingress Controller
  → controller matches rule host hello.com, path / (Prefix)
  → hello-world-service port 80
  → hello-world pod targetPort 5678 (hashicorp/http-echo)
  → "Hello from ApnaCollege!"
```

Opening `http://localhost:8080` in a browser returns `404 Not Found (nginx)` because the browser sends `Host: localhost`, which matches no rule. Adding `127.0.0.1 hello.com` to `C:\Windows\System32\drivers\etc\hosts` and opening `http://hello.com:8080` fixes it.

### Submodule Pointer Flow

```
Commit pushed in github-actions-demo
  → parent still points at the old commit (gitlink)
  → in the parent: git add github-actions-demo → git commit → git push
  → parent now records the new commit SHA
```

Current pointers: `github-actions-demo` at `d96fe57`, `github-actions-self-hosted-runner` at `252942a`.

### Error Propagation

| Layer | Failure | How it surfaces |
|---|---|---|
| Jest | Assertion fails | Non-zero exit, step and job marked failed, red status on the commit |
| npm | Lockfile mismatch | `npm ci` exits non-zero before tests run |
| Runner guard | Node is not v22 | `throw` in PowerShell fails the job at the environment step |
| Express | Non-numeric params | Silent: `{ "ans": null }` with 200 |
| Kubernetes | Image pull or start failure | Pod stays `ContainerCreating` or goes to `CrashLoopBackOff`; visible in `kubectl describe pod` |
| Mongo Express | Wrong DB host | Connection retry loop in `kubectl logs deployment/mongo-express` |
| Ingress | Host header mismatch | `404 Not Found` from the controller |

---

## UML Diagrams

<details>
<summary>UML Diagrams - Full Suite (9 Diagrams plus Swimlane)</summary>

### UML 1 - Use Case Diagram

```mermaid
graph LR
  UC_DEV["Developer"]
  UC_GHA["GitHub Actions"]
  UC_USER["Browser User"]
  subgraph UC_SYS["aiml-deployment lab"]
    UC1(["Push code to main"])
    UC2(["Open pull request to main"])
    UC3(["Run Node.js CI on hosted runner"])
    UC4(["Run Trusted Windows CI on self-hosted runner"])
    UC5(["Register self-hosted runner"])
    UC6(["Apply Kubernetes manifests"])
    UC7(["Browse MongoDB through Mongo Express"])
    UC8(["Test Ingress host routing"])
    UC9(["Update submodule pointers"])
  end
  UC_DEV --> UC1
  UC_DEV --> UC2
  UC_DEV --> UC5
  UC_DEV --> UC6
  UC_DEV --> UC8
  UC_DEV --> UC9
  UC_USER --> UC7
  UC1 -.->|"triggers"| UC3
  UC1 -.->|"triggers"| UC4
  UC2 -.->|"triggers"| UC3
  UC_GHA --> UC3
  UC_GHA --> UC4
```

### UML 2 - Class Diagram

```mermaid
classDiagram
  class ExpressApp {
    +Number PORT
    +home() Json
    +getSum(a, b) Json
  }
  class SumModule {
    +sum(a, b) Number
  }
  class SumTestSuite {
    +addsOnePlusTwo()
    +addsOnePlusMinusFour()
    +addsZeroPlusZero()
  }
  class Workflow {
    +String name
    +Trigger on
    +Permissions permissions
    +Concurrency concurrency
  }
  class Job {
    +String runsOn
    +Number timeoutMinutes
    +Matrix strategy
  }
  class Step {
    +String name
    +String uses
    +String run
  }
  class Deployment {
    +String name
    +Number replicas
    +Map selector
  }
  class Pod {
    +String image
    +Number containerPort
    +List~EnvVar~ env
  }
  class Service {
    +String name
    +String type
    +Number port
    +Number targetPort
  }
  class ConfigMap {
    +String databaseUrl
  }
  class Secret {
    +String type
    +String mongoRootUsername
    +String mongoRootPassword
  }
  class Ingress {
    +String host
    +String ingressClassName
  }
  ExpressApp ..> SumModule : imports
  SumTestSuite ..> SumModule : tests
  Workflow "1" *-- "1..*" Job : contains
  Job "1" *-- "1..*" Step : contains
  Deployment "1" o-- "1..*" Pod : manages
  Service --> Pod : selects by label
  Ingress --> Service : routes host to
  Pod ..> ConfigMap : reads env from
  Pod ..> Secret : reads env from
```

### UML 3 - Sequence Diagram (Trusted Windows CI run)

```mermaid
sequenceDiagram
  autonumber
  actor Dev as Developer
  participant GH as GitHub repo
  participant GHA as GitHub Actions
  participant RUN as Self-hosted runner on Dell G15
  participant PS as pwsh
  participant NPM as npm
  participant JEST as Jest
  Dev->>GH: git push origin main
  GH->>GHA: push event on main
  GHA->>GHA: cancel older run in group windows-self-hosted-ci
  RUN->>GHA: long-poll for a job labelled self-hosted, Windows, X64
  GHA-->>RUN: assign job Build on Windows
  RUN->>GH: checkout pinned SHA without persisted credentials
  RUN->>PS: run Check Windows Environment
  PS-->>RUN: Node v22 confirmed
  RUN->>NPM: npm ci
  NPM-->>RUN: dependencies installed
  RUN->>NPM: npm run build if present
  NPM-->>RUN: no build script, skipped
  RUN->>JEST: npm test
  JEST-->>RUN: 3 tests passed
  RUN-->>GHA: job succeeded
  GHA-->>GH: commit status success
```

### UML 4 - Collaboration Diagram (Mongo Express request)

```mermaid
graph LR
  CO_BR["Browser"]
  CO_MK["minikube service URL"]
  CO_MESVC["mongo-express-service"]
  CO_MEPOD["mongo-express Pod"]
  CO_CM["mongodb-configmap"]
  CO_SEC["mongodb-secret"]
  CO_DNS["Cluster DNS"]
  CO_MDBSVC["mongodb-service"]
  CO_MDBPOD["mongodb Pod"]
  CO_CM -->|"0a. database-url at pod start"| CO_MEPOD
  CO_SEC -->|"0b. admin credentials at pod start"| CO_MEPOD
  CO_BR -->|"1. HTTP GET"| CO_MK
  CO_MK -->|"2. nodePort 30000"| CO_MESVC
  CO_MESVC -->|"3. port 8081 to targetPort 8081"| CO_MEPOD
  CO_MEPOD -->|"4. resolve mongodb-service"| CO_DNS
  CO_DNS -->|"5. ClusterIP"| CO_MEPOD
  CO_MEPOD -->|"6. query on 27017"| CO_MDBSVC
  CO_MDBSVC -->|"7. forward to endpoint"| CO_MDBPOD
  CO_MDBPOD -->|"8. documents"| CO_MEPOD
  CO_MEPOD -->|"9. HTML page"| CO_BR
```

### UML 5 - Activity Diagram (CI pipelines)

```mermaid
flowchart TD
  AC_START(["git push or pull request"]) --> AC_BR{"Targets main?"}
  AC_BR -->|"No"| AC_SKIP(["No workflow run"])
  AC_BR -->|"Yes"| AC_WF{"Which repository?"}
  AC_WF -->|"github-actions-demo"| AC_HOST["ubuntu-latest VM, setup-node 22.x with npm cache"]
  AC_WF -->|"self-hosted repo, push only"| AC_CONC["Cancel in-progress run in concurrency group"]
  AC_CONC --> AC_WAIT{"Matching runner online?"}
  AC_WAIT -->|"No"| AC_QUEUE["Job waits in queue"]
  AC_QUEUE --> AC_WAIT
  AC_WAIT -->|"Yes"| AC_NODE{"Node major version is 22?"}
  AC_NODE -->|"No"| AC_FAILENV(["Throw: Node.js 22 is required"])
  AC_NODE -->|"Yes"| AC_CI["npm ci"]
  AC_HOST --> AC_CI
  AC_CI --> AC_CIOK{"Lockfile in sync?"}
  AC_CIOK -->|"No"| AC_FAIL(["Job failed"])
  AC_CIOK -->|"Yes"| AC_BUILD["npm run build if present"]
  AC_BUILD --> AC_TEST["npm test with Jest"]
  AC_TEST --> AC_PASS{"All tests pass?"}
  AC_PASS -->|"No"| AC_FAIL
  AC_PASS -->|"Yes"| AC_OK(["Job succeeded"])
```

### UML 6 - State Diagram (workflow job lifecycle)

```mermaid
stateDiagram-v2
  [*] --> Queued : push event
  Queued --> Cancelled : newer push in same concurrency group
  Queued --> InProgress : runner picks up job
  InProgress --> Cancelled : newer push with cancel-in-progress
  InProgress --> TimedOut : exceeds timeout-minutes
  InProgress --> Failed : a step exits non-zero
  InProgress --> Succeeded : all steps pass
  Succeeded --> [*]
  Failed --> [*]
  Cancelled --> [*]
  TimedOut --> [*]
```

### UML 7 - Component Diagram

```mermaid
flowchart LR
  subgraph CMP7A["«component» CI Workflows"]
    CMP7A_CI["ci.yml"]
    CMP7A_CICD["cicd.yml"]
  end
  subgraph CMP7B["«component» Demo Service"]
    CMP7B_SRV["server.js"]
    CMP7B_SUM["sum.js"]
  end
  subgraph CMP7C["«component» Test Suite"]
    CMP7C_T["sum.test.js"]
    CMP7C_CFG["jest.config.js"]
  end
  subgraph CMP7D["«component» MongoDB Stack Manifests"]
    CMP7D_SEC["mongo-secret.yaml"]
    CMP7D_CM["mongo-configmap.yaml"]
    CMP7D_DB["mongo.yaml"]
    CMP7D_ME["mongo-express.yaml"]
    CMP7D_ING["mongo-ingress.yaml"]
  end
  subgraph CMP7E["«component» Web Server Manifests"]
    CMP7E_D["nginx-deployment.yaml"]
    CMP7E_S["nginx-service.yaml"]
  end
  subgraph CMP7F["«component» Ingress Test Manifests"]
    CMP7F_H["hello.yaml"]
    CMP7F_I["hello-ingress.yaml"]
  end
  CMP7A_CI -->|"npm test"| CMP7C_T
  CMP7A_CICD -->|"npm test"| CMP7C_T
  CMP7C_T -->|"imports"| CMP7B_SUM
  CMP7B_SRV -->|"imports"| CMP7B_SUM
  CMP7D_SEC --> CMP7D_DB
  CMP7D_SEC --> CMP7D_ME
  CMP7D_CM --> CMP7D_ME
  CMP7D_ME --> CMP7D_DB
  CMP7D_ING --> CMP7D_ME
  CMP7E_S --> CMP7E_D
  CMP7F_I --> CMP7F_H
```

### UML 8 - Deployment Diagram

```mermaid
graph TD
  subgraph DP_LAPTOP["Node: Dell G15 laptop, Windows 11 x64"]
    DP_RUNNER["Actions runner process, _work directory"]
    DP_NODE["Node.js 22 and npm"]
    DP_KCTL["kubectl and minikube CLI"]
    subgraph DP_MK["Node: minikube"]
      DP_APISRV["kube-apiserver"]
      DP_INGC["ingress-nginx controller"]
      DP_PODS["Pods: mongodb, mongo-express, nginx, hello-world"]
    end
  end
  subgraph DP_GH["Node: GitHub cloud"]
    DP_REPOS["Git repositories"]
    DP_ACT["Actions service"]
    DP_VM["Ephemeral ubuntu-latest VM"]
  end
  DP_BROWSER["Node: Web browser"]
  DP_RUNNER -->|"HTTPS 443 long-poll"| DP_ACT
  DP_ACT -->|"provisions"| DP_VM
  DP_VM -->|"HTTPS git fetch"| DP_REPOS
  DP_RUNNER -->|"HTTPS git fetch"| DP_REPOS
  DP_RUNNER -->|"spawns"| DP_NODE
  DP_KCTL -->|"HTTPS via kubeconfig"| DP_APISRV
  DP_BROWSER -->|"HTTP 8080 port-forward"| DP_INGC
  DP_BROWSER -->|"HTTP nodePort 30000"| DP_PODS
  DP_INGC -->|"HTTP to Service"| DP_PODS
```

### UML 9 - Package Diagram

```mermaid
flowchart TD
  subgraph PK_ROOT[aiml-deployment Package]
    subgraph PK_DEMO[github-actions-demo Package]
      PK_DEMO_WF[workflows Package]
      PK_DEMO_SRC[app source Package]
    end
    subgraph PK_SELF[github-actions-self-hosted-runner Package]
      PK_SELF_WF[workflows Package]
      PK_SELF_SRC[app source Package]
    end
    subgraph PK_K8S[kubernetes Package]
      PK_MONGO[mongodb stack Package]
      PK_WEB[nginx Package]
      PK_ING[ingress-test Package]
    end
  end
  PK_DEMO_WF --> PK_DEMO_SRC
  PK_SELF_WF --> PK_SELF_SRC
  PK_ING -.->|"same Ingress pattern"| PK_MONGO
```

### Swimlane Diagram (self-hosted CI across three actors)

```mermaid
graph TB
  subgraph SWL_DEV["Developer"]
    SWL1_A1["Edit code locally"] --> SWL1_A2["Run npm test locally"]
    SWL1_A2 --> SWL1_A3["git push origin main"]
    SWL1_A4["Check the Actions tab"]
  end
  subgraph SWL_GH["GitHub Actions"]
    SWL2_B1["Receive push event"] --> SWL2_B2["Cancel stale run in group"]
    SWL2_B2 --> SWL2_B3["Queue job for self-hosted, Windows, X64"]
    SWL2_B4["Set commit status"]
  end
  subgraph SWL_RUN["Self-hosted runner"]
    SWL3_C1["Pick up job"] --> SWL3_C2["Checkout pinned SHA"]
    SWL3_C2 --> SWL3_C3["Verify Node 22"]
    SWL3_C3 --> SWL3_C4["npm ci, build, test"]
    SWL3_C4 --> SWL3_C5["Report result"]
  end
  SWL1_A3 --> SWL2_B1
  SWL2_B3 --> SWL3_C1
  SWL3_C5 --> SWL2_B4
  SWL2_B4 --> SWL1_A4
```

</details>

## Data Flow Diagrams

<details>
<summary>Data Flow Diagrams - Level 0 and Level 1</summary>

### DFD Level 0 - Context Diagram

```mermaid
graph LR
  E1["E1: Developer"]
  E2["E2: GitHub Platform"]
  E3["E3: Browser User"]
  P0(("0.0<br/>Automate CI and Orchestrate Containers"))
  E1 -->|"Commits, manifests, kubectl commands"| P0
  P0 -->|"Workflow status, kubectl output"| E1
  P0 -->|"Pushed commits"| E2
  E2 -->|"Workflow jobs"| P0
  P0 -->|"Job results"| E2
  E3 -->|"HTTP requests"| P0
  P0 -->|"Admin UI pages, echo text"| E3
```

### DFD Level 1 - System Diagram

```mermaid
graph LR
  E1["E1: Developer"]
  E2["E2: GitHub Platform"]
  E3["E3: Browser User"]
  P1(("1.0<br/>Version Source Code"))
  P2(("2.0<br/>Execute CI Job"))
  P3(("3.0<br/>Apply Cluster Manifests"))
  P4(("4.0<br/>Route External Traffic"))
  P5(("5.0<br/>Serve Database Admin UI"))
  D1[("D1: Git Repositories")]
  D2[("D2: Runner Work Directory")]
  D3[("D3: etcd Cluster State")]
  D4[("D4: MongoDB Data")]
  E1 -->|"Commits"| P1
  P1 -->|"Commits and gitlinks"| D1
  P1 -->|"Push event"| E2
  E2 -->|"Job assignment"| P2
  D1 -->|"Checked-out source"| P2
  P2 -->|"Dependencies and test output"| D2
  P2 -->|"Job result"| E2
  E1 -->|"YAML manifests"| P3
  P3 -->|"Desired state"| D3
  D3 -->|"Ingress rules"| P4
  E3 -->|"HTTP request with Host header"| P4
  P4 -->|"Echo text"| E3
  P4 -->|"Routed request"| P5
  D3 -->|"ConfigMap and Secret values"| P5
  P5 -->|"Queries"| D4
  D4 -->|"Documents"| P5
  P5 -->|"HTML pages"| E3
```

</details>

---

## Folder Structure

```
aiml-deployment/
├── .gitmodules                         # Submodule URLs and paths
├── README.md                           # This file
├── github-actions-demo/                # Submodule: CI on a GitHub-hosted runner
│   ├── .github/workflows/ci.yml        # "Node.js CI": push and PR to main, ubuntu-latest, Node 22.x matrix
│   ├── server.js                       # Express app: GET /home, GET /getSum/:a/:b
│   ├── sum.js                          # sum(a, b)
│   ├── sum.test.js                     # 3 Jest unit tests
│   ├── jest.config.js                  # Node test environment, no transform (native ESM)
│   ├── package.json                    # "type": "module", test script, express, jest, nodemon
│   └── package-lock.json               # Locked dependency tree used by npm ci
├── github-actions-self-hosted-runner/  # Submodule: CI on my self-hosted Windows runner
│   ├── .github/workflows/cicd.yml      # "Trusted Windows CI": push to main only, hardened
│   ├── .gitignore                      # Keeps runner credentials, _work, _diag and scripts out of Git
│   ├── server.js, sum.js, sum.test.js  # Same demo app and tests
│   ├── jest.config.js
│   ├── package.json
│   └── package-lock.json
└── kubernetes/                         # Manifests applied to minikube
    ├── nginx-deployment.yaml           # Deployment nginx-deployment (nginx:1.24, 1 replica)
    ├── nginx-service.yaml              # ClusterIP Service nginx-service, port 80 to targetPort 5000
    ├── mongo-secret.yaml               # Opaque Secret mongodb-secret (demo root credentials)
    ├── mongo-configmap.yaml            # ConfigMap mongodb-configmap: database-url = mongodb-service
    ├── mongo.yaml                      # Deployment mongodb-deployment + Service mongodb-service (27017)
    ├── mongo-express.yaml              # Deployment mongo-express + Service mongo-express-service (8081, nodePort 30000)
    ├── mongo-ingress.yaml              # Ingress mongo-express-ingress for host app.com
    └── ingress-test/
        ├── hello.yaml                  # Deployment hello-world (http-echo) + Service hello-world-service
        └── hello-ingress.yaml          # Ingress hello-ingress for host hello.com, class nginx
```

---

## Prerequisites

| Tool | Needed for | Notes |
|---|---|---|
| Git | Cloning with submodules | Any recent version |
| Node.js 22 and npm | Running the demo app and tests | The self-hosted workflow fails on any other major version |
| PowerShell 7 (`pwsh`) | Self-hosted runner machine | `cicd.yml` uses `shell: pwsh`; Windows PowerShell 5.1 alone is not enough |
| Docker Desktop | Docker practicals, and a common minikube driver | Recorded locally as Docker 29.9.2, Compose 5.6.1 |
| minikube and kubectl | Kubernetes manifests | Installing minikube also brings kubectl |
| kubens and kubectx | Optional namespace and context switching | `winget install --id ahmetb.kubens` and `winget install --id ahmetb.kubectx` |

---

## Installation

### 1. Clone with submodules

```bash
git clone --recurse-submodules https://github.com/KARTHIKAKRISHNA123/aiml-deployment.git
cd aiml-deployment

# already cloned without submodules?
git submodule update --init --recursive
```

### 2. Run the demo app and tests

```bash
cd github-actions-demo
npm ci
npm test                       # runs the 3 Jest tests
node server.js                 # listens on port 8000
# in another terminal
curl http://localhost:8000/home
curl http://localhost:8000/getSum/2/3
```

### 3. Register the self-hosted runner (Windows x64)

1. In `github-actions-self-hosted-runner` on GitHub, open **Settings > Actions > Runners > New self-hosted runner** and choose **Windows x64**.
2. Download and extract the runner as shown on that page.
3. Register and start it with the token from that page:

```powershell
.\config.cmd --url https://github.com/KARTHIKAKRISHNA123/github-actions-self-hosted-runner --token <TOKEN>
.\run.cmd
```

The runner should appear as **Idle** with the labels `self-hosted`, `Windows` and `X64`. Push to `main` to trigger "Trusted Windows CI".

### 4. Deploy the MongoDB and Mongo Express stack on minikube

```bash
minikube start
kubectl create namespace kk
kubens kk                      # or: kubectl config set-context --current --namespace=kk

kubectl apply -f kubernetes/mongo-secret.yaml
kubectl apply -f kubernetes/mongo.yaml
kubectl apply -f kubernetes/mongo-configmap.yaml
kubectl apply -f kubernetes/mongo-express.yaml

kubectl get all
minikube service mongo-express-service
```

The Secret must exist before `mongo.yaml`, and both the Secret and the ConfigMap before `mongo-express.yaml`, because the pods read them at startup.

### 5. Deploy nginx

```bash
kubectl apply -f kubernetes/nginx-deployment.yaml
kubectl apply -f kubernetes/nginx-service.yaml
kubectl describe service nginx-service
```

### 6. Test host-based Ingress routing

```bash
minikube addons enable ingress
kubectl apply -f kubernetes/ingress-test/hello.yaml
kubectl apply -f kubernetes/ingress-test/hello-ingress.yaml

# forward the ingress controller to localhost:8080, for example:
kubectl port-forward -n ingress-nginx service/ingress-nginx-controller 8080:80

curl -H "Host: hello.com" http://localhost:8080
# Hello from ApnaCollege!
```

> *The addon and port-forward commands above are the standard minikube way to reach the controller on `localhost:8080`; adjust them if your setup differs.*

### 7. Clean up

```bash
kubectl delete -f kubernetes/ingress-test/
kubectl delete -f kubernetes/mongo-express.yaml -f kubernetes/mongo-configmap.yaml -f kubernetes/mongo.yaml -f kubernetes/mongo-secret.yaml
kubectl delete -f kubernetes/nginx-service.yaml -f kubernetes/nginx-deployment.yaml
minikube stop
```

---

## Environment Variables

| Variable | Used by | Source | Value or default |
|---|---|---|---|
| `PORT` | `server.js` (both submodules) | Process environment | `8000` if unset |
| `MONGO_INITDB_ROOT_USERNAME` | `mongodb` container | Secret `mongodb-secret`, key `mongo-root-username` | Demo value |
| `MONGO_INITDB_ROOT_PASSWORD` | `mongodb` container | Secret `mongodb-secret`, key `mongo-root-password` | Demo value |
| `ME_CONFIG_MONGODB_SERVER` | `mongo-express` container | ConfigMap `mongodb-configmap`, key `database-url` | `mongodb-service` |
| `ME_CONFIG_MONGODB_ADMINUSERNAME` | `mongo-express` container | Secret `mongodb-secret`, key `mongo-root-username` | Demo value |
| `ME_CONFIG_MONGODB_ADMINPASSWORD` | `mongo-express` container | Secret `mongodb-secret`, key `mongo-root-password` | Demo value |

Secret values must be base64-encoded in the manifest:

```bash
echo -n 'your-value' | base64
```

---

## Configuration Guide

### Workflow Keywords Used

| Keyword | Purpose |
|---|---|
| `on: push` / `on: pull_request` | Event that starts the workflow, filtered to `main` |
| `jobs` | Units of work; separate jobs run in parallel on separate machines |
| `runs-on` | Selects the machine: `ubuntu-latest` or `[self-hosted, Windows, X64]` |
| `steps` | Ordered operations inside a job |
| `uses` | Calls a reusable action such as `actions/checkout` |
| `run` | Runs a shell command |
| `permissions` | Scope of the job's `GITHUB_TOKEN` |
| `concurrency` | Groups runs so only the latest one proceeds |
| `timeout-minutes` | Hard limit for a job |

### Self-Hosted Runner Environment

| Property | Value |
|---|---|
| Machine | Dell G15 5530 |
| OS | Windows 11 |
| Architecture | x64 |
| Runner type | Self-hosted |
| Runner version | 2.338.2 |
| Execution shell | Set per step in the workflow (`pwsh` for the environment check) |
| Working directory | `_work` |

### Repository Actions Settings (`github-actions-self-hosted-runner`)

| Setting | Value | Why |
|---|---|---|
| Fork pull request workflows | Disabled | Code from forks never runs on my laptop |
| Workflow permissions | Read-only | Default token cannot push or change the repo |
| Create and approve pull requests | Disabled | Workflows cannot open or approve PRs |
| Full-length SHA requirement | Enabled | Actions must be pinned to a commit SHA, which is why `cicd.yml` pins `actions/checkout` |
| Self-hosted runner | Online | Required for jobs to start |

### Kubernetes Configuration

- Non-sensitive values (the MongoDB host) go in `mongo-configmap.yaml`.
- Sensitive values (root username and password) go in `mongo-secret.yaml` as base64.
- Labels tie everything together: each Deployment's `selector.matchLabels` must equal its pod template labels, and each Service's `selector` must match those same labels.

---

## API Documentation

Both submodules ship the same Express app.

| Method | Route | Description | Example request | Example response |
|---|---|---|---|---|
| GET | `/home` | Welcome message | `curl localhost:8000/home` | `{ "msg": "Welcome to the home page!" }` |
| GET | `/getSum/:a/:b` | Sum of two numbers from the path | `curl localhost:8000/getSum/2/3` | `{ "ans": 5 }` |

Non-numeric parameters return `{ "ans": null }` with status 200; unknown routes return Express's default 404.

---

## Database Schema Overview

MongoDB runs here as infrastructure practice; no application writes a schema to it, and the Express demo does not use a database. What matters is how the Kubernetes objects around it relate:

```mermaid
erDiagram
  MONGODB_SECRET ||--|{ MONGODB_DEPLOYMENT : "injects root credentials"
  MONGODB_SECRET ||--|{ MONGO_EXPRESS_DEPLOYMENT : "injects admin credentials"
  MONGODB_CONFIGMAP ||--|{ MONGO_EXPRESS_DEPLOYMENT : "injects database-url"
  MONGODB_SERVICE ||--|| MONGODB_DEPLOYMENT : "selects app mongodb"
  MONGO_EXPRESS_SERVICE ||--|| MONGO_EXPRESS_DEPLOYMENT : "selects app mongo-express"
  MONGO_EXPRESS_DEPLOYMENT }|--|| MONGODB_SERVICE : "connects on 27017"
  MONGO_EXPRESS_INGRESS ||--|| MONGO_EXPRESS_SERVICE : "routes app.com"
  MONGODB_SECRET {
    string type "Opaque"
    string mongo_root_username "base64"
    string mongo_root_password "base64"
  }
  MONGODB_CONFIGMAP {
    string database_url "mongodb-service"
  }
  MONGODB_DEPLOYMENT {
    string image "mongo"
    int replicas "1"
    int containerPort "27017"
  }
  MONGODB_SERVICE {
    string type "ClusterIP"
    int port "27017"
  }
  MONGO_EXPRESS_DEPLOYMENT {
    string image "mongo-express"
    int replicas "1"
    int containerPort "8081"
  }
  MONGO_EXPRESS_SERVICE {
    string type "LoadBalancer"
    int port "8081"
    int nodePort "30000"
  }
  MONGO_EXPRESS_INGRESS {
    string host "app.com"
  }
```

There is no PersistentVolume, so MongoDB data lives only as long as the pod.

---

## Authentication and Access Flow

### Runner Registration and Job Token

```mermaid
sequenceDiagram
  autonumber
  actor Dev as Developer
  participant GH as GitHub repo settings
  participant RUN as Runner on Dell G15
  participant GHA as GitHub Actions
  Dev->>GH: open New self-hosted runner page
  GH-->>Dev: short-lived registration token
  Dev->>RUN: config.cmd with repo URL and token
  RUN->>GH: register runner
  GH-->>RUN: runner identity saved in .credentials and .runner
  Dev->>RUN: run.cmd
  RUN->>GHA: authenticated long-poll for jobs
  GHA-->>RUN: job plus GITHUB_TOKEN limited to contents read
  RUN->>GH: checkout with persist-credentials false
  Note over RUN: token is not written into .git config
```

The registration token is single-use and short-lived. The files that hold the runner's long-term identity (`.credentials`, `.credentials_rsaparams`, `.runner`) are listed in `.gitignore`.

### Kubernetes Secret Injection

```mermaid
sequenceDiagram
  participant K as kubectl
  participant API as kube-apiserver
  participant ETCD as etcd
  participant KL as kubelet
  participant POD as mongodb container
  K->>API: apply mongo-secret.yaml
  API->>ETCD: store Secret mongodb-secret as base64
  K->>API: apply mongo.yaml
  API->>ETCD: store Deployment and Service
  KL->>API: watch for pods on this node
  API-->>KL: pod spec with secretKeyRef
  KL->>API: read Secret values
  KL->>POD: start with root username and password as env vars
```

---

## State Management

There is no frontend state in this repo. Two kinds of state matter:

- **Kubernetes desired state.** Manifests declare what should exist; the control plane keeps reconciling until reality matches. In my practical, changing `replicas: 1` to `replicas: 2` in `nginx-deployment.yaml` and re-running `kubectl apply` scaled the Deployment to 2 pods without any imperative command. The chain is Deployment, then ReplicaSet, then Pods.
- **Runner and job state.** The self-hosted runner is Offline (process stopped), Idle (polling) or Active (running a job). Jobs move through the states in [UML 6](#uml-6---state-diagram-workflow-job-lifecycle).

---

## Backend Architecture

`server.js` is deliberately tiny so the CI pipeline is the subject, not the app:

- `express()` app with no middleware
- `PORT` from the environment, default `8000`
- Two GET handlers; `/getSum/:a/:b` converts path strings with `Number()` and delegates to `sum.js`
- `sum.js` exports one pure function, which makes it trivial to unit test

`app.listen()` is called before the routes are registered. This works because Express registers routes synchronously before the first request arrives.

---

## CI/CD Workflow

```mermaid
flowchart LR
  CD_PUSH["git push to main"] --> CD_CHK["checkout"]
  CD_CHK --> CD_ENV["setup-node 22.x or verify Node 22 on runner"]
  CD_ENV --> CD_CI["npm ci"]
  CD_CI --> CD_BUILD["npm run build if present"]
  CD_BUILD --> CD_TEST["npm test"]
  CD_TEST --> CD_STATUS["commit status"]
```

| | `ci.yml` (github-actions-demo) | `cicd.yml` (github-actions-self-hosted-runner) |
|---|---|---|
| Name | Node.js CI | Trusted Windows CI |
| Triggers | Push and pull request to `main` | Push to `main` only |
| Runner | `ubuntu-latest` (GitHub-hosted) | `[self-hosted, Windows, X64]` |
| Node setup | `actions/setup-node@v4`, matrix `22.x`, npm cache | Preinstalled on the laptop, verified by a `pwsh` step |
| Checkout | `actions/checkout@v4` | `actions/checkout` pinned to a full SHA, `persist-credentials: false` |
| Token permissions | Repository default | `contents: read` |
| Concurrency | None | Group `windows-self-hosted-ci`, cancel in progress |
| Timeout | Default | 20 minutes |
| Steps | install, build if present, test | environment check, install, build if present, test |

Both workflows are continuous integration only. Continuous deployment (a runner that redeploys the app to an EC2 server on every push) is covered in my notes for a separate MERN project; see [Deployment Guide](#deployment-guide).

---

## Kubernetes Manifests

| File | Kind | Name | Image | Ports | Exposure |
|---|---|---|---|---|---|
| `nginx-deployment.yaml` | Deployment | `nginx-deployment` | `nginx:1.24` | containerPort 5000 | — |
| `nginx-service.yaml` | Service (ClusterIP) | `nginx-service` | — | 80 to 5000 | Inside cluster |
| `mongo-secret.yaml` | Secret (Opaque) | `mongodb-secret` | — | — | — |
| `mongo-configmap.yaml` | ConfigMap | `mongodb-configmap` | — | — | — |
| `mongo.yaml` | Deployment and Service (ClusterIP) | `mongodb-deployment`, `mongodb-service` | `mongo` | 27017 | Inside cluster |
| `mongo-express.yaml` | Deployment and Service (LoadBalancer) | `mongo-express`, `mongo-express-service` | `mongo-express` | 8081, nodePort 30000 | Outside cluster |
| `mongo-ingress.yaml` | Ingress | `mongo-express-ingress` | — | to 8081 | Host `app.com` |
| `ingress-test/hello.yaml` | Deployment and Service (ClusterIP) | `hello-world`, `hello-world-service` | `hashicorp/http-echo` | 80 to 5678 | Inside cluster |
| `ingress-test/hello-ingress.yaml` | Ingress (class nginx) | `hello-ingress` | — | to 80 | Host `hello.com` |

Kubernetes control flow for every `kubectl apply`, from my notes:

```
kube-apiserver   validates the request and stores it in etcd
→ controller manager   notices desired and actual state differ and creates pod records
→ scheduler   picks a node with free CPU and memory
→ kubelet   on that node sees the assignment
→ container runtime (CRI)   pulls the image and starts the container
```

---

## Learning Notes

Condensed from my Notion notes (AIML Deployment - MLOps and Production).

### Docker

| Concept | Takeaway |
|---|---|
| Why Docker | Solves "it works on my machine" by shipping the app with its environment |
| Image vs container | Image is the read-only blueprint; a container is a running instance with a writable top layer |
| Layers | Images are stacked read-only layers; shared layers are not downloaded again |
| Docker vs VM | Docker virtualises the application layer only, so images are MBs instead of GBs; Docker Desktop adds a light hypervisor to run Linux images on Windows |
| Port mapping | `-p HOST:CONTAINER`, for example `-p 8080:3306`; two containers can both use 3306 inside but need different host ports |
| Environment variables | `-e KEY=value`, for example `MYSQL_ROOT_PASSWORD` |
| Volumes | `-v host:container`; named volumes for production; data survives container removal |
| Networks | Drivers: bridge, host, none. A custom bridge network gives DNS by container name; the default bridge does not |
| Compose | `up` creates the network and containers; `down` removes containers and the network |
| Dockerfile | Many `RUN` instructions build the image; a single `CMD` starts the container |
| Registry | Build, tag, `docker push` to Docker Hub (Docker Hub is to images what GitHub is to code) |

### CI/CD

| Concept | Takeaway |
|---|---|
| Continuous integration | Every change is built and tested automatically |
| Continuous delivery vs deployment | Delivery keeps a release ready with a manual gate; deployment ships automatically |
| Testing levels | Unit tests by developers; integration tests check the whole flow from a user's point of view; plus UI and API testing |
| Environments | dev, test, staging, prod; releases can roll out as a canary |
| Jobs | Jobs in a workflow run in parallel on separate VMs |
| Hosted vs self-hosted | Hosted is clean and maintenance-free; self-hosted uses your own machine and toolchain but you own its security |
| CD for MERN on EC2 | Separate frontend and backend repos; runner installed on EC2 as a service (`svc.sh`); backend redeployed on every push; frontend built with `npm run build` and served from `dist` by Nginx as a reverse proxy; open ports in security groups; reach the app at the public DNS |

### Kubernetes

| Concept | Takeaway |
|---|---|
| What | Container orchestration ("helmsman"), started at Google, cloud agnostic, built for hundreds to thousands of containers |
| Cluster and node | A cluster is a set of nodes; the control plane is the brain, worker nodes execute |
| Control plane | kube-apiserver (entry point, auth), controller manager (watches state), scheduler (places pods), etcd (cluster database) |
| Worker node | Container runtime (containerd by default), kubelet (keeps containers running), kube-proxy (networking) |
| Pod | Smallest unit; gets an ephemeral private IP |
| Service | Stable endpoint and load balancer in front of pods |
| Ingress | Single entry point that routes by host or path, instead of exposing each Service |
| Deployment vs StatefulSet | Deployments for stateless apps; StatefulSets for databases so each replica keeps a stable identity and storage |
| ConfigMap vs Secret | Plain config vs sensitive data; Secrets are base64-encoded, which is encoding, not encryption |
| Protecting Secrets | RBAC, encryption at rest for etcd, or an external vault such as AWS Secrets Manager or HashiCorp Vault |
| Namespaces | `default`, `kube-system` (do not touch), `kube-public`, `kube-node-lease`; separate teams or apps get their own namespace |

---

## Security Considerations

| Threat | Mitigation in this repo | Remaining risk |
|---|---|---|
| Untrusted code running on my laptop | `cicd.yml` triggers on push to `main` only; fork PR workflows disabled | Anyone with write access to `main` can run code on the runner |
| Over-privileged workflow token | `permissions: contents: read`; repo default set to read-only | — |
| Token left on disk after checkout | `persist-credentials: false` | — |
| Compromised or moved action tag | `actions/checkout` pinned to a full commit SHA in `cicd.yml` | `ci.yml` still uses the `@v4` tags |
| Runner credentials leaked to Git | `.credentials`, `.runner`, `_work/`, `_diag/` and runner scripts in `.gitignore` | — |
| Long-running or stuck jobs | `timeout-minutes: 20` and a concurrency group | — |
| Secret values readable in the repo | Demo-only credentials, repo kept private | `mongo-secret.yaml` is committed; base64 is reversible with `base64 --decode`. Real credentials belong in an untracked file or a vault |
| Secrets readable in etcd | — | Encryption at rest is not enabled on minikube by default |
| Database admin UI exposed | Local minikube only | `mongo-express-service` is type LoadBalancer with a NodePort |
| Floating image tags | `nginx:1.24` pinned | `mongo`, `mongo-express` and `hashicorp/http-echo` resolve to `latest` |
| Unvalidated input | — | `/getSum` accepts any string and returns `null` for non-numbers |

---

## Performance Optimizations

- **npm cache on hosted runs.** `setup-node` restores the npm cache keyed on `package-lock.json`, so unchanged dependencies are not downloaded again.
- **`npm ci` instead of `npm install`.** Installs straight from the lockfile without resolving versions, which is faster and deterministic.
- **Preinstalled toolchain on the self-hosted runner.** No Node download step; the job only verifies the version.
- **Cancel superseded runs.** `cancel-in-progress` stops work on commits that are already outdated.
- **Docker layer reuse.** Shared base layers are pulled once and reused across images.

---

## Scalability Design

- **More Node versions:** add entries to `strategy.matrix.node-version` in `ci.yml`; each runs as a parallel job.
- **More runners:** register additional machines with the same labels and GitHub spreads jobs across them.
- **More pods:** raise `replicas` in a Deployment and re-apply; the Service load-balances across the new pods.
- **Known limits:** MongoDB runs as a single-replica Deployment without a volume, so it cannot scale safely or keep data across restarts. A StatefulSet with a PersistentVolumeClaim is the correct pattern for a database. A single self-hosted runner also processes one job at a time.

---

## Deployment Guide

### Local (this repo)

Follow [Installation](#installation) steps 4 to 6 to run every manifest on minikube. Use `kubectl get all`, `kubectl describe` and `kubectl logs` to verify.

### Cloud (from my CI/CD notes, separate MERN repos)

1. Launch an EC2 instance and open the required ports in its security group.
2. Connect over SSH and install Node.js and Nginx.
3. Register a self-hosted runner on the instance and install it as a service with `svc.sh install` and `svc.sh start`.
4. Backend workflow: on every push, the runner pulls the code and restarts the backend on the server. Create the `.env` on the server.
5. Frontend workflow: same runner pattern, but `npm run build` replaces `npm test`; Nginx serves the Vite `dist` folder (Nginx needs execute permission on its parent directories).
6. Point the frontend's Axios base URL at the backend, push, and the change reaches the public DNS without manual steps.

---

## Testing Strategy

| Layer | What is tested | Tool | Where it runs |
|---|---|---|---|
| Unit | `sum()` with positive, negative and zero inputs | Jest 30 | Locally, `ci.yml`, `cicd.yml` |
| HTTP routes | Not covered | — | — |
| Kubernetes manifests | Verified manually with `kubectl get` and `kubectl describe` | kubectl | minikube |
| Ingress routing | Verified manually with `curl -H "Host: hello.com"` | curl | Local |

The commit history includes a deliberate failing commit to prove the pipeline catches regressions before the fix was pushed.

---

## Error Handling Strategy

- **CI:** steps fail fast; a non-zero exit stops the job and marks the commit. The self-hosted workflow fails early with an explicit message if the runner's Node version is wrong.
- **App:** no custom error middleware; Express's default 404 handles unknown routes, and invalid numbers produce `null` rather than a 400.
- **Kubernetes:** Deployments recreate crashed pods automatically; Mongo Express retries its database connection until MongoDB is reachable.

## Logging Strategy

| Source | Where to read it |
|---|---|
| Workflow steps | Repository Actions tab, per run and per step |
| Self-hosted runner process | Console window of `run.cmd`; diagnostic logs in the runner's `_diag` folder |
| Express app | `console.log` on startup only |
| Pods | `kubectl logs <pod>`, `kubectl logs deployment/mongo-express` |
| Pod events | `kubectl describe pod <pod>` |

---

## Engineering Decisions and Tradeoffs

| Decision | Alternative | Why this choice | Tradeoff |
|---|---|---|---|
| One repo per CI experiment, linked as submodules | Folders in one repo | Workflows only run from a repo's own root `.github/workflows` | Extra step to bump submodule pointers |
| Self-hosted runner for the second demo | Hosted runners only | Learn runner setup, use my own machine | I own its security and uptime |
| Push-only trigger on the self-hosted workflow | Also run on pull requests | Untrusted PR code never executes on my laptop | No CI feedback on PRs in that repo |
| Pin `actions/checkout` by SHA | Version tag `@v4` | A tag can be moved; a SHA cannot. Also required by the repo setting | Manual updates for new versions |
| Verify Node in `pwsh` instead of `setup-node` | `actions/setup-node` on the runner | Faster, uses the preinstalled toolchain | Runner environment can drift |
| ConfigMap and Secret for Mongo settings | Hard-coded env values | Change config without editing Deployments; separates sensitive data | Base64 Secrets are not real protection |
| MongoDB as a Deployment | StatefulSet with a volume | Simpler for a first practical | Data lost on pod restart; not scalable |
| LoadBalancer Service for Mongo Express on minikube | NodePort | Matches cloud behaviour | On minikube the external IP stays pending; `minikube service` is used instead |
| Native ESM with `--experimental-vm-modules` | Babel transform | No extra build tooling | Relies on an experimental Node flag |
| Jest and Nodemon under `dependencies` | `devDependencies` | Simple setup | Production installs pull test and dev tools |

---

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| Submodule folders are empty | Cloned without submodules | `git submodule update --init --recursive` |
| Self-hosted job stuck waiting for a runner | `run.cmd` not running, or labels do not match | Start the runner; confirm it shows Idle with `self-hosted`, `Windows`, `X64` |
| `Node.js 22 is required on this runner.` | Laptop has a different Node major version | Install Node 22 and restart the runner |
| `pwsh` is not recognized | PowerShell 7 not installed on the runner | Install PowerShell 7 |
| `npm ci` fails | `package.json` and `package-lock.json` disagree | Run `npm install` locally and commit the lockfile |
| `Cannot use import statement outside a module` from Jest | Jest run directly without the ESM flag | Use `npm test`, which adds `--experimental-vm-modules` |
| `kubectl` connection refused | minikube is stopped | `minikube start` |
| Pod stuck in `ContainerCreating` | Image still pulling | Wait, then check `kubectl describe pod <pod>` |
| `NotFound` when describing a pod | Wrong pod name or stray characters | Copy the name from `kubectl get pods` |
| Mongo Express keeps retrying its connection | ConfigMap host does not match the Service name | Set `database-url: mongodb-service`, re-apply, then `kubectl rollout restart deployment mongo-express` |
| `mongo-express-service` EXTERNAL-IP stays pending | LoadBalancer on minikube | `minikube service mongo-express-service`, or run `minikube tunnel` |
| Mongo Express asks for a login | The image's default basic auth | Username `admin`, password `pass` |
| Browser shows `404 Not Found (nginx)` on `localhost:8080` | Host header does not match `hello.com` | Use `curl -H "Host: hello.com"`, or add `127.0.0.1 hello.com` to the hosts file and open `http://hello.com:8080` |
| `kubectl apply -f mongo-ingress.yaml` fails with `pathType: Required value` | `networking.k8s.io/v1` Ingress paths need `path` and `pathType` | Add `path: /` and `pathType: Prefix` (and `ingressClassName: nginx`, as in `hello-ingress.yaml`) |
| `nginx-service` has an endpoint but requests are refused | `nginx:1.24` listens on 80, the manifests use 5000 | Set `containerPort` and `targetPort` to 80 |
| `git push` rejected | Remote has commits you do not have (for example a README edit on GitHub) | `git pull`, then `git push origin main` |
| `brew: command not found` in Git Bash | Homebrew is not available on Windows | Use `winget` |

---

## FAQ

**Why are the CI demos submodules instead of plain folders?**
GitHub Actions only reads workflows from the root `.github/workflows/` of the repository that receives the push. A workflow inside a subfolder or submodule never runs from the parent, so each experiment needs its own repository.

**When should I use a self-hosted runner instead of a GitHub-hosted one?**
When jobs need hardware, software or network access a hosted VM does not have, or to avoid hosted-minute limits. The cost is that you maintain the machine and must keep untrusted code off it.

**Why doesn't the self-hosted workflow run on pull requests?**
A pull request can contain anyone's code, and a self-hosted runner executes it on my laptop with my network access. Restricting it to pushes on `main` keeps execution limited to code I have already accepted.

**Is `mongo-secret.yaml` safe to commit?**
No. Base64 is reversible by anyone. It holds demo values for a local cluster in a private repo. Real credentials should stay out of Git and come from encryption at rest, RBAC or an external vault.

**Why does the browser get a 404 while `curl -H "Host: hello.com"` works?**
Ingress routes by the `Host` header. The browser sends `localhost`, which matches no rule.

**How do I move a submodule to its latest commit?**
`git submodule update --remote --merge`, then `git add <submodule>`, commit and push in the parent.

**Where is the ML part?**
This repo is the deployment track of my AI/ML learning. The same building blocks (CI that tests every push, containers, Kubernetes Services and Ingress) are how a model-serving API is shipped; the Express app here stands in for that service.

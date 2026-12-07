# How to Run: Monitoring Kubeflow Workloads with Prometheus and Grafana

This guide reproduces the whole lab on **Windows (PowerShell)** from an empty machine. Each step shows the command, what you should see, and what to do next.

Author: Abdul-Rehman (23L-0787), FAST NUCES Lahore

---

## 0. Prerequisites

| Tool | Check with | Install (if missing) |
|---|---|---|
| Docker Desktop | `docker version` | https://www.docker.com/products/docker-desktop |
| kind | `kind version` | `winget install Kubernetes.kind` |
| kubectl | `kubectl version --client` | `winget install Kubernetes.kubectl` |
| Helm 3 or newer | `helm version` | `winget install Helm.Helm` |
| Git | `git --version` | `winget install Git.Git` |
| Python 3.9+ | `python --version` | https://www.python.org/downloads |

Close and reopen the terminal after installing anything.

**Docker resources:** Docker Desktop, then Settings, then Resources. Give it at least **4 CPUs and 8 GB RAM**. With less memory the cluster container can stop and kubectl shows `connection refused`.

**Files you need in the project folder:**
`load_pipeline.py`, `kfp-servicemonitor.yaml`, `kfp-alerts.yaml`

---

## Terminals and ports

You will keep several port-forwards running at the same time. Open one terminal for each and leave it open.

| Terminal | Purpose | Command | Open in browser |
|---|---|---|---|
| T1 | main work | normal commands | none |
| T2 | Kubeflow UI | `kubectl port-forward -n kubeflow svc/ml-pipeline-ui 8080:80` | http://localhost:8080 |
| T3 | Prometheus | `kubectl port-forward -n monitoring svc/monitoring-kube-prometheus-prometheus 9090:9090` | http://localhost:9090 |
| T4 | Grafana | `kubectl port-forward -n monitoring svc/monitoring-grafana 3000:80` | http://localhost:3000 |
| T5 | Alertmanager | `kubectl port-forward -n monitoring svc/monitoring-kube-prometheus-alertmanager 9093:9093` | http://localhost:9093 |

If a port-forward stops, run its command again.

---

## Step 1: Create the cluster

```powershell
kind create cluster --name mlops-lab
kubectl config use-context kind-mlops-lab
kubectl get nodes
kubectl get pods -n kube-system
```

**You should see:** node `mlops-lab-control-plane` with status `Ready`, and all kube-system pods `Running`. If a pod is `Pending`, wait a minute and run the command again.

> Cluster names must be lowercase (`^[a-z0-9.-]+$`).

---

## Step 2: Install Kubeflow Pipelines (KFP)

`kubectl apply -k github.com/...` can fail on Windows with `hit 27s timeout running git fetch`. To avoid this, clone the release first and apply from the local folder.

```powershell
git clone --depth 1 --branch 2.18.2 https://github.com/kubeflow/pipelines.git kfp-src

kubectl apply -k kfp-src/manifests/kustomize/cluster-scoped-resources
kubectl wait --for condition=established --timeout=60s crd/applications.app.k8s.io
kubectl apply -k kfp-src/manifests/kustomize/env/platform-agnostic
```

(Use the newest tag from https://github.com/kubeflow/pipelines/releases if you prefer. 2.18.2 is what this lab used.)

**You should see:** many `created` lines, then `...applications.app.k8s.io condition met`, then more `created` lines.

Watch the pods start:

```powershell
kubectl get pods -n kubeflow -w
```

This takes **3 to 30 minutes**, depending on your internet speed. It is normal for several pods (`metadata-grpc`, `metadata-writer`, `ml-pipeline`, `persistenceagent`, `scheduledworkflow`) to show `Init:Error` or `CrashLoopBackOff` for a while. They wait for MySQL and recover by themselves. Press `Ctrl+C` when all pods are `1/1 Running`. The `ml-pipeline-ui-signing-key-init` pod shows `Completed`, which is correct.

**If `ml-pipeline-ui` stays in `CreateContainerConfigError`:**

```powershell
kubectl get jobs -n kubeflow
kubectl delete job -n kubeflow <the ml-pipeline-ui-signing-key-init job name>
kubectl apply -k kfp-src/manifests/kustomize/env/platform-agnostic
```

The job runs again and the UI pod starts.

Open the UI (T2): `kubectl port-forward -n kubeflow svc/ml-pipeline-ui 8080:80`, then go to http://localhost:8080.

**Check:**

```powershell
kubectl get svc ml-pipeline -n kubeflow
```

You should see port `8888/TCP`.

---

## Step 3: Install Prometheus and Grafana

```powershell
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update

helm install monitoring prometheus-community/kube-prometheus-stack `
  --namespace monitoring --create-namespace `
  --set prometheus.prometheusSpec.serviceMonitorSelectorNilUsesHelmValues=false `
  --set prometheus.prometheusSpec.podMonitorSelectorNilUsesHelmValues=false `
  --set prometheus.prometheusSpec.ruleSelectorNilUsesHelmValues=false

kubectl get pods -n monitoring
```

The backtick `` ` `` continues the command on the next line in PowerShell.

**You should see:** `STATUS: deployed`. Wait 2 to 10 minutes until all pods are `Running`: alertmanager (2/2), grafana (3/3), operator, kube-state-metrics, node-exporter, prometheus (2/2).

Start the port-forwards for Prometheus (T3) and Grafana (T4) from the table above.

**Grafana password** (username is `admin`). Run these as two separate lines:

```powershell
$p = kubectl get secret -n monitoring monitoring-grafana -o jsonpath="{.data.admin-password}"
[System.Text.Encoding]::UTF8.GetString([System.Convert]::FromBase64String($p))
```

> The secret key is `admin-password`, with a hyphen.

**Check:**
- Grafana (http://localhost:3000): log in, open Dashboards, and you should see the built-in Kubernetes dashboards.
- Prometheus (http://localhost:9090): Status, then Targets. Most targets should be UP. Some control-plane targets (etcd, scheduler, kube-proxy) can be DOWN on kind, and that is expected.
- Query `up` in the Query/Graph tab and click Execute to see results.

---

## Step 4: Build and run the load pipeline

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install kfp
python load_pipeline.py
```

If activation is blocked, run `Set-ExecutionPolicy -Scope Process Bypass` and activate again. The prompt should start with `(.venv)`.

**You should see:** a new file `load_pipeline.yaml`.

In the KFP UI (http://localhost:8080):
1. Pipelines, then **Upload pipeline**, choose `load_pipeline.yaml`, then Create.
2. Click the pipeline, then **Create run**.
3. Healthy run: `burn_seconds = 180`, `should_fail = false`, then Start.

Watch it:

```powershell
kubectl get pods -n kubeflow -w
```

The first run can take several minutes because it pulls the `python:3.11` image. Step pods appear (`load-and-fail-...`) and later become `Completed`. In the UI the run graph turns green and the status is **Succeeded**.

---

## Step 5: Scrape Kubeflow with a ServiceMonitor

Check that the API server exposes metrics. Run the port-forward in a separate terminal and stop it afterwards with `Ctrl+C`:

```powershell
kubectl port-forward -n kubeflow svc/ml-pipeline 8888:8888
```

Then in T1:

```powershell
curl.exe -s localhost:8888/metrics | Select-Object -First 20
```

Use `curl.exe`, because plain `curl` is a different command in PowerShell. You should see metric lines such as `experiment_server_get_requests`.

Label the service and check the port name:

```powershell
kubectl label svc ml-pipeline -n kubeflow monitoring=kfp-api
kubectl get svc ml-pipeline -n kubeflow -o jsonpath='{.spec.ports[*].name}'
```

Expected output: `http grpc`. If the first name is not `http`, change `port:` in `kfp-servicemonitor.yaml`.

Apply it:

```powershell
kubectl apply -f kfp-servicemonitor.yaml
```

**Check (wait 1 to 2 minutes):**
- Prometheus, Status, Targets: `serviceMonitor/kubeflow/kfp-api/0` with **1 / 1 up**.
- Query `up{namespace="kubeflow"}`: one series with value `1`.

---

## Step 6: Build the Grafana dashboard

Start a new healthy run (180 seconds) so there is data. Then in Grafana:

1. Dashboards, then New, then New dashboard, then Add visualization.
2. Choose the **Prometheus** data source and switch the query editor to **Code**.
3. Create four panels:

| Panel | Type | Query |
|---|---|---|
| CPU per pod (cores) | Time series | `sum(rate(container_cpu_usage_seconds_total{namespace="kubeflow", container!=""}[5m])) by (pod)` |
| Memory per pod | Time series | `sum(container_memory_working_set_bytes{namespace="kubeflow", container!=""}) by (pod)` |
| Pods by phase | Bar gauge | `sum(kube_pod_status_phase{namespace="kubeflow"}) by (phase)` |
| KFP API server up | Stat | `up{namespace="kubeflow", service="ml-pipeline"}` |

4. Memory panel: Standard options, Unit, **Bytes (IEC)**.
5. Stat panel: add value mappings `1` to text `UP` (green) and `0` to text `DOWN` (red).
6. Set the time range to the last 30 minutes and save the dashboard as **Kubeflow Pipelines Health**.
7. Export it: Share (or Export), then Export, then Save to file.

**You should see:** a CPU spike while `burn_cpu` runs (about 0.6 cores for one pod) that drops afterwards, and a green **UP** stat.

To reuse the saved dashboard on another cluster: Dashboards, New, Import, upload the JSON file.

---

## Step 7: Create and trigger the alert

```powershell
kubectl apply -f kfp-alerts.yaml
```

**Check:** Prometheus, Alerts. The group `kubeflow.rules` shows both `KubeflowPipelineStepFailed` and `KubeflowApiServerDown` as **Inactive**.

Trigger the alert. In the KFP UI create a run with `burn_seconds = 30` and `should_fail = true`.

What happens:
1. `burn-cpu` succeeds.
2. `maybe-fail` raises the intentional error and its pod ends in a failed state (`kubectl get pods -n kubeflow` shows `Error`).
3. In Prometheus, Alerts: `KubeflowPipelineStepFailed` goes **Pending**, then **Firing** after the `for: 1m` duration (about 1 to 2 minutes).

Open Alertmanager (T5, http://localhost:9093, Alerts page) and expand the groups with the **+** buttons to see the alert. The default Helm config has only a `null` receiver, so alerts are shown in the UI but no email or chat message is sent.

---

## Troubleshooting

| Problem | Fix |
|---|---|
| `kind create cluster`: not a valid cluster name | Use lowercase letters, numbers, dots, hyphens only |
| `kubectl`: connection refused on 127.0.0.1:port | Run `docker ps -a`. If the node container is stopped: `docker start mlops-lab-control-plane`, then `kind export kubeconfig --name mlops-lab`. Increase Docker memory to 8 GB |
| `hit 27s timeout running git fetch` | Clone the repo and apply from the local folder (Step 2) |
| Pods `Init:Error` / `CrashLoopBackOff` right after install | Wait, they need MySQL to finish starting |
| `ml-pipeline-ui` in `CreateContainerConfigError` | Delete the signing-key-init job and re-apply the manifests (Step 2) |
| `python3` not found | Use `python` on Windows |
| Port already in use | Close the old port-forward terminal, or change the local port |
| `kfp-api` target missing in Prometheus | Check the label (`kubectl get svc ml-pipeline -n kubeflow --show-labels`) and the port name in the YAML |
| Alert never fires | Run `sum(kube_pod_status_phase{namespace="kubeflow", phase="Failed"})` in Prometheus. If it is 0, run another failing pipeline and wait about 2 minutes |
| Rules not listed in Prometheus | Check `kubectl get prometheusrule -n monitoring` and that `release: monitoring` is in `kfp-alerts.yaml` |

---

## Clean up

When you are completely finished (after you have saved all screenshots and files):

```powershell
kind delete cluster --name mlops-lab
```

This removes the cluster and everything installed in it.

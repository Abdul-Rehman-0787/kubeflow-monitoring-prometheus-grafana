# Monitoring Kubeflow Workloads with Prometheus and Grafana

MLOps lab assignment by **Abdul-Rehman (23L-0787)**, BSCS, FAST NUCES Lahore.

This project runs Kubeflow Pipelines (standalone, v2.18.2) on a local kind
cluster and monitors it with kube-prometheus-stack (Prometheus, Grafana,
Alertmanager). It makes three things visible:

- how much CPU and memory each pipeline step uses
- whether the Kubeflow Pipelines API server is healthy
- when a pipeline step fails (alert)

## What is in this repo

| File | Purpose |
|---|---|
| `load_pipeline.py` | Pipeline with a CPU-heavy step (`burn_cpu`) and a step that can fail on purpose (`maybe_fail`) |
| `load_pipeline.yaml` | Compiled pipeline uploaded to the KFP UI |
| `kfp-servicemonitor.yaml` | ServiceMonitor that makes Prometheus scrape the KFP API server (`ml-pipeline`, port `http`, `/metrics`) |
| `kfp-alerts.yaml` | PrometheusRule with `KubeflowPipelineStepFailed` and `KubeflowApiServerDown` alerts |
| `Kubeflow Pipelines Health-*.json` | Exported Grafana dashboard (4 panels) |
| `Kubeflow_Monitoring_Report_23L-0787.docx` | Full report with screenshots |

## How to run (Windows, PowerShell)

1. Create the cluster: `kind create cluster --name mlops-lab`
2. Install KFP: clone `kubeflow/pipelines` at tag `2.18.2`, then
   `kubectl apply -k` the `cluster-scoped-resources` and `env/platform-agnostic` folders.
3. Install the monitoring stack with Helm (`kube-prometheus-stack`, release `monitoring`,
   with the three `...NilUsesHelmValues=false` flags).
4. Compile and run the pipeline: `python load_pipeline.py`, upload the YAML in the KFP UI.
5. Apply the monitoring config:
   `kubectl label svc ml-pipeline -n kubeflow monitoring=kfp-api`,
   `kubectl apply -f kfp-servicemonitor.yaml`, `kubectl apply -f kfp-alerts.yaml`.
6. Import the dashboard JSON in Grafana.
7. Run the pipeline with `should_fail = true` and watch the alert fire in Prometheus and Alertmanager.

## Dashboard panels

| Panel | Query |
|---|---|
| CPU per pod | `sum(rate(container_cpu_usage_seconds_total{namespace="kubeflow", container!=""}[5m])) by (pod)` |
| Memory per pod | `sum(container_memory_working_set_bytes{namespace="kubeflow", container!=""}) by (pod)` |
| Pods by phase | `sum(kube_pod_status_phase{namespace="kubeflow"}) by (phase)` |
| KFP API server up | `up{namespace="kubeflow", service="ml-pipeline"}` |

## Tools

Docker Desktop, kind, kubectl, Helm, Python, Kubeflow Pipelines 2.18.2,
Prometheus, Grafana, Alertmanager.
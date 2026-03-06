# MTN SRE Practical Implementation Assessment

## Overview
This repository contains the required configuration, patches, and deployment instructions to instrument the Online Boutique architecture with OpenTelemetry, forwarding telemetry to an Elastic Stack (Elasticsearch + Kibana via APM) via a Gateway-Agent Collector topology.

## Prerequisites
- Kubernetes cluster with Helm.
- An Elastic Stack instance running with Fleet, Integrations Server, and Elasticsearch.
- Credentials configured as Kubernetes Secrets (`elastic-credentials`).

## Deployment Steps

### 1. Deploy OTel Collector (Gateway + Agent)
```bash
helm repo add open-telemetry https://open-telemetry.github.io/opentelemetry-helm-charts
helm repo update

# Install Collector Gateway
helm install otel-collector-gateway open-telemetry/opentelemetry-collector -f otel-collector/values-gateway.yaml

# Install Agent DaemonSet
helm install otel-collector-agent open-telemetry/opentelemetry-collector -f otel-collector/values-agent.yaml
```

*Collector Health Checks:*
Ensure they are healthy by curling the configured extensions ports locally via port-forwarding:
- Health Check: `curl http://localhost:13133/`
- zPages (Debugging/Inspection): Open `http://localhost:55679/debug/tracez` in browser.

### 2. Apply Application Instrumentation Patches
Check the specific language directories in `instrumentation/` for exact implementation scripts and manifest variable changes.
- **Go**: `instrumentation/emailservice-go/README.md`
- **Python**: `instrumentation/recommendationservice-python/README.md`
- **Node.js**: `instrumentation/checkoutservice-node/README.md`

Rebuild and deploy your modified container images and Kubernetes configs specifying the injected `OTEL_EXPORTER_OTLP_ENDPOINT`.

### 3. Implement RUM on Frontend
Apply changes noted in `rum/README.md` directly into the `frontend` application codebase.

### 4. Setup Infrastructure Monitoring
Install Elastic Agent on your nodes via Fleet:
- Review integration settings and targets in `infrastructure/` directory.

### 5. Import Dashboards
Navigate to Kibana -> Stack Management -> Saved Objects -> Import, and import the 3 files in `dashboards/`:
- `service-health.ndjson`
- `rum-performance.ndjson`
- `business-transactions.ndjson`

### 6. Traffic Generator / Distributed Trace Validation
Use the existing load generator in standard Online Boutique, or a simple python loop calling the frontend application:

```bash
# Traffic Generator to traverse the stack
while true; do
  curl -s -X POST http://<FRONTEND_IP>/cart -d "product_id=0PUK6V6EV0&quantity=1"
  curl -s -X POST http://<FRONTEND_IP>/cart/checkout -d "email=user@example.com&street_address=1&city=2&country=3&zip_code=4"
  sleep 2
done
```

**Validating in Kibana:**
1. Open kibana -> APM -> Traces.
2. Ensure you filter for `service.name: "frontend-browser"`. You should seamlessly click down into downstream spans through `checkoutservice`, `recommendationservice`, and `emailservice`.
3. To test error handling, manually crash `emailservice` or inject network failures. Observe the Gateway tail-sampler reliably indexing these error anomalies despite our base 10% volumetric sampling.

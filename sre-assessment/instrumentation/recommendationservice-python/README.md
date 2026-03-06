# Recommendation Service Python Instrumentation

## Instrumentation Steps

1. Install OTel packages:
```bash
pip install opentelemetry-distro \
            opentelemetry-exporter-otlp \
            opentelemetry-instrumentation-grpc
opentelemetry-bootstrap -a install
```

2. Main application patch (`recommendation_server.py`):

```python
from opentelemetry import trace, metrics
from opentelemetry.instrumentation.grpc import GrpcInstrumentorServer

# Auto-instrument gRPC server
grpc_server_instrumentor = GrpcInstrumentorServer()
grpc_server_instrumentor.instrument()

tracer = trace.get_tracer(__name__)
meter = metrics.get_meter(__name__)

# Custom Metric
recommendations_served = meter.create_counter(
    "recommendations_served_total",
    description="Total number of recommendations served",
)

class RecommendationService(demo_pb2_grpc.RecommendationServiceServicer):
    def ListRecommendations(self, request, context):
        with tracer.start_as_current_span("recos.fetch_candidates") as span:
            span.set_attribute("user.id", request.user_id)
            candidates = self._get_candidates(request.user_id)
            
        with tracer.start_as_current_span("recos.rank") as span:
            span.set_attribute("candidates.count", len(candidates))
            ranked = self._rank_candidates(candidates)

        recommendations_served.add(len(ranked))
        
        response = demo_pb2.ListRecommendationsResponse()
        response.product_ids.extend(ranked)
        return response
```

## Deployment manifest patch (K8s)
Modify the deployment to run the app using `opentelemetry-instrument`:
```yaml
command:
  - "opentelemetry-instrument"
  - "--traces_exporter"
  - "otlp"
  - "--metrics_exporter"
  - "otlp"
  - "python"
  - "recommendation_server.py"

env:
  - name: OTEL_EXPORTER_OTLP_ENDPOINT
    value: "http://$(HOST_IP):4317" # Pointing to local node Agent DaemonSet
  - name: HOST_IP
    valueFrom:
      fieldRef:
        fieldPath: status.hostIP
  - name: OTEL_RESOURCE_ATTRIBUTES
    value: "service.name=recommendationservice,deployment.environment=production"
```

## Validation in Kibana
1. Navigate to APM -> Services -> Look for `recommendationservice`.
2. Inspect the traces for `recos.fetch_candidates` and `recos.rank` spans to ensure attributes like `user.id` and `candidates.count` are captured.
3. Use Discover to query `recommendations_served_total` metric.

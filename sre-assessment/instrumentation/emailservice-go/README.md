# Email Service Go Instrumentation

## Instrumentation Steps

1. Install OTel packages:
```bash
go get go.opentelemetry.io/otel \
       go.opentelemetry.io/otel/sdk \
       go.opentelemetry.io/contrib/instrumentation/google.golang.org/grpc/otelgrpc \
       go.opentelemetry.io/otel/exporters/otlp/otlptrace/otlptracegrpc \
       go.opentelemetry.io/otel/exporters/otlp/otlpmetric/otlpmetricgrpc
```

2. Main application patch (`main.go`):

```go
import (
	"context"
	"go.opentelemetry.io/otel"
	"go.opentelemetry.io/otel/sdk/resource"
	semconv "go.opentelemetry.io/otel/semconv/v1.17.0"
	"go.opentelemetry.io/contrib/instrumentation/google.golang.org/grpc/otelgrpc"
	"go.opentelemetry.io/otel/metric"
    "go.opentelemetry.io/otel/attribute"
)

var (
    tracer = otel.Tracer("emailservice")
    meter  = otel.Meter("emailservice")
    emailsSentCounter metric.Int64Counter
)

func init() {
    var err error
    emailsSentCounter, err = meter.Int64Counter("emails_sent_total", metric.WithDescription("Total number of emails sent"))
    if err != nil {
        panic(err)
    }
}

// Inside main():
res := resource.NewWithAttributes(
    semconv.SchemaURL,
    semconv.ServiceName("emailservice"),
    semconv.ServiceVersion("1.0.0"),
    semconv.DeploymentEnvironment("production"),
)

// Set up TracerProvider and MeterProvider with OTLP Exporters
// ...

// When starting gRPC server
srv := grpc.NewServer(
    grpc.UnaryInterceptor(otelgrpc.UnaryServerInterceptor()),
    grpc.StreamInterceptor(otelgrpc.StreamServerInterceptor()),
)

// In the email sending logic (e.g., SendOrderConfirmation):
func (s *server) SendOrderConfirmation(ctx context.Context, req *pb.SendOrderConfirmationRequest) (*pb.Empty, error) {
    ctx, span := tracer.Start(ctx, "email.render_template")
    span.SetAttributes(attribute.String("user.email", req.Email))
    // Render logic...
    span.End()

    ctx, sendSpan := tracer.Start(ctx, "email.send_smtp")
    // Send logic...
    sendSpan.SetAttributes(attribute.String("destination", req.Email))
    emailsSentCounter.Add(ctx, 1)
    sendSpan.End()
    
    return &pb.Empty{}, nil
}
```

## Deployment manifest patch (K8s)
Add environment variables to the Pod/Deployment:
```yaml
env:
  - name: OTEL_EXPORTER_OTLP_ENDPOINT
    value: "http://$(HOST_IP):4317" # Pointing to local node Agent DaemonSet
  - name: HOST_IP
    valueFrom:
      fieldRef:
        fieldPath: status.hostIP
  - name: OTEL_RESOURCE_ATTRIBUTES
    value: "service.name=emailservice,deployment.environment=production"
```

## Validation in Kibana
1. Go to APM -> Services -> Look for `emailservice`.
2. Look at traces containing the manual spans `email.render_template` and `email.send_smtp`.
3. Check Lens or Discover for `emails_sent_total` metrics.

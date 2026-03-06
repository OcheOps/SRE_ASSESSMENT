# Checkout Service Node.js Instrumentation

## Instrumentation Steps

1. Install OTel packages:
```bash
npm install \
  @opentelemetry/sdk-node \
  @opentelemetry/api \
  @opentelemetry/auto-instrumentations-node \
  @opentelemetry/exporter-metrics-otlp-grpc \
  @opentelemetry/exporter-trace-otlp-grpc
```

2. Main application patch (`tracing.js`):

```javascript
'use strict';
const { NodeSDK } = require('@opentelemetry/sdk-node');
const { getNodeAutoInstrumentations } = require('@opentelemetry/auto-instrumentations-node');
const { OTLPTraceExporter } = require('@opentelemetry/exporter-trace-otlp-grpc');
const { OTLPMetricExporter } = require('@opentelemetry/exporter-metrics-otlp-grpc');
const { Resource } = require('@opentelemetry/resources');
const { SemanticResourceAttributes } = require('@opentelemetry/semantic-conventions');

const traceExporter = new OTLPTraceExporter({ url: process.env.OTEL_EXPORTER_OTLP_ENDPOINT });
const metricExporter = new OTLPMetricExporter({ url: process.env.OTEL_EXPORTER_OTLP_ENDPOINT });

const sdk = new NodeSDK({
  resource: new Resource({
    [SemanticResourceAttributes.SERVICE_NAME]: 'checkoutservice',
    [SemanticResourceAttributes.DEPLOYMENT_ENVIRONMENT]: 'production',
  }),
  traceExporter,
  metricReader: new require('@opentelemetry/sdk-metrics').PeriodicExportingMetricReader({
    exporter: metricExporter,
    exportIntervalMillis: 10000,
  }),
  instrumentations: [getNodeAutoInstrumentations()]
});

sdk.start();
```

Requires running server with `node -r ./tracing.js index.js`.

3. Instrumentation logic (`index.js`):
```javascript
const { trace, metrics } = require('@opentelemetry/api');

const tracer = trace.getTracer('checkoutservice');
const meter = metrics.getMeter('checkoutservice');

const checkoutsStartedCounter = meter.createCounter('checkouts_started_total', {
  description: 'Total number of started checkouts',
});

// Inside PlaceOrder handler:
async function PlaceOrder(call, callback) {
  const span1 = tracer.startSpan('checkout.validate_cart');
  span1.setAttribute('user.id', call.request.user_id);
  // validation logic
  span1.end();

  const checkoutSpan = tracer.startSpan('checkout.place_order');
  checkoutsStartedCounter.add(1);
  const cartItemsCount = call.request.user_currency ? 1 : 0; // simple mock
  checkoutSpan.setAttribute('cart.items_count', cartItemsCount);
  checkoutSpan.setAttribute('order.currency', call.request.user_currency);

  try {
     // call other services 
     checkoutSpan.end();
     callback(null, response);
  } catch (error) {
     checkoutSpan.recordException(error);
     checkoutSpan.setStatus({ code: require('@opentelemetry/api').SpanStatusCode.ERROR });
     checkoutSpan.end();
     callback(error);
  }
}
```

## Deployment manifest patch (K8s)
Add environment variables to the Pod/Deployment:
```yaml
env:
  - name: OTEL_EXPORTER_OTLP_ENDPOINT
    value: "http://$(HOST_IP):4317" # Node local Agent
  - name: HOST_IP
    valueFrom:
      fieldRef:
        fieldPath: status.hostIP
```

## Validation in Kibana
1. Open APM -> Services -> View traces for `checkoutservice`.
2. Find spans for `checkout.validate_cart` and `checkout.place_order`.
3. Metric validation for `checkouts_started_total`.

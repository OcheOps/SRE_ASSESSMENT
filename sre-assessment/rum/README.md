# Real User Monitoring (RUM) Configuration

## Overview
We employ the Elastic RUM Agent to capture Core Web Vitals (CWV) and user journey performance directly from the browser, correlating the frontend traces with the backend operations (distributed tracing).

## RUM Patches

In the `frontend` application (e.g., `index.html` or main template):

1. Install Elastic APM RUM library:
```html
<script src="https://unpkg.com/@elastic/apm-rum@5.15.0/dist/bundles/elastic-apm-rum.umd.min.js" crossorigin></script>
<script>
  elasticApm.init({
    serviceName: 'frontend-browser',
    serverUrl: 'https://<APM-SERVER-URL>:8200', // Points to the Elastic APM Server
    distributedTracingOrigins: ['http://localhost:8080', 'https://shop.example.com'], // Ensures headers are sent for backend correlation
    pageLoadTraceId: '${traceId}',
    pageLoadSpanId: '${spanId}',
    pageLoadSampled: '${sampled}',
    environment: 'production'
  });
</script>
```

2. APM Server Settings:
To allow the RUM agent to securely send data, update the APM Server configurations:
```yaml
apm-server:
  rum:
    enabled: true
    allow_origins: ['*'] 
    allow_headers: ["header1", "header2"]
```

## Trace Correlation Validation
When the frontend makes a request to the backend microservice, the RUM agent attaches a `traceparent` header to outgoing HTTP requests matching the origins in `distributedTracingOrigins`. This allows Elastic APM to construct a single trace representing the journey from the user's browser, through the load balancers, down to the deepest downstream service.

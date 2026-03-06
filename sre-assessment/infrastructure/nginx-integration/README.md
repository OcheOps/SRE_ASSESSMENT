# NGINX Integration

## Overview
Monitor ingress traffic through NGINX to capture 5xx errors, traffic spikes, and web flow logs.

## Configuration Details
- **Data Source**: `nginx` Elastic Agent integration
- **Host / Logs**: `http://localhost/server-status` and `/var/log/nginx/access.log`, `/var/log/nginx/error.log`
- **Metrics Collected**: Active connections, accepted, handled, requests, reading, writing, waiting limits, upstreams.

## Validating
Open Kibana. Search for `event.dataset: "nginx.access"`. View status codes grouped by endpoint.

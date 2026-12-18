# Online Bookstore Architecture

Browser → Nginx/Frontend NodePort → `/api/*` proxy → Backend ClusterIP → PostgreSQL ClusterIP/PVC.

Prometheus discovers the backend Kubernetes endpoints and scrapes `/metrics`. Grafana uses Prometheus as its data source.

All application traffic stays inside the same cluster where possible. The frontend uses same-origin API URLs, avoiding browser dependency on Kubernetes DNS.
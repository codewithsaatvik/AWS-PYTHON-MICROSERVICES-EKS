# Monitoring

This project uses `kube-prometheus-stack` to install Prometheus and Grafana on EKS.

## Install

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update

helm upgrade --install kube-prometheus-stack prometheus-community/kube-prometheus-stack \
  -n monitoring \
  --create-namespace \
  -f monitoring/kube-prometheus-stack-values.yaml
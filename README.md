# Odyssey Helm Chart

**Unofficial** [Odyssey](https://pg-odyssey.tech) Helm Chart.

## Prerequisites

Create a secret with Odyssey configuration:

```bash
kubectl create secret generic odyssey-configuration \
  --from-file=odyssey.conf=./odyssey.conf
```

## Installation

```bash
helm install odyssey ./odyssey-helm-chart/
```

## Parameters

| Parameter                       | Description        | Default                  |
|---------------------------------|--------------------|--------------------------|
| `configuration.existingSecret`  | Secret with config | `odyssey-configuration`  |
| `configuration.key`             | Key in secret      | `odyssey.conf`           |
| `image.repository`              | Image              | `ghcr.io/yandex/odyssey` |
| `image.tag`                     | Tag                | `v1.5.0`                 |
| `replicaCount`                  | Replicas           | `1`                      |
| `service.port`                  | Port               | `6432`                   |

## Links

- [Odyssey Documentation](https://pg-odyssey.tech)

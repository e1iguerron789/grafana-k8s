# Grafana en Kubernetes con Deployment y ReplicaSet

Despliegue de **Grafana** en Kubernetes (Docker Desktop) usando un Deployment con 3 réplicas,
un Service NodePort para exponerlo y un ReplicaSet independiente de Redis para comparar.

## Archivos
| Archivo | Recurso |
|---|---|
| `k8s/00-namespace.yaml` | Namespace `monitoreo` |
| `k8s/01-grafana-deployment.yaml` | Deployment de Grafana (3 réplicas, RollingUpdate, probes) |
| `k8s/02-grafana-service.yaml` | Service NodePort en el puerto 30300 |
| `k8s/03-redis-replicaset.yaml` | ReplicaSet de Redis (2 réplicas) |

## Despliegue
```bash
kubectl apply -f k8s/
kubectl get all -n monitoreo
```
Grafana queda disponible en http://localhost:30300 (usuario `admin`, clave `admin123`).

## Pruebas realizadas
```bash
kubectl delete pod <pod-grafana> -n monitoreo                 # autorreparación
kubectl scale deployment grafana --replicas=5 -n monitoreo    # escalado
kubectl set image deployment/grafana grafana=grafana/grafana:11.3.0 -n monitoreo   # rolling update
kubectl rollout history deployment/grafana -n monitoreo
kubectl rollout undo deployment/grafana -n monitoreo          # rollback
```

## Limpieza
```bash
kubectl delete namespace monitoreo
```

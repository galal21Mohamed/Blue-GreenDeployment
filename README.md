# Lab 4: Deployment Strategies and Storage Troubleshooting

## Lab Summary
In this lab, I created a logging app in Kubernetes inside the `staging` namespace.

First, I made version `v1` of the app and used `emptyDir` so the container can save logs in a file. Then I tested what happens when the container restarts and when the pod is deleted.

After that, I created a service called `logger-service`. Then I created version `v2` and switched the service from `v1` to `v2`. Finally, I fixed the problem in `v2` and checked that it was working.

## Storage Behavior Explanation
`emptyDir` is temporary storage in Kubernetes.

If the container restarts inside the same pod, the data stays.

If the pod is deleted and a new pod is created, the old data is lost.

So `emptyDir` is good for temporary files, not permanent storage.

## Blue-Green Deployment Steps
1. I created the first deployment `logger` for version `v1`.
2. I added labels `app: logger` and `version: v1`.
3. I mounted the volume on `/log`.
4. I created the service `logger-service`.
5. I created the second deployment `logger-v2`.
6. I changed the service selector from `v1` to `v2`.
7. I checked that the service was pointing to `v2`.

## Troubleshooting Section
The problem in `v2` was with the volume path.

The app was writing to:

`/log/output.txt`

But the volume was mounted on:

`/var/log/app`

So the app path and the volume path were different.

### How I found the problem
I used these commands:
- `kubectl get pods -n staging`
- `kubectl describe pod <pod-name> -n staging`
- `kubectl logs -n staging <pod-name>`
- `kubectl get deployment logger-v2 -n staging -o yaml`

Then I saw that the `mountPath` was wrong.

### How I fixed it
I changed:
mountPath: /var/log/app
to:
mountPath: /log

### Commands Used


```bash
kubectl create namespace staging

kubectl apply -f manifests/v1/logger-deployment.yaml
kubectl get pods -n staging
kubectl describe deployment logger -n staging
kubectl exec -it -n staging <pod-name> -- sh
kubectl delete pod -n staging <pod-name>

kubectl apply -f manifests/service/logger-service.yaml
kubectl get svc -n staging
kubectl describe svc logger-service -n staging

kubectl apply -f manifests/v2/logger-deployment.yaml
kubectl get deployment logger-v2 -n staging -o yaml
kubectl get pods -n staging -l version=v2
kubectl logs -n staging <v2-pod-name>
kubectl exec -it -n staging <v2-pod-name> -- sh
kubectl describe svc logger-service -n staging
```
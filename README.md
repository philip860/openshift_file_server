# OpenShift HTTPS File Server (NGINX + PVC + ConfigMap nginx.conf)

This deploys an NGINX file server:
- Files live on a PVC (TopoLVM StorageClass `lvms-vg1`, 5Gi)
- NGINX config comes from a ConfigMap
- Route enforces HTTPS (edge termination) and redirects HTTP -> HTTPS
- Files are browsable at: `https://<route-host>/files/`

## Deploy
From this directory:

```bash
oc apply -f 00-namespace.yaml
oc apply -f 10-pvc-5gi.yaml
oc apply -f 15-configmap-nginx.yaml
oc apply -f 20-deployment.yaml
oc apply -f 30-service.yaml
oc apply -f 40-route-https.yaml
```

## Wait for PVC bind (WaitForFirstConsumer)
Your `lvms-vg1` StorageClass uses `WaitForFirstConsumer`, so the PVC may stay Pending until the pod is scheduled.

```bash
oc -n file-server get pvc files-pvc -o wide
oc -n file-server get pods -o wide
```

## Upload files into the PVC
Create a local folder `http_server_files/` with content, then:

```bash
POD="$(oc -n file-server get pod -l app=http-fileserver -o jsonpath='{.items[0].metadata.name}')"
oc -n file-server rsync ./http_server_files/ "$POD":/usr/share/nginx/html/files/
```

## Get the URL
```bash
HOST="$(oc -n file-server get route http-fileserver -o jsonpath='{.spec.host}')"
echo "https://$HOST/files/"
curl -Ik "https://$HOST/files/"
```

## Cleanup
```bash
oc delete -f 40-route-https.yaml -f 30-service.yaml -f 20-deployment.yaml -f 15-configmap-nginx.yaml -f 10-pvc-5gi.yaml -f 00-namespace.yaml
```

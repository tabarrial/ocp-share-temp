# Cheatsheets

### Login and management

Login cluster cmd line
```bash
oc login https://api.cluster:6443 --token=xxxx
```

Obtener contexto
```bash
oc whoami
```

### Operations

Obtener pods version extendida
```bash
oc get pods -o wide
```

Obtener detalles pod/deploy
```bash
oc describe pod PODNAME
oc describe deploy DEPLOYMENT
```

Ver logs pod/container
```bash
oc logs POD
oc logs POD -c CONTAINER
```

Ejecuta comando dentro de un pod
```bash
oc exec -it POD -- bash
```

Ver estado del rollout
```bash
oc rollout status deploy/NAME
```

Forzar redeploy
```bash
oc rollout restart deploy/NAME
```

Ver eventos recientes
```bash
oc get events --sort-by=.metadata.creationTimestamp
```

Obtener SCC aplicada a un pod
```bash
oc get pod POD -o yaml | grep scc
```

Test conectividad desde un pod
```bash
oc exec POD -- curl -vk http://SERVICE:PORT
```

Explorar FS dentro de un pod
```bash
oc exec POD -- df -h
```

Explorar almacenamiento
```bash
oc -n openshift-storage get pods
```

Asociar SSC a un SA
```bash
oc adm policy add-scc-to-user anyuid -z SERVICEACCOUNT -n NAMESPACE
```

Get RBAC del NS
```bash
oc get rolebinding
```

Crear secret desde literal
```bash
oc create secret generic NAME --from-literal=key=value
```

Poner nodo en mantenimiento
```bash
oc adm cordon NODENAME
oc adm drain NODENAME --ignore-daemonsets --delete-emptydir-data
oc adm uncordon NODENAME
```

Consultar operadores instalados/CRDs
```bash
oc get csv -A
oc get crd
```

Ver variables de entorno de un pod
```bash
oc set env --list pod/POD
```

Lanzar pod temporal con utilidades
```bash
oc run -it tools --image=registry.access.redhat.com/ubi8/ubi -- bash
```

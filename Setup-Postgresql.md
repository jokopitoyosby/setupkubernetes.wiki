# Menggunakan StatefulSets dan ConfigMaps (Manual Setup)

1. Buat PersistentVolume (PV) dan PersistentVolumeClaim (PVC)
Anda perlu menyiapkan storage untuk database. Berikut contoh untuk development (gunakan storage class yang sesuai di cluster Anda):

```
# postgres-storage.yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: postgres-pv-claim
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 5Gi
```
2. Buat ConfigMap untuk konfigurasi PostgreSQL

```
# postgres-config.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: postgres-config
  labels:
    app: postgres
data:
  POSTGRES_DB: mydb
  POSTGRES_USER: myuser
  POSTGRES_PASSWORD: mypassword
  PGDATA: /var/lib/postgresql/data/pgdata
```

3. Buat Service untuk primary dan replicas

```
# postgres-services.yaml
apiVersion: v1
kind: Service
metadata:
  name: postgres-primary
  labels:
    app: postgres
    role: primary
spec:
  ports:
    - port: 5432
  selector:
    app: postgres
    role: primary
---
apiVersion: v1
kind: Service
metadata:
  name: postgres-replicas
  labels:
    app: postgres
    role: replica
spec:
  ports:
    - port: 5432
  selector:
    app: postgres
    role: replica
```

4. Buat StatefulSet untuk PostgreSQL cluster

```
# postgres-statefulset.yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: postgres
spec:
  serviceName: "postgres"
  replicas: 3
  selector:
    matchLabels:
      app: postgres
  template:
    metadata:
      labels:
        app: postgres
    spec:
      containers:
      - name: postgres
        image: postgres:14
        envFrom:
        - configMapRef:
            name: postgres-config
        ports:
        - containerPort: 5432
        volumeMounts:
        - name: postgres-data
          mountPath: /var/lib/postgresql/data
        - name: postgres-config
          mountPath: /docker-entrypoint-initdb.d
      volumes:
      - name: postgres-config
        configMap:
          name: postgres-config
  volumeClaimTemplates:
  - metadata:
      name: postgres-data
    spec:
      accessModes: [ "ReadWriteOnce" ]
      resources:
        requests:
          storage: 5Gi
```

5. Terapkan semua manifest

```
kubectl apply -f postgres-storage.yaml
kubectl apply -f postgres-config.yaml
kubectl apply -f postgres-services.yaml
kubectl apply -f postgres-statefulset.yaml
```

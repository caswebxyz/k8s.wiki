```
kops create cluster --name=casweb.xyz --state=s3://casweb.xyz --zones=us-east-1a,us-east-1b,us-east-1c  --node-count=2 --node-size=t2.micro --master-size=t2.small --master-volume-size 20 --node-volume-size 10 --dns-zone=casweb.xyz --yes
```
Install Java on all the 3 machines
```
sudo apt install openjdk-8-jdk openjdk-8-jre
```
```
cat >> /etc/environment <<EOL
JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64
JRE_HOME=/usr/lib/jvm/java-8-openjdk-amd64/jre
EOL
```

Centralized logs with EFK

E - Elastic Search
F - FluentD
K - Kibana

Deploying Prometheus Monitoring and Grafana.

TO validate cluster initially - create a pod & expose - check if it is success

```
kubectl get nodes -o wide
```
```
kubectl get svc
```
```
kubectl run nginx001 --image=srinivaskch/rollingupdate:v1
```
```
kubectl expose pod nginx001 --port=8000 --target-port=80 --type=NodePort
```
`kubectl get pods -o wide`
`Allow all Traffic to Nodes thru AWS Security groups`

![](https://github.com/caswebxyz/k8s/blob/main/podv.PNG)
```
 kubectl logs nginx001 -f

```
Problem Statement is -: Now delete the pod, we will loose all the logs `kubectl delete pod nginx001`

_Now the intention here is to save all these logs to centralized location permanently_
 
`Create a EFS file system`
![](https://github.com/caswebxyz/k8s/blob/main/EFK.PNG)
Use below URL for LAB:
https://medium.com/@chris_linguine/how-to-monitor-distributed-logs-in-kubernetes-with-the-efk-stack-1218a565ce0c

To deploy EFK Stack as per above article, please configure following prior to deploying the the yamls.

* Give the security Groups allow all permissions.
* Deploy the AWS File System.
* Deploy EFS provisioner as Elasticsearch needs persistent volume.
* Check the EFS is proper mounted to the EFS Provisioner. Timeout error in you don't give proper security groups for nodes and efs file system.
* Deploy Elasticsearch First
* Deploy Kibana
* Deploy FluentD
* Deploy a new deployment using srinivaskch/rollingupdate:v5
* kubectl create deploy testing001 --image=srinivaskch/rollingupdate:v5 --replicas 2

Run a curl to the deployment to generate logs and login to kibana . You need to expose kubana on the nodeport.
Enter logstash-* in the field for the index pattern.

```
kind: ClusterRole
apiVersion: rbac.authorization.k8s.io/v1
metadata:
  name: efs-provisioner-runner
rules:
  - apiGroups: [""]
    resources: ["persistentvolumes"]
    verbs: ["get", "list", "watch", "create", "delete"]
  - apiGroups: [""]
    resources: ["persistentvolumeclaims"]
    verbs: ["get", "list", "watch", "update"]
  - apiGroups: ["storage.k8s.io"]
    resources: ["storageclasses"]
    verbs: ["get", "list", "watch"]
  - apiGroups: [""]
    resources: ["events"]
    verbs: ["create", "update", "patch"]
  - apiGroups: [""]
    resources: ["endpoints"]
    verbs: ["get", "list", "watch", "create", "update", "patch"]
```
`clusterrole.rbac.authorization.k8s.io/efs-provisioner-runner created`
```
kind: ClusterRoleBinding
apiVersion: rbac.authorization.k8s.io/v1
metadata:
  name: run-efs-provisioner
subjects:
  - kind: ServiceAccount
    name: efs-provisioner
     # replace with namespace where provisioner is deployed
    namespace: default
roleRef:
  kind: ClusterRole
  name: efs-provisioner-runner
  apiGroup: rbac.authorization.k8s.io
```
`clusterrolebinding.rbac.authorization.k8s.io/run-efs-provisioner created`

```
kind: Role
apiVersion: rbac.authorization.k8s.io/v1
metadata:
  name: leader-locking-efs-provisioner
rules:
  - apiGroups: [""]
    resources: ["endpoints"]
    verbs: ["get", "list", "watch", "create", "update", "patch"]
```
`role.rbac.authorization.k8s.io/leader-locking-efs-provisioner created`

```
kind: RoleBinding
apiVersion: rbac.authorization.k8s.io/v1
metadata:
  name: leader-locking-efs-provisioner
subjects:
  - kind: ServiceAccount
    name: efs-provisioner
    # replace with namespace where provisioner is deployed
    namespace: default
roleRef:
  kind: Role
  name: leader-locking-efs-provisioner
  apiGroup: rbac.authorization.k8s.io
```
`rolebinding.rbac.authorization.k8s.io/leader-locking-efs-provisioner created`

```
---
apiVersion: v1
kind: ServiceAccount
metadata:
  name: efs-provisioner
  namespace: default
```
`serviceaccount/efs-provisioner created`


![](https://github.com/caswebxyz/k8s/blob/main/efk_roles.PNG)
![](https://github.com/caswebxyz/k8s/blob/main/efk_roles2.PNG)

```
apiVersion: v1
kind: ConfigMap
metadata:
  name: efs-provisioner
data:
  file.system.id: fs-0fb738751326fd813
  aws.region: us-east-1
  provisioner.name: example.com/aws-efs
  dns.name: ""
```
`Change the filesystem to id you created ..configmap/efs-provisioner created`
_`Go to KubeADM page if cluster is setup on premises - and install nfs-common package`_

```
kind: Deployment
apiVersion: apps/v1
metadata:
  name: efs-provisioner
spec:
  replicas: 1
  selector:
    matchLabels:
      app: efs-provisioner
  strategy:
    type: Recreate
  template:
    metadata:
      labels:
        app: efs-provisioner
    spec:
      serviceAccount: efs-provisioner
      containers:
        - name: efs-provisioner
          image: quay.io/external_storage/efs-provisioner:latest
          env:
            - name: FILE_SYSTEM_ID
              valueFrom:
                configMapKeyRef:
                  name: efs-provisioner
                  key: file.system.id
            - name: AWS_REGION
              valueFrom:
                configMapKeyRef:
                  name: efs-provisioner
                  key: aws.region
            - name: DNS_NAME
              valueFrom:
                configMapKeyRef:
                  name: efs-provisioner
                  key: dns.name
                  optional: true
            - name: PROVISIONER_NAME
              valueFrom:
                configMapKeyRef:
                  name: efs-provisioner
                  key: provisioner.name
          volumeMounts:
            - name: pv-volume
              mountPath: /persistentvolumes
      volumes:
        - name: pv-volume
          nfs:
            server: fs-0fb738751326fd813.efs.us-east-1.amazonaws.com
            path: /
```
`deployment.apps/efs-provisioner created`

```
kind: StorageClass
apiVersion: storage.k8s.io/v1
metadata:
  name: aws-efs
provisioner: example.com/aws-efs
```
`storageclass.storage.k8s.io/aws-efs created`

```
kubectl get pods
```
```
kind: PersistentVolumeClaim
apiVersion: v1
metadata:
  name: efs-1
spec:
  storageClassName: aws-efs
  accessModes:
    - ReadWriteMany
  resources:
    requests:
      storage: 1Gi

```
```
kubectl create namespace kube-logging
```
```
kind: Service
apiVersion: v1
metadata:
  name: elasticsearch
  namespace: kube-logging
  labels:
    app: elasticsearch
spec:
  selector:
    app: elasticsearch
  clusterIP: None
  ports:
    - port: 9200
      name: rest
    - port: 9300
      name: inter-node
---      
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: es-cluster
  namespace: kube-logging
spec:
  serviceName: elasticsearch
  replicas: 3
  selector:
    matchLabels:
      app: elasticsearch
  template:
    metadata:
      labels:
        app: elasticsearch
    spec:
      containers:
      - name: elasticsearch
        image: docker.elastic.co/elasticsearch/elasticsearch:7.2.0
        resources:
            limits:
              cpu: 1000m
            requests:
              cpu: 100m
        ports:
        - containerPort: 9200
          name: rest
          protocol: TCP
        - containerPort: 9300
          name: inter-node
          protocol: TCP
        volumeMounts:
        - name: data
          mountPath: /usr/share/elasticsearch/data
        env:
          - name: cluster.name
            value: k8s-logs
          - name: node.name
            valueFrom:
              fieldRef:
                fieldPath: metadata.name
          - name: discovery.seed_hosts
            value: "es-cluster-0.elasticsearch,es-cluster-1.elasticsearch,es-cluster-2.elasticsearch"
          - name: cluster.initial_master_nodes
            value: "es-cluster-0,es-cluster-1,es-cluster-2"
          - name: ES_JAVA_OPTS
            value: "-Xms512m -Xmx512m"
      initContainers:
      - name: fix-permissions
        image: busybox
        command: ["sh", "-c", "chown -R 1000:1000 /usr/share/elasticsearch/data"]
        securityContext:
          privileged: true
        volumeMounts:
        - name: data
          mountPath: /usr/share/elasticsearch/data
      - name: increase-vm-max-map
        image: busybox
        command: ["sysctl", "-w", "vm.max_map_count=262144"]
        securityContext:
          privileged: true
      - name: increase-fd-ulimit
        image: busybox
        command: ["sh", "-c", "ulimit -n 65536"]
        securityContext:
          privileged: true
  volumeClaimTemplates:
  - metadata:
      name: data
      labels:
        app: elasticsearch
    spec:
      accessModes: [ "ReadWriteOnce" ]
      storageClassName: aws-efs
      resources:
        requests:
          storage: 3Gi

```

`service/elasticsearch unchanged`

`statefulset.apps/es-cluster configured`

Make Sure elasticsearch is up and running, if not need to resolve errors
```
kubectl get pods -n kube-logging
```
![](https://github.com/caswebxyz/k8s/blob/main/elasticsearch.PNG)
```

apiVersion: v1
kind: Service
metadata:
  name: kibana
  namespace: kube-logging
  labels:
    app: kibana
spec:
  ports:
  - port: 5601
    nodePort: 31212
  selector:
    app: kibana
  type: NodePort
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: kibana
  namespace: kube-logging
  labels:
    app: kibana
spec:
  replicas: 1
  selector:
    matchLabels:
      app: kibana
  template:
    metadata:
      labels:
        app: kibana
    spec:
      containers:
      - name: kibana
        image: docker.elastic.co/kibana/kibana:7.2.0
        resources:
          limits:
            cpu: 1000m
          requests:
            cpu: 100m
        env:
          - name: ELASTICSEARCH_URL
            value: http://elasticsearch:9200
        ports:
        - containerPort: 5601
```
```
ku get pods -n kube-logging
```


Verify Kibana service & pod is up and running
```
kubectl get pods -n kube-logging
ku get svc -n kube-logging
```
Access Service through browser and see if Kibana page comes up 
![](https://github.com/caswebxyz/k8s/blob/main/kibana1.PNG)
![](https://github.com/caswebxyz/k8s/blob/main/kibana2.PNG)

Install FluentD

```
#https://github.com/fluent/fluentd-kubernetes-daemonset/issues/434
---
apiVersion: v1
kind: ServiceAccount
metadata:
  name: fluentd
  namespace: kube-logging
  labels:
    app: fluentd
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: fluentd
  labels:
    app: fluentd
rules:
- apiGroups:
  - ""
  resources:
  - pods
  - namespaces
  verbs:
  - get
  - list
  - watch
---
kind: ClusterRoleBinding
apiVersion: rbac.authorization.k8s.io/v1
metadata:
  name: fluentd
roleRef:
  kind: ClusterRole
  name: fluentd
  apiGroup: rbac.authorization.k8s.io
subjects:
- kind: ServiceAccount
  name: fluentd
  namespace: kube-logging
---
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: fluentd
  namespace: kube-logging
  labels:
    app: fluentd
spec:
  selector:
    matchLabels:
      app: fluentd
  template:
    metadata:
      labels:
        app: fluentd
    spec:
      serviceAccount: fluentd
      serviceAccountName: fluentd
      tolerations:
      - key: node-role.kubernetes.io/master
        effect: NoSchedule
      containers:
      - name: fluentd
        #image: fluent/fluentd-kubernetes-daemonset:v1.4.2-debian-elasticsearch-1.1
        image: fluent/fluentd-kubernetes-daemonset:v1.11.5-debian-elasticsearch7-1.1
        env:
          - name:  FLUENT_ELASTICSEARCH_HOST
            value: "elasticsearch.kube-logging.svc.cluster.local"
          - name:  FLUENT_ELASTICSEARCH_PORT
            value: "9200"
          - name: FLUENT_ELASTICSEARCH_SCHEME
            value: "http"
          - name: FLUENTD_SYSTEMD_CONF
            value: disable
          - name: FLUENT_CONTAINER_TAIL_EXCLUDE_PATH
            value: /var/log/containers/fluent*
          - name: FLUENT_CONTAINER_TAIL_PARSER_TYPE
            value: /^(?<time>.+) (?<stream>stdout|stderr)( (?<logtag>.))? (?<log>.*)$/
        resources:
          limits:
            memory: 1024Mi
          requests:
            cpu: 100m
            memory: 200Mi
        volumeMounts:
        - name: varlog
          mountPath: /var/log
        - name: varlibdockercontainers
          mountPath: /var/lib/docker/containers
          readOnly: true
      terminationGracePeriodSeconds: 30
      volumes:
      - name: varlog
        hostPath:
          path: /var/log
      - name: varlibdockercontainers
        hostPath:
          path: /var/lib/docker/containers
```

![](https://github.com/caswebxyz/k8s/blob/main/fluentD.PNG)

Now create a Pod and Service - see logs were captured
```
kubectl create deploy srininginx01 --image=nginx --replicas=3
```
```
apiVersion: v1
kind: Service
metadata:
  labels:
    app: srininginx01
  name: srininginx01
  annotations:
    service.beta.kubernetes.io/aws-load-balancer-type: "nlb"
spec:
  ports:
  - port: 80
    protocol: TCP
    targetPort: 80
  selector:
    app: srininginx01
  type: LoadBalancer
```
https://www.youtube.com/watch?v=vMlUVDcriww

Go to docker hub - login - goto security and click generate token - name it as - jenkins

_Create namespace as jenkins_
***

```
kubectl create namespace jenkins
```
```
kubectl create secret docker-registry docker-credentials --docker-username=srinivaskch --docker-password=dbc96c5d-39e9-4bb5-a188-90fdce42e5b5 --docker-email=srinivaskchv@gmail.com --namespace jenkins
```
to create images using dockers is not a good idea, will be using kaniko to build images inside a container of kubernetes cluster using Dockers file.
kaniko is a tool to build container images from a Dockerfile, inside a container or Kubernetes cluster.

kaniko doesn't depend on a Docker daemon and executes each command within a Dockerfile completely in userspace. This enables building container images in environments that can't easily or securely run a Docker daemon, such as a standard Kubernetes cluster.

kaniko is meant to be run as an image: gcr.io/kaniko-project/executor. We do not recommend running the kaniko executor binary in another image, as it might not work.

https://www.jenkins.io/download/thank-you-downloading-windows-installer-stable/

Configure Jenkins by following steps - https://www.jenkins.io/doc/book/installing/windows/

Goto Manage Jenkins -> Click on Manage Plugins -> Available -> search for Kubernetes
Select all Kubernetes plugins -> install &  restart

Again goto Manage Jenkins -> Manage Nodes and Clouds -> Configure Clouds ( left menu )
Choose Kubernetes -> At Kubernetes URL -> and fill in below values
```
kubectl cluster-info 
```
to get CoreDNS value
![](https://github.com/caswebxyz/k8s/blob/main/17.jpg)

Choose websocket option
Fill in Jenkins URL http://localhost:8080/

Create a New pipeline -> Click on New item
kube-pipeline -> Click on pipeline

**** > jenkins File

```jenkins
pipeline {
  agent {
    kubernetes {
      yaml """
kind: Pod
spec:
  containers:
  - name: kaniko
    image: gcr.io/kaniko-project/executor:debug
    imagePullPolicy: Always
    command:
    - sleep
    args:
    - 9999999
    volumeMounts:
      - name: jenkins-docker-cfg
        mountPath: /kaniko/.docker
  volumes:
  - name: jenkins-docker-cfg
    projected:
      sources:
      - secret:
          name: docker-credentials
          items:
            - key: .dockerconfigjson
              path: config.json
"""
    }
  }
  stages {
    stage('Build with Kaniko') {
      steps {
        container(name: 'kaniko', shell: '/busybox/sh') {
          sh '''#!/busybox/sh
            echo "FROM jenkins/inbound-agent:latest" > Dockerfile
            /kaniko/executor --context `pwd` --destination darinpope/hello-kaniko:latest
          '''
        }
      }
    }
  }
}
```
# Open-IoT-Service-Platform (OISP) platform
The aim of Open-IoT-Service-Platform (OISP) platform is to develop an easy deployable E2E infrastructure for IoT projects. 
This document tries to cover steps involved in installing the OISP application in StarlingX and Cloud platform.

The following steps follows the procedure mentioned on the  of **OISP quickstart with additional configuration to use StarlingX** ceph storage as dynamic persistent volume.
1. Installation using Native Kubernetes Deployment of StarlingX
StarlingX comes with the already installed kubernetes cluster and helm with its component and one master node. OISP prerequisite has Helm 3 as requirement to install helm charts but STX 3.0 comes with the Helm 2, so you need to install Helm 3 (STX 4.0 has Helm 3 installed).

Versions of these components on STX 3.0 are:
- Kuberentes version :  1.16
- Helm version: v2.13

Version of the OISP req.
- Helm version: v3

1.1	Install Helm3 side by side of helm 2
Install helm 3 from helm webpage and  name it as helm3 (keep separate name; by default helm 3 also has helm name, which might conflict with helm 2 of starlingX)

1.1.2	Adding sysadmin to docker user
~~~
$sudo usermod -aG docker $USER
~~~
check if it works:
~~~
controller-0:~$ docker ps
~~~~
1.1.3	Creating OISP Namespace
To use the ceph storage as PVC for OISP, we need to create OISP & Cassandra  namespace beforehand and add the ceph security credential to this namespace.
~~~~
controller-0:~$ kubectl create ns OISP 
controller-0:~$ kubectl create ns cassandra
~~~~
	OR
~~~~
$ kubectl apply -f oisp_namespace.yml
		
oisp_namespace.yml 
<<
{
  "apiVersion": "v1",
  "kind": "Namespace",
  "metadata": {
    "name": "oisp",
    "labels": {
      "name": "oisp"
    }
  }
}
~~~~
# Please repeat above steps for Cassandra namespace

1.1.4	Exporting Secret of the Ceph-pool from Kube-system Namespace to OISP
Execute the command to export and save the secret of ceph storage to the OISP namespace
~~~
$ kubectl get secret ceph-pool-kube-rbd --namespace=kube-system -o yaml | sed 's/namespace: kube-system/namespace: oisp/g'| kubectl apply --namespace=oisp -f - 
 Response: secret/ceph-pool-kube-rbd created
~~~~~
For Cassandra namespace:
~~~~
$ kubectl get secret ceph-pool-kube-rbd --namespace=kube-system -o yaml | sed 's/namespace: kube-system/namespace: cassandra/g'| kubectl apply --namespace=cassandra -f -
~~~~ 
1.1.5	Install pre-requisites for OISP
Run the following command from the repositories root:
~~~~
cd kubernetes/util
vi deploy_operators.sh
~~~~~
Remove line # kubectl create ns Cassandra from './deploy_operators.sh' if already created above in section 1.1.2 
-	Edit helm to helm3 if helm3 installed in deploy_operators.sh as helm3 binary
-	Add proxy while adding helm repo ahead of repo
~~~~
    https_proxy=https://{your proxy}:{port}  no_proxy=192.168.206.1 helm repo add
./deploy_operators.sh
~~~~
1.1.6	Configuring OISP application
If you have access to the OISP dockerhub repository, export your user credentials to your shell or add in the Makefile:
~~~~
export DOCKERUSER=[YOURUSERNAME]
read -s DOCKERPASS # type your password and press enter
export NODOCKERLOGIN=true
~~~~

1.1.7 Change the storageclass for the stolon from local to general as starlingX use storage class as general
~~~~
$vi platform-launcher/kubernetes/charts/stolon
##Persistant Volume Storage Class Name
  storageClassName: general

$ make deploy-oisp-test
~~~~  
1.1.8 Change the nameserver ip in the localhost for fronted access from Windows

Edit host file as below with reference to host name given in frontend yaml of OISP (Ingress controller should be installed and accessible):
~~~~
C:\Windows\System32\drivers\etc\hosts

#172.28.239.104	my-nginx.example.com
172.28.239.140  	my-duplex-nginx.example.com
10.10.15.16         	my-nginx-lb.example.com
~~~~

1.1.9	Create Persistent Volume Claim (PVC) for the OISP Applications specific Ceph-storage (optional, default pvc can be used)
Execute the following command to create pvc with name ceph-rbd.
(Storage size can be changed according to need)
~~~~
$ kubectl apply -f oisp_ceph.yml
Oisp_ceph.yml
<<
kind: PersistentVolumeClaim
apiVersion: v1
metadata:
  name: ceph-rbd
  namespace: oisp
spec:
  accessModes:
    - ReadWriteOnce
  storageClassName: general
  resources:
    requests:
      storage: 5Gi
>>
~~~~
#This file may be provided with this document, check the directory.
#Note You can create multiple pvc as mentioned above if you want separate pvc for each component of OISP

1.1.10	Changes required in the OISP Folder (develop branch) if not using default pvc
Edit the template files like “templates/zookeeper.yaml” with the  pvc ( e.g ceph-rbd) name as shown in the following example and other PVC claims in that file can be removed.
Template files that need to be edited are
~~~
-	zookeeper.yaml
-	redis.yaml
-	data etc. which uses pvc
~~~
. E.g>>>>
~~~
volumes:
      - name: zookeeper-data
        persistentVolumeClaim:
          claimName: ceph-rbd
~~~
1.1.11	Uninstalling OISP
You can remove your deployment by running make undeploy-oisp (it deletes oisp namespace as well)

1.1.12	Exposing through the Ingress controller of Kube-system
Please install MetalLB load balancer and use already installed Ingress-controller. Look for the [Openstack wiki page](https://wiki.openstack.org/wiki/StarlingX/Features_Around_Kubernetes)

1.1.13	Exposing the Nodeport

You can create service object that exposes the frontend deployment and make it accessible through the browser of the network. 
Look in the link for more details to expose deployment.
~~~~
kubectl expose deployment frontend-xx.xx-xx --type=NodePort --name=example-service
~~~~

## WIP 
NOTE:In Future below section will be updated after testing the below scenario:

  1.2. Create a VM in StarlingX and Run OISP on it.
  1.1.14 Create a VM 
         Create VM as per the Openstack VM creation Method.
  1.1.15 Install the Kubernetes 
         kubeadm can be used to install kubernetes and join other node to the cluster.
         This link can be taken as [reference](https://www.howtoforge.com/tutorial/centos-kubernetes-docker-cluster/)

============================================================================================================

### The following steps follows the procedure mentioned on the  of OISP quickstart with additional configuration for Cloud Configuration for running OISP.

# Instructions to deploy OISP on 1&1 IONOS managed kubernetes service: 
* Cloning OISP platform launcher:
~~~
$ git clone https://github.com/wagmarcel/platform-launcher.git 
$ cd platform-launcher 
$ git checkout deploy-ibn-staging
$ KUBECONFIG=~/.kube/kubeconfig-ibn4.0.yaml kubectl get nodes
$ cd util
$ KUBECONFIG=~/.kube/kubeconfig-ibn4.0.yaml sh ./deploy_operators.sh
$ KUBECONFIG=~/.kube/kubeconfig-ibn4.0.yaml kubectl get ns
$ cd ..
$ export DOCKERUSER=<username>
$ read -s DOCKERPASS
$ export DOCKERPASS
$ KUBECONFIG=~/.kube/kubeconfig-ibn4.0.yaml DOCKER_TAG=1.3-beta.1 make deploy-oisp
$ KUBECONFIG=~/.kube/kubeconfig-ibn4.0.yaml kubectl get ns
$ KUBECONFIG=~/.kube/kubeconfig-ibn4.0.yaml kubectl -n oisp get pods
~~~ 
* Please wait until all pods are up & running.
* Please check the pods like below for dissecting the issue in the pod.
~~~
$ KUBECONFIG=~/.kube/kubeconfig-ibn4.0.yaml kubectl -n oisp describe pod oisp-stolon-keeper-0
$ KUBECONFIG=~/.kube/kubeconfig-ibn4.0.yaml kubectl -n oisp get pvc
$ KUBECONFIG=~/.kube/kubeconfig-ibn4.0.yaml kubectl -n oisp edit pvc stolon-data-oisp-stolon-keeper-0
~~~
* if something went wrong during or after deploying oisp you can undeploy it.
~~~
$ KUBECONFIG=~/.kube/kubeconfig-ibn4.0.yaml DOCKER_TAG=1.3-beta.1 make undeploy-oisp
$ KUBECONFIG=~/.kube/kubeconfig-ibn4.0.yaml kubectl get ns
  ( oisp namespace needs to be deleted)
$ git checkout deploy-latest-new
$ cp deploy-latest.sh deploy-ibn-staging.sh (or you can create this file)
$ git checkout deploy-ibn-staging
$ nano deploy-ibn-staging.sh
  export NAMESPACE=oisp-staging
  export KUBECONFIG=${HOME}/.kube/kubeconfig-ibn40.yaml
  export DOCKER-TAG=1.3-beta.1
  export HELM_ARGS="--set stolon.persistence.storageClassName=\"Ionos-enterprise-hdd\" --set less_resources=\"false\" --set production=\"true\" "
  make deploy-oisp
$ nano kubernetes/values.yaml
  (search those variable and change the values)
  numberReplicas:
   frontend : 2
   backend:  2
   debugger: 0
   minio: 1

  less_resources: false
  production: true
$ sh deploy-ibn-staging.sh
$ KUBECONFIG=~/.kube/kubeconfig-ibn4.0.yaml kubectl -n oisp-staging get pods
$ KUBECONFIG=~/.kube/kubeconfig-ibn4.0.yaml kubectl -n cassandra get ns
$ KUBECONFIG=~/.kube/kubeconfig-ibn4.0.yaml kubectl -n cassandra get pods
$ KUBECONFIG=~/.kube/kubeconfig-ibn4.0.yaml kubectl -n oisp-staging get pods
~~~
* Kubernetes ingress-ngnix for GCE-GKE:
~~~
$ KUBECONFIG=~/.kube/kubeconfig-ibn4.0.yaml kubectl apply -f kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/controller-v0.34.1/deploy/static/provider/cloud/deploy.yaml
~~~
* check and edit Ingress pods & svc
~~~
$ KUBECONFIG=~/.kube/kubeconfig-ibn4.0.yaml kubectl -n ingress-nginx get pods
$ KUBECONFIG=~/.kube/kubeconfig-ibn4.0.yaml kubectl -n ingress-nginx edit svc
  spec:
  externalTrafficPolicy: Cluster
~~~
* Edit kubernetes values.yaml for hosts name of osip
~~~
$ nano kubernetes/values.yaml
  hosts:
  frontend: <platform.industry-fusion.com>
  websocketserver: <ws.platform.industry-fusion.com>
  mqttserver: <mqtt.platform.industry-fusion.com>
~~~

* Edit deploy-ibn-staging.sh to upgrade oisp deployment
~~~
$ vi deploy-ibn-staging.sh
......
make upgrade-oisp

$ sh ./deploy-ibn-staging.sh
~~~
* Check whether oisp instance is updated in ingress hosts
~~~
$ KUBECONFIG=~/.kube/kubeconfig-ibn4.0.yaml kubectl -n oisp-staging get ingress -o yaml
~~~
*  Check the certificate manager pods and crd status
~~~
$ KUBECONFIG=~/.kube/kubeconfig-ibn4.0.yaml kubectl -n cert-manager get pods
$ KUBECONFIG=~/.kube/kubeconfig-ibn4.0.yaml kubectl -n cert-manager get crd
$ KUBECONFIG=~/.kube/kubeconfig-ibn4.0.yaml kubectl -n cert-manager get clusterissuer
$ KUBECONFIG=~/.kube/kubeconfig-ibn4.0.yaml kubectl -n oisp-staging get certificate
~~~
* Change the email address on the certificate
~~~
$ cd kubernetes/cert-manager
$ vi clusterissuer-prod.yaml
  email: <konstantin.kernschmidt@industry-fusion.com>
$ less certificate_web_prod.yaml (cross check certificate)
~~~
* Re-apply the clusterissuer configuration and production certiifcate.
~~~
$ KUBECONFIG=~/.kube/kubeconfig-ibn4.0.yaml kubectl apply -f cluster-prod.yaml
$ KUBECONFIG=~/.kube/kubeconfig-ibn4.0.yaml kubectl -n oisp-staging get cert/frontend-web-prod-tls
$ KUBECONFIG=~/.kube/kubeconfig-ibn4.0.yaml kubectl -n oisp-staging delete cert/frontend-web-prod-tls
$ KUBECONFIG=~/.kube/kubeconfig-ibn4.0.yaml kubectl apply -f certificate_web_prod.yaml
$ KUBECONFIG=~/.kube/kubeconfig-ibn4.0.yaml kubectl -n oisp-staging get cert
$ KUBECONFIG=~/.kube/kubeconfig-ibn4.0.yaml kubectl -n oisp-staging get crds
~~~

* If we need to get admin keycloak and passwd:
~~~
$KUBECONFIG=~/.kube/config-oisp-staging.yaml kubectl -n oisp-staging get cm/oisp-config -o yaml | less
 keycloak-admin:
  {
   "username": <USERNAME>,
   "password": <ALPHANUMERICPASSWORD>
  }
~~~
* Login to OISP keycloak instance inder admin login:
  Example URL: [OISP keycloak adminsitered User](https://platform.industry-fusion.com/keycloak/)

* Expose services which are not otherwise publicly accessible:
~~~
$ sudo KUBECONFIG=~/.kube/kubeconfig-ibn4.0.yaml kubefwd svc -n oisp-staging
~~~
* Delete the database for exisitng data for various sample tables already present
~~~
$ KUBECONFIG=KUBECONFIG=~/.kube/kubeconfig-ibn4.0.yaml kubectl-n industryfusion delete job/createdb
$ KUBECONFIG=KUBECONFIG=~/.kube/kubeconfig-ibn4.0.yaml kubectl-n industryfusion get pods
$ KUBECONFIG=KUBECONFIG=~/.kube/kubeconfig-ibn4.0.yaml kubectl-n industryfusion delete pod fuslonfrontend-6fcc746896 
$ KUBECONFIG=KUBECONFIG=~/.kube/kubeconfig-ibn4.0.yaml kubectl-n industryfusion delete deployment/postgres
$ KUBECONFIG=KUBECONFIG=~/.kube/kubeconfig-ibn4.0.yaml kubectl -n industryfusion get pvc
$  KUBECONFIG=KUBECONFIG=~/.kube/kubeconfig-ibn4.0.yaml kubectl -n industryfusion delete pvc/postgres-pv-claim
~~~

* Deploying FusionFrontend application, ensure you are in "deploy-ibn-staging" branch :
~~~
$ cd platform-launcher/kubernetes/industryfusion
$ sh ./deploy.sh
$ KUBEC0NFIG=~/.kube/kubeconflg-lbn4.0.yaml kubectl -n industryfusion get pods
NAME            STATUS	             RESTARTS	AGE
createdb-9h494  **Running	**       0	40s
Fustonbackend-  **Running	 **      0	57m
Fustonfrontend  **Running	**       0	3m4s
postgres-       **Running	** 	 0	36S
~~~
*  Please change the creatdeb.yaml file for postgress DB name
~~~
$ cd platform-launcher/kubernetes/industryfusion
$ nano createdb.yaml
  args: ["/usr/bin/psql postgresql://${POSTGRES_USER}:${PGPASSWORD}@postgres:5432/${**POSTGRES_DB**} 
$ KUBEC0NFIG=~/.kube/kubeconflg-lbn4.0.yaml kubectl -n industryfusion delete job/createdb
$ cp ~/src/IndustryFusion-private-/setup/d configs/
$ cp ~/src/IndustryFusion-private-/setup/ddl.sql configs/
$ sh ./deploy.sh
$ KUBECONFIG=KUBECONFIG=~/.kube/kubeconfig-ibn4.0.yaml kubectl-n industryfusion delete deployment/postgres
$ KUBECONFIG=KUBECONFIG=~/.kube/kubeconfig-ibn4.0.yaml kubectl -n industryfusion get pvc
$ KUBECONFIG=KUBECONFIG=~/.kube/kubeconfig-ibn4.0.yaml kubectl -n industryfusion delete pvc/postgres-pv-claim
$ KUBEC0NFIG=~/.kube/kubeconflg-lbn4.0.yaml kubectl -n industryfusion get pods
$ sh ./deploy.sh
$ KUBEC0NFIG=~/.kube/kubeconflg-lbn4.0.yaml kubectl -n industryfusion get pods
$ KUBECONFIG=KUBECONFIG=~/.kube/kubeconfig-ibn4.0.yaml kubectl-n industryfusion delete job/createdb
$ KUBEC0NFIG=~/.kube/kubeconflg-lbn4.0.yaml kubectl -n industryfusion get pods
NAME            STATUS	             RESTARTS	AGE
createdb-9h494  **Running	**       0	40s
Fustonbackend-  **Running	 **      0	57m
Fustonfrontend  **Running	**       0	3m4s
postgres-       **Running	** 	 0	36S
~~~
* Once above steps are done , Login to FusionFrontend web interface and check for Onboarded device :
  https://<url>/fusionfrontend/factorymanager/companies/2/locations/1/rooms/1/assets/3

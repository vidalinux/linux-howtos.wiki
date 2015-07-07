= master configuration =
configure hostname:
 hostname master.example.com
 echo "master.example.com" > /etc/hostname
configure hosts:
 echo >> /etc/hosts << "EOF"
 127.0.0.1  localhost
 10.44.1.44 master.example.com master
 10.44.1.45 node1.example.com node1
 EOF
configure ip address:
 cat >> /etc/sysconfig/network-scripts/ifcfg-eth0 << "EOF"
 DEVICE=eth0
 ONBOOT=yes
 IPADDR=10.44.1.44
 PREFIX=24
 GATEWAY=10.44.1.1
 DNS1=4.2.2.1
 DNS2=4.2.2.2
 EOF
apply changes:
 service network restart
disable docker service:
 systemctl stop docker ; systemctl disable docker ; ifconfig docker0 down ; brctl delbr docker0
edit /etc/etcd/etcd.conf:
 [member]
 ETCD_NAME=default
 ETCD_DATA_DIR="/var/lib/etcd/default.etcd"
 ETCD_LISTEN_PEER_URLS="http://localhost:2380,http://localhost:7001"
 ETCD_LISTEN_CLIENT_URLS="http://0.0.0.0:4001,http://0.0.0.0:2379"
edit /etc/kubernetes/controller-manager:
 KUBELET_ADDRESSES="--machines=http://master.example.com"
edit /etc/kubernetes/config:
 KUBE_LOGTOSTDERR="--logtostderr=true"
 KUBE_LOG_LEVEL="--v=0"
 KUBE_ALLOW_PRIV="--allow_privileged=false"
 KUBE_MASTER="--master=http://master.example.com:8080"
edit /etc/kubernetes/apiserver:
 KUBE_API_ADDRESS="--address=0.0.0.0"
 KUBE_ETCD_SERVERS="--etcd_servers=http://master.example.com:4001"
 KUBE_SERVICE_ADDRESSES="--portal_net=10.254.0.0/16"
 KUBE_ADMISSION_CONTROL="--admission_control=NamespaceAutoProvision,LimitRanger,ResourceQuota"
 KUBE_API_ARGS=""
restart services:
 for SERVICES in etcd kube-apiserver kube-controller-manager kube-scheduler; do 
   systemctl restart $SERVICES
   systemctl enable $SERVICES
   systemctl status $SERVICES 
 done
use curl to verify services are up:
 curl -s -L http://master.example.com:4001/version
then:
 curl -s -L http://master.example.com:8080/version | python -mjson.tool
also: 
 curl -s -L http://master.example.com:8080/api/v1beta1/minions | python -mjson.tool

= node1 configuration =
configure hostname:
 hostname node1.example.com
 echo "node1.example.com" > /etc/hostname
configure hosts:
 echo >> /etc/hosts << "EOF"
 127.0.0.1  localhost
 10.44.1.44 master.example.com master
 10.44.1.45 node1.example.com node1
 EOF
configure ip address:
 cat >> /etc/sysconfig/network-scripts/ifcfg-eth0 << "EOF"
 DEVICE=eth0
 ONBOOT=yes
 IPADDR=10.44.1.45
 PREFIX=24
 GATEWAY=10.44.1.1
 DNS1=4.2.2.1
 DNS2=4.2.2.2
 EOF
apply changes:
 service network restart
edit /etc/kubernetes/config:
 KUBE_MASTER="--master=http://master.example.com:8080"
 KUBE_ETCD_SERVERS="--etcd_servers=http://127.0.0.1:4001"
edit /etc/kubernetes/kubelet:
 # KUBE_ETCD_SERVERS="--api_servers=http://master.example.com:8080"
 KUBELET_ADDRESS="--address=0.0.0.0"
 KUBELET_HOSTNAME="--hostname_override=node1.example.com"
 KUBELET_API_SERVER="--api_servers=http://master.example.com:8080"
 # Add your own!
 KUBELET_ARGS=""
edit /etc/kubernetes/proxy:
 # KUBE_PROXY_ARGS=""
restart services:
 for SERVICES in docker kube-proxy.service kubelet.service; do 
    systemctl restart $SERVICES
    systemctl enable $SERVICES
    systemctl status $SERVICES 
 done
= configure flannel =
configuration file:
 cat >> flannel-config.json << "EOF"
 {
  "Network": "10.20.0.0/16",
  "SubnetLen": 24,
  "Backend": {
    "Type": "vxlan",
    "VNI": 1
  }  
 }
 EOF
* on master

upload flannel configuration to etcd service:
 etcdctl set coreos.com/network/config < flannel-config.json
then check that the upload completed properly:
 etcdctl get coreos.com/network/config
edit /etc/sysconfig/flanneld:
 FLANNEL_ETCD="http://master.example.com:4001"
 FLANNEL_ETCD_KEY="/coreos.com/network"
first on the master, then on the two nodes, start and enable the flanneld service:
 for SERVICES in flanneld; do
 systemctl restart $SERVICES
 systemctl enable $SERVICES
 systemctl status $SERVICES
 done
* on node

edit /etc/sysconfig/flanneld:
 FLANNEL_ETCD="http://master.example.com:4001"
 FLANNEL_ETCD_KEY="/coreos.com/network"
start and enable the flanneld service:
 for SERVICES in flanneld; do
 systemctl restart $SERVICES
 systemctl enable $SERVICES
 systemctl status $SERVICES
 done
reboot master and nodes:
 systemctl reboot
= build docker images =
pull latest centos7 image:
 docker pull centos:latest
* dbforweb ( mariadb container )

download dockerfile:
 mkdir ~/mydbcontainer
 cd ~/mydbcontainer
 curl -O http://vidalinux.com/files/mariadb_cont.tgz
 tar xvf mariadb_cont.tgz
edit dockerfile:
 # Database container with simple data for a Web application
 # Using Centos 7 base image and MariahDB database
 # Version 1
 
 # Pull the rhel image from the local repository
 FROM centos:latest
 USER root
 
 MAINTAINER Maintainer_Name
 
 # Update image
 RUN yum update -y
 
 # Add Mariahdb software
 RUN yum -y install mariadb-server
 
 # Set up Mariahdb database
 ADD gss_db.sql /tmp/gss_db.sql
 RUN /usr/libexec/mariadb-prepare-db-dir
 RUN /usr/bin/mysqld_safe --basedir=/usr & \
    sleep 10s && \
    /usr/bin/mysqladmin -u root password 'redhat' && \
    mysql --user=root --password=redhat < /tmp/gss_db.sql && \
    mysqladmin shutdown --password=redhat
 
 # Expose Mysql port 3306
 EXPOSE 3306 
 
 # Start the service
 CMD ["--basedir=/usr"]
 ENTRYPOINT ["/usr/bin/mysqld_safe"]
build image:
 docker build -t dbforweb .
start the database server container: 
 docker run -d -p 3306:3306 --name=mydbforweb dbforweb
* webwithdb ( httpd container )
download dockerfile:
 mkdir ~/mywebcontainer
 cd ~/mywebcontainer
 curl -O http://vidalinux.com/files/webserver_cont.tgz
 tar xvf webserver_cont.tgz
modify action cgi script and change ip address:
 DB_SERVICE_SERVICE_HOST','10.20.53.1
edit dockerfile:
 # Webserver container with CGI python script
 # Using Centos 7 base image and Apache Web server
 # Version 1
 
 # Pull the rhel image from the local repository
 FROM centos:latest
 USER root
 
 MAINTAINER Maintainer_Name
 
 RUN yum -y install deltarpm yum-utils 
 
 # Update image
 RUN yum update -y
 RUN yum install httpd procps-ng MySQL-python -y
 
 # Add configuration file
 ADD action /var/www/cgi-bin/action
 RUN echo "PassEnv DB_SERVICE_SERVICE_HOST" >> /etc/httpd/conf/httpd.conf
 RUN chown root:apache /var/www/cgi-bin/action
 RUN chmod 755 /var/www/cgi-bin/action
 RUN echo "The Web Server is Running" > /var/www/html/index.html
 EXPOSE 80 
 
 # Start the service
 CMD ["-D", "FOREGROUND"]
 ENTRYPOINT ["/usr/sbin/httpd"]
build image:
 docker build -t webwithdb .
start the server container:
 docker run -d -p 80:80 --name=mywebwithdb webwithdb

= creating services =
download kubernetes service db-service.yaml:
 curl -O http://vidalinux.com/files/kubernetes/db-service.yaml
db-service.yaml:
 apiVersion: v1beta3
 kind: Service
 metadata:
   labels:
     name: db
   name: db-service
   namespace: default
 spec:
   ports:
   - port: 3306
   selector:
     name: db
create kubernetes service and start it:
 kubectl create -f db-service.yaml
download replication controller yaml file that identifies then number of database pods to have running:
 curl -O http://vidalinux.com/files/kubernetes/db-rc.yaml
db-rc.yaml:
 apiVersion: v1beta3
 kind: ReplicationController
 metadata:
   labels:
     name: db-controller
   name: db-controller
   namespace: default
 spec:
   replicas: 2
   selector:
     selectorname: db
   template:
     metadata:
       labels:
         name: db
         selectorname: db
     spec:
       containers:
       - image: dbforweb
         name: db
         ports:
         - containerPort: 3306
create kubernetes service and start it:
 kubectl create -f db-rc.yaml
download kubernetes service webserver-service.yaml:
 curl -O http://vidalinux.com/files/kubernetes/webserver-service.yaml
webserver-service.yaml:
 apiVersion: v1beta3
 kind: Service
 metadata:
   labels:
     name: webserver
   name: webserver-service
   namespace: default
 spec:
   ports:
   - port: 80
   publicIPs:
   - 10.44.1.45
   selector:
     name: webserver
the publicIPs value should align with an IP address associated with an external network interface on the node:
 kubectl create -f webserver-service.yaml
download kubernetes service webserver-rc.yaml:
 curl -O http://vidalinux.com/files/kubernetes/webserver-rc.yaml
webserver-rc.yaml:
 apiVersion: v1beta3
 kind: ReplicationController
 metadata:
   labels:
     name: webserver-controller
   name: webserver-controller
   namespace: default
 spec:
   replicas: 2
   selector:
     selectorname: webserver
   template:
     metadata:
       labels:
         name: webserver
         selectorname: webserver
         uses: db
     spec:
       containers:
       - image: webwithdb
         name: apache-frontend
         ports:
         - containerPort: 80
start the replication controller for the webserver:
 kubectl create -f webserver-rc.yaml
check webserver running the following commands:
 kubectl get pod | grep webwithdb
then:
 curl http://10.20.53.24/index.html
also:
 curl http://10.20.53.24/cgi-bin/action
check the kubernetes cluster:
 kubectl get pods
 kubectl get replicationControllers
 kubectl get services
 kubectl get nodes

= troubleshooting =
check the services: 
* on master

 netstat -tulnp | grep -E "(kube)|(etcd)"

* on nodes:

 netstat -tulnp | grep kube
= referencias =
* https://access.redhat.com/articles/1330533
* https://access.redhat.com/articles/1198103
* https://access.redhat.com/articles/1353773
* https://www.technovelty.org/linux/running-cloud-images-locally.html
* https://github.com/GoogleCloudPlatform/kubernetes/blob/master/docs/getting-started-guides/centos/centos_manual_config.md
* http://cockpit-project.org/

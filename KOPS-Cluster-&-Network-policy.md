Welcome to the k8s wiki!

Create a KOPS Cluster ( prerequisites install kops and kubectl tools )

TO Create NLB service go over below Link
https://www.poeticoding.com/create-a-high-availability-kubernetes-cluster-on-aws-with-kops/
```
kops create cluster --name=casweb.xyz --state=s3://casweb.xyz --zones=us-east-1a,us-east-1b,us-east-1c  --node-count=2 --node-size=t2.micro --master-size=t2.small --master-volume-size 20 --node-volume-size 10 --dns-zone=casweb.xyz --yes
```
```
kops validate cluster
```

![ValidateCluster](https://github.com/caswebxyz/k8s/blob/main/1.jpg)

Using cluster from kubectl context: casweb.xyz

Note: Above Message says process set to casweb.xyz cluster, means all the pods or objects will be created in this cluster.

Install Calico - Network policy
Install Calico
Install the Tigera Calico operator and custom resource definitions.
```kops
kubectl create -f https://docs.projectcalico.org/manifests/tigera-operator.yaml
```
Install Calico by creating the necessary custom resource. For more information on configuration options available in this manifest, see the installation reference.
```
kubectl create -f https://docs.projectcalico.org/manifests/custom-resources.yaml
```
Note: Before creating this manifest, read its contents and make sure its settings are correct for your environment. For example, you may need to change the default IP pool CIDR to match your pod network CIDR.
3.	Confirm that all of the pods are running with the following command.
```
watch kubectl get pods -n calico-system
```
Wait until each pod has the STATUS of Running.

```
kubectl get nodes -o wide
```

## Scenario 1: create 3 namespaces & pods in those names and establish connection b/w all the 3 utils pods.
> 1. Block Traffic from  2 & 3 pods to pod 1.. should be able to ping from pod 1 to pod2 ,3 but cannot establish ping from 2,3 to pod 1
> 2. Block traffic b/w all the 3 pods so that pod to pod communication cannot be established.

## Create 3 Namespaces and its corresponding pods ( utilspod )
## Creating Namespaces 
```
kubectl create ns alpha
kubectl create ns bravo
kubectl create ns charlie
```
![](https://github.com/caswebxyz/k8s/blob/main/2.jpg)

### Create 3 Utils pods for each Namespace

```
kubectl run -n alpha alphautils --image=srinivaskch/utils -l ns=alpha
kubectl run -n bravo bravoutils --image=srinivaskch/utils -l ns=bravo
kubectl run -n charlie charlieutils --image=srinivaskch/utils --labels ns=charlie
```
![](https://github.com/caswebxyz/k8s/blob/main/3.jpg)

![](https://github.com/caswebxyz/k8s/blob/main/1.deploy_ns.yml)
## Test connection b/w pods
## Get pods ip by using command 
```
kubectl get pods -A -o wide
```
![](https://github.com/caswebxyz/k8s/blob/main/4.jpg)

Connect to alphautils  and ping to bravoutils & charlieutils
```kubectl exec -it -n alpha alphautils -- bash```  

Connect to bravoutils and ping to alphautils  & charlieutils
```kubectl exec -it -n bravo bravoutils -- bash ```

Connect to charlieutils and ping to alphautils  & bravoutils 
 ```kubectl exec -it -n charlie charlieutils -- bash  ```

![](https://github.com/caswebxyz/k8s/blob/main/6.jpg)

Above screen shot shows- Able to ping to Alpha from bravo and Charlie

Apply network policy :  to say no pods will be able to reach alphautils ( note above -1 ns=alpha ..... label as ns=alpha)

```yaml
kind: NetworkPolicy
apiVersion: networking.k8s.io/v1
metadata:
  name: alpha-deny-all
  namespace: alpha
spec:
  podSelector:
    matchLabels:
      ns: alpha
  ingress: []
```
![](https://github.com/caswebxyz/k8s/blob/main/8.jpg)

Block Traffic b/w all the pods

#Blocking Traffic Between The Util Pods
```yaml
kind: NetworkPolicy
apiVersion: networking.k8s.io/v1
metadata:
  name: alpha-deny-all
  namespace: alpha
spec:
  podSelector:
    matchLabels:
      ns: alpha
  ingress: []

---
kind: NetworkPolicy
apiVersion: networking.k8s.io/v1
metadata:
  name: bravo-deny-all
  namespace: bravo
spec:
  podSelector:
    matchLabels:
      ns: bravo
  ingress: []

---
kind: NetworkPolicy
apiVersion: networking.k8s.io/v1
metadata:
  name: charlie-deny-all
  namespace: charlie
spec:
  podSelector:
    matchLabels:
      ns: charlie
  ingress: []
```

![](https://github.com/caswebxyz/k8s/blob/main/9.jpg)

Above screenshot clearly says - Traffic is blocked between all the pods. 
![](https://github.com/caswebxyz/k8s/blob/main/13.jpg)

verify all the pods labels by using below command 
```
kubectl get pods --show-labels -A
```
## Scenario 2
### Create 3 deployments and 3 services

```yaml

apiVersion: apps/v1
kind: Deployment
metadata:
  labels:
    app: alphanginx01
  name: alphanginx01
  namespace: alpha
spec:
  replicas: 2
  selector:
    matchLabels:
      app: alphanginx01
  template:
    metadata:
      labels:
        app: alphanginx01
    spec:
      containers:
      - image: nginx:latest
        name: rollingupdate
---
apiVersion: v1
kind: Service
metadata:
  labels:
    app: alphanginx01
  name: alphanginx01
  namespace: alpha
spec:
  ports:
  - port: 8000
    protocol: TCP
    targetPort: 80
  selector:
    app: alphanginx01

---
apiVersion: apps/v1
kind: Deployment
metadata:
  labels:
    app: bravonginx01
  name: bravonginx01
  namespace: bravo
spec:
  replicas: 2
  selector:
    matchLabels:
      app: bravonginx01
  template:
    metadata:
      labels:
        app: bravonginx01
    spec:
      containers:
      - image: nginx:latest
        name: rollingupdate

---
apiVersion: v1
kind: Service
metadata:
  labels:
    app: bravonginx01
  name: bravonginx01
  namespace: bravo
spec:
  ports:
  - port: 8000
    protocol: TCP
    targetPort: 80
  selector:
    app: bravonginx01

---
apiVersion: apps/v1
kind: Deployment
metadata:
  labels:
    app: charlienginx01
  name: charlienginx01
  namespace: charlie
spec:
  replicas: 2
  selector:
    matchLabels:
      app: charlienginx01
  template:
    metadata:
      labels:
        app: charlienginx01
    spec:
      containers:
      - image: nginx:latest
        name: rollingupdate
---
apiVersion: v1
kind: Service
metadata:
  labels:
    app: charlienginx01
  name: charlienginx01
  namespace: charlie
spec:
  ports:
  - port: 8000
    protocol: TCP
    targetPort: 80
  selector:
    app: charlienginx01
```
```
kubectl get svc -A
```
![](https://github.com/caswebxyz/k8s/blob/main/10.jpg)

Connect to alphautils pod and try the below command
```
kubectl exec -it -n alpha alphautils -- bash
```
** Connect to alphanginx01 service and see if you are able to get response

```
curl http://alphanginx01.alpha.svc.cluster.local:8000
```
![](https://github.com/caswebxyz/k8s/blob/main/11.jpg)

try this command from Bravo utils - 
```
kubectl exec -it -n bravo bravoutils -- bash
```
** Connect to charlienginx01 service and see if you are able to get response
```
curl http://charlienginx01.charlie.svc.cluster.local:8000
```

try this command from Charlie utils 
```
kubectl exec -it -n charlie charlieutils -- bash
```
```
curl http://bravonginx01.bravo.svc.cluster.local:8000
```
![](https://github.com/caswebxyz/k8s/blob/main/12.jpg)
Connection will be in place 
#Allow Traffic Only Between UtilsPod and The Deployment.

```yaml
kind: NetworkPolicy
apiVersion: networking.k8s.io/v1
metadata:
  name: allow-utils-pod
  namespace: alpha
spec:
  podSelector:
    matchLabels:
      app: alphanginx01
  ingress:
  - from:
      - podSelector:
          matchLabels:
            ns: alpha

---
kind: NetworkPolicy
apiVersion: networking.k8s.io/v1
metadata:
  name: allow-utils-pod
  namespace: bravo
spec:
  podSelector:
    matchLabels:
      app: bravonginx01
  ingress:
  - from:
      - podSelector:
          matchLabels:
            ns: bravo

---
kind: NetworkPolicy
apiVersion: networking.k8s.io/v1
metadata:
  name: allow-utils-pod
  namespace: charlie
spec:
  podSelector:
    matchLabels:
      app: charlienginx01
  ingress:
  - from:
      - podSelector:
          matchLabels:
            ns: charlie
```

Scenario 3: Create mysql db and connect only from few pods

```
kubectl create ns mysqldb
```

```yaml
apiVersion: v1
kind: Service
metadata:
  name: mysql
spec:
  ports:
  - port: 3306
  selector:
    app: mysql
  clusterIP: None
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: mysql
spec:
  selector:
    matchLabels:
      app: mysql
  strategy:
    type: Recreate
  template:
    metadata:
      labels:
        app: mysql
    spec:
      containers:
      - image: mysql
        name: mysql
        env:
          # Use secret in real usage
        - name: MYSQL_ROOT_PASSWORD
          value: Mis@1234
        ports:
        - containerPort: 3306
          name: mysql
        volumeMounts:
        - name: mysql-persistent-storage
          mountPath: /var/lib/mysql
      volumes:
      - name: mysql-persistent-storage
        emptyDir: {}
```
```
kubectl get svc -n mysqldb
```
```
kubens mysqldb
```
connect to mysql pod
```
kubectl exec -it mysql-6cc8747c88-vxk4b -- bash
```
Connect to mysql database
```
mysql -u root -p
```
Enter password - Should be able to login to database
Next step is to configure database
```
CREATE DATABASE  IF NOT EXISTS `myflixdb` /*!40100 DEFAULT CHARACTER SET latin1 */;
USE `myflixdb`;
-- MySQL dump 10.13  Distrib 5.5.16, for Win32 (x86)
--
-- Host: localhost    Database: myflixdb
-- ------------------------------------------------------
-- Server version	5.5.25a

/*!40101 SET @OLD_CHARACTER_SET_CLIENT=@@CHARACTER_SET_CLIENT */;
/*!40101 SET @OLD_CHARACTER_SET_RESULTS=@@CHARACTER_SET_RESULTS */;
/*!40101 SET @OLD_COLLATION_CONNECTION=@@COLLATION_CONNECTION */;
/*!40101 SET NAMES utf8 */;
/*!40103 SET @OLD_TIME_ZONE=@@TIME_ZONE */;
/*!40103 SET TIME_ZONE='+00:00' */;
/*!40014 SET @OLD_UNIQUE_CHECKS=@@UNIQUE_CHECKS, UNIQUE_CHECKS=0 */;
/*!40014 SET @OLD_FOREIGN_KEY_CHECKS=@@FOREIGN_KEY_CHECKS, FOREIGN_KEY_CHECKS=0 */;
/*!40101 SET @OLD_SQL_MODE=@@SQL_MODE, SQL_MODE='NO_AUTO_VALUE_ON_ZERO' */;
/*!40111 SET @OLD_SQL_NOTES=@@SQL_NOTES, SQL_NOTES=0 */;

--
-- Table structure for table `movies`
--

DROP TABLE IF EXISTS `movies`;
/*!40101 SET @saved_cs_client     = @@character_set_client */;
/*!40101 SET character_set_client = utf8 */;
CREATE TABLE `movies` (
  `movie_id` int(11) NOT NULL AUTO_INCREMENT,
  `title` varchar(300) DEFAULT NULL,
  `director` varchar(150) DEFAULT NULL,
  `year_released` year(4) DEFAULT NULL,
  `category_id` int(11) DEFAULT NULL,
  PRIMARY KEY (`movie_id`),
  KEY `fk_Movies_Categories1` (`category_id`),
  KEY `title_index` (`title`),
  KEY `qw` (`title`),
  CONSTRAINT `fk_Movies_Categories1` FOREIGN KEY (`category_id`) REFERENCES `categories` (`category_id`) ON DELETE NO ACTION ON UPDATE NO ACTION
) ENGINE=InnoDB AUTO_INCREMENT=17 DEFAULT CHARSET=latin1;
/*!40101 SET character_set_client = @saved_cs_client */;

--
-- Dumping data for table `movies`
--

LOCK TABLES `movies` WRITE;
/*!40000 ALTER TABLE `movies` DISABLE KEYS */;
INSERT INTO `movies` VALUES (1,'Pirates of the Caribean 4',' Rob Marshall',2011,1),(2,'Forgetting Sarah Marshal','Nicholas Stoller',2008,2),(3,'X-Men',NULL,2008,NULL),(4,'Code Name Black','Edgar Jimz',2010,NULL),(5,'Daddy\'s Little Girls',NULL,2007,8),(6,'Angels and Demons',NULL,2007,6),(7,'Davinci Code',NULL,2007,6),(9,'Honey mooners','John Schultz',2005,8),(16,'67% Guilty',NULL,2012,NULL);
/*!40000 ALTER TABLE `movies` ENABLE KEYS */;
UNLOCK TABLES;

--
-- Table structure for table `payments`
--

DROP TABLE IF EXISTS `payments`;
/*!40101 SET @saved_cs_client     = @@character_set_client */;
/*!40101 SET character_set_client = utf8 */;
CREATE TABLE `payments` (
  `payment_id` int(11) NOT NULL AUTO_INCREMENT,
  `membership_number` int(11) DEFAULT NULL,
  `payment_date` date DEFAULT NULL,
  `description` varchar(75) DEFAULT NULL,
  `amount_paid` float DEFAULT NULL,
  `external_reference_number` int(11) DEFAULT NULL,
  PRIMARY KEY (`payment_id`),
  KEY `fk_Payments_Members1` (`membership_number`),
  CONSTRAINT `fk_Payments_Members1` FOREIGN KEY (`membership_number`) REFERENCES `members` (`membership_number`) ON DELETE NO ACTION ON UPDATE NO ACTION
) ENGINE=InnoDB AUTO_INCREMENT=4 DEFAULT CHARSET=latin1;
/*!40101 SET character_set_client = @saved_cs_client */;

--
-- Dumping data for table `payments`
--

LOCK TABLES `payments` WRITE;
/*!40000 ALTER TABLE `payments` DISABLE KEYS */;
INSERT INTO `payments` VALUES (1,1,'2012-07-23','Movie rental payment',2500,11),(2,1,'2012-07-25','Movie rental payment',2000,12),(3,3,'2012-07-30','Movie rental payment',6000,NULL);
/*!40000 ALTER TABLE `payments` ENABLE KEYS */;
UNLOCK TABLES;

--
-- Table structure for table `members`
--

DROP TABLE IF EXISTS `members`;
/*!40101 SET @saved_cs_client     = @@character_set_client */;
/*!40101 SET character_set_client = utf8 */;
CREATE TABLE `members` (
  `membership_number` int(11) NOT NULL AUTO_INCREMENT,
  `full_names` varchar(350) NOT NULL,
  `gender` varchar(6) DEFAULT NULL,
  `date_of_birth` date DEFAULT NULL,
  `physical_address` varchar(255) DEFAULT NULL,
  `postal_address` varchar(255) DEFAULT NULL,
  `contact_number` varchar(75) DEFAULT NULL,
  `email` varchar(255) DEFAULT NULL,
  PRIMARY KEY (`membership_number`)
) ENGINE=InnoDB AUTO_INCREMENT=5 DEFAULT CHARSET=latin1;
/*!40101 SET character_set_client = @saved_cs_client */;

--
-- Dumping data for table `members`
--

LOCK TABLES `members` WRITE;
/*!40000 ALTER TABLE `members` DISABLE KEYS */;
INSERT INTO `members` VALUES (1,'Janet Jones','Female','1980-07-21','First Street Plot No 4','Private Bag','0759 253 542','janetjones@yagoo.cm'),(2,'Janet Smith Jones','Female','1980-06-23','Melrose 123',NULL,NULL,'jj@fstreet.com'),(3,'Robert Phil','Male','1989-07-12','3rd Street 34',NULL,'12345','rm@tstreet.com'),(4,'Gloria Williams','Female','1984-02-14','2nd Street 23',NULL,NULL,NULL);
/*!40000 ALTER TABLE `members` ENABLE KEYS */;
UNLOCK TABLES;

--
-- Temporary table structure for view `accounts_v_members`
--

DROP TABLE IF EXISTS `accounts_v_members`;
/*!50001 DROP VIEW IF EXISTS `accounts_v_members`*/;
SET @saved_cs_client     = @@character_set_client;
SET character_set_client = utf8;
/*!50001 CREATE TABLE `accounts_v_members` (
  `membership_number` int(11),
  `full_names` varchar(350),
  `gender` varchar(6)
) ENGINE=MyISAM */;
SET character_set_client = @saved_cs_client;

--
-- Temporary table structure for view `general_v_movie_rentals`
--

DROP TABLE IF EXISTS `general_v_movie_rentals`;
/*!50001 DROP VIEW IF EXISTS `general_v_movie_rentals`*/;
SET @saved_cs_client     = @@character_set_client;
SET character_set_client = utf8;
/*!50001 CREATE TABLE `general_v_movie_rentals` (
  `membership_number` int(11),
  `full_names` varchar(350),
  `title` varchar(300),
  `transaction_date` date,
  `return_date` date
) ENGINE=MyISAM */;
SET character_set_client = @saved_cs_client;

--
-- Table structure for table `categories`
--

DROP TABLE IF EXISTS `categories`;
/*!40101 SET @saved_cs_client     = @@character_set_client */;
/*!40101 SET character_set_client = utf8 */;
CREATE TABLE `categories` (
  `category_id` int(11) NOT NULL AUTO_INCREMENT,
  `category_name` varchar(150) DEFAULT NULL,
  `remarks` varchar(500) DEFAULT NULL,
  PRIMARY KEY (`category_id`)
) ENGINE=InnoDB AUTO_INCREMENT=9 DEFAULT CHARSET=latin1;
/*!40101 SET character_set_client = @saved_cs_client */;

--
-- Dumping data for table `categories`
--

LOCK TABLES `categories` WRITE;
/*!40000 ALTER TABLE `categories` DISABLE KEYS */;
INSERT INTO `categories` VALUES (1,'Comedy','Movies with humour'),(2,'Romantic','Love stories'),(3,'Epic','Story acient movies'),(4,'Horror',NULL),(5,'Science Fiction',NULL),(6,'Thriller',NULL),(7,'Action',NULL),(8,'Romantic Comedy',NULL);
/*!40000 ALTER TABLE `categories` ENABLE KEYS */;
UNLOCK TABLES;

--
-- Table structure for table `movierentals`
--

DROP TABLE IF EXISTS `movierentals`;
/*!40101 SET @saved_cs_client     = @@character_set_client */;
/*!40101 SET character_set_client = utf8 */;
CREATE TABLE `movierentals` (
  `reference_number` int(11) NOT NULL AUTO_INCREMENT,
  `transaction_date` date DEFAULT NULL,
  `return_date` date DEFAULT NULL,
  `membership_number` int(11) DEFAULT NULL,
  `movie_id` int(11) DEFAULT NULL,
  `movie_returned` bit(1) DEFAULT b'0',
  PRIMARY KEY (`reference_number`),
  KEY `fk_MovieRentals_Members1` (`membership_number`),
  KEY `fk_MovieRentals_Movies1` (`movie_id`),
  CONSTRAINT `fk_MovieRentals_Members1` FOREIGN KEY (`membership_number`) REFERENCES `members` (`membership_number`) ON DELETE NO ACTION ON UPDATE NO ACTION,
  CONSTRAINT `fk_MovieRentals_Movies1` FOREIGN KEY (`movie_id`) REFERENCES `movies` (`movie_id`) ON DELETE NO ACTION ON UPDATE NO ACTION
) ENGINE=InnoDB AUTO_INCREMENT=16 DEFAULT CHARSET=latin1;
/*!40101 SET character_set_client = @saved_cs_client */;

--
-- Dumping data for table `movierentals`
--

LOCK TABLES `movierentals` WRITE;
/*!40000 ALTER TABLE `movierentals` DISABLE KEYS */;
INSERT INTO `movierentals` VALUES (11,'2012-06-20',NULL,1,1,'\0'),(12,'2012-06-22','2012-06-25',1,2,'\0'),(13,'2012-06-22','2012-06-25',3,2,'\0'),(14,'2012-06-21','2012-06-24',2,2,'\0'),(15,'2012-06-23',NULL,3,3,'\0');
/*!40000 ALTER TABLE `movierentals` ENABLE KEYS */;
UNLOCK TABLES;

--
-- Final view structure for view `accounts_v_members`
--

/*!50001 DROP TABLE IF EXISTS `accounts_v_members`*/;
/*!50001 DROP VIEW IF EXISTS `accounts_v_members`*/;
/*!50001 SET @saved_cs_client          = @@character_set_client */;
/*!50001 SET @saved_cs_results         = @@character_set_results */;
/*!50001 SET @saved_col_connection     = @@collation_connection */;
/*!50001 SET character_set_client      = utf8 */;
/*!50001 SET character_set_results     = utf8 */;
/*!50001 SET collation_connection      = utf8_general_ci */;
/*!50001 CREATE ALGORITHM=UNDEFINED */
/*!50013 DEFINER=`root`@`localhost` SQL SECURITY DEFINER */
/*!50001 VIEW `accounts_v_members` AS select `members`.`membership_number` AS `membership_number`,`members`.`full_names` AS `full_names`,`members`.`gender` AS `gender` from `members` */;
/*!50001 SET character_set_client      = @saved_cs_client */;
/*!50001 SET character_set_results     = @saved_cs_results */;
/*!50001 SET collation_connection      = @saved_col_connection */;

--
-- Final view structure for view `general_v_movie_rentals`
--

/*!50001 DROP TABLE IF EXISTS `general_v_movie_rentals`*/;
/*!50001 DROP VIEW IF EXISTS `general_v_movie_rentals`*/;
/*!50001 SET @saved_cs_client          = @@character_set_client */;
/*!50001 SET @saved_cs_results         = @@character_set_results */;
/*!50001 SET @saved_col_connection     = @@collation_connection */;
/*!50001 SET character_set_client      = utf8 */;
/*!50001 SET character_set_results     = utf8 */;
/*!50001 SET collation_connection      = utf8_general_ci */;
/*!50001 CREATE ALGORITHM=UNDEFINED */
/*!50013 DEFINER=`root`@`localhost` SQL SECURITY DEFINER */
/*!50001 VIEW `general_v_movie_rentals` AS select `mb`.`membership_number` AS `membership_number`,`mb`.`full_names` AS `full_names`,`mo`.`title` AS `title`,`mr`.`transaction_date` AS `transaction_date`,`mr`.`return_date` AS `return_date` from ((`movierentals` `mr` join `members` `mb` on((`mr`.`membership_number` = `mb`.`membership_number`))) join `movies` `mo` on((`mr`.`movie_id` = `mo`.`movie_id`))) */;
/*!50001 SET character_set_client      = @saved_cs_client */;
/*!50001 SET character_set_results     = @saved_cs_results */;
/*!50001 SET collation_connection      = @saved_col_connection */;
/*!40103 SET TIME_ZONE=@OLD_TIME_ZONE */;

/*!40101 SET SQL_MODE=@OLD_SQL_MODE */;
/*!40014 SET FOREIGN_KEY_CHECKS=@OLD_FOREIGN_KEY_CHECKS */;
/*!40014 SET UNIQUE_CHECKS=@OLD_UNIQUE_CHECKS */;
/*!40101 SET CHARACTER_SET_CLIENT=@OLD_CHARACTER_SET_CLIENT */;
/*!40101 SET CHARACTER_SET_RESULTS=@OLD_CHARACTER_SET_RESULTS */;
/*!40101 SET COLLATION_CONNECTION=@OLD_COLLATION_CONNECTION */;
/*!40111 SET SQL_NOTES=@OLD_SQL_NOTES */;
```
```mysql
show databases;

use myflixdb;
show tables;
```
```sql
INSERT INTO `movies` VALUES (100,'Pirates of the Caribean 40',' Rob Marshall',2022,1);
INSERT INTO `movies` VALUES (101,'Pirates of the Caribean 41',' Rob Marshall',2022,1);
INSERT INTO `movies` VALUES (103,'Pirates of the Caribean 42',' Rob Marshall',2022,1);
INSERT INTO `movies` VALUES (104,'Pirates of the Caribean 43',' Rob Marshall',2022,1);
INSERT INTO `movies` VALUES (105,'Pirates of the Caribean 44',' Rob Marshall',2022,1);

INSERT INTO `movies` VALUES (107,'Fast & Furious 30',' Rob Marshall',2018,7);
INSERT INTO `movies` VALUES (108,'Fast & Furious 31',' Rob Marshall',2019,7);
INSERT INTO `movies` VALUES (109,'Fast & Furious 32',' Rob Marshall',2020,7);
INSERT INTO `movies` VALUES (110,'Fast & Furious 33',' Rob Marshall',2021,7);
INSERT INTO `movies` VALUES (111,'Fast & Furious 34',' Rob Marshall',2022,7);
INSERT INTO `movies` VALUES (112,'Fast & Furious 34',' Rob Marshall',2023,7);
INSERT INTO `movies` VALUES (113,'Fast & Furious 36',' Rob Marshall',2024,7);
commit;
```
![](https://github.com/caswebxyz/k8s/blob/main/14.jpg)

Connect to mysqldb from utils pods
```
kubectl exec -it -n charlie charlieutils -- bash
```

```
telnet mysql.default.svc.cluster.local 3306
```
![](https://github.com/caswebxyz/k8s/blob/main/15.jpg)
Requirement - only from Alpha and Bravo - should be able to connect to database.. Not from Charlie
```
kubectl label ns alpha nsp=alpha
kubectl label ns bravo nsp=bravo
kubectl label ns charlie nsp=charlie
```


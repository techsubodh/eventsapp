@techsubodh ➜ /workspaces/eventsapp (main) $ helm status database-server
NAME: database-server
LAST DEPLOYED: Wed Dec 30 18:56:42 2026
NAMESPACE: default
STATUS: deployed
REVISION: 1
DESCRIPTION: Install complete
RESOURCES:
==> v1/ConfigMap
NAME                      DATA   AGE
database-server-mariadb   1      73s

==> v1/Service
NAME                               TYPE        CLUSTER-IP   EXTERNAL-IP   PORT(S)    AGE
database-server-mariadb-headless   ClusterIP   None         <none>        3306/TCP   73s
database-server-mariadb   ClusterIP   10.98.43.158   <none>   3306/TCP   73s

==> v1/StatefulSet
NAME                      READY   AGE
database-server-mariadb   1/1     73s

==> v1/Pod(related)
NAME                        READY   STATUS    RESTARTS   AGE
database-server-mariadb-0   1/1     Running   0          73s

==> v1/NetworkPolicy
NAME                      POD-SELECTOR                                                                AGE
database-server-mariadb   app.kubernetes.io/instance=database-server,app.kubernetes.io/name=mariadb   73s

==> v1/PodDisruptionBudget
NAME                      MIN AVAILABLE   MAX UNAVAILABLE   ALLOWED DISRUPTIONS   AGE
database-server-mariadb   N/A             1                 1                     73s

==> v1/ServiceAccount
NAME                      AGE
database-server-mariadb   73s

==> v1/Secret
NAME                      TYPE     DATA   AGE
database-server-mariadb   Opaque   1      73s


TEST SUITE: None
NOTES:
CHART NAME: mariadb
CHART VERSION: 28.1.11
APP VERSION: 13.1.2

** Please be patient while the chart is being deployed **

Tip:

  Watch the deployment status using the command: kubectl get pods -w --namespace default -l app.kubernetes.io/instance=database-server

Services:

  echo Primary: database-server-mariadb.default.svc.cluster.local:3306

To get the admin credentials (username "root"), run:

    export MARIADB_ROOT_PASSWORD=$(kubectl get secret --namespace "default" database-server-mariadb -o jsonpath="{.data.mariadb-root-password}" | base64 -d)

To connect to your database, create a client pod:

    kubectl run database-server-mariadb-client --rm --tty -i --restart='Never' --image  registry-1.docker.io/bitnami/mariadb:latest --env MARIADB_ROOT_PASSWORD=$MARIADB_ROOT_PASSWORD --namespace default --command -- bash

To connect to primary service (read/write):

    mysql -h database-server-mariadb.default.svc.cluster.local -uroot -p my_database
WARNING: Rolling tag detected (bitnami/mariadb:latest), please note that it is strongly recommended to avoid using rolling tags in a production environment.
+info https://techdocs.broadcom.com/us/en/vmware-tanzu/bitnami-secure-images/bitnami-secure-images/services/bsi-doc/apps-tutorials-understand-rolling-tags-containers-index.html
WARNING: Rolling tag detected (bitnami/mysqld-exporter:latest), please note that it is strongly recommended to avoid using rolling tags in a production environment.
+info https://techdocs.broadcom.com/us/en/vmware-tanzu/bitnami-secure-images/bitnami-secure-images/services/bsi-doc/apps-tutorials-understand-rolling-tags-containers-index.html
WARNING: Rolling tag detected (bitnami/os-shell:latest), please note that it is strongly recommended to avoid using rolling tags in a production environment.
+info https://techdocs.broadcom.com/us/en/vmware-tanzu/bitnami-secure-images/bitnami-secure-images/services/bsi-doc/apps-tutorials-understand-rolling-tags-containers-index.html

WARNING: There are "resources" sections in the chart not set. Using "resourcesPreset" is not recommended for production. For production installations, please set the following values according to your workload needs:
  - primary.resources
  - secondary.resources
+info https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/
@techsubodh ➜ /workspaces/eventsapp (main) $ 

------------

-------------
@techsubodh ➜ /workspaces/eventsapp (main) $ helm status database-server
NAME: database-server
LAST DEPLOYED: Wed Dec 30 18:56:42 2026
NAMESPACE: default
STATUS: deployed
REVISION: 1
DESCRIPTION: Install complete
RESOURCES:
==> v1/ServiceAccount
NAME                      AGE
database-server-mariadb   5m38s

==> v1/Secret
NAME                      TYPE     DATA   AGE
database-server-mariadb   Opaque   1      5m38s

==> v1/ConfigMap
NAME                      DATA   AGE
database-server-mariadb   1      5m38s

==> v1/Service
NAME                               TYPE        CLUSTER-IP   EXTERNAL-IP   PORT(S)    AGE
database-server-mariadb-headless   ClusterIP   None         <none>        3306/TCP   5m38s
database-server-mariadb   ClusterIP   10.98.43.158   <none>   3306/TCP   5m38s

==> v1/StatefulSet
NAME                      READY   AGE
database-server-mariadb   1/1     5m38s

==> v1/Pod(related)
NAME                        READY   STATUS    RESTARTS   AGE
database-server-mariadb-0   1/1     Running   0          5m38s

==> v1/NetworkPolicy
NAME                      POD-SELECTOR                                                                AGE
database-server-mariadb   app.kubernetes.io/instance=database-server,app.kubernetes.io/name=mariadb   5m38s

==> v1/PodDisruptionBudget
NAME                      MIN AVAILABLE   MAX UNAVAILABLE   ALLOWED DISRUPTIONS   AGE
database-server-mariadb   N/A             1                 1                     5m38s


TEST SUITE: None
NOTES:
CHART NAME: mariadb
CHART VERSION: 28.1.11
APP VERSION: 13.1.2

** Please be patient while the chart is being deployed **

Tip:

  Watch the deployment status using the command: kubectl get pods -w --namespace default -l app.kubernetes.io/instance=database-server

Services:

  echo Primary: database-server-mariadb.default.svc.cluster.local:3306

To get the admin credentials (username "root"), run:

    export MARIADB_ROOT_PASSWORD=$(kubectl get secret --namespace "default" database-server-mariadb -o jsonpath="{.data.mariadb-root-password}" | base64 -d)

To connect to your database, create a client pod:

    kubectl run database-server-mariadb-client --rm --tty -i --restart='Never' --image  registry-1.docker.io/bitnami/mariadb:latest --env MARIADB_ROOT_PASSWORD=$MARIADB_ROOT_PASSWORD --namespace default --command -- bash

To connect to primary service (read/write):

    mysql -h database-server-mariadb.default.svc.cluster.local -uroot -p my_database
WARNING: Rolling tag detected (bitnami/mariadb:latest), please note that it is strongly recommended to avoid using rolling tags in a production environment.
+info https://techdocs.broadcom.com/us/en/vmware-tanzu/bitnami-secure-images/bitnami-secure-images/services/bsi-doc/apps-tutorials-understand-rolling-tags-containers-index.html
WARNING: Rolling tag detected (bitnami/mysqld-exporter:latest), please note that it is strongly recommended to avoid using rolling tags in a production environment.
+info https://techdocs.broadcom.com/us/en/vmware-tanzu/bitnami-secure-images/bitnami-secure-images/services/bsi-doc/apps-tutorials-understand-rolling-tags-containers-index.html
WARNING: Rolling tag detected (bitnami/os-shell:latest), please note that it is strongly recommended to avoid using rolling tags in a production environment.
+info https://techdocs.broadcom.com/us/en/vmware-tanzu/bitnami-secure-images/bitnami-secure-images/services/bsi-doc/apps-tutorials-understand-rolling-tags-containers-index.html

WARNING: There are "resources" sections in the chart not set. Using "resourcesPreset" is not recommended for production. For production installations, please set the following values according to your workload needs:
  - primary.resources
  - secondary.resources
+info https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/


-----
-----

@techsubodh ➜ /workspaces/eventsapp (main) $ helm list
NAME            NAMESPACE       REVISION        UPDATED                                 STATUS          CHART            APP VERSION
database-server default         1               2026-12-30 18:56:42.977642876 +0000 UTC deployed        mariadb-28.1.11  13.1.2     

---------------
---------------

@techsubodh ➜ /workspaces/eventsapp (main) $ helm install tomcat-server oci://registry-1.docker.io/bitnamicharts/tomcat
Pulled: registry-1.docker.io/bitnamicharts/tomcat:13.6.47
Digest: sha256:f5220170e5177a855127b96351d8abb3ead7f5f2dd2c180ba5743c4a4ff3864e
NAME: tomcat-server
LAST DEPLOYED: Wed Dec 30 19:04:25 2026
NAMESPACE: default
STATUS: deployed
REVISION: 1
DESCRIPTION: Install complete
TEST SUITE: None
NOTES:
CHART NAME: tomcat
CHART VERSION: 13.6.47
APP VERSION: 11.0.30

⚠ WARNING: Since August 28th, 2025, only a limited subset of images/charts are available for free.
    Subscribe to Bitnami Secure Images to receive continued support and security updates.
    More info at https://bitnami.com and https://github.com/bitnami/containers/issues/83267

** Please be patient while the chart is being deployed **

1. Get the Tomcat URL by running:

  NOTE: It may take a few minutes for the LoadBalancer IP to be available.
        Watch the status with: 'kubectl get svc --namespace default -w tomcat-server'

  export SERVICE_IP=$(kubectl get svc --namespace default tomcat-server --template "{{ range (index .status.loadBalancer.ingress 0) }}{{ . }}{{ end }}")
  echo "Tomcat URL:            http://$SERVICE_IP/"
  echo "Tomcat Management URL: http://$SERVICE_IP/manager"

2. Login with the following credentials

  echo Username: user
  echo Password: $(kubectl get secret --namespace default tomcat-server -o jsonpath="{.data.tomcat-password}" | base64 -d)
WARNING: Rolling tag detected (bitnami/tomcat:latest), please note that it is strongly recommended to avoid using rolling tags in a production environment.
+info https://techdocs.broadcom.com/us/en/vmware-tanzu/bitnami-secure-images/bitnami-secure-images/services/bsi-doc/apps-tutorials-understand-rolling-tags-containers-index.html
WARNING: Rolling tag detected (bitnami/os-shell:latest), please note that it is strongly recommended to avoid using rolling tags in a production environment.
+info https://techdocs.broadcom.com/us/en/vmware-tanzu/bitnami-secure-images/bitnami-secure-images/services/bsi-doc/apps-tutorials-understand-rolling-tags-containers-index.html

WARNING: There are "resources" sections in the chart not set. Using "resourcesPreset" is not recommended for production. For production installations, please set the following values according to your workload needs:
  - resources
+info https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/
@techsubodh ➜ /workspaces/eventsapp (main) $ 
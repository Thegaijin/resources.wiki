### Commands
#### Create service account
`gcloud iam service-accounts create <account-name> --display-name "<account-description>"`

#### Download service key
`gcloud iam service-accounts keys create <project-name> --iam-account <account-name>@$<project-name>.iam.gserviceaccount.com`

#### Set default cluster
`gcloud config set container/cluster <cluster-name>`

#### Show set configurations
`gcloud config list`

#### List service accounts
`gcloud auth list``

#### Set gcloud account to use
`gcloud config set account <service-account>`

#### Activate service account
`gcloud auth activate-service-account --project=<project-name> --key-file <path to key file>.`

`gcloud auth activate-service-account --key-file <path to key file>.`

#### set cluster context
`gcloud container clusters get-credentials <clustername> --zone <zone> --project <gcp-project-name>`

#### Creating a service account for working with CloudSQL
Under Cloud SQL, give the account the `Cloud SQL Client` role to be able to access SQL instances and under Project, give it the `Project Editor` role.

#### Creating user account to be used to access the Cloud SQL instance
`gcloud sql users create <db-username> cloudsqlproxy~% --instance=[INSTANCE_NAME] --password=<db-username-password>`

#### Creating secrets to allow the GKE application to access the data in the CloudSQL instance
- Create a secret containing a service account which enables authentication to Cloud SQL
`kubectl create secret generic cloudsql-instance-credentials --from-file=credentials.json=[_KEY_FILE_PATH]`

#### Creating a secret needed for DB access with the DB user's details
`kubectl create secret generic cloudsql-db-credentials --from-literal=username=<db-username> --from-literal=password=<db-username-password>`

### Kubernetes objects
#### CloudSQL Deployment 
```
apiVersion: extension/v1beta1
kind: Deployment
metadata: 
  name: cloudsql-proxy
spec:
  replicas: 1
  template:
    metadata:
      labels:
        app: cloudsql-proxy
        unit: mycloudsql
  spec:
    containers:
      name: cloudsql-proxy
      image: gcr.io/cloudsql-docker/gce-proxy:1.13
      command: ["/cloud_sql_proxy",
            "-instances={{ INSTANCE_CONNECTION_NAME }}=tcp:5432",
            "-credential_file=/secrets/cloudsql/credentials.json"]
       volumeMounts:
         - name: cloudsql-instance-credentials
           mountPath: /secrets/cloudsql
           readOnly: true
       volumes:
        - name: cloudsql-instance-credentials
          secret:
            secretName: cloudsql-instance-credentials
        - name: tmp-pod
          emptyDir: {}
```
#### CloudSQL Service
```
apiVersion: v1
kind: service
metadata:
name: cloudsql-service
spec:
  ports:
  - port: 5432
    name: cloudsql
  selector:
    unit: mycloudsql
```

**OR** Using a **Job** with migrations
```
apiVersion: batch/v1
kind: Job
metadata:
  name: "{{ PROJECT_NAME }}-{{ NAMESPACE }}"
  namespace: "{{ NAMESPACE }}"
spec:
  template:
    metadata:
      name: "{{ PROJECT_NAME }}-{{ NAMESPACE }}"
    spec:
      volumes:
        - name: cloudsql-instance-credentials
          secret:
            secretName: cloudsql-instance-credentials
        - name: tmp-pod
          emptyDir: {}
      containers:
        - name: cloudsql-proxy
          image: gcr.io/cloudsql-docker/gce-proxy:1.13
          command: ["sh", "-c"]
          args:
            - |
              /cloud_sql_proxy -instances={{ INSTANCE_CONNECTION_NAME }}=tcp:5432 -credential_file=/secrets/cloudsql/credentials.json -log_debug_stdout=true &
              CHILD_PID=$!
              (while true; do echo "waiting for termination file"; if [[ -f "/tmp/pod/main-terminated" ]]; then kill $CHILD_PID; echo "Killed $CHILD_PID as the main container terminated."; fi; sleep 1; done) &
              wait $CHILD_PID
              if [[ -f "/tmp/pod/main-terminated" ]]; then exit 0; echo "Job completed. Exiting..."; fi
          securityContext:
            runAsUser: 2  # non-root user
            allowPrivilegeEscalation: false
          volumeMounts:
            - name: cloudsql-instance-credentials
              mountPath: /secrets/cloudsql
              readOnly: true
            - name: tmp-pod
              mountPath: /tmp/pod
          volumes:
            - name: cloudsql-instance-credentials
              secret:
                secretName: cloudsql-instance-credentials
            - name: tmp-pod
              emptyDir: {}
        - name: "{{ PROJECT_NAME }}-{{ NAMESPACE }}"
          image: gcr.io/{{ GCP_PROJECT_ID }}/{{ PROJECT_NAME }}:{{ IMG_TAG }}
          command: ["sh", "-c"]
          args:
            - |
              trap "touch /tmp/pod/main-terminated" EXIT
              yarn db:migrate
          volumeMounts:
            - name: tmp-pod
              mountPath: /tmp/pod
          env:
            - name: DATABASE_URL
              value: "{{ DATABASE_URL }}"
            - name: DB_USER
              valueFrom:
                secretKeyRef:
                  name: cloudsql-db-credentials
                  key: username
            - name: DB_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: cloudsql-db-credentials
                  key: password
      restartPolicy: Never
```

#### Deployment
```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api
spec:
  replicas: <number of pods>
  selector:
    matchLabels:
      app: <pod label>
  template:
    metadata:
      labels:
        app: api
    spec:
      containers:
      - image: <image used to create pods>
        name: api
        imagePullPolicy: Always
        command:
          - add
          - commands
          - here
        ports:
          - containerPort: <port application is running on>
        env:
        - name: <variable name>
          value: <variable value>
        - name: DB_USER
            valueFrom:
              secretKeyRef:
                name: cloudsql-db-credentials
                key: username
          - name: DB_PASSWORD
            valueFrom:
              secretKeyRef:
                name: cloudsql-db-credentials
                key: password
        # Given a setup where migrations are run in a side car via cloudsql proxy
        - name: cloudsql-proxy
          image: gcr.io/cloudsql-docker/gce-proxy:1.13
          command: ["/cloud_sql_proxy",
                    "-instances={{ INSTANCE_CONNECTION_NAME }}=tcp:5432",
                    "-credential_file=/secrets/cloudsql/credentials.json"]
          securityContext:
            runAsUser: 2
            allowPrivilegeEscalation: false
          volumeMounts:
            - name: cloudsql-instance-credentials
              mountPath: /secrets/cloudsql
              readOnly: true
      volumes:
        - name: cloudsql-instance-credentials
          secret:
            secretName: cloudsql-instance-credentials 
```

#### Service
```
apiVersion: v1
kind: Service
metadata:
  labels:
    app: <service-label>
  name: <service-name>
spec:
  ports:
  - name: 80-80
    port: <port-service-is-exposed-on-in-cluster>
    protocol: TCP
    targetPort: <port-app-is-running-on>
  selector:
    app: <deployment-label>
  type: ClusterIP
```

### When setting up an Nginx ingress LB, we need to create the Ingress in the cluster
If you're using GKE you need to initialize your user as a cluster-admin with the following command: 

```
kubectl create clusterrolebinding cluster-admin-binding \
  --clusterrole cluster-admin \
  --user $(gcloud config get-value account)
```

This command is required irrespective of the deployment platform

`kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress nginx/master/deploy/static/mandatory.yaml
`
#### Nginx Ingress

```
apiVersion: networking.k8s.io/v1beta1
kind: Ingress
metadata:
  name: ingress
  annotations:
      kubernetes.io/ingress.class: nginx
spec:
  rules:
  - host: <domain to be loadbalanced>
    http:
      paths:
      - backend:
          serviceName: <Name of service managing the deployment>
          servicePort: <Port-service-is-exposed-on>
  - host: <domain to be loadbalanced>
    http:
      paths:
      - backend:
          serviceName: <Name of service managing the deployment>
          servicePort: <Port-service-is-exposed-on>
```
More information on working with the nginx-ingress can be found [here](https://kubernetes.github.io/ingress-nginx/deploy/) 

[Service types](https://gardener.cloud/050-tutorials/content/howto/service-access/)
#### Docker GCR commands
`gcloud auth configure-docker`

`gcloud docker -- push <gcr.io/project-name/<image-name>`

- Using the json key

`docker login -u _json_key -p "$(cat keyfile.json)" https://gcr.io`

#### Context commands
`kubectl config get-contexts`

`kubectl config current-context`

`kubectl config use-context <cluster-name>`

#### Pods commands
`kubectl get pods — namespace=<name-of-namespace>`

`kubectl get pods`

`kubectl describe pod <pod-name>`

`kubectl describe pod <pod-name> -o wide`

`kubectl get deployments`

`kubectl exec -it <pod-name> bash`

#### Service commands
`kubectl get services`

#### Kubernetes commands without yaml files

- Create deployment

`kubectl run <deployment-name> --image=<image-to-use> --port=<app-port>`

- Create Service

`kubectl expose deployment <deployment-name> --type=<type of service(NodePort, LoadBalancer)>`

- Scale Deployment

`kubectl scale --replicas=<no-of-replicas> deployment/<deployment-name>`
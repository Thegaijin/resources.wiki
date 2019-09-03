### Kubernetes objects
#### Deployment

```apiVersion: apps/v1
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
```


#### Nginx Ingress

```apiVersion: networking.k8s.io/v1beta1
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
          servicePort: 80
  - host: <domain to be loadbalanced>
    http:
      paths:
      - backend:
          serviceName: <Name of service managing the deployment>
          servicePort: 80
```

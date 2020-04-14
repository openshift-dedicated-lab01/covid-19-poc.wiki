# Deployments

When in **Administrator** mode, click on **Workloads** > **Deployments**

Make sure that you're in the proper Namespace/Project then click on _Create Deployments_, and the following MANIFEST will be created:

```YAML
apiVersion: apps/v1
kind: Deployment
metadata:
  name: example
  namespace: fl-project
spec:
  selector:
    matchLabels:
      app: hello-openshift
  replicas: 3
  template:
    metadata:
      labels:
        app: hello-openshift
    spec:
      containers:
        - name: hello-openshift
          image: openshift/hello-openshift
          ports:
            - containerPort: 8080
```

Make sure to give an appropriate Deployment and App name.

```YAML
metadata:
  name: example
```
```YAML
    matchLabels:
      app: hello-openshift
```

Edit the Container settings as needed:

```YAML
      containers:
        - name: hello-openshift
          image: openshift/hello-openshift
          ports:
            - containerPort: 8080
```

In our case, we'll set the image to one that is located on the same namespace/project which was previously uploaded. Then we'll give the container a fitting name, and make sure the port settings are good. You may also add ENV variables if necessary. And you can pull info from the Openshift Secrets Vault.

```YAML
      containers:
        - name: covid-19-poc-rest
          image: image-registry.openshift-image-registry.svc:5000/fl-project/covid-19-poc-rest:develop
          ports:
            - containerPort: 8080
          env:
            - name: SPRING_DATASOURCE_INITIALIZE
              value: always
            - name: SPRING_H2_WEB
              value: 'true'
            - name: SPRING_DATASOURCE
              value: mysql
            - name: MYSQL_HOST
              value: mysql-boyce
            - name: MYSQL_USER
              value: user04G
            - name: MYSQL_DBNAME
              value: sampledb
            - name: MYSQL_PASS
              valueFrom:
                secretKeyRef:
                  name: mysql-boyce
                  key: database-password
```
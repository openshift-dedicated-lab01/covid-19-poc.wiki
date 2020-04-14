# Cron Jobs

When in Administrator mode, click on **Workloads** > **Cron Jobs**

Make sure that you're in the proper Namespace/Project then click on _Create Cron Jobs_, and the following MANIFEST will be created:

```YAML
apiVersion: batch/v1beta1
kind: CronJob
metadata:
  name: example
  namespace: fl-project
spec:
  schedule: '@daily'
  jobTemplate:
    spec:
      template:
        spec:
          containers:
            - name: hello
              image: busybox
              args:
                - /bin/sh
                - '-c'
                - date; echo Hello from the Kubernetes cluster
          restartPolicy: OnFailure
```

You can give it an appropriate name, and set the schedule. Note that the schedule can be in _CronTab_ notation.
In our case, we want the **Batch** application to run every hour. So we set it as follows:

```YAML
apiVersion: batch/v1beta1
kind: CronJob
metadata:
  name: covid-19-poc-batch
  namespace: fl-project
spec:
  schedule: '@daily'
  jobTemplate:
    spec:
      template:
        spec:
          containers:
            - name: hello
              image: image-registry.openshift-image-registry.svc:5000/fl-project/covid-19-poc-batch:develop
              ports:
                - containerPort: 8801
                  protocol: TCP
              env:
                - name: COVID_INPUT_URL
                  value: 'https://corona-stats.online/?source=1&format=json'
                - name: COVID_OUTPUT_URL
                  value: >-
                    http://covid-19-poc-rest-fl-project.apps.lq-01.c8k7.p1.openshiftapps.com/stats/update
                - name: SPRING_BATCH_PORT
                  value: '8801'
          restartPolicy: OnFailure
```

Once you're in the **Cron Jobs** page, you can click on **Events**, this will allow you to see the history of all previous executed jobs.
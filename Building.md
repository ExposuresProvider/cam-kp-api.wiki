### Building

The CAM-KP-API project is written in Scala.  The build tool used to execute numerous development tasks is the Scala Build Tool ([SBT](https://www.scala-sbt.org/)).  

## Compiling
```
cam-kp-api$ sbt compile
cam-kp-api$ sbt Test/compile
cam-kp-api$ sbt IntegrationTest/compile
```

## Deploying to a local Docker container
```
cam-kp-api$ sbt docker:stage docker:publishLocal
```

## Testing

```
cam-kp-api$ sbt test
cam-kp-api$ sbt IntegrationTest/test
```

(As of May 17, 2022, there appears to be a problem downloading the [`ryuk`](https://hub.docker.com/r/testcontainers/ryuk) container from Docker. You can download it yourself by running `docker -D pull testcontainers/ryuk:0.3.3` from the command line.)

## Running from a local Docker container
```
cam-kp-api$ docker run -p 8080:8080 -it renciorg/cam-kp-api:0.1
```
Note that the version used in these examples may not reflect the latest build version.

## Deployment to Kubernetes
The following will build a Docker image with the specified version/tag & push it to hub.docker.com.
```
sbt 'set version := "0.1-trapi-1.2"' docker:stage docker:publish
```

The Helm Chart templates are located here: https://github.com/helxplatform/translator-devops/tree/develop/helm/cam-kp-api

To deploy to the 'translator-dev' namespace on the RENCI Sterling Kubernetes cluster:
```
KUBECONFIG=/home/jdr0887/.kube/kubeconfig-sterling-jdr0887-jdr0887 helm upgrade --install --debug -n translator-dev -f /home/jdr0887/cam-kp-api-dev-values.yaml cam-kp-api-dev helm/cam-kp-api/
```

If the cam-kp-api-dev Pod already exists (meaning you already ran the above command) & you want to deploy a new version straight from Docker, just delete the Pod & Kubernetes will grab the configured version from Docker Hub.

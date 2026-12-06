# Example Voting App

A simple distributed application running across multiple Docker containers.

## Getting started

Download [Docker Desktop](https://www.docker.com/products/docker-desktop) for Mac or Windows. [Docker Compose](https://docs.docker.com/compose) will be automatically installed. On Linux, make sure you have the latest version of [Compose](https://docs.docker.com/compose/install/).

This solution uses Python, Node.js, .NET, with Redis for messaging and Postgres for storage.

Run in this directory to build and run the app:

```shell
docker compose up
```

The `vote` app will be running at [http://localhost:8080](http://localhost:8080), and the `results` will be at [http://localhost:8081](http://localhost:8081).

Alternately, if you want to run it on a [Docker Swarm](https://docs.docker.com/engine/swarm/), first make sure you have a swarm. If you don't, run:

```shell
docker swarm init
```

Once you have your swarm, in this directory run:

```shell
docker stack deploy --compose-file docker-stack.yml vote
```

## Run the app in Kubernetes

The folder k8s-specifications contains the YAML specifications of the Voting App's services.

Run the following command to create the deployments and services. Note it will create these resources in your current namespace (`default` if you haven't changed it.)

```shell
kubectl create -f k8s-specifications/
```

The `vote` web app is then available on port 31000 on each host of the cluster, the `result` web app is available on port 31001.

To remove them, run:

```shell
kubectl delete -f k8s-specifications/
```

## Architecture

![Architecture diagram](architecture.excalidraw.png)

* A front-end web app in [Python](/vote) which lets you vote between two options
* A [Redis](https://hub.docker.com/_/redis/) which collects new votes
* A [.NET](/worker/) worker which consumes votes and stores them in…
* A [Postgres](https://hub.docker.com/_/postgres/) database backed by a Docker volume
* A [Node.js](/result) web app which shows the results of the voting in real time

## Notes

The voting application only accepts one vote per client browser. It does not register additional votes if a vote has already been submitted from a client.

This isn't an example of a properly architected perfectly designed distributed app... it's just a simple
example of the various types of pieces and languages you might see (queues, persistent data, etc), and how to
deal with them in Docker at a basic level.



## Docker CI Smoke Test (Part 1)

I added a GitHub Actions workflow to check whether the Vote application can actually run inside its Docker image. The check runs whenever a pull request is opened or updated.

The workflow builds the existing Dockerfile at `vote/Dockerfile` using the `vote/` directory as the build context. It then starts a container from the newly built image and maps container port `80` to host port `18080`.

Since the application may take a few seconds to start, the workflow retries an HTTP GET request to the root endpoint (`/`). The check passes only when it receives HTTP 200 within the retry limit. If the application fails to start or respond correctly, the job fails and captures the container logs before removing the container.

### Commits and tools

- Baseline commit: `63e9150ca17af4ed05880d4245e486481f73fcb4`
- Workflow implementation commit: `e9f7c8bb8643b59c91b158461228a56a454ddab5`
- Commit tested by GitHub Actions: `e2171d9e95e9a47e2380c3f1383efd0a96ac3ff8`
- Runner: `ubuntu-24.04`
- Git: `2.56.1`
- Docker: `28.0.4` (build `b8034c0`)

The workflow can be run again by opening or updating a pull request, or by pushing another commit to the `assessment-ci` branch.

## Engineering considerations

**Correctness:** The check verifies that the newly built Vote image starts and successfully serves HTTP 200 on its root endpoint.

**Troubleshooting:** Startup retries allow the application time to become ready. If the test fails, container logs are captured before the container is removed.

**Safety:** The workflow uses only `contents: read` permissions. It does not require application secrets or deployment credentials, publish Docker images, deploy the application, or modify external infrastructure.

**Reproducibility:** The workflow runs automatically when a pull request is opened, reopened, or updated. The tested commit and relevant tool versions are recorded above.

## Limitation

This check only verifies that the Vote application starts and serves its root page successfully. It does not test submitting votes or the interaction with Redis, the worker, PostgreSQL, and the results application.

**Pull request:** https://github.com/Vidu465/example-voting-app/pull/1
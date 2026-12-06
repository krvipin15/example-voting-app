# Vote image smoke test (PR CI)

A pull-request check for the `vote` app in this fork of
[dockersamples/example-voting-app](https://github.com/dockersamples/example-voting-app).

- Baseline commit: `63e9150ca17af4ed05880d4245e486481f73fcb4`
- Final commit tested (`assessment-ci` branch head): `2f5648f0542ce0a50b75324249eb9694976165d7`
- Workflow: `.github/workflows/vote-smoke-test.yml`
- PR: `https://github.com/krvipin15/example-voting-app/pull/1`

## What the check verifies

On every pull request to `main` (`opened`, `synchronize`, `reopened`) the job, on `ubuntu-24.04`:

1. Builds the existing `./vote/Dockerfile` (context `./vote`, default final image) from the PR's own checkout.
2. Starts a container from that image with container port 80 published on host port 8080.
3. Polls `GET http://localhost:8080/` up to 30 times, 2 seconds apart (about 60 seconds).
4. **Passes only on HTTP 200.** A connection failure, timeout, or any other status keeps retrying and then fails the job.
5. On failure, prints `docker ps -a` and `docker logs` for the container.
6. Always removes the container afterwards.

A green check means the image builds, the process inside it starts, and it serves its root page. A red check means one of those failed. Read the "Wait for HTTP 200" step and the container logs to see which.

Safety: `permissions: contents: read` only, `pull_request` trigger (not `pull_request_target`), no secrets, nothing is pushed or deployed.

## How to rerun

**On GitHub:** open the PR, go to the Checks / Actions tab, and choose "Re-run all jobs". Pushing a new commit to the branch also reruns it.

**Locally** (Docker and curl required):

```bash
docker build -t vote-smoke ./vote
docker run -d --name vote-smoke -p 8080:80 vote-smoke
for i in $(seq 30); do
  code=$(curl -s -o /dev/null -m 5 -w '%{http_code}' http://localhost:8080/ || true)
  echo "attempt $i: HTTP $code"; [ "$code" = 200 ] && break; sleep 2
done
docker logs vote-smoke   # inspect on failure
docker rm -f vote-smoke
```

## Tool versions (from the green run)

- Runner: `ubuntu-24.04`
- Docker: `28.0.4, build b8034c0`
- curl: `8.5.0`

## Result and troubleshooting notes

First run was green. The log shows attempt 1 returned `HTTP 000` (connection refused while gunicorn was still starting) and attempt 2 returned `HTTP 200`. A single immediate request after `docker run` would have failed, which is why the check retries within a bounded timeout. No application or Dockerfile changes were needed.

## Limitation

The check only proves that the vote container starts and serves `/`. It does not start Redis or the other services, and it does not submit a vote. A bug in the backend integration (for example, a broken Redis connection on `POST /`) would still pass.

---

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

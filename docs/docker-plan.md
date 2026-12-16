# Docker Learning Plan

A hands-on course for a frontend developer: **14 lessons, 3–4 weeks**, about 1–1.5 hours a day, 5 days a week.

Each lesson adds a new capability to one project, a **Task Manager** (Angular + Node.js API + PostgreSQL + Nginx). By the end, the whole app starts with a single command.

```
Browser → Frontend (Angular, Nginx) → Backend (Node.js API) → PostgreSQL
```

Design reference: [My task kanban – Task Management Dashboard (VKTR Supply, Dribbble)](https://dribbble.com/shots/24671911-My-task-kanban-Task-Management-Dashboard)

## Learning goals

- Build Docker images for frontend apps.
- Work with containers, networks and volumes.
- Run Frontend + Backend + Database together with Docker Compose.
- Optimize Dockerfiles for production.
- Understand how Docker is used in CI/CD and AWS.

## My progress: 0/14

- [ ] 1. What Docker is and your first container
- [ ] 2. Working with containers
- [ ] 3. Docker images
- [ ] 4. Dockerfile
- [ ] 5. Volumes and bind mounts
- [ ] 6. Docker networking
- [ ] 7. Docker Compose
- [ ] 8. Docker for Angular / React
- [ ] 9. Multi-stage builds and production
- [ ] 10. Environment variables and configuration
- [ ] 11. Debugging
- [ ] 12. Security and best practices
- [ ] 13. Docker Hub and publishing images
- [ ] 14. CI/CD and AWS

---

## Stage 1. Docker basics (lessons 1–4)

### Lesson 1. What Docker is and why you need it

**Theory:** what problem Docker solves; containerization; containers vs virtual machines; Docker Engine; images and containers; how a frontend developer uses Docker day to day.

**Practice:**
1. Install Docker Desktop and check that it works.
2. Run the `hello-world` test container.
3. Run Nginx in the background with a published port and open it in the browser.

**Result:** you understand what an image, a container and Docker Engine are, and you've run your first container.

**Materials:** [What is a container?](https://docs.docker.com/get-started/docker-concepts/the-basics/what-is-a-container/) · [Docker overview](https://docs.docker.com/get-started/docker-overview/) · [Get Docker](https://docs.docker.com/get-started/get-docker/)

### Lesson 2. Working with containers

**Theory:** container lifecycle; start, stop, restart, remove; detached and interactive modes; port mapping; environment variables; logs.

**Practice:**
1. Run two Nginx containers at the same time on different ports (8080 and 8081).
2. Get a shell inside each one and find the HTML file Nginx serves.
3. Change it so the containers show "Hello from container 1" and "Hello from container 2".
4. Check in the browser, look at the logs, then stop and remove both containers.

**Result:** you can manage containers and understand how ports work.

**Materials:** [Publishing ports](https://docs.docker.com/get-started/docker-concepts/running-containers/publishing-ports/) · [Overriding container defaults](https://docs.docker.com/get-started/docker-concepts/running-containers/overriding-container-defaults/)

### Lesson 3. Docker images

**Theory:** what an image is; Docker Hub; layers; tags and versions; images vs containers.

**Practice:**
1. Find the official Node.js and Nginx images on Docker Hub.
2. Pull Node.js 22 and look at its size and layer history.
3. Run an interactive Node.js container and check the node and npm versions.
4. Compare `node:22` and `node:22-alpine`: size, contents, when to use each.

**Result:** you understand where images come from, how they're stored and how they differ.

**Materials:** [What is an image?](https://docs.docker.com/get-started/docker-concepts/the-basics/what-is-an-image/) · [Understanding image layers](https://docs.docker.com/get-started/docker-concepts/building-images/understanding-image-layers/)

### Lesson 4. Your own image: Dockerfile ⭐

**Theory:** what a Dockerfile is; the FROM, WORKDIR, COPY, RUN, CMD and EXPOSE instructions; build context; `.dockerignore`; RUN vs CMD.

**Practice:**
1. Create a minimal Node.js HTTP server that replies "Hello from Docker!" on port 3000.
2. Write a Dockerfile for it based on `node:22-alpine`.
3. Build the image, run a container, check it in the browser.
4. Change the response text, rebuild, and see which layers Docker took from cache.
5. Add a `.dockerignore` (at least `node_modules`).

**Result:** you've built a Docker image for a Node.js app on your own.

**Materials:** [Writing a Dockerfile](https://docs.docker.com/get-started/docker-concepts/building-images/writing-a-dockerfile/) · [Using the build cache](https://docs.docker.com/get-started/docker-concepts/building-images/using-the-build-cache/)

## Stage 2. Data and networking (lessons 5–7)

### Lesson 5. Volumes and bind mounts

**Theory:** why container data disappears; volumes; bind mounts; the difference between them; where Docker stores data.

**Practice:**
1. Run PostgreSQL 17 without a volume, create a table and insert a few rows.
2. Remove the container, recreate it and confirm the data is gone.
3. Repeat with a named volume: remove and recreate the container, the data should survive.

**Result:** you understand how to keep data independent of the container lifecycle.

**Materials:** [Persisting container data](https://docs.docker.com/get-started/docker-concepts/running-containers/persisting-container-data/) · [Sharing local files](https://docs.docker.com/get-started/docker-concepts/running-containers/sharing-local-files/) · [Volumes](https://docs.docker.com/engine/storage/volumes/)

### Lesson 6. Docker networking

**Theory:** how containers talk to each other; bridge networks; DNS inside a Docker network; why `localhost` inside a container isn't your computer.

**Practice:**
1. Create your own network called `app-network`.
2. Run PostgreSQL in it with the name `database`.
3. Run a Node.js container on the same network and connect to the database using the hostname `database`.
4. Confirm the connection works and explain why it wouldn't without a shared network.

**Result:** you understand how a backend reaches a database in another container.

**Materials:** [Networking overview](https://docs.docker.com/engine/network/) · [Multi-container applications](https://docs.docker.com/get-started/docker-concepts/running-containers/multi-container-applications/)

### Lesson 7. Docker Compose ⭐

**Theory:** what Compose and `compose.yaml` are; services; dependencies between services; environment variables; starting and stopping everything with one command.

**Practice:**
1. Describe two services in `compose.yaml`: `backend` (Node.js) and `database` (PostgreSQL with a named volume).
2. Write a backend that connects to PostgreSQL.
3. Bring everything up with one command, check the Backend → Database connection, read the logs.
4. Stop the project and confirm the data volume survived.

**Result:** you can bring up a multi-service system with one command.

**Materials:** [What is Docker Compose?](https://docs.docker.com/get-started/docker-concepts/the-basics/what-is-docker-compose/) · [Compose quickstart](https://docs.docker.com/compose/gettingstarted/)

## Stage 3. Docker for frontend developers (lessons 8–10)

### Lesson 8. Angular in Docker (development)

**Theory:** how to containerize Angular; Node.js inside a container; dev mode; bind mounts for live reload; why you don't install Node.js directly on a server.

**Practice:**
1. Create the Task Manager Angular app in `frontend/`.
2. Write a dev Dockerfile that runs the dev server on port 4200 (mind the `0.0.0.0` host).
3. Run it with a bind mount for the code, while keeping `node_modules` from the image.
4. Change a component and confirm the browser reloads on its own.

**Result:** Angular runs in Docker in dev mode with live reload.

**Materials:** [Angular language-specific guide](https://docs.docker.com/guides/angular/)

### Lesson 9. Multi-stage builds and production ⭐

**Theory:** why a dev image isn't for production; multi-stage builds; how Nginx works; serving an Angular build with Nginx; why the production image doesn't need Node.js.

**Practice:**
1. Write a production Dockerfile with two stages: build on Node.js → static files in Nginx.
2. Find the correct build output path for your project.
3. Build, run, check in the browser.
4. Compare the dev and prod image sizes; confirm Node.js isn't in the final image.

**Result:** you can build an optimized production image for Angular.

**Materials:** [Multi-stage builds](https://docs.docker.com/get-started/docker-concepts/building-images/multi-stage-builds/) · [Multi-stage builds (manual)](https://docs.docker.com/build/building/multi-stage/)

### Lesson 10. Environment variables and configuration

**Theory:** environment variables; ENV vs ARG; `.env` files; how to store secrets; why passwords must never go into a Dockerfile.

**Practice:**
1. Make the backend read its port and database URL from environment variables.
2. Pass them through Compose and move the values into `.env`.
3. Change the port via `.env`, restart and verify.
4. Add `.env` to `.gitignore` and commit an `.env.example` instead.

**Result:** you can configure the app for different environments without changing code.

**Materials:** [Environment variables in Compose](https://docs.docker.com/compose/how-tos/environment-variables/)

## Stage 4. Production and real-world scenarios (lessons 11–14)

### Lesson 11. Debugging

**Theory:** how to diagnose problems; logs; container state; healthchecks; checking network connections; what to do when a container keeps restarting.

**Practice:** break the Task Manager on purpose and find the cause of each failure using only logs, `inspect` and the container list:
1. Wrong PostgreSQL password.
2. Database stopped while the backend is running.
3. Wrong port.
4. Backend can't resolve the database hostname.

Then add a healthcheck to the database and make the backend wait for a healthy database.

**Result:** you can diagnose Docker problems on your own.

**Materials:** [Control startup order in Compose](https://docs.docker.com/compose/how-tos/startup-order/)

### Lesson 12. Security and best practices

**Theory:** why not to run as root; the USER instruction; `.dockerignore`; why secrets must not be stored in an image; vulnerability scanning; pinned versions instead of `latest`.

**Practice:**
1. Switch the backend image to run as a non-root user.
2. Add a `.dockerignore` and make sure `.env` doesn't end up in the image.
3. Scan the image with Docker Scout and go through its recommendations.

**Result:** you can build safer images.

**Materials:** [Building best practices](https://docs.docker.com/build/building/best-practices/) · [Docker Scout](https://docs.docker.com/scout/)

### Lesson 13. Docker Hub and publishing images

**Theory:** what a registry is; Docker Hub; tags; pushing images; how another developer runs your app.

**Practice:**
1. Create a free Docker Hub account and log in.
2. Tag your production image with a version and push it.
3. Delete the local image, pull it back from Docker Hub and run it.

**Result:** you can share images with others.

**Materials:** [What is a registry?](https://docs.docker.com/get-started/docker-concepts/the-basics/what-is-a-registry/) · [Build, tag, and publish an image](https://docs.docker.com/get-started/docker-concepts/building-images/build-tag-and-publish-an-image/)

### Lesson 14. CI/CD and AWS

**Theory:** what happens after `git push`; building images in GitHub Actions; automated tests; publishing to a registry; AWS ECR; how Docker is used in ECS.

**Practice:**
1. Create a GitHub Actions workflow: push → tests → build image → publish to Docker Hub.
2. Add build caching and tags based on version / commit hash.
3. Optional: replace Docker Hub with AWS ECR.

**Result:** you understand the full path from code to a deployable image.

**Materials:** [GitHub Actions with Docker](https://docs.docker.com/build/ci/github-actions/) · [Amazon ECR](https://docs.aws.amazon.com/AmazonECR/latest/userguide/what-is-ecr.html)

---

## Final project: Task Manager in Docker

Target repository layout:

```
task-manager/
├── frontend/        # Angular + Dockerfile
├── backend/         # Node.js API + Dockerfile
├── nginx/           # default.conf
├── compose.yaml
├── .env.example
├── .dockerignore
└── README.md
```

Requirements:

- [ ] The Angular frontend runs in its own container.
- [ ] The Node.js backend runs in its own container.
- [ ] PostgreSQL runs in its own container.
- [ ] Nginx serves the frontend and proxies API requests.
- [ ] PostgreSQL data survives restarts.
- [ ] All services start with `docker compose up`.
- [ ] There are separate development and production configurations.
- [ ] Images are optimized with multi-stage builds.
- [ ] Images are published to Docker Hub.
- [ ] GitHub Actions builds the images and runs the tests automatically.

## Free courses to support the plan

1. **[Docker Get Started](https://docs.docker.com/get-started/)** — the official path from your first container to Compose. The main resource.
2. **[Docker 101 Tutorial](https://www.docker.com/101-tutorial/)** — a short interactive course to reinforce the basics.
3. **[Play with Docker](https://labs.play-with-docker.com/)** — Docker in the browser, for experimenting without installing anything.

## How to work through the lessons

- 20–30 min theory → 30–40 min practice → 10–15 min experiments (break it, fix it, verify).
- After each lesson, the repository should contain a result and short notes.
- Don't move on until you can explain the topic in your own words.

## Recommendations

- **Type commands by hand, don't copy them.** After a week, `docker ps`, `logs` and `exec` will be muscle memory.
- **Break things on purpose.** The best understanding comes from seeing an error and finding the cause yourself.
- **Watch your image sizes.** After each lesson, check `docker images` and `docker system df`; clean up from time to time with `docker system prune`.
- **Always pin image versions** (`node:22-alpine`, `postgres:17`) instead of `latest`, starting from the first lessons.
- **Order in a Dockerfile matters for caching:** rarely changing things (dependencies) first, then the code.
- **Kubernetes can wait.** Get confident with Docker, Dockerfiles, Compose, volumes and networking first. That's already enough for a frontend developer's day-to-day work.

# Docker answer bank

Answers for the Docker questions in [Docker_Kubernetes_Scenario_Bank.md](./Docker_Kubernetes_Scenario_Bank.md).

Questions **1–176** are the distinct Docker situations. Questions **1286–1405** and **1486–1525** repeat those situations on named services and wrong first fixes. The Kubernetes half of the bank, including the Compose-to-Kubernetes translations (1540–1579), is in [Kubernetes_Answer_Bank.md](./Kubernetes_Answer_Bank.md).

Each answer is the same loop: cause, change, guard, and the move that makes it worse.

Worked walkthroughs of the main shapes: [Core_Scenarios_Worked.md](./Core_Scenarios_Worked.md).

## 1

**Question.** You own a Go API. The Dockerfile is FROM golang:1.22, then go build and CMD in that same stage. In CI, the image is 1.2 GB and every node pull blows the rollout deadline. Which stages do you split, what is the final base, and which files must not survive into it?

**Cause.** Compile and run share the golang:1.22 stage, so the compiler, module cache, and source ship in the runtime image. Nodes pull about 1.2 GB and the rollout exceeds progressDeadlineSeconds.

**Change.** Use a build stage and a final stage. Final base is gcr.io/distroless/static-debian12:nonroot or scratch for a static binary. COPY --from the binary only. Leave go, the module cache, and the source in the build stage. Deploy that image by digest.

**Guard.** CI fails the build if the runtime image still contains the compiler, and the Deployment records the digest.

**Do not.** Delete pods to unstick a pull. The controller pulls the same fat image again.

## 2

**Question.** You own a Node service. The Dockerfile is npm install and npm run build happen after COPY . .. In CI, changing one source file rebuilds node_modules from scratch. What copy order and which BuildKit cache mount stop that?

**Cause.** COPY . . sits above npm install, so any source edit invalidates the dependency layer.

**Change.** COPY package.json and the lockfile first, RUN npm ci, then COPY the rest. Add a BuildKit cache mount: RUN --mount=type=cache,target=/root/.npm npm ci. First line of the Dockerfile: # syntax=docker/dockerfile:1.

**Guard.** A one-line source change does not re-download packages. docker build --progress=plain shows the npm layer as CACHED.

**Do not.** COPY the whole tree and then install.

## 3

**Question.** You own a Java service. The Dockerfile is a JDK image is the runtime, and the fat jar is 80 MB of a 700 MB image. In CI, startup is slow and CVE count is dominated by the JDK. What do you copy into a JRE or distroless base, and what breaks if the app needs a shell for the probe?

**Cause.** The runtime image is a JDK. The 80 MB jar does not need javac, and the JDK dominates both startup and the CVE list.

**Change.** Build the jar in a JDK stage. COPY only the jar into a JRE image (eclipse-temurin:21-jre) or a distroless java base. A shell probe breaks on distroless because there is no shell and often no curl. Use an in-process HTTP probe, or a debug stage that is not the prod target.

**Guard.** The published image has no javac. The probe command exists in that image.

**Do not.** apt-get install curl in the runtime stage to make a probe work.

## 4

**Question.** You own a Python API. The Dockerfile is pip install is not pinned and the build is not locked. In CI, two builds a day apart produce different site-packages. What file do you commit, and which instruction must run before COPY of the rest of the tree?

**Cause.** pip install without a lockfile resolves versions at build time, so two builds from the same commit differ.

**Change.** Commit a lockfile (requirements.txt pinned, or uv.lock / poetry.lock). COPY that file and RUN pip install --require-hashes -r requirements.txt (or the lockfile's install command) before COPY of the rest of the tree.

**Guard.** Two builds of the same commit produce the same site-packages digest.

**Do not.** pip install with floating ranges inside the image build.

## 5

**Question.** You own a Rust worker. The Dockerfile is the build uses the default dynamic glibc link. In CI, the binary will not start on distroless/static. Which linker flags make it static, and how do you confirm with ldd before you switch the final FROM?

**Cause.** The default Rust link is dynamic glibc. distroless/static has no dynamic loader, so the binary will not start.

**Change.** Build with a musl target or RUSTFLAGS='-C target-feature=+crt-static'. Before switching the final FROM, run ldd on the binary. You want 'not a dynamic executable'. Then COPY only that binary into the static base.

**Guard.** The CI check fails if ldd still reports libgcc or libc.

**Do not.** Switch the final FROM to scratch and discover the missing loader in production.

## 6

**Question.** You own a frontend. The Dockerfile is the build stage emits /dist but the runtime stage copies the whole repo. In CI, nginx is serving .git and source maps you did not mean to ship. What do you COPY --from, and what belongs in .dockerignore?

**Cause.** The runtime stage copies the repo, so nginx serves .git, source, and source maps.

**Change.** COPY --from=build /dist /usr/share/nginx/html and nothing else. Put .git, tests, maps you do not intend to ship, and local env files in .dockerignore.

**Guard.** A listing of the image filesystem shows only the built assets and the nginx config.

**Do not.** COPY . . into the runtime stage and then delete files in a later layer. The earlier layer still has them.

## 7

**Question.** You own a monorepo. The Dockerfile is one Dockerfile at the repo root sends the entire git history as context. In CI, builds take four minutes before the first instruction. What do you put in .dockerignore, and when would you rather set a smaller context path?

**Cause.** The context is the whole repo, including .git, so the daemon receives history before the first instruction runs.

**Change.** Ignore .git, build outputs, and dependency trees in .dockerignore. When the Dockerfile only needs one package of a monorepo, set the build context to that directory (or a scratch context that CI assembles) instead of the repo root.

**Guard.** The build log shows a context of megabytes, not gigabytes, and .git is absent.

**Do not.** Assume -f path/Dockerfile changes the context. It does not. The context is the path argument, which defaults to the current directory.

## 8

**Question.** You own a private module. The Dockerfile is go mod download needs a token. In CI, someone baked the token into an ENV and it shows up in docker history. How do you pass it as a BuildKit secret so it is not in a layer?

**Cause.** ENV and RUN that echo a token write it into a layer. docker history and the registry can recover it.

**Change.** Pass the token as a BuildKit secret: RUN --mount=type=secret,id=token go mod download, and invoke the build with --secret id=token,env=GITHUB_TOKEN. Do not assign it to ENV or ARG that becomes ENV.

**Guard.** docker history on the published image does not contain the token. Rotate the token that was already baked.

**Do not.** Delete the token in a later RUN. The earlier layer still holds it.

## 9

**Question.** You own a apt-based image. The Dockerfile is apt-get update and apt-get install are separate RUN lines. In CI, the install layer hits a stale index and fails halfway through CI. Why must they be one RUN, and what else do you delete in that same layer?

**Cause.** apt-get update and apt-get install in separate RUN lines can cache a stale index, and the index layer is never deleted.

**Change.** One RUN: apt-get update && apt-get install -y --no-install-recommends PKG && rm -rf /var/lib/apt/lists/*. Pin package versions in that same instruction.

**Guard.** The image has no /var/lib/apt/lists and the install is reproducible.

**Do not.** Leave the lists in the image, or split update and install so a cached index is reused forever.

## 10

**Question.** You own a healthcheck. The Dockerfile is the image HEALTHCHECK curls localhost but curl is not installed. In CI, the container is always unhealthy and Compose never starts dependents. What binary do you actually have, or which instruction should you drop because Kubernetes probes replace it?

**Cause.** The image HEALTHCHECK calls curl, which is not installed, so the container is always unhealthy. Compose with condition service_healthy never starts dependents.

**Change.** Probe with a binary that is in the image (wget on busybox, or the app's own health command). On Kubernetes, drop the image HEALTHCHECK and use a startup/readiness/liveness probe. Kubernetes does not use the Dockerfile HEALTHCHECK to gate a Service.

**Guard.** docker inspect .State.Health is healthy on a running container, using a command that exists.

**Do not.** Install curl in the production image only to satisfy HEALTHCHECK.

## 11

**Question.** You own a USER. The Dockerfile is the process runs as root because USER was never set. In CI, a writable-layer escape in a library becomes a root process on the node. Where do you add the user, and which files must be chowned in the same layer that creates them?

**Cause.** There is no USER, so PID 1 is root. A library bug that can write and exec becomes root in the container, and root-owned files on a bind mount are root on the host when user namespaces are off.

**Change.** Create the user in the same layer that needs ownership: RUN useradd --uid 65532 --create-home app && chown -R app:app /app, then USER app. COPY --chown=app:app for files copied later. Match Kubernetes runAsUser to that uid.

**Guard.** docker inspect .Config.User is the non-root user, and the process can read its config.

**Do not.** chown in a later layer and assume the runtime user sees it when the files were copied as root into a path the user cannot traverse. Put chown in the layer that creates the files.

## 12

**Question.** You own a ENTRYPOINT. The Dockerfile is ENTRYPOINT is the shell form. In CI, SIGTERM never reaches the app and Kubernetes waits the full terminationGracePeriodSeconds. What is the exec form, and what does PID 1 have to do with zombie reaping?

**Cause.** Shell-form ENTRYPOINT (ENTRYPOINT myapp) runs /bin/sh -c. sh is PID 1, does not forward SIGTERM to the child, and does not reap zombies.

**Change.** Exec form: ENTRYPOINT ["/api"]. If you need a script, the script must exec the app so the app becomes PID 1. Kubernetes then delivers SIGTERM to the process, which should drain and exit before terminationGracePeriodSeconds.

**Guard.** A test sends SIGTERM and the container exits before the grace period, without a leftover zombie.

**Do not.** Use the shell form because it expands variables. Expand those at build time, or exec from a one-line wrapper.

## 13

**Question.** You own a CMD override. The Dockerfile is CMD ["node", "server.js"] and someone runs docker run IMAGE bash. In CI, bash replaces the whole command and the server never starts. When do you want ENTRYPOINT for the binary and CMD for default args instead?

**Cause.** docker run IMAGE bash replaces CMD. If CMD is the only instruction, bash becomes the command and the server never starts. That is how you get a shell. It is the wrong shape when the binary must always run.

**Change.** ENTRYPOINT ["node", "server.js"] for the binary that must always run, and CMD ["--port", "8080"] for default args that docker run can replace. Then docker run IMAGE bash still replaces everything only if you also pass --entrypoint.

**Guard.** The image always starts the server unless someone sets --entrypoint.

**Do not.** Put the server only in CMD if operators must not be able to skip it by passing another command.

## 14

**Question.** You own a latest tag. The Dockerfile is CI tags every build :latest and also deploys :latest. In CI, a rollback pulls whatever was pushed last, not the previous release. What immutable reference do you deploy, and what is latest allowed to mean?

**Cause.** The Deployment pulls :latest. A rollback pulls whatever the tag points at now, which may be the bad build you just pushed.

**Change.** Deploy image@sha256:<digest> recorded at the CI push that passed tests. latest may move for a local convenience tag. It is not a release name.

**Guard.** The pod status imageID is the digest from the release, and rollout undo returns to the previous digest.

**Do not.** Redeploy :latest and call it a rollback.

## 15

**Question.** You own a cache bust. The Dockerfile is a RUN apt-get sits above COPY of a file that changes hourly. In CI, the apt layer reruns every build even though packages did not change. What order keeps the expensive layer cached?

**Cause.** A rarely changing apt-get sits after a COPY of a file that changes hourly, so the expensive layer reruns every build.

**Change.** Put apt-get (and other slow, stable RUNs) above the COPY of frequently changing files. Copy lockfiles, install dependencies, then copy source.

**Guard.** Source-only commits show the apt layer CACHED.

**Do not.** COPY the changing file first 'so the build is correct'. Correctness does not require busting the apt cache.

## 16

**Question.** You own a multi-arch. The Dockerfile is the image was built on an Apple Silicon laptop and pushed. In CI, the server is amd64 and the container exits exec format error. How do you build and push a manifest list for amd64 and arm64?

**Cause.** The image was built for the laptop's architecture (arm64). amd64 nodes fail with exec format error.

**Change.** docker buildx build --platform linux/amd64,linux/arm64 --push -t REG/app:TAG . That pushes a manifest list. Inspect it with docker buildx imagetools inspect before the rollout.

**Guard.** The index lists both platforms, and a test pull on amd64 runs.

**Do not.** Push the single-arch local image and assume the registry rewrites it.

## 17

**Question.** You own a scratch. The Dockerfile is the final stage is FROM scratch and the app needs CA certificates and /etc/passwd. In CI, TLS calls fail and the non-root user does not exist. What do you copy from the build stage besides the binary?

**Cause.** scratch has no CA bundle and no /etc/passwd. TLS fails, and USER has no name or uid to switch to.

**Change.** From the build stage, COPY the binary, COPY /etc/ssl/certs/ca-certificates.crt, and COPY a minimal /etc/passwd that contains the non-root uid. Build that passwd in the build stage if the final stage has no shell.

**Guard.** A TLS call from the scratch image succeeds, and the process is not uid 0.

**Do not.** FROM scratch and COPY only the binary when the process opens HTTPS or drops privileges.

## 18

**Question.** You own a npm ci. The Dockerfile is the Dockerfile runs npm install in production. In CI, devDependencies ship and the lockfile is ignored. Which command honors the lockfile, and which env var drops devDependencies?

**Cause.** npm install does not require the lockfile to match, and with the default NODE_ENV it installs devDependencies.

**Change.** RUN npm ci. Set NODE_ENV=production for that install (or npm ci --omit=dev) so devDependencies are not installed. Commit package-lock.json and COPY it before the install.

**Guard.** The image has no devDependencies, and a lockfile drift fails the build.

**Do not.** npm install in the production stage.

## 19

**Question.** You own a layer secret. The Dockerfile is a RUN echoes an API key into a file, then a later RUN deletes it. In CI, the key is still recoverable from the earlier layer. Why does deleting in a later layer not remove the secret, and what is the right mechanism?

**Cause.** Images are layered. A later RUN that deletes a file does not rewrite the layer that added it. docker history and a pull of the earlier layer still have the key.

**Change.** Do not write the key into a layer. Mount it with RUN --mount=type=secret. Rotate the key that already leaked, including in any registry that still has the old layers.

**Guard.** A scan of the image history finds no secret. The leaked key is revoked.

**Do not.** Squash the image and leave the old digest in the registry.

## 20

**Question.** You own a build context. The Dockerfile is docker build is run from $HOME. In CI, the context upload is 20 GB and the daemon times out. What directory should be the context, and how does COMPOSE_FILE or -f not fix the context by itself?

**Cause.** docker build from $HOME uploads the home directory as context. The daemon times out on a 20 GB upload before the Dockerfile runs.

**Change.** The context is the directory that contains the Dockerfile and the files it COPYs, usually the service directory. COMPOSE_FILE and docker build -f pick the Dockerfile. They do not change the context. Pass the context path explicitly: docker build -f svc/Dockerfile svc.

**Guard.** The first build log line shows a small context.

**Do not.** Run the build from $HOME because that is where the terminal opened.

## 21

**Question.** A reviewer flags this Dockerfile pattern: COPY package.json package-lock.json before COPY . . Why is that a problem (the lockfile layer stays cached when only application source changes)? What do you change, in which instruction?

**Cause.** This is not a problem. Copying the lockfile before COPY . . is what keeps the dependency layer cached when only application source changes.

**Change.** Keep that order. Do not invert it. The instruction to protect is the COPY of package.json and the lockfile, followed by the install RUN, followed by COPY . .

**Guard.** A source-only edit leaves the install layer CACHED.

**Do not.** Treat the review comment as a defect and merge the install back under COPY . .

## 22

**Question.** A reviewer flags this Dockerfile pattern: COPY . . before RUN pip install -r requirements.txt. Why is that a problem (every source edit invalidates the dependency layer)? What do you change, in which instruction?

**Cause.** COPY . . before pip install invalidates the dependency layer on every source edit.

**Change.** COPY requirements.txt (or the lockfile) first, RUN pip install -r requirements.txt, then COPY the application tree.

**Guard.** Editing a .py file does not rerun pip.

**Do not.** Copy the whole tree first so 'the install can see the app'. The install only needs the requirements file.

## 23

**Question.** A reviewer flags this Dockerfile pattern: RUN apt-get update in one stage and apt-get install in a later stage. Why is that a problem (the install uses a stale package index)? What do you change, in which instruction?

**Cause.** The package index from apt-get update is not available, or is stale, when a later stage runs apt-get install. Indexes are not a contract across stages.

**Change.** In the stage that installs, one RUN does update and install together, then deletes /var/lib/apt/lists.

**Guard.** That stage does not depend on another stage's apt lists.

**Do not.** Update in a base stage and install in a child stage.

## 24

**Question.** A reviewer flags this Dockerfile pattern: a HEALTHCHECK that hits a remote dependency. Why is that a problem (the image is marked unhealthy whenever that dependency blips, even though the process is fine)? What do you change, in which instruction?

**Cause.** A HEALTHCHECK that calls a remote dependency marks the container unhealthy when the dependency blips, even if the process is fine. Compose will not start dependents, and an orchestrator may replace a healthy process.

**Change.** HEALTHCHECK a local condition: the process is listening, or a local /health that does not call the database. Put dependency checks in readiness, or in client retries, not in 'is this process dead'.

**Guard.** Stopping the database does not flip this container to unhealthy.

**Do not.** Curl the database from HEALTHCHECK.

## 25

**Question.** A reviewer flags this Dockerfile pattern: ADD https://example.com/app.tar.gz /. Why is that a problem (the remote tarball is baked in with no checksum and ADD also auto-extracts)? What do you change, in which instruction?

**Cause.** ADD of a URL bakes whatever the URL returns, with no checksum, and ADD auto-extracts archives. The bytes can change under you.

**Change.** Pin a checksum. Prefer curl or wget in a RUN that fails if sha256sum does not match, then extract explicitly. Use COPY for local files. ADD is for the rare case of a local tar you want extracted.

**Guard.** The build fails if the tarball checksum changes.

**Do not.** ADD https://... and assume the URL is immutable.

## 26

**Question.** A reviewer flags this Dockerfile pattern: ENV DEBIAN_FRONTEND=noninteractive left in the final stage. Why is that a problem (every later interactive apt in a debug shell inherits it)? What do you change, in which instruction?

**Cause.** ENV DEBIAN_FRONTEND=noninteractive persists in the image config. Every later apt in a debug shell inherits noninteractive, which hides prompts you may have wanted and surprises people.

**Change.** Set it for one RUN only: RUN DEBIAN_FRONTEND=noninteractive apt-get install -y ... Do not leave it as ENV in the final stage.

**Guard.** docker inspect .Config.Env on the runtime image does not list DEBIAN_FRONTEND.

**Do not.** ENV it at the top of the Dockerfile for convenience.

## 27

**Question.** Production images use ubuntu:latest. A teammate treats that tag as stable. What actually happens (the digest moved under you and a CVE scan that passed yesterday fails today)? What reference do you pin instead?

**Cause.** ubuntu:latest is a moving tag. The digest changes, a CVE scan that passed yesterday fails today, and two builds are not the same image.

**Change.** Pin the digest: ubuntu:24.04@sha256:<digest>. Rebuild on purpose when you want patches.

**Guard.** The Dockerfile contains a digest, and CI records it.

**Do not.** Keep :latest and rely on --pull alone. --pull still follows a moving tag.

## 28

**Question.** Production images use node:current. A teammate treats that tag as stable. What actually happens (current is not a contract and the major Node version jumps on the next build)? What reference do you pin instead?

**Cause.** node:current is not a major-version contract. The next build can jump Node majors and break the app.

**Change.** Pin a major and a digest, for example node:22-bookworm-slim@sha256:<digest>.

**Guard.** The major is visible in the tag and the bytes are pinned.

**Do not.** Use current or latest because 'we always want the newest Node'.

## 29

**Question.** Production images use python:3. A teammate treats that tag as stable. What actually happens (the minor version floats and a wheel built last week no longer matches)? What reference do you pin instead?

**Cause.** python:3 floats across minors. A wheel built last week can fail or change behavior on 3.x+1.

**Change.** Pin the minor and the digest: python:3.12-slim-bookworm@sha256:<digest>.

**Guard.** The Python version in the image is 3.12 until you change the pin.

**Do not.** Use python:3 or python:3-slim as if it were a lock.

## 30

**Question.** Production images use alpine. A teammate treats that tag as stable. What actually happens (musl breaks a wheel that was built against glibc)? What reference do you pin instead?

**Cause.** Alpine uses musl. Wheels and binaries built against glibc fail in ways that look like a missing interpreter or an illegal instruction, not like a 'tag moved' problem. Pinning alpine's digest does not switch it to glibc.

**Change.** If you need glibc wheels, use a glibc base (debian slim or distroless) pinned by digest. Use Alpine only when every dependency is built for musl, and then still pin the digest.

**Guard.** The runtime libc matches the libc the wheels were built for.

**Do not.** Treat an Alpine failure as a cache problem and rebuild.

## 31

**Question.** Production images use scratch. A teammate treats that tag as stable. What actually happens (there is no shell, no package manager, and no CA bundle unless you copied them)? What reference do you pin instead?

**Cause.** scratch is empty. It has no shell, no package manager, and no CA bundle. A floating tag is not the bug. The missing files are.

**Change.** Keep FROM scratch when the binary is static, and COPY ca-certificates and passwd from a pinned build stage. Pin the image you copy those files from.

**Guard.** TLS works and there is still no package manager in the runtime image.

**Do not.** Expect scratch to behave like a small Linux distribution.

## 32

**Question.** Production images use distroless. A teammate treats that tag as stable. What actually happens (kubectl exec and docker exec have nothing to run, so probes must be in-process or you accept that)? What reference do you pin instead?

**Cause.** Distroless has no shell. docker exec and kubectl exec have nothing to run. A tag such as :nonroot still moves until you pin the digest. Probes that call a shell fail closed.

**Change.** Pin distroless by digest. Use an HTTP probe inside the process, or a debug stage that is not what production runs. Accept that prod has no shell.

**Guard.** The probe does not invoke sh, and the image digest is pinned.

**Do not.** Install a shell in the distroless runtime so operators can exec.

## 33

**Question.** The build context includes .git. What is the risk (history and secrets in old commits)? Where do you exclude it, and what do you check with docker build --progress=plain to prove it was not sent?

**Cause.** .git in the context uploads history, including secrets removed from later commits.

**Change.** Add .git to .dockerignore. Prove it with docker build --progress=plain and confirm the context transfer does not list .git, or with a build that fails if COPY .git succeeds.

**Guard.** The context file list has no .git.

**Do not.** Assume .dockerignore in a parent directory applies. It applies to the context root.

## 34

**Question.** The build context includes node_modules. What is the risk (a host-built tree that does not match the image libc)? Where do you exclude it, and what do you check with docker build --progress=plain to prove it was not sent?

**Cause.** A host node_modules tree was built for the host libc and architecture. Copied into the image, it breaks or silently uses the wrong native addons.

**Change.** Ignore node_modules. Install dependencies inside the image with npm ci.

**Guard.** The image's node_modules is produced by the Linux build, not copied from the laptop.

**Do not.** COPY node_modules from the developer machine to 'save a minute'.

## 35

**Question.** The build context includes *.md and tests. What is the risk (context bloat with zero runtime value)? Where do you exclude it, and what do you check with docker build --progress=plain to prove it was not sent?

**Cause.** Markdown and tests increase the context and can end up in the image if you COPY . . They do not help the running process.

**Change.** Ignore docs, tests, and other non-runtime files. COPY only the build output into the runtime stage.

**Guard.** The runtime image listing does not contain the test suite.

**Do not.** Leave them in the context because they are 'harmless'. They cost upload time and leak layout.

## 36

**Question.** The build context includes .env. What is the risk (local secrets uploaded to the daemon and possibly into a layer)? Where do you exclude it, and what do you check with docker build --progress=plain to prove it was not sent?

**Cause.** .env is uploaded to the daemon. A careless COPY or a debug layer stores those secrets in the image.

**Change.** Ignore .env and .env.*. Pass runtime config as an env file at run time, or a BuildKit secret at build time, never as a copied file.

**Guard.** The build context listing and docker history do not contain .env. Rotate anything that was already sent.

**Do not.** COPY .env because the app needs it. The app can read environment variables at run time.

## 37

**Question.** The build context includes terraform state. What is the risk (cloud credentials sitting in the build context)? Where do you exclude it, and what do you check with docker build --progress=plain to prove it was not sent?

**Cause.** Terraform state holds cloud credentials and is now in the build context, one COPY . . away from the registry.

**Change.** Ignore *.tfstate and *.tfstate.*. The context should be the service directory, not the infra directory.

**Guard.** A context listing shows no state files. Credentials that were uploaded are revoked.

**Do not.** Rely on the Dockerfile 'not mentioning' the state file. COPY . . would still include it.

## 38

**Question.** The build context includes coverage and dist from the host. What is the risk (stale artifacts copied over the in-image build)? Where do you exclude it, and what do you check with docker build --progress=plain to prove it was not sent?

**Cause.** A host coverage/ or dist/ directory is stale and can overwrite the artifacts the image just built.

**Change.** Ignore coverage and dist. Produce dist in a build stage and COPY --from that stage.

**Guard.** The served files match the source in that commit, not the laptop's last local build.

**Do not.** COPY dist from the host to skip the in-image build.

## 39

**Question.** CI builds with DOCKER_BUILDKIT=0: a RUN --mount=type=cache line fails. What has to be enabled, and what syntax directive belongs on line 1?

**Cause.** RUN --mount=type=cache is BuildKit syntax. DOCKER_BUILDKIT=0 uses the legacy builder, which rejects it.

**Change.** Enable BuildKit (DOCKER_BUILDKIT=1, or the daemon's default on current Docker) and put # syntax=docker/dockerfile:1 on line 1 so the frontend that understands --mount is selected.

**Guard.** The build log says it is using BuildKit, and the cache mount hits on the second build.

**Do not.** Rewrite the Dockerfile to the legacy builder to keep a flag at 0.

## 40

**Question.** two stages are named build and the COPY --from=build is ambiguous: the wrong stage's binary is copied. How do you name stages so --from is deterministic?

**Cause.** Two stages named build make COPY --from=build pick one of them by a rule you should not have to remember. The wrong binary ships.

**Change.** Give every stage a unique name: FROM golang:1.22 AS build-api, COPY --from=build-api. Do not reuse the name build.

**Guard.** The Dockerfile has one stage with that name, and the runtime binary's version matches that stage.

**Do not.** Depend on 'the last stage named build'.

## 41

**Question.** the Dockerfile sets ARG VERSION and also ENV VERSION=$VERSION: VERSION is now in the image config and in every container's environment. When is ARG enough, and when is leaking it into ENV a bug?

**Cause.** ARG VERSION exists only during the build unless something copies it into the image config. ENV VERSION=$VERSION does that copy, so the value is in docker inspect and in every container environment.

**Change.** Use ARG when the value only selects a build (a version to download). Use ENV only when the running process must see it. Do not assign secrets or one-off build numbers to ENV.

**Guard.** docker inspect Config.Env contains VERSION only if the process needs it.

**Do not.** Set both for every build argument so 'it is available'.

## 42

**Question.** a Windows developer uses CRLF in the entrypoint shell script: the container crashes with no such file or directory because of a hidden \r. How do you catch that in the image build?

**Cause.** CRLF leaves a \r on the shebang or the exec path. The kernel looks for /bin/sh\r or a script name that does not exist, and the error is 'no such file or directory', which looks like a missing interpreter.

**Change.** Force LF: a .gitattributes rule of eol=lf on *.sh, and a build RUN that fails if file entrypoint.sh | grep -q CRLF. Do not strip CR at container start.

**Guard.** The image build fails on CRLF, so the bad script never ships.

**Do not.** Debug it as a missing binary and change the base image.

## 43

**Question.** the app writes logs to a file instead of stdout: docker logs is empty during an outage. What do you change in the process, not in a logging driver, so the platform can collect it?

**Cause.** The process writes a file under /var/log. docker logs reads the container's stdout and stderr, so the outage is invisible to the platform.

**Change.** Log to stdout and stderr from the process. Configure the app's logger, or start it so its log stream is not redirected to a file. A logging driver can ship stdout. It cannot see a file you never attached.

**Guard.** docker logs shows the same errors the users hit.

**Do not.** Add a tail sidecar first. Fix the process. A volume of log files still needs rotation.

## 44

**Question.** WORKDIR is not set and COPY uses absolute and relative paths mixed: the binary lands in / and the runtime user cannot see it where CMD looks. What WORKDIR and which COPY destinations make the layout obvious?

**Cause.** With no WORKDIR, relative COPY and a CMD that expects another directory disagree. The binary lands in / and the runtime user cannot see it where the command looks.

**Change.** Set WORKDIR /app near the top. COPY --chown=app:app app /app and ENTRYPOINT ["/app/bin"]. Use absolute paths in ENTRYPOINT.

**Guard.** The process cwd and the binary path are both /app, and a non-root user can execute it.

**Do not.** Mix COPY ./foo and COPY /foo and fix it with a cd in a shell-form CMD.

## 45

**Question.** you need a small debug image and a small prod image from one Dockerfile: prod is being rebuilt with apt-get install curl just for operators. How do you add a debug target stage without changing the default prod target?

**Cause.** Prod is being rebuilt with curl so operators can debug, which undoes the small image.

**Change.** Keep the last stage as the prod target with no shell. Add a later stage FROM prod AS debug that installs curl, and do not push it by default. CI builds --target prod. Operators opt into the debug tag.

**Guard.** The prod digest has no package manager. The debug image is a different tag.

**Do not.** Install curl in the only stage the file has.

## 46

**Question.** BuildKit cache is shared across branches on one builder: a feature branch picks up another branch's go-mod cache and a private replace directive. When is a shared cache wrong, and what cache key or scope do you set?

**Cause.** A shared BuildKit cache across branches reused another branch's module cache, including a private replace directive that does not belong on this branch.

**Change.** A shared cache is right for public modules on one trusted repo. It is wrong across repos or when replace directives differ. Scope the cache with a key that includes the lockfile (BuildKit cache id or a CI cache key on go.sum) so a feature branch cannot reuse another branch's replace.

**Guard.** A branch with a different go.sum does not restore the other branch's module cache.

**Do not.** One global cache mount for every job on the builder.

## 47

**Question.** the image runs as uid 1000 but the base image already uses 1000 for a different user: files are owned by an unexpected name and a volume init fails. How do you pick a uid and record it so Kubernetes runAsUser matches?

**Cause.** uid 1000 is already a user in the base image. Files end up owned by that name, and a volume init or runAsUser: 1000 does not mean the user you think.

**Change.** Pick a uid the base does not use. Distroless nonroot is 65532. Create that user, chown to it, and set Kubernetes runAsUser to the same number. Record the uid in the Dockerfile comment and in the pod spec.

**Guard.** getent passwd in the build stage shows one owner for the app files, and the pod spec uses that numeric uid.

**Do not.** Assume 1000 is free in every base image.

## 48

**Question.** docker build --pull is not set: the base image is months old on the builder even though the registry has patches. When do you force a pull, and why is pinning by digest stronger than --pull?

**Cause.** Without --pull, the builder reuses a local base image that can be months old while the registry has patches.

**Change.** Use --pull when the base is a tag you expect to move. Pinning by digest is stronger: the build does not depend on what the tag means today, and two builders cannot silently differ. You still rebuild and bump the digest when you want the patch.

**Guard.** The base in docker image history is the digest you pinned, not a floating local image.

**Do not.** Treat --pull as a pin. It only refreshes the tag.

## 49

**Question.** a multi-stage build leaves the toolchain as the default target: the registry promotion job pushes the builder stage. What --target do you set in CI, and how do you check the pushed image has no compiler?

**Cause.** The default target is the last stage. If that is the toolchain, the promotion job pushes the compiler.

**Change.** Put the runtime stage last, or always pass --target runtime in CI. Check the pushed image with docker image history or by running it and confirming gcc, go, or javac is absent.

**Guard.** The registry digest's history ends at the runtime base, not the JDK or golang image.

**Do not.** Tag whatever the default target produced.

## 50

**Question.** COPY --chown is omitted and the process drops privileges: the app cannot read its own config and exits 1. Where does the chown have to happen so it is in the layer the runtime user uses?

**Cause.** Files were copied as root. The process drops to a non-root uid and cannot read them, so it exits 1.

**Change.** COPY --chown=app:app in the layer that adds the files, or chown in the same RUN that creates them, before USER takes effect. The runtime user must be able to traverse every parent directory.

**Guard.** Starting the container as that uid can read the config. The build does not rely on a root entrypoint to chmod.

**Do not.** chmod 777 the tree.

## 51

**Question.** you squash layers in CI to hide a secret: the secret was in history on the registry already and squash is not a security control. What do you rotate, and how should the secret have been mounted?

**Cause.** Squash hides a layer in a new image. It does not remove the digest already pushed, and it is not a control. Anyone who pulled the old image has the secret.

**Change.** Rotate the secret now. Rebuild with a BuildKit secret mount so the value never enters a layer. Delete the old tags and let registry GC drop untagged digests, knowing copies may already exist.

**Guard.** The new image history has no secret, and the leaked credential no longer works.

**Do not.** Squash and move on without rotation.

## 52

**Question.** the Dockerfile uses shell redirects in exec-form RUN: the build fails because exec form does not invoke a shell. Which form do you use when you need a pipe, and how do you keep it as one layer?

**Cause.** Exec-form RUN does not invoke a shell, so pipes and redirects in that JSON array are arguments to the binary, not shell syntax. The build fails or, worse, misreads the command.

**Change.** When you need a pipe, use one shell-form RUN, or exec form that calls the shell once: RUN ["sh", "-c", "cmd | other"]. Keep update and install in that single layer.

**Guard.** The Dockerfile uses exec form for ENTRYPOINT and shell form only where a pipe is required.

**Do not.** Put shell syntax in a JSON exec array.

## 53

**Question.** an ONBUILD instruction in a base image surprises a child build: a downstream Dockerfile triggers a copy the author did not write. Why do you avoid ONBUILD in shared bases?

**Cause.** ONBUILD runs in every child image, including a COPY the child author did not write. Shared bases then surprise every downstream build.

**Change.** Do not put ONBUILD in a shared base. Make the child Dockerfile copy what it needs in an instruction you can see.

**Guard.** A downstream Dockerfile's behavior is explained by its own lines.

**Do not.** Hide required setup in ONBUILD so children 'do not have to think'.

## 54

**Question.** docker push fails with denied. the tag is still dockerhub user/app and the credential is for a private registry. What three names must agree: local tag, login host, and the repository path?

**Cause.** The local tag still points at docker.io/user/app while docker login authenticated a different registry. Push sends the tag's registry, not the registry you logged into last if the tag names another host.

**Change.** The tag's host, the docker login host, and the repository path must be the same string: docker login ghcr.io, then docker tag app ghcr.io/org/app:1.2.0, then docker push ghcr.io/org/app:1.2.0.

**Guard.** The push URL and the login host match, including the registry port.

**Do not.** Login to one registry and push a short name, expecting Docker to remember where you meant.

## 55

**Question.** ECR pull works on your laptop and fails on the node. the node role has no ecr:GetAuthorizationToken. Why does a successful local pull prove nothing about the kubelet or containerd identity?

**Cause.** The laptop used your user credentials. The node pulls with the kubelet or containerd identity: the instance role, or an imagePullSecret. That role has no ecr:GetAuthorizationToken, so the node is denied.

**Change.** Grant the node role, or the pod's image pull identity, ecr:GetAuthorizationToken and pull on that repository. Test a pull as that identity, not as yourself.

**Guard.** A new node can pull the image with its own role and no docker login on the node.

**Do not.** Treat a successful local docker pull as proof the cluster can pull.

## 56

**Question.** GHCR packages are private. Kubernetes ImagePullBackOff says pull access denied. What imagePullSecret or cloud identity has to exist in the pod namespace, not in your docker config?

**Cause.** GHCR is private. The cluster does not read your laptop docker config. ImagePullBackOff pull access denied means the pod namespace has no credential the kubelet will use.

**Change.** Create an imagePullSecret in that namespace and set imagePullSecrets on the pod, or attach a cloud identity the runtime is configured to use. The secret has to exist in the pod's namespace. A secret in dev is invisible to prod.

**Guard.** A fresh pod in that namespace pulls the private image.

**Do not.** docker login on a workstation and re-apply the Deployment.

## 57

**Question.** you retag an image without pulling. the digest behind :1.4 changed and :1.4-rollback still points at the new digest. How do you record the digest at deploy time so a retag cannot move production?

**Cause.** A tag is a pointer. Retagging :1.4 and pushing moves every manifest that uses the tag, including one you thought was a rollback alias, if that alias was also just a tag pointing at the same name.

**Change.** At deploy time record the digest from the push (image@sha256:...). Roll back by digest. Tags can move. Digests of already pushed content do not.

**Guard.** The running imageID is a digest stored in the release record, and retagging :1.4 does not change it.

**Do not.** Make a second tag called rollback and expect it to freeze the bytes.

## 58

**Question.** Docker Hub rate-limits anonymous pulls. a node scale-out at 09:00 starts failing with toomanyrequests. What identity should the runtime use, and why is mirroring the base images onto your registry the durable fix?

**Cause.** Anonymous Docker Hub pulls are rate-limited. A scale-out at 09:00 is many nodes pulling at once, which returns toomanyrequests.

**Change.** Authenticate the runtime (a Hub account or a pull-through cache). The durable fix is to mirror the base images into your registry and point Dockerfiles at that registry, so node scale-out never talks to Hub.

**Guard.** A scale test pulls only from your registry.

**Do not.** Retry the pull. The next scale-out hits the same limit.

## 59

**Question.** two images share a tag in two regions. a failover cluster runs different bytes under the same tag. What do you replicate: the tag, or the manifest digest?

**Cause.** A tag in two regions can point at different bytes if replication lagged or someone pushed each region separately. Failover then runs a different image under the same name.

**Change.** Replicate the manifest digest, and deploy by digest. Replicating a tag name is not enough unless the replication copies the digest the tag points at and clients pin it.

**Guard.** Both regions report the same digest for the release.

**Do not.** Assume the tag string is the identity of the image.

## 60

**Question.** a CI job uses docker login in a shared builder. the next job from another repo pushes to your registry with your creds. How do you scope credentials to the job and wipe the config?

**Cause.** docker login wrote credentials into the shared builder's config.json. The next job, from another repo, reuses that file and can push as you.

**Change.** Inject credentials as a job secret, run docker login in that job, and wipe ~/.docker/config.json at the end. Prefer a short-lived token and isolated builders or BuildKit secrets over a long-lived shared daemon home.

**Guard.** A following job's config.json does not contain your token. The token that leaked into the shared home is revoked.

**Do not.** Leave the builder logged in because it is convenient.

## 61

**Question.** you delete a tag but not the digest. clusters that pin the digest keep running a image you thought you removed. What does deletion of a tag actually remove?

**Cause.** Deleting a tag removes that name. It does not delete the blob while any digest pin or other tag still references it. Clusters that pull by digest keep running the image you thought you removed.

**Change.** A tag delete only drops the pointer. To stop execution you change what the cluster runs, then delete tags, then garbage-collect unreferenced digests. Assume copies exist outside the registry.

**Guard.** You can say which clusters still pin the digest before you call the image gone.

**Do not.** Delete the tag and tell people the bytes are gone.

## 62

**Question.** manifest list push succeeds but one platform is missing. arm nodes crash with exec format error while amd64 is fine. How do you inspect the index before you call the rollout done?

**Cause.** The manifest list pushed without an arm (or amd64) platform. Nodes of the missing architecture fail with exec format error. The list push itself can still succeed.

**Change.** Before the rollout, docker buildx imagetools inspect REG/app:TAG and confirm both linux/amd64 and linux/arm64 are in the index.

**Guard.** The release check fails if either platform is missing.

**Do not.** Call the rollout done because the push command exited 0.

## 63

**Question.** a registry mirror is configured on the daemon. builds still hit Docker Hub and the mirror logs are empty. Which daemon.json key is for pull-through, and which clients ignore it?

**Cause.** registry-mirrors in daemon.json is a Docker Engine pull-through setting, and for Docker Hub. Builds that use another builder, and clusters on containerd or cri-o, do not read that file, so Hub still sees the pulls and the mirror stays empty.

**Change.** The key is registry-mirrors, and it applies to the Docker daemon. containerd uses certs.d. cri-o uses registries.conf. Configure the runtime that actually pulls.

**Guard.** The mirror log shows the pull, and the node runtime's config names the mirror.

**Do not.** Edit /etc/docker/daemon.json on a host whose cluster does not use dockerd.

## 64

**Question.** image was pushed with a cosign signature. the admission policy rejects it as unsigned. What identity signed it, and which identity is the policy expecting?

**Cause.** A signature existing is not the identity the policy checks. The image was signed by a different Fulcio identity (issuer and subject) than the admission policy allows, so it is rejected as unsigned or unverified.

**Change.** cosign verify and read the certificate subject and OIDC issuer. Change the signing identity or the policy so they are the same pair. Re-sign with the identity the cluster expects.

**Guard.** Admission logs show a matched issuer and subject, not only 'signature present'.

**Do not.** Turn the policy off because 'we did sign it'.

## 65

**Question.** you promote by rebuilding in prod. the prod binary is not the bytes that passed CI. What do you promote instead of rebuilding?

**Cause.** Rebuilding in prod compiles again. The binary is not the bytes CI tested. A difference in the builder, the clock, or an unpinned dependency is a different release.

**Change.** Promote the digest that passed CI. Copy that digest to the prod registry or retag that digest. Do not run the compiler in the prod pipeline.

**Guard.** The prod image digest equals the CI image digest.

**Do not.** Rebuild from the same commit and call it the same artifact.

## 66

**Question.** latest and v1.2.0 diverge. the dashboard shows v1.2.0 but the node is running whatever latest was on Friday. Which reference is in the Deployment spec?

**Cause.** The dashboard shows the tag you intended. The node runs whatever is in the pod spec. If that field is :latest, Friday's latest is what is running, even if the dashboard says v1.2.0.

**Change.** Read the container image field and the running imageID. Put the digest, or the immutable tag that points at the digest you released, in the Deployment spec.

**Guard.** imageID matches the digest for v1.2.0.

**Do not.** Trust the dashboard label over the pod spec.

## 67

**Question.** a short name nginx is pulled. one cluster resolves it to Docker Hub and another to a private mirror with a different nginx. Why do you always use a fully qualified registry host?

**Cause.** The short name nginx is expanded by the runtime's default registry. One cluster uses Docker Hub. Another uses a mirror whose nginx is different. Same YAML, different bytes.

**Change.** Always write a fully qualified name: docker.io/library/nginx:1.27.2@sha256:....

**Guard.** Every cluster resolves that string to one digest.

**Do not.** Depend on each cluster's unqualified-search registries matching.

## 68

**Question.** credentials are in a committed config.json. anyone with the repo can push. Where do those credentials live instead, and what do you revoke today?

**Cause.** config.json in git is a credential. Anyone who can read the repo can push until you revoke it.

**Change.** Credentials live in a credential helper or a CI secret, not in the repo. Revoke the leaked token today, remove the file from the tree, and purge it from history if the repo is shared.

**Guard.** The revoked token fails, and git grep finds no registry password.

**Do not.** Delete the file in a new commit and leave the old token valid.

## 69

**Question.** Pull succeeds with a laptop docker login and fails with the containerd config on the node. What credential path is the runtime actually using, and which one did you test by mistake?

**Cause.** You tested the laptop's docker login. The node pulls with containerd's config, which does not read ~/.docker/config.json.

**Change.** The runtime path is containerd's hosts config or certs.d, or a Kubernetes imagePullSecret. Configure that path and pull with it.

**Guard.** A pull from a clean node, with your laptop logged out, succeeds.

**Do not.** Debug the laptop credential again.

## 70

**Question.** Pull succeeds with a GitHub Actions GITHUB_TOKEN and fails with a long-lived robot account in the cluster. What credential path is the runtime actually using, and which one did you test by mistake?

**Cause.** CI pulled with GITHUB_TOKEN, which can read that repo's GHCR package during the job. The cluster uses a robot account that was never granted the package.

**Change.** The pull that matters is the robot (or imagePullSecret) in the cluster. Grant that identity, not the Actions token, and test as that identity.

**Guard.** The pod pulls after the robot is given the package read role.

**Do not.** Extend the Actions token and expect the cluster to use it.

## 71

**Question.** Pull succeeds with an ECR authorization token and fails with a token that expired after 12 hours during a slow rollout. What credential path is the runtime actually using, and which one did you test by mistake?

**Cause.** An ECR authorization token lasts 12 hours. A slow rollout pulls again after it expires. The test at the start of the rollout used a fresh token.

**Change.** The node role or credential helper should mint tokens as needed. Do not bake a 12-hour token into a long-lived secret and walk away.

**Guard.** A pull still works 13 hours after the last manual login.

**Do not.** Re-login once and restart the rollout.

## 72

**Question.** Pull succeeds with an imagePullSecret in namespace dev and fails with the same Deployment in namespace prod. What credential path is the runtime actually using, and which one did you test by mistake?

**Cause.** imagePullSecrets are namespace-local. You tested dev. prod has the same Deployment YAML and no secret of that name.

**Change.** Create the secret in prod, or reference a secret that exists there. Confirm with a pod in prod.

**Guard.** The prod namespace contains the pull secret the pod spec names.

**Do not.** Copy the Deployment and assume secrets follow it.

## 73

**Question.** Pull succeeds with a daemon.json registry-mirrors entry and fails with a cri-o cluster that does not read the docker daemon file. What credential path is the runtime actually using, and which one did you test by mistake?

**Cause.** You tested a Docker daemon that honors registry-mirrors. cri-o does not read daemon.json.

**Change.** The runtime path is cri-o's registries.conf (or the equivalent drop-in). Configure the mirror there.

**Guard.** A pull on a cri-o node hits the mirror.

**Do not.** Keep editing the Docker daemon file on a cri-o host.

## 74

**Question.** You see this: the container exits 0 immediately. the process was a shell script that finished its last command. Why is a container not a virtual machine that stays up, and what has to be the foreground process?

**Cause.** A container is a process, not a machine that idles at a login prompt. The script ran its last command and exited 0, so the container stopped.

**Change.** The foreground process has to be the server. exec it from the script so it replaces the shell and stays running.

**Guard.** The container is Up for as long as the server is serving, and exit 0 is reserved for a finished job.

**Do not.** Add a tail -f /dev/null so the container 'stays up'.

## 75

**Question.** You see this: restart policy is always and the app crashes on a missing env var. the host is burning CPU restarting a container that can never succeed. Which restart policy fits a bad config, and what do you look at in docker inspect State.ExitCode before you raise replicas?

**Cause.** restart always retries a process that exits because a required env var is missing. It will never become healthy, and it burns CPU.

**Change.** A bad config fits restart no, or on-failure with a small max retry, until the config is fixed. Read docker inspect State.ExitCode and the logs before you raise replicas. Exit 1 with a missing-env message is a config bug.

**Guard.** The container stays stopped on a missing variable, and the deploy fails the health check.

**Do not.** Scale it out. You get more copies of a process that cannot start.

## 76

**Question.** You see this: restart policy is no and a transient network blip killed the process. the container stays dead until a human notices. When is on-failure the better policy, and when should the orchestrator own restarts instead of the daemon?

**Cause.** restart no means the daemon will not start it again. A blip that killed the process stays dead until a person notices.

**Change.** on-failure is the daemon policy when a non-zero exit should be retried and a clean exit 0 should stay down. In Compose, Swarm, or Kubernetes the orchestrator should own restarts so you do not also set always on the engine and restart twice.

**Guard.** A killed server comes back. A finished migration stays finished.

**Do not.** Use always for every container, including one-shot jobs.

## 77

**Question.** You see this: docker stop takes 10 seconds and then SIGKILL. the app ignores SIGTERM. What is the default grace period, how do you change it, and what must PID 1 do with the signal?

**Cause.** docker stop sends SIGTERM and waits 10 seconds by default, then SIGKILL. The app ignores SIGTERM, so every stop is a hard kill.

**Change.** Change the wait with docker stop -t SECONDS, and in Kubernetes with terminationGracePeriodSeconds. PID 1 must catch SIGTERM, stop taking work, and exit.

**Guard.** A stop test shows a clean exit before the grace period.

**Do not.** Lengthen the timeout and leave the process ignoring the signal.

## 78

**Question.** You see this: a shell is PID 1. zombies accumulate and the container eventually wedges. Why does a shell not reap, and which init do people add when the app cannot be PID 1?

**Cause.** A shell as PID 1 does not reap adopted children. Zombies accumulate until the process table in the container wedges.

**Change.** exec the app so it is PID 1 and reaps its own children, or add a tiny init. docker run --init uses tini. Use that when the app cannot be PID 1.

**Guard.** The process table does not grow zombies across a day of traffic.

**Do not.** Ignore zombies because the app 'works' in a five-minute demo.

## 79

**Question.** You see this: docker exec into a distroless container fails. there is no shell. How do you still get a thread dump or a filesystem listing without baking a shell into prod?

**Cause.** Distroless has no shell, so docker exec sh fails. That is the image working as designed.

**Change.** Get a thread dump from the runtime without a shell: SIGQUIT for the JVM, a Go pprof port, or an HTTP debug endpoint you leave off by default. For a filesystem listing, use a debug image or an ephemeral container that mounts the same filesystem. Do not bake a shell into the prod target.

**Guard.** You can take a dump from prod without a package manager in the image.

**Do not.** Install bash in the runtime image so exec works.

## 80

**Question.** You see this: the app logs only after it daemonizes. docker thinks the container exited because the parent returned. Why must the process stay in the foreground?

**Cause.** Docker watches PID 1. If the app daemonizes, the parent returns and Docker records an exit, even if a background child is still running. That child is not supervised.

**Change.** The process must stay in the foreground. Disable daemonize in the server config and exec the binary.

**Guard.** PID 1 is the server, and docker logs follows it.

**Do not.** Use a restart policy to paper over the parent exiting.

## 81

**Question.** You see this: stop sends SIGTERM to PID 1 but the worker is a child. jobs are cut mid-flight. How does the entrypoint have to forward signals?

**Cause.** SIGTERM is delivered to PID 1. If PID 1 is an entrypoint script and the worker is a child, the worker never sees the signal and is killed mid-job when the grace period ends.

**Change.** The entrypoint must exec the worker, or trap SIGTERM and forward it to the child's process group and wait.

**Guard.** An in-flight request finishes or is rejected cleanly on stop.

**Do not.** Trap the signal in the script and exit without signaling the child.

## 82

**Question.** You see this: OOM killer sends SIGKILL. no finally blocks run and the lock file is left behind. Why can you not catch exit 137, and what lock strategy survives an unclean death?

**Cause.** SIGKILL cannot be caught, blocked, or handled. Exit 137 means finally blocks did not run. A lock file left behind will stall the next start.

**Change.** Use a lock with a lease or fencing token that expires, or record the owner in a store that notices a dead holder. Do not rely on atexit after OOM.

**Guard.** Killing -9 the process still lets the next start take the lock.

**Do not.** Catch exit 137. You cannot.

## 83

**Question.** You see this: you set --init. signals and zombies improve but your custom entrypoint no longer sees the app as PID 1. When is tini worth it, and what changes in the process tree?

**Cause.** tini becomes PID 1. It reaps zombies and forwards signals. Your script is a child, so it is no longer the process Docker signals unless tini is told to forward, which it does, to the child it exec'd.

**Change.** Use --init when the app does not reap or does not handle signals. The process tree is tini as PID 1 and the app as its child. If you needed custom signal logic in the entrypoint, that logic must live in the app or in a wrapper tini execs, and you should test who receives SIGTERM.

**Guard.** Zombies are reaped and SIGTERM still reaches the app.

**Do not.** Add --init and also keep a shell as the process that ignores signals.

## 84

**Question.** You see this: HEALTHCHECK fails three times. the daemon marks the container unhealthy but does not restart it unless you also set a restart policy or a Swarm/Compose condition. What does unhealthy mean by itself?

**Cause.** Unhealthy means the HEALTHCHECK command failed enough times. The daemon records the status. It does not restart the container.

**Change.** A restart happens only if you also set a restart policy, or a Swarm/Compose condition that replaces unhealthy tasks. Know which of those you turned on. Unhealthy by itself is a status.

**Guard.** docker inspect shows unhealthy, and you can say whether a restart policy will act.

**Do not.** Expect the engine to reboot the container because the check failed.

## 85

**Question.** You see this: docker rm -f on a container with a named volume. the volume is still there. What did you delete, and what command actually removes the data?

**Cause.** docker rm -f deletes the container and its writable layer. A named volume is a separate object. It is still there.

**Change.** The data is removed with docker volume rm NAME, or docker compose down -v for volumes of that project. rm does not do that.

**Guard.** You can name the volume that holds the database after the container is gone.

**Do not.** Assume rm deleted the database because the container is gone.

## 86

**Question.** You see this: docker rm -f on a container that wrote to the writable layer. the data is gone. Why was that data in the wrong place?

**Cause.** The files lived on the container writable layer, which rm deletes with the container.

**Change.** That data was in the wrong place. Put it on a named volume mounted at the data directory.

**Guard.** rm of the container leaves the volume, and a new container mounts it.

**Do not.** Look for an image feature that keeps the writable layer. There is not one.

## 87

**Question.** You see this: you update the image tag and docker start the old container. it keeps the old filesystem. Why does start not pick up a new image, and what command creates a new container from the new image?

**Cause.** docker start runs the same container, which still has the old writable layer and the old image it was created from. Moving a tag does not edit an existing container.

**Change.** Create a new container from the new image: docker run, or docker compose up --force-recreate. Then remove the old one.

**Guard.** The new container's image digest is the one you just pushed.

**Do not.** docker start and expect the new tag to apply.

## 88

**Question.** You see this: two containers share a PID namespace. a kill in one can see processes of the other. When would you set pid: host or share a namespace, and why is that not the default?

**Cause.** A shared PID namespace means both containers see one process table. A kill in one can signal the other. pid: host shares the host's process table.

**Change.** Use a shared PID namespace only for a debugger or a sidecar that must see the other process, and only on purpose. It is not the default because it breaks the isolation containers are for.

**Guard.** The default remains a private PID namespace. The exception is written down.

**Do not.** Set pid: host on an API so 'ps works'.

## 89

**Question.** A container exits 0. That usually means the process finished cleanly. What do you check next so you treat it as a job that ended, not a crash? What would be the wrong first move?

**Cause.** Exit 0 means the process finished cleanly. For a server that is surprising. For a job it is success.

**Change.** Read the logs, confirm the work completed, and leave it stopped.

**Guard.** Exit 0 on a job is a successful run, not an alert.

**Do not.** Restart it or page it as a crash.

## 90

**Question.** A container exits 1. That usually means the application returned a generic error. What do you check next so you read stdout and stderr before you touch the orchestrator? What would be the wrong first move?

**Cause.** Exit 1 is a generic application error.

**Change.** Read stdout and stderr and fix the config or bug they name before you touch the orchestrator.

**Guard.** The log line is the ticket. The restart count is not.

**Do not.** Scale the service or restart the cluster.

## 91

**Question.** A container exits 2. That usually means a shell builtin misuse or a missing file in a script. What do you check next so you check the entrypoint script and its interpreter? What would be the wrong first move?

**Cause.** Exit 2 from a shell script is usually a misuse of a builtin or a missing file.

**Change.** Open the entrypoint and check the interpreter and the paths it uses.

**Guard.** The script fails the build or the start with the path in the message.

**Do not.** Treat it as a Docker network fault.

## 92

**Question.** A container exits 126. That usually means the file is not executable or a permission problem. What do you check next so you check the bit and the mount options? What would be the wrong first move?

**Cause.** Exit 126 means the file exists but cannot be executed: the bit is missing, or the mount is noexec.

**Change.** Check the executable bit in the image and the mount options.

**Guard.** The binary is +x on a mount that allows execution.

**Do not.** Rebuild the cluster.

## 93

**Question.** A container exits 127. That usually means command not found. What do you check next so you the binary or the dynamic linker path is wrong for this base image? What would be the wrong first move?

**Cause.** Exit 127 means the command was not found. The binary is absent, or the dynamic linker path does not exist on this base.

**Change.** Check the PATH, the file in the image, and ldd against the base. Alpine versus glibc is a common cause.

**Guard.** The same binary starts on the base image you actually ship.

**Do not.** Add a restart policy and hope the command appears.

## 94

**Question.** A container exits 137. That usually means SIGKILL, often the OOM killer. What do you check next so you check memory limits and dmesg before you raise replicas? What would be the wrong first move?

**Cause.** Exit 137 is SIGKILL. In a container that is usually the cgroup OOM killer.

**Change.** Read the memory limit and dmesg for an OOM in this cgroup before you add replicas.

**Guard.** OOMKilled is an alert on this container's limit.

**Do not.** Raise replicas. Each copy will be killed the same way.

## 95

**Question.** A container exits 139. That usually means SIGSEGV. What do you check next so you this is an application bug, not a Docker networking bug? What would be the wrong first move?

**Cause.** Exit 139 is SIGSEGV. The process faulted. That is an application bug.

**Change.** Get a stack or a core from that binary. Do not start with DNS, iptables, or the CNI.

**Guard.** The crash is reproduced outside Docker with the same inputs.

**Do not.** Reconfigure Docker networking.

## 96

**Question.** A container exits 143. That usually means SIGTERM. What do you check next so you something stopped it on purpose; see who sent the signal? What would be the wrong first move?

**Cause.** Exit 143 is SIGTERM (128+15). Something stopped the container on purpose.

**Change.** Find the sender: docker stop, a compose recreate, a Kubernetes probe or rollout, or a person.

**Guard.** The event or the audit log names the stopper.

**Do not.** Treat it as a binary crash and roll the image.

## 97

**Question.** a container with no --memory limit. one leak makes the host OOM and ssh dies before the container does. Which flag caps it, which cgroup file is that on cgroup v2, and why is --oom-kill-disable the wrong safety?

**Cause.** No --memory means no cgroup cap. One leak is the host's problem, and the host OOM killer can take ssh before it takes the container.

**Change.** Set --memory (or -m). On cgroup v2 that is memory.max. Do not use --oom-kill-disable. That removes the kill and lets the container push the host into a stall.

**Guard.** A leak dies inside the cgroup. ssh still answers.

**Do not.** Disable the OOM killer and call it safety.

## 98

**Question.** --memory 512m is set and the JVM sees the host's 64 GB in /proc/meminfo. the heap is sized to the host and the container is OOMKilled at 512m. Where does the process have to read the limit?

**Cause.** The JVM read /proc/meminfo, which is the host's 64 GB, and sized the heap to that. The cgroup cap is 512m, so the kernel OOM-kills it.

**Change.** The process has to read the cgroup limit (memory.max) or be told a heap that fits under it (-Xmx). Use a JDK that understands cgroup limits, and set the flag anyway so it does not depend on detection.

**Guard.** The heap is below 512m and the container is not OOMKilled on startup.

**Do not.** Raise --memory to the host size so the JVM's guess works.

## 99

**Question.** --cpus 0.5 is set. the container is throttled, not killed, and latency climbs. How is that different from a memory limit, and which metric shows throttling?

**Cause.** --cpus 0.5 throttles. The container is not killed. Latency climbs while the process stays up. A memory limit kills at the cap.

**Change.** Look at CPU throttling (docker stats, the cgroup cpu.stat nr_throttled, or the runtime's throttle metric), not at restarts.

**Guard.** You can show throttle time for this container when latency moves.

**Do not.** Treat high latency under --cpus as an OOM.

## 100

**Question.** --cpu-shares 512 next to a neighbor at 1024. shares only matter when the CPU is contended. What do you tell someone who thinks shares are a hard cap?

**Cause.** --cpu-shares 512 against a neighbor at 1024 is a weight. It matters only when the CPU is contended. It is not a cap. An idle neighbor leaves this container the whole CPU.

**Change.** Tell them shares are a ratio under contention. A hard cap is --cpus.

**Guard.** The runbook names --cpus when the question is 'never more than half a core'.

**Do not.** Promise that 512 shares means half a core.

## 101

**Question.** pids-limit is unset and a fork bomb runs. the node PID table fills and docker itself cannot spawn. Which limit contains that?

**Cause.** With no PID limit a fork bomb fills the host PID table. docker itself cannot spawn. The blast radius is the node.

**Change.** Set --pids-limit (cgroup v2 pids.max) on the container.

**Guard.** A fork storm stops at that container's PID cap.

**Do not.** Restart the daemon and leave the next container uncapped.

## 102

**Question.** the overlay2 directory fills the disk. pulls fail with no space left on device even though df on the data volume looks fine if you checked the wrong mount. Where does Docker store layers, and what do you prune versus what must you not prune on a node that is running containers?

**Cause.** Docker's layers and container writable layers live under the data root, usually /var/lib/docker/overlay2, which may be a different mount than the disk you ran df on.

**Change.** Find the data root with docker info. On a live node, prune stopped junk you have identified and rotate logs. Do not docker system prune -a on a node that is running containers: that removes images the next start needs. A CI builder can prune build cache. A production node should not.

**Guard.** df on the data-root mount is in the node alert, and a prune policy exists for builders only.

**Do not.** Prune -a on the production node because df on /home looked fine.

## 103

**Question.** log driver json-file with no rotation. one chatty container fills the disk. What max-size and max-file do you set, and why is logging to a volume still your problem?

**Cause.** json-file with no rotation keeps every byte the container writes to stdout. One chatty process fills the disk.

**Change.** Set the daemon or container log options max-size (for example 10m) and max-file (for example 3). Logging to a volume is still your problem: the file grows until something rotates it or the node dies.

**Guard.** The log files on the node stay bounded.

**Do not.** Move logs to a volume and call that solved.

## 104

**Question.** memory reservation is 256m and the limit is 1g. under pressure the kernel reclaims above the reservation first. Which one is a hard kill line?

**Cause.** The reservation is a soft line. The limit is the hard kill. Under pressure the kernel reclaims memory the container holds above its reservation first. Crossing the limit OOM-kills.

**Change.** The hard kill line is --memory (memory.max), here 1g. 256m is the reservation, not the kill.

**Guard.** Alerts fire on the limit, and the reservation is only a reclaim hint.

**Do not.** Treat the reservation as the maximum.

## 105

**Question.** you set --memory-swap equal to --memory. the container cannot swap. When is that what you want for a latency-sensitive process?

**Cause.** --memory-swap equal to --memory sets swap allowance to zero. The container cannot swap.

**Change.** That is what you want for a latency-sensitive process: it should OOM at the limit instead of stalling on disk. Do not set it that way if the process is built to spill a burst to swap and you accept the latency.

**Guard.** Latency-sensitive services run with swap disabled for their cgroup.

**Do not.** Turn swap off for a large batch job that was sized to use it.

## 106

**Question.** two containers have no CPU limit on a CI runner. builds steal from the daemon and healthchecks time out. What budget do you put on the build container?

**Cause.** Uncapped build containers steal CPU from the daemon and from healthchecks, which then time out.

**Change.** Put a CPU budget on the build container (--cpus, or a CI runner class with a quota) so dockerd and healthchecks keep time.

**Guard.** A heavy build does not blow healthcheck deadlines on the same host.

**Do not.** Leave builds unlimited because they are 'temporary'.

## 107

**Question.** the host is on cgroup v1 and the docs you followed are v2 paths. you cannot find memory.max. How do you tell which hierarchy is mounted?

**Cause.** The docs you followed use cgroup v2 filenames. This host is still cgroup v1, so memory.max does not exist. v1 uses memory.limit_in_bytes.

**Change.** stat -f -c %T /sys/fs/cgroup reports cgroup2fs on v2 and tmpfs on a hybrid or v1 layout. Or read /proc/1/cgroup and mount. Use the files for the hierarchy that is actually mounted.

**Guard.** The runbook names both layouts, and the host's layout is known.

**Do not.** Create memory.max by hand on a v1 host.

## 108

**Question.** a container is OOMKilled but docker stats showed 40% of the host. the limit, not the host, was exhausted. Which number matters?

**Cause.** docker stats at 40% of the host only says the host has free RAM. The container's own limit was exhausted, and the kernel killed it.

**Change.** The number that matters is the container limit versus the container's usage, not the host percentage.

**Guard.** The OOM alert includes the limit that was hit.

**Do not.** Add host RAM because the container was 'only' at 40% of the machine.

## 109

**Question.** Someone asks what --memory actually programs in the kernel. Which cgroup v2 file is it (memory.max), and what is the user-visible effect (hard OOM kill at the cap)? What does the container see in /proc that lies about this?

**Cause.** --memory writes memory.max. Cross it and the cgroup OOM killer sends SIGKILL. Exit 137.

**Change.** /proc/meminfo inside the container still reports the host. The process that sizes itself from that file is wrong. Read memory.max.

**Guard.** The runtime heap is set from the cgroup, not from /proc/meminfo.

**Do not.** Trust free inside the container.

## 110

**Question.** Someone asks what --memory-reservation actually programs in the kernel. Which cgroup v2 file is it (memory.high), and what is the user-visible effect (soft reclaim before the hard cap)? What does the container see in /proc that lies about this?

**Cause.** The question names memory.high. Docker's --memory-reservation does not program memory.high. On cgroup v2 it programs memory.low, a best-effort protection from reclaim. memory.high is a separate throttle the engine does not set with that flag. The hard kill remains memory.max from --memory.

**Change.** Use --memory for the kill line and --memory-reservation for the soft protection. Confirm the file on this host instead of trusting a cheat sheet.

**Guard.** A note in the repo maps the flag to memory.low so the next incident does not look at the wrong file.

**Do not.** Repeat memory.high because the question said it.

## 111

**Question.** Someone asks what --cpus actually programs in the kernel. Which cgroup v2 file is it (cpu.max), and what is the user-visible effect (throttle, do not kill)? What does the container see in /proc that lies about this?

**Cause.** --cpus writes cpu.max as a quota and period. The container is throttled when it exceeds the quota. It is not killed.

**Change.** /proc/cpuinfo still lists every host CPU. A runtime that starts one thread per CPU will overshoot and then throttle. Set the thread pool from the quota.

**Guard.** Throttle time is visible, and the thread pool matches the quota.

**Do not.** Expect --cpus to SIGKILL the way --memory does.

## 112

**Question.** Someone asks what --cpu-shares actually programs in the kernel. Which cgroup v2 file is it (cpu.weight), and what is the user-visible effect (relative weight only under contention)? What does the container see in /proc that lies about this?

**Cause.** --cpu-shares maps to cpu.weight on cgroup v2. It is a relative weight and applies when the CPU is contended. Idle neighbors leave this container uncapped.

**Change.** /proc/cpuinfo does not show the weight. Nothing in free or nproc tells you the share.

**Guard.** People reach for --cpus when they want a ceiling.

**Do not.** Describe shares as a hard cap.

## 113

**Question.** Someone asks what --pids-limit actually programs in the kernel. Which cgroup v2 file is it (pids.max), and what is the user-visible effect (cap threads and processes)? What does the container see in /proc that lies about this?

**Cause.** --pids-limit writes pids.max. New forks fail once the cap is hit. The rest of the node can still fork.

**Change.** /proc/meminfo does not show this. The lying file people check is still the host-wide process table, which stays healthy if the cap is doing its job.

**Guard.** A fork bomb in one container stops at pids.max.

**Do not.** Raise the host pid_max and leave containers uncapped.

## 114

**Question.** MySQL data is under /var/lib/mysql inside the container. docker rm wipes the database. What mount do you add, and what survives rm versus what survives volume rm?

**Cause.** MySQL wrote under /var/lib/mysql on the container writable layer. docker rm deletes that layer, so the database goes with it.

**Change.** Mount a named volume at /var/lib/mysql. rm removes the container and leaves the volume. docker volume rm, or compose down -v, removes the data.

**Guard.** Recreating the container shows the old tables.

**Do not.** Commit the container to an image and call that a backup.

## 115

**Question.** a bind mount of the source tree over /app. the anonymous volume or image's /app/node_modules disappears. Why does the mount hide the files that were built into the image?

**Cause.** A bind mount hides the directory that was in the image. The image's /app/node_modules is not merged with the host directory. The host directory replaces it.

**Change.** Do not mount the source tree over a path that must keep the image's dependencies. Mount the source and use an anonymous or named volume on /app/node_modules if you need the image's modules to survive, or install modules on the host for that dev layout and know that you did.

**Guard.** The running app sees the modules you meant, and you can say whether they came from the image or the host.

**Do not.** Expect the mount to overlay file-by-file. It replaces the directory.

## 116

**Question.** a named volume is mounted into a non-root container. the data directory is root-owned from the first run and the app cannot write. When does Docker copy image contents into an empty volume, and as which uid?

**Cause.** On first mount of an empty named volume, Docker copies the image contents at that path into the volume, as the uid that owned them in the image, usually root. The non-root process cannot write.

**Change.** That copy happens only when the volume is empty. chown in the image to the runtime uid before the first run, or initialize ownership in an entrypoint that can, then drop privileges. A volume that already has root-owned files will not fix itself.

**Guard.** A new volume is writable by the uid the container runs as.

**Do not.** chmod 777 the volume from the host.

## 117

**Question.** two containers write the same bind-mounted file. you get torn writes and no locking from Docker itself. What does Docker not provide here?

**Cause.** Docker does not give you file locking, a single writer, or a clustered filesystem because two containers mounted the same path.

**Change.** It provides a shared directory and nothing else. If both write, the application has to lock, or only one writer is allowed.

**Guard.** The design names a single writer.

**Do not.** Assume the bind mount serializes writes.

## 118

**Question.** you use tmpfs for a secret file. it vanishes on stop, which is what you wanted, until a process restarts and expects the file to still be there. Who has to rewrite it on every start?

**Cause.** tmpfs lives in memory and is gone when the container stops. That is why it is fit for a secret. A process that expects the file after restart will not find it.

**Change.** The entrypoint, or the secret mechanism, has to rewrite the file on every start. Nothing in Docker will.

**Guard.** Start is idempotent: the secret file is recreated each time, and it is not on disk.

**Do not.** Put a secret on tmpfs and also expect it to survive a recreate.

## 119

**Question.** the volume driver is local and you move the container to another host. the data is not on the new host. Why is a local volume not a network filesystem?

**Cause.** The local volume driver stores data on that host's filesystem. Moving the container schedules a new process. It does not copy the disk.

**Change.** A local volume is not a network filesystem. Another host needs a volume plugin or a remote filesystem that both nodes mount, and you have to choose that on purpose.

**Guard.** Data that must follow the container is on storage that is not tied to one node.

**Do not.** docker run the same volume name on a second host and expect the rows to be there.

## 120

**Question.** SELinux denies the container access to a bind mount. the app sees permission denied even though chmod is 777. What mount option labels the path for the container?

**Cause.** SELinux ignores chmod 777 when the file type is not a type the container may read. The denial is in the audit log, and the app sees permission denied.

**Change.** Relabel the bind mount for containers. :z is a shared container label. :Z is a private label for this container only. Prefer the narrower one.

**Guard.** The denial is gone without disabling SELinux.

**Do not.** setenforce 0.

## 121

**Question.** you docker cp a file in to hotfix prod. the next recreate loses it. Why is that not a release?

**Cause.** docker cp writes the container writable layer. The next recreate throws that layer away, so the hotfix is gone and it was never built, scanned, or reviewed.

**Change.** It is not a release. Ship a new image.

**Guard.** Production changes only by a new digest.

**Do not.** docker cp onto a live container and leave it.

## 122

**Question.** overlay2 shows a huge upper dir. the container is writing data that should have been a volume. How do you tell writable-layer growth from image size?

**Cause.** A huge overlay upper directory means the container is writing data that should have been a volume. Image size does not include that growth.

**Change.** docker ps -s shows the writable size. docker image history shows the image. du on the container's upper dir is the writable layer. Move the write path to a volume.

**Guard.** The image stays small and the data path is a volume you can name.

**Do not.** Rebuild the image and hope the upper dir shrinks. It will not. It is not in the image.

## 123

**Question.** a volume is shared with :ro. the app's migration step fails to write. Where do you allow writes, and where do you keep the mount read-only?

**Cause.** The mount is :ro, so the migration cannot write.

**Change.** Mount the data directory read-write for the migration. Keep code and config read-only. Do not flip the whole tree to read-write because one directory needs writes.

**Guard.** The process cannot modify its own image files, and it can write its data.

**Do not.** Remove :ro from every mount.

## 124

**Question.** You are choosing a named volume. When is it the right tool (database files that must outlive the container)? When is it the wrong tool (a path you need to edit from the host editor as yourself)?

**Cause.** A named volume is the right place for database files that must outlive the container.

**Change.** It is the wrong tool for a path you want to edit in the host editor as yourself. Use a bind mount for that dev loop.

**Guard.** Production data is a named volume. Dev source is a bind mount.

**Do not.** Use a named volume for live code reload.

## 125

**Question.** You are choosing a bind mount. When is it the right tool (live source in development)? When is it the wrong tool (the only copy of production data on a laptop path)?

**Cause.** A bind mount is the right tool for live source in development.

**Change.** It is the wrong tool for the only copy of production data on a laptop path. That data is a host file you can delete with the directory, and it will not exist on another machine.

**Guard.** Prod data is a named volume or a real disk. The bind mount is dev-only.

**Do not.** Bind-mount the production database directory from a home folder.

## 126

**Question.** You are choosing a tmpfs. When is it the right tool (secrets and scratch that must not hit disk)? When is it the wrong tool (anything you need after a restart)?

**Cause.** tmpfs is right for secrets and scratch that must not hit disk.

**Change.** It is wrong for anything you need after a restart. It is empty on the next start.

**Guard.** Secrets are rewritten at start. Durable data is a volume.

**Do not.** Put the database on tmpfs to 'make it fast'.

## 127

**Question.** You are choosing a anonymous volume. When is it the right tool (a mount the Dockerfile VOLUME created that you forgot about)? When is it the wrong tool (data you intend to back up, because you will not remember its id)?

**Cause.** An anonymous volume is what you get when a Dockerfile VOLUME has no name at run time. It is easy to forget. It is rarely the tool you meant.

**Change.** It is the wrong place for data you intend to back up, because the id is a long hash you will not remember. Use a named volume.

**Guard.** Every data volume in this compose file has a name.

**Do not.** Rely on the anonymous volume the base image created.

## 128

**Question.** two containers are on the default bridge and one tries to ping the other's name. DNS name resolution fails. Why does the default bridge not give service DNS, and what do you create instead?

**Cause.** The default bridge does not register container names with a DNS server. Ping by name fails. IP addresses on that bridge can still work, and they change.

**Change.** Create a user-defined network and attach both containers. They then resolve each other by name.

**Guard.** Containers on the app network resolve by service name. Nothing important is left on the default bridge.

**Do not.** Hard-code the other container's bridge IP.

## 129

**Question.** a container listens on 127.0.0.1:8080. -p 8080:8080 still does not accept traffic from the host's LAN path the way you expect. Where did the process bind, and what address must it bind to inside the namespace?

**Cause.** The process bound 127.0.0.1 inside its own network namespace. -p forwards to the container IP, not to the container's loopback. The host path never reaches the socket.

**Change.** Bind 0.0.0.0 (or the container's eth0 address) inside the namespace.

**Guard.** ss inside the container shows 0.0.0.0:8080, and the published port accepts a connection.

**Do not.** Publish a second port and keep the process on loopback.

## 130

**Question.** -p 8080:80 is published. another container on the same bridge still cannot use localhost:8080 to reach it. What address is the published port on, and what DNS name should the other container use?

**Cause.** localhost:8080 inside the other container is that other container, not the host and not you. The published port is on the host.

**Change.** The other container uses the service or container DNS name and the container port, here port 80, on the shared user-defined network.

**Guard.** Service-to-service traffic does not depend on a published host port.

**Do not.** Tell the other container to call localhost:8080.

## 131

**Question.** you use --network host. the app works and you have also given it the host's network namespace. What isolation did you drop, and which port conflict appears next?

**Cause.** --network host drops the container's network namespace. You gave it the host's interfaces, routes, and ports.

**Change.** The next failure is a port conflict with anything else on the host, including another container that also uses host networking. Use it only when the process must see host interfaces and you accept that.

**Guard.** Normal APIs stay on a bridge. Host networking is an exception with a reason.

**Do not.** Set host networking on every service to 'make DNS easier'.

## 132

**Question.** a user-defined bridge has an MTU of 1500 on a cloud VPC that is 1460 or less. TLS handshakes hang while small pings work. What symptom is that, and where do you set MTU?

**Cause.** Small pings pass. Full-size TLS segments do not. That is an MTU black hole: the bridge is 1500 and the VPC path is 1460 or less, and something in the path drops ICMP fragmentation-needed.

**Change.** Set the network MTU down, for example docker network create --opt com.docker.network.driver.mtu=1460. Match the path, do not guess upward.

**Guard.** A large TLS handshake to the outside succeeds from a container on that network.

**Do not.** Raise the bridge MTU.

## 133

**Question.** IPv6 is disabled and the app only binds v6. the port publish looks up but connections reset. What do you check with ss inside the container?

**Cause.** The process listens only on IPv6, and IPv6 is disabled or the publish is IPv4. The port looks published and connections reset.

**Change.** ss -lnt inside the container. You want 0.0.0.0:port, or a working dual stack. Then align the publish.

**Guard.** The listen address family and the publish address family match.

**Do not.** Restart the container without looking at the listen address.

## 134

**Question.** docker DNS is 127.0.0.11. a process that replaces resolv.conf with 8.8.8.8 can no longer resolve other compose service names. What did it break?

**Cause.** 127.0.0.11 is the embedded DNS on a user-defined network. Replacing resolv.conf with 8.8.8.8 removed the resolver that knows Compose service names.

**Change.** You broke service DNS. Keep the embedded resolver, or forward only the names it cannot answer. Do not overwrite resolv.conf with a public resolver if containers must find each other.

**Guard.** Service names resolve, and public names still resolve through the embedded DNS.

**Do not.** Hard-code 8.8.8.8 in the image.

## 135

**Question.** hairpin traffic to the published port from inside the same container fails. the app calls its own public URL. Why does that path differ from calling the other container by service name?

**Cause.** Hairpin to the host's published port from inside the same container leaves the namespace, hits docker-proxy or iptables, and is not routed back. Calling the other container by service name stays on the bridge and works.

**Change.** The app should call the other service by name. If it must call itself, call its own listen address, not the public URL, or set the network so hairpin is supported and test it.

**Guard.** Service-to-service calls use Docker DNS, not the published port.

**Do not.** Debug this as a firewall on the other container. The packet never got there.

## 136

**Question.** you open the container firewall with ufw on the host and forget Docker's iptables rules. published ports bypass the policy you thought you wrote. Where does Docker install its NAT rules relative to your host firewall?

**Cause.** Docker installs DNAT and FORWARD rules for published ports. Those rules sit ahead of the UFW policy people think is the firewall, so the published port is reachable anyway.

**Change.** Put host policy in the DOCKER-USER chain, which Docker leaves for you and does not overwrite. Do not disable the firewall and do not fight the DOCKER chain by flushing it.

**Guard.** A port you did not mean to publish is closed, and the rule that closes it is in DOCKER-USER.

**Do not.** Assume ufw deny incoming covers docker -p.

## 137

**Question.** --network none. the process cannot reach anything but loopback. When is that the right sandbox?

**Cause.** --network none leaves only loopback.

**Change.** That is the right sandbox for a batch job or a build step that must not phone home. It is the wrong sandbox for anything that calls a database or a webhook.

**Guard.** Jobs that should be offline use none. Services that call others do not.

**Do not.** Use none on the API to 'harden' it, then wonder why the database is unreachable.

## 138

**Question.** macvlan. the container has a LAN MAC and the host cannot ping it. What is the usual host-to-macvlan limitation?

**Cause.** macvlan puts the container on the LAN with its own MAC. The host cannot usually talk to that container through the same parent interface. The switch delivers the container's MAC out the wire, not back to the host.

**Change.** The usual limitation is host-to-container connectivity. Add a macvlan shim on the host if the host must be a peer, or do not use macvlan when the host must call the container.

**Guard.** You tested host-to-container before choosing macvlan.

**Do not.** Expect the host to ping the container because they share a NIC.

## 139

**Question.** a corporate proxy is required. apt inside the build fails and the running container also cannot reach the webhook. Which of build args, daemon config, and container env do you set? They are not the same knob.

**Cause.** Build, daemon pull, and the running process each have their own proxy setting. Setting one leaves the others failing.

**Change.** Build args (ARG HTTP_PROXY, or BuildKit's build args) cover apt during docker build. The daemon's systemd environment or config.json proxies cover pulls the engine makes. The container environment covers the running app's webhook. Set the one that matches the failure. A build arg does not become the app's runtime proxy unless you also put it in ENV, which you should not do with a credential-bearing proxy URL if you can avoid it.

**Guard.** Build, pull, and the running webhook each succeed, and you can say which knob fixed which.

**Do not.** Export HTTP_PROXY in one shell and assume build, daemon, and container all inherited it.

## 140

**Question.** Someone proposes the bridge network driver. When is it justified (single-host container-to-container with DNS on a user-defined network)? When is it a mistake (multi-host overlay or giving every container the host NIC)?

**Cause.** A user-defined bridge is justified for single-host container-to-container traffic with DNS.

**Change.** It is the wrong driver for multi-host Swarm overlay, and it is the wrong driver if the proposal is really 'give every container the host NIC'. That is host networking.

**Guard.** Single-host Compose stays on a bridge.

**Do not.** Use the default bridge and call it the same thing. The default bridge has no DNS.

## 141

**Question.** Someone proposes the host network driver. When is it justified (a packet-path tool that must see host interfaces and you accept the loss of isolation)? When is it a mistake (a normal API next to other APIs)?

**Cause.** Host networking is justified for a packet-path tool that must see host interfaces, and only if you accept the loss of isolation.

**Change.** It is a mistake for a normal API next to other APIs. You will collide on ports and you will have dropped the network namespace.

**Guard.** The exception is written next to the one container that needs it.

**Do not.** Set it on the web tier.

## 142

**Question.** Someone proposes the none network driver. When is it justified (a batch job that should have no network)? When is it a mistake (anything that must call a database)?

**Cause.** none is justified for a batch job that should have no network.

**Change.** It is a mistake for anything that must call a database.

**Guard.** Offline jobs use none. Everything else has a network you can name.

**Do not.** Use none and also a database URL.

## 143

**Question.** Someone proposes the overlay network driver. When is it justified (Swarm services across nodes)? When is it a mistake (a single-host compose file where a bridge is enough)?

**Cause.** Overlay is justified for Swarm services that have to talk across nodes.

**Change.** It is a mistake for a single-host Compose file. A bridge is enough and is easier to debug.

**Guard.** Overlay is only in the Swarm stack.

**Do not.** Add an overlay network to a one-machine compose file.

## 144

**Question.** Someone proposes the macvlan network driver. When is it justified (a legacy app that must be a first-class LAN citizen)? When is it a mistake (Kubernetes, which has its own CNI and will fight you)?

**Cause.** macvlan is justified for a legacy app that must be a first-class LAN citizen with its own MAC.

**Change.** It is a mistake on Kubernetes. The CNI owns the pod network and will fight a second MAC scheme you invent inside the container.

**Guard.** macvlan stays a Docker-only exception, not a Kubernetes design.

**Do not.** Run macvlan inside a pod because it worked in Compose.

## 145

**Question.** depends_on without a healthcheck. the API starts before Postgres accepts connections and crash-loops. What condition do you wait for, and why is depends_on alone only start order?

**Cause.** depends_on without a condition only waits until the dependency process has been started. Postgres can be started and still refusing connections. The API crash-loops.

**Change.** Wait for condition: service_healthy, and write a healthcheck that means 'accepts connections', not 'pid 1 exists'. depends_on alone is start order.

**Guard.** The API container is not created until the database check passes.

**Do not.** Add a sleep 5 in the API entrypoint and leave depends_on as it is.

## 146

**Question.** both services use the default network and published ports to talk. the API is configured with localhost as the database host. What hostname must the API use from inside its own network namespace?

**Cause.** Inside its network namespace, localhost is the API container. The database is a different namespace. Publishing both ports on the host does not change that.

**Change.** The API uses the Compose service name as the database hostname, on the shared network, and the container port, not the host port.

**Guard.** From the API container, getent hosts db returns the database container.

**Do not.** Set the database host to localhost because both ports are published.

## 147

**Question.** a compose file and a Dockerfile both set environment variables. the one you edited is not the one the process sees. What is the precedence of env_file, environment, and the image ENV?

**Cause.** You edited one of three sources. The process sees another.

**Change.** For variables inside the container, an explicit environment entry in the Compose file overrides env_file, which overrides the image ENV. Interpolation of the Compose file itself is different: it uses the shell and the Compose --env-file, not the service env_file. Know which of the two you edited.

**Guard.** docker compose config shows the value that will actually be set.

**Do not.** Change the Dockerfile ENV and assume the running Compose service picked it up. It will not, if environment or env_file overrides it.

## 148

**Question.** profiles are used for a debug sidecar. docker compose up does not start it and someone thinks the file is broken. How do you turn a profile on, and why is it off by default?

**Cause.** A profile is off unless you name it. docker compose up skipping the debug sidecar is the feature, not a broken file.

**Change.** Turn it on with docker compose --profile debug up. It is off by default so optional tools do not start, publish ports, or mount the socket in a normal up.

**Guard.** A normal up does not start the debug sidecar. A profile up does.

**Do not.** Remove the profile because the sidecar 'did not work'.

## 149

**Question.** you bind-mount over the image's entrypoint. a Windows checkout breaks the script. What did the mount hide?

**Cause.** The bind mount replaced the image's entrypoint with the host file. A Windows checkout often makes that file CRLF, so the kernel cannot find the interpreter.

**Change.** The mount hid the entrypoint the image was built with. Do not mount over it. Fix line endings if you must mount the script, and prefer the script baked into the image.

**Guard.** The running entrypoint is the one from the image unless you have a written reason to hide it.

**Do not.** Mount the repo over / and then debug a missing binary.

## 150

**Question.** compose project name differs between two directories. you get a second network and a second volume and the data looks 'lost'. What key isolates the project?

**Cause.** Compose prefixes networks and volumes with the project name. Two directories mean two project names, so you created a second volume and the data looks lost. It is on the other volume.

**Change.** The key is the project name: the name: field, COMPOSE_PROJECT_NAME, or the directory name by default.

**Guard.** Every environment you care about sets the project name on purpose.

**Do not.** Delete the 'empty' volume before you find the one that has the data.

## 151

**Question.** scale: 3 on a service that bind-mounts a single host port. the second replica fails to bind. What cannot be replicated that way?

**Cause.** A single published host port can be bound once. The second replica fails to bind it.

**Change.** A host port cannot be replicated that way. Scale a service that is reached on the Compose network, or stop publishing a fixed host port on a scaled service.

**Guard.** Replicas do not each demand the same host port.

**Do not.** Give each replica the same ports: 8080:8080.

## 152

**Question.** a secret is passed with environment instead of secrets. it is visible in docker inspect and in the process environ. What compose secret mount keeps it out of the image and out of inspect config?

**Cause.** An environment entry is in docker inspect and in the process environ. It is also easy to leak into logs.

**Change.** Use a Compose secret: a top-level secrets: entry and a service secrets: mount. The process reads the file, usually under /run/secrets/<name>. That value is not in the image and not in Config.Env.

**Guard.** inspect shows the secret source and not the secret value.

**Do not.** base64 the value into the Compose file and call it hidden.

## 153

**Question.** you docker compose down. named volumes survive. What flag deletes them, and why should that not be in the production muscle memory?

**Cause.** docker compose down removes containers and networks. Named volumes survive, which is why the database is still there.

**Change.** -v deletes the project's named volumes. That flag does not belong in production muscle memory. Production teardown should not be the command that drops data.

**Guard.** The documented prod stop command has no -v. Volume deletion is a separate, deliberate command.

**Do not.** Alias down to down -v.

## 154

**Question.** you docker compose down -v on a shared dev database volume. the team's data is gone. What should you have removed instead?

**Cause.** down -v removed the shared dev database volume. The team's data is gone.

**Change.** You should have removed the containers only: docker compose down, or stopped one service. Recreate from a backup if you have one. Do not run -v against a volume other people use.

**Guard.** Shared volumes are named, backed up, and not owned by a command in someone's shell history.

**Do not.** Run it again to 'reset', which deletes the next copy too.

## 155

**Question.** the compose file builds a different context than CI. local works and the pipeline image does not. What do you diff: the compose build section or the image that was actually pushed?

**Cause.** Local works because the local build context, Dockerfile, and .dockerignore are not the ones CI used. The pipeline image is a different build.

**Change.** Diff the compose build section (context, dockerfile, args, target) against CI, and then diff the digest that was actually pushed. The local image id is not the release.

**Guard.** CI and local produce the same digest from the same commit.

**Do not.** Compare only the Compose file's ports and environment.

## 156

**Question.** healthcheck interval is 30s and start_period is 0. a slow JVM is killed before it listens. Which timer has to cover startup?

**Cause.** interval is how often the check runs. start_period is how long failures do not count toward the retry limit. With start_period 0, a slow JVM fails the check before it listens and is marked unhealthy.

**Change.** start_period has to cover startup. Set it above the worst acceptable boot, and keep the check itself local.

**Guard.** A cold start becomes healthy without a restart.

**Do not.** Shorten the interval and kill the process faster.

## 157

**Question.** A compose stack is flaky. The current setting is `docker compose up`. Why is `docker compose up -d --build --wait` the thing you switch to, and what incident does it prevent?

**Cause.** docker compose up in the foreground, without a build and without a wait, races the first request against a stale image and an unfinished healthcheck.

**Change.** docker compose up -d --build --wait builds, detaches, and returns only when the healthchecks pass. It prevents serving traffic from an old image that is not ready yet.

**Guard.** The command you use in CI and in the documented local start is up -d --build --wait.

**Do not.** Start it, assume it worked, and send traffic.

## 158

**Question.** A compose stack is flaky. The current setting is `localhost in the app config`. Why is `the compose service name` the thing you switch to, and what incident does it prevent?

**Cause.** localhost in the app config points at the app container itself.

**Change.** Use the Compose service name. That stops the incident where the API 'cannot connect to the database' that is running next to it.

**Guard.** The config contains the service name, and a test resolves it inside the container.

**Do not.** Publish the database and keep localhost.

## 159

**Question.** A compose stack is flaky. The current setting is `depends_on: db`. Why is `depends_on with condition service_healthy` the thing you switch to, and what incident does it prevent?

**Cause.** depends_on: db only waits for the process to start.

**Change.** depends_on with condition: service_healthy waits until the database accepts connections. It prevents the API crash loop on a database that is up but not ready.

**Guard.** The database healthcheck is a real readiness check, and the API depends on it.

**Do not.** Add a sleep in the API.

## 160

**Question.** A compose stack is flaky. The current setting is `ports: 5432:5432 on the database`. Why is `expose only, and let the API use the compose network` the thing you switch to, and what incident does it prevent?

**Cause.** ports: 5432:5432 publishes Postgres on the host. The API does not need that to reach it, and the LAN now can.

**Change.** Expose the port on the Compose network only, and let the API use the service name. That prevents a database that is reachable from the network.

**Guard.** The host port scan does not show 5432. The API still connects.

**Do not.** Publish it so you can connect with a laptop client, and leave it that way.

## 161

**Question.** A compose stack is flaky. The current setting is `a restart: always on a migration container`. Why is `a one-shot service that must exit 0` the thing you switch to, and what incident does it prevent?

**Cause.** restart: always on a migration runs the migration again after it exits, including after a SQL error, and it can hold locks forever.

**Change.** A migration is a one-shot that must exit 0 and stay stopped. Use a service that is not restarted, or a Kubernetes Job. That prevents a failed migration from looping.

**Guard.** A non-zero migration stays failed and is not restarted.

**Do not.** always, because you always want the migration to have run.

## 162

**Question.** the container is --privileged. a container breakout becomes host root. What narrower capability or device did you actually need?

**Cause.** --privileged lifts the device, capability, and isolation limits. A container breakout is then host root.

**Change.** Name the narrower thing you needed: one capability such as NET_BIND_SERVICE, or one device such as /dev/net/tun. Add that. Do not add privileged.

**Guard.** The runtime config has no Privileged: true.

**Do not.** Use privileged because the precise grant was annoying to look up.

## 163

**Question.** cap_sys_admin is added. you have nearly privileged behavior with a friendlier flag. Why is that capability not a small grant?

**Cause.** CAP_SYS_ADMIN is the capability behind mount, many namespace operations, and a large set of escapes. It is close to privileged. The friendlier name is the trap.

**Change.** It is not a small grant. Do not add it to make one syscall work. Find the specific capability or change the program.

**Guard.** The capability list does not include SYS_ADMIN.

**Do not.** Add it and drop privileged, and call the container hardened.

## 164

**Question.** the socket /var/run/docker.sock is mounted in. the container can start a privileged sibling and own the host. What API did you just hand over?

**Cause.** You mounted the Docker Engine API. That socket is root-equivalent on the host. The container can create a privileged sibling and mount the host root.

**Change.** You handed over the Docker API. Remove the mount. If a CI job must build images, isolate that daemon or use a remote builder, and do not mount this socket into an app container.

**Guard.** No service mount has docker.sock on it.

**Do not.** Mount it read-only and call that safe. Read-only still lets the API create containers.

## 165

**Question.** a root process in the container with no user namespace. files it writes on a bind mount are root on the host. What does rootless or userns-remap change?

**Cause.** Without a user namespace, root in the container is root on the host. Files it writes on a bind mount are host-root owned.

**Change.** Rootless Docker, or userns-remap on the daemon, maps container root to an unprivileged host uid. Bind-mount ownership follows that map. Prefer running the process as non-root even after you turn the map on.

**Guard.** A file created by the container on a bind mount is not host uid 0.

**Do not.** Run as root and chmod the host path.

## 166

**Question.** seccomp is unconfined. syscalls the default profile would block are allowed. When, if ever, do you drop the default profile?

**Cause.** seccomp unconfined allows syscalls the default profile blocks.

**Change.** Almost never drop the default profile. The exception is a named syscall you have reviewed, added as a local profile, not a full unconfined switch.

**Guard.** The default profile stays on. Exceptions are a one-syscall patch.

**Do not.** Set unconfined because a program failed once and you did not read the denial.

## 167

**Question.** AppArmor or SELinux is disabled because it was noisy. the noise was a real denial. What do you change in the policy instead of disabling the LSM?

**Cause.** The noise was a denial. That is the LSM doing what you asked. Disabling AppArmor or SELinux removes the control for every process.

**Change.** Read the denial, then change the profile or the file label so the one action you intend is allowed. Do not set the profile to unconfined and do not disable the LSM.

**Guard.** The denial is allowed explicitly, and the LSM is still enforcing.

**Do not.** Set apparmor=unconfined or setenforce 0.

## 168

**Question.** the image runs apt-get upgrade at container start. startup is nondeterministic and a mirror outage takes prod down. Where do patches belong?

**Cause.** apt-get upgrade at container start makes startup depend on a mirror and on whatever the mirror serves today. A mirror outage takes production down, and two starts are not the same image.

**Change.** Patches belong in the image build, pinned, rebuilt on a schedule, and rolled like any other change.

**Guard.** Start does not touch the network for packages.

**Do not.** Upgrade on start so you are 'always patched'.

## 169

**Question.** trivy fails the build on a CVE in a package the app never uses. the base image is debian with a full userland. What smaller base removes the package instead of waiving the CVE?

**Cause.** The CVE is in a package the app never executes, because the base is a full Debian userland.

**Change.** Use a smaller base (distroless or a slim image that does not contain the package) so the finding disappears. A waiver leaves the package for the next CVE.

**Guard.** The runtime image does not contain the unused package.

**Do not.** Waive the CVE and keep the full distribution.

## 170

**Question.** read-only root filesystem. the app crashes because it writes /tmp. What tmpfs do you add, and what does the read-only root still buy you?

**Cause.** The root filesystem is read-only and the app writes /tmp, so it crashes.

**Change.** Add a tmpfs on /tmp (and any other scratch path the app documents). The read-only root still stops the process from changing its own binaries and libraries.

**Guard.** The root is read-only and the scratch path is a tmpfs.

**Do not.** Turn read-only off.

## 171

**Question.** no-new-privileges is unset and a setuid binary is in the image. a user in the container can gain the file owner's privileges. Which flag blocks that transition?

**Cause.** A setuid binary can raise the caller's privileges to the file owner. no-new-privileges is unset, so that transition is allowed.

**Change.** Set --security-opt no-new-privileges (Kubernetes securityContext.allowPrivilegeEscalation: false). That blocks the setuid transition.

**Guard.** The flag is on, and there is no setuid binary in the image either.

**Do not.** Delete the flag because a program needed setuid. Remove the setuid bit instead.

## 172

**Question.** You enable USER nonroot. What class of incident does it stop (accidental root writes and a class of privileged escapes)? What does it not stop (kernel exploits or a mounted docker socket)?

**Cause.** USER nonroot stops accidental root writes and a class of escapes that need root inside the container.

**Change.** It does not stop a kernel exploit, and it does not matter if the Docker socket is mounted. The socket is root on the host regardless of USER.

**Guard.** The process is non-root, and the socket is not mounted.

**Do not.** Treat USER as the whole security story.

## 173

**Question.** You enable --cap-drop ALL then add back. What class of incident does it stop (the default capability set)? What does it not stop (misconfiguration of the volume you mounted from the host)?

**Cause.** --cap-drop ALL, then adding back the few you need, removes the default capability set.

**Change.** It does not stop a bad host mount. A bind mount of the host root or the Docker socket does not require extra capabilities to be abused from a process that can write to them.

**Guard.** Capabilities are dropped, and host mounts are reviewed separately.

**Do not.** Drop capabilities and mount the host root read-write.

## 174

**Question.** You enable read-only root. What class of incident does it stop (tampering with the image filesystem at runtime)? What does it not stop (a writable volume you also mounted)?

**Cause.** A read-only root stops the process from tampering with the image filesystem at runtime.

**Change.** It does not stop writes to a volume you also mounted read-write. Put only data there.

**Guard.** Code paths are read-only. The data volume is the only writable mount.

**Do not.** Mount the whole root as a volume and also set read-only.

## 175

**Question.** You enable default seccomp. What class of incident does it stop (many uncommon syscalls)? What does it not stop (a vulnerable app protocol on a normal syscall)?

**Cause.** The default seccomp profile blocks many uncommon and historically abused syscalls.

**Change.** It does not stop a vulnerable application protocol that only uses normal syscalls such as read, write, and connect.

**Guard.** The default profile stays on, and the app is still patched.

**Do not.** Expect seccomp to stop an RCE in the application.

## 176

**Question.** You enable pinning by digest. What class of incident does it stop (a tag moving under you)? What does it not stop (a CVE that was already in that digest)?

**Cause.** Pinning by digest stops a tag from moving under you.

**Change.** It does not remove a CVE that is already in that digest. You still have to rebuild and move the pin when you want the patch.

**Guard.** The digest is pinned, and there is a process that bumps it for patches.

**Do not.** Pin and never rebuild.

## 1286

**Question.** Service checkout API: CI and a laptop produce different image digests from the same commit. One of them is not sending the lockfile because of a different .dockerignore. How do you prove which context each build used, and what do you pin so the digest is a function of the commit?

**Cause.** checkout API builds on a laptop and in CI from the same commit produce different digests because the .dockerignore files differ and one context omits the lockfile.

**Change.** Diff the two contexts. docker build --progress=plain shows what was sent. Pin the build so the digest is a function of the commit: same context, same lockfile, base image by digest.

**Guard.** CI and a clean local build of the same commit match digests.

**Do not.** Ship the laptop image because it worked.

## 1287

**Question.** Service invoice worker: CI and a laptop produce different image digests from the same commit. One of them is not sending the lockfile because of a different .dockerignore. How do you prove which context each build used, and what do you pin so the digest is a function of the commit?

**Cause.** invoice worker builds on a laptop and in CI from the same commit produce different digests because the .dockerignore files differ and one context omits the lockfile.

**Change.** Diff the two contexts. docker build --progress=plain shows what was sent. Pin the build so the digest is a function of the commit: same context, same lockfile, base image by digest.

**Guard.** CI and a clean local build of the same commit match digests.

**Do not.** Ship the laptop image because it worked.

## 1288

**Question.** Service session service: CI and a laptop produce different image digests from the same commit. One of them is not sending the lockfile because of a different .dockerignore. How do you prove which context each build used, and what do you pin so the digest is a function of the commit?

**Cause.** session service builds on a laptop and in CI from the same commit produce different digests because the .dockerignore files differ and one context omits the lockfile.

**Change.** Diff the two contexts. docker build --progress=plain shows what was sent. Pin the build so the digest is a function of the commit: same context, same lockfile, base image by digest.

**Guard.** CI and a clean local build of the same commit match digests.

**Do not.** Ship the laptop image because it worked.

## 1289

**Question.** Service search indexer: CI and a laptop produce different image digests from the same commit. One of them is not sending the lockfile because of a different .dockerignore. How do you prove which context each build used, and what do you pin so the digest is a function of the commit?

**Cause.** search indexer builds on a laptop and in CI from the same commit produce different digests because the .dockerignore files differ and one context omits the lockfile.

**Change.** Diff the two contexts. docker build --progress=plain shows what was sent. Pin the build so the digest is a function of the commit: same context, same lockfile, base image by digest.

**Guard.** CI and a clean local build of the same commit match digests.

**Do not.** Ship the laptop image because it worked.

## 1290

**Question.** Service webhook receiver: CI and a laptop produce different image digests from the same commit. One of them is not sending the lockfile because of a different .dockerignore. How do you prove which context each build used, and what do you pin so the digest is a function of the commit?

**Cause.** webhook receiver builds on a laptop and in CI from the same commit produce different digests because the .dockerignore files differ and one context omits the lockfile.

**Change.** Diff the two contexts. docker build --progress=plain shows what was sent. Pin the build so the digest is a function of the commit: same context, same lockfile, base image by digest.

**Guard.** CI and a clean local build of the same commit match digests.

**Do not.** Ship the laptop image because it worked.

## 1291

**Question.** Service report exporter: CI and a laptop produce different image digests from the same commit. One of them is not sending the lockfile because of a different .dockerignore. How do you prove which context each build used, and what do you pin so the digest is a function of the commit?

**Cause.** report exporter builds on a laptop and in CI from the same commit produce different digests because the .dockerignore files differ and one context omits the lockfile.

**Change.** Diff the two contexts. docker build --progress=plain shows what was sent. Pin the build so the digest is a function of the commit: same context, same lockfile, base image by digest.

**Guard.** CI and a clean local build of the same commit match digests.

**Do not.** Ship the laptop image because it worked.

## 1292

**Question.** Service auth gateway: CI and a laptop produce different image digests from the same commit. One of them is not sending the lockfile because of a different .dockerignore. How do you prove which context each build used, and what do you pin so the digest is a function of the commit?

**Cause.** auth gateway builds on a laptop and in CI from the same commit produce different digests because the .dockerignore files differ and one context omits the lockfile.

**Change.** Diff the two contexts. docker build --progress=plain shows what was sent. Pin the build so the digest is a function of the commit: same context, same lockfile, base image by digest.

**Guard.** CI and a clean local build of the same commit match digests.

**Do not.** Ship the laptop image because it worked.

## 1293

**Question.** Service image resizer: CI and a laptop produce different image digests from the same commit. One of them is not sending the lockfile because of a different .dockerignore. How do you prove which context each build used, and what do you pin so the digest is a function of the commit?

**Cause.** image resizer builds on a laptop and in CI from the same commit produce different digests because the .dockerignore files differ and one context omits the lockfile.

**Change.** Diff the two contexts. docker build --progress=plain shows what was sent. Pin the build so the digest is a function of the commit: same context, same lockfile, base image by digest.

**Guard.** CI and a clean local build of the same commit match digests.

**Do not.** Ship the laptop image because it worked.

## 1294

**Question.** Service billing consumer: CI and a laptop produce different image digests from the same commit. One of them is not sending the lockfile because of a different .dockerignore. How do you prove which context each build used, and what do you pin so the digest is a function of the commit?

**Cause.** billing consumer builds on a laptop and in CI from the same commit produce different digests because the .dockerignore files differ and one context omits the lockfile.

**Change.** Diff the two contexts. docker build --progress=plain shows what was sent. Pin the build so the digest is a function of the commit: same context, same lockfile, base image by digest.

**Guard.** CI and a clean local build of the same commit match digests.

**Do not.** Ship the laptop image because it worked.

## 1295

**Question.** Service notification sender: CI and a laptop produce different image digests from the same commit. One of them is not sending the lockfile because of a different .dockerignore. How do you prove which context each build used, and what do you pin so the digest is a function of the commit?

**Cause.** notification sender builds on a laptop and in CI from the same commit produce different digests because the .dockerignore files differ and one context omits the lockfile.

**Change.** Diff the two contexts. docker build --progress=plain shows what was sent. Pin the build so the digest is a function of the commit: same context, same lockfile, base image by digest.

**Guard.** CI and a clean local build of the same commit match digests.

**Do not.** Ship the laptop image because it worked.

## 1296

**Question.** Service graphql gateway: CI and a laptop produce different image digests from the same commit. One of them is not sending the lockfile because of a different .dockerignore. How do you prove which context each build used, and what do you pin so the digest is a function of the commit?

**Cause.** graphql gateway builds on a laptop and in CI from the same commit produce different digests because the .dockerignore files differ and one context omits the lockfile.

**Change.** Diff the two contexts. docker build --progress=plain shows what was sent. Pin the build so the digest is a function of the commit: same context, same lockfile, base image by digest.

**Guard.** CI and a clean local build of the same commit match digests.

**Do not.** Ship the laptop image because it worked.

## 1297

**Question.** Service feature-flag service: CI and a laptop produce different image digests from the same commit. One of them is not sending the lockfile because of a different .dockerignore. How do you prove which context each build used, and what do you pin so the digest is a function of the commit?

**Cause.** feature-flag service builds on a laptop and in CI from the same commit produce different digests because the .dockerignore files differ and one context omits the lockfile.

**Change.** Diff the two contexts. docker build --progress=plain shows what was sent. Pin the build so the digest is a function of the commit: same context, same lockfile, base image by digest.

**Guard.** CI and a clean local build of the same commit match digests.

**Do not.** Ship the laptop image because it worked.

## 1298

**Question.** Service audit logger: CI and a laptop produce different image digests from the same commit. One of them is not sending the lockfile because of a different .dockerignore. How do you prove which context each build used, and what do you pin so the digest is a function of the commit?

**Cause.** audit logger builds on a laptop and in CI from the same commit produce different digests because the .dockerignore files differ and one context omits the lockfile.

**Change.** Diff the two contexts. docker build --progress=plain shows what was sent. Pin the build so the digest is a function of the commit: same context, same lockfile, base image by digest.

**Guard.** CI and a clean local build of the same commit match digests.

**Do not.** Ship the laptop image because it worked.

## 1299

**Question.** Service pdf renderer: CI and a laptop produce different image digests from the same commit. One of them is not sending the lockfile because of a different .dockerignore. How do you prove which context each build used, and what do you pin so the digest is a function of the commit?

**Cause.** pdf renderer builds on a laptop and in CI from the same commit produce different digests because the .dockerignore files differ and one context omits the lockfile.

**Change.** Diff the two contexts. docker build --progress=plain shows what was sent. Pin the build so the digest is a function of the commit: same context, same lockfile, base image by digest.

**Guard.** CI and a clean local build of the same commit match digests.

**Do not.** Ship the laptop image because it worked.

## 1300

**Question.** Service catalog API: CI and a laptop produce different image digests from the same commit. One of them is not sending the lockfile because of a different .dockerignore. How do you prove which context each build used, and what do you pin so the digest is a function of the commit?

**Cause.** catalog API builds on a laptop and in CI from the same commit produce different digests because the .dockerignore files differ and one context omits the lockfile.

**Change.** Diff the two contexts. docker build --progress=plain shows what was sent. Pin the build so the digest is a function of the commit: same context, same lockfile, base image by digest.

**Guard.** CI and a clean local build of the same commit match digests.

**Do not.** Ship the laptop image because it worked.

## 1301

**Question.** Service checkout API: the running container does not contain the commit you think you deployed. The orchestrator pulled :latest and the registry tag moved after the deploy. Which reference should have been in the manifest, and how do you find the digest that is actually running?

**Cause.** checkout API is running whatever :latest pointed at, not the commit you think you deployed. The tag moved after the deploy.

**Change.** Put the digest in the manifest. Find the running digest in the container status and compare it to the release record.

**Guard.** The running imageID is the digest CI produced for that commit.

**Do not.** Redeploy :latest and call it the commit.

## 1302

**Question.** Service invoice worker: the running container does not contain the commit you think you deployed. The orchestrator pulled :latest and the registry tag moved after the deploy. Which reference should have been in the manifest, and how do you find the digest that is actually running?

**Cause.** invoice worker is running whatever :latest pointed at, not the commit you think you deployed. The tag moved after the deploy.

**Change.** Put the digest in the manifest. Find the running digest in the container status and compare it to the release record.

**Guard.** The running imageID is the digest CI produced for that commit.

**Do not.** Redeploy :latest and call it the commit.

## 1303

**Question.** Service session service: the running container does not contain the commit you think you deployed. The orchestrator pulled :latest and the registry tag moved after the deploy. Which reference should have been in the manifest, and how do you find the digest that is actually running?

**Cause.** session service is running whatever :latest pointed at, not the commit you think you deployed. The tag moved after the deploy.

**Change.** Put the digest in the manifest. Find the running digest in the container status and compare it to the release record.

**Guard.** The running imageID is the digest CI produced for that commit.

**Do not.** Redeploy :latest and call it the commit.

## 1304

**Question.** Service search indexer: the running container does not contain the commit you think you deployed. The orchestrator pulled :latest and the registry tag moved after the deploy. Which reference should have been in the manifest, and how do you find the digest that is actually running?

**Cause.** search indexer is running whatever :latest pointed at, not the commit you think you deployed. The tag moved after the deploy.

**Change.** Put the digest in the manifest. Find the running digest in the container status and compare it to the release record.

**Guard.** The running imageID is the digest CI produced for that commit.

**Do not.** Redeploy :latest and call it the commit.

## 1305

**Question.** Service webhook receiver: the running container does not contain the commit you think you deployed. The orchestrator pulled :latest and the registry tag moved after the deploy. Which reference should have been in the manifest, and how do you find the digest that is actually running?

**Cause.** webhook receiver is running whatever :latest pointed at, not the commit you think you deployed. The tag moved after the deploy.

**Change.** Put the digest in the manifest. Find the running digest in the container status and compare it to the release record.

**Guard.** The running imageID is the digest CI produced for that commit.

**Do not.** Redeploy :latest and call it the commit.

## 1306

**Question.** Service report exporter: the running container does not contain the commit you think you deployed. The orchestrator pulled :latest and the registry tag moved after the deploy. Which reference should have been in the manifest, and how do you find the digest that is actually running?

**Cause.** report exporter is running whatever :latest pointed at, not the commit you think you deployed. The tag moved after the deploy.

**Change.** Put the digest in the manifest. Find the running digest in the container status and compare it to the release record.

**Guard.** The running imageID is the digest CI produced for that commit.

**Do not.** Redeploy :latest and call it the commit.

## 1307

**Question.** Service auth gateway: the running container does not contain the commit you think you deployed. The orchestrator pulled :latest and the registry tag moved after the deploy. Which reference should have been in the manifest, and how do you find the digest that is actually running?

**Cause.** auth gateway is running whatever :latest pointed at, not the commit you think you deployed. The tag moved after the deploy.

**Change.** Put the digest in the manifest. Find the running digest in the container status and compare it to the release record.

**Guard.** The running imageID is the digest CI produced for that commit.

**Do not.** Redeploy :latest and call it the commit.

## 1308

**Question.** Service image resizer: the running container does not contain the commit you think you deployed. The orchestrator pulled :latest and the registry tag moved after the deploy. Which reference should have been in the manifest, and how do you find the digest that is actually running?

**Cause.** image resizer is running whatever :latest pointed at, not the commit you think you deployed. The tag moved after the deploy.

**Change.** Put the digest in the manifest. Find the running digest in the container status and compare it to the release record.

**Guard.** The running imageID is the digest CI produced for that commit.

**Do not.** Redeploy :latest and call it the commit.

## 1309

**Question.** Service billing consumer: the running container does not contain the commit you think you deployed. The orchestrator pulled :latest and the registry tag moved after the deploy. Which reference should have been in the manifest, and how do you find the digest that is actually running?

**Cause.** billing consumer is running whatever :latest pointed at, not the commit you think you deployed. The tag moved after the deploy.

**Change.** Put the digest in the manifest. Find the running digest in the container status and compare it to the release record.

**Guard.** The running imageID is the digest CI produced for that commit.

**Do not.** Redeploy :latest and call it the commit.

## 1310

**Question.** Service notification sender: the running container does not contain the commit you think you deployed. The orchestrator pulled :latest and the registry tag moved after the deploy. Which reference should have been in the manifest, and how do you find the digest that is actually running?

**Cause.** notification sender is running whatever :latest pointed at, not the commit you think you deployed. The tag moved after the deploy.

**Change.** Put the digest in the manifest. Find the running digest in the container status and compare it to the release record.

**Guard.** The running imageID is the digest CI produced for that commit.

**Do not.** Redeploy :latest and call it the commit.

## 1311

**Question.** Service graphql gateway: the running container does not contain the commit you think you deployed. The orchestrator pulled :latest and the registry tag moved after the deploy. Which reference should have been in the manifest, and how do you find the digest that is actually running?

**Cause.** graphql gateway is running whatever :latest pointed at, not the commit you think you deployed. The tag moved after the deploy.

**Change.** Put the digest in the manifest. Find the running digest in the container status and compare it to the release record.

**Guard.** The running imageID is the digest CI produced for that commit.

**Do not.** Redeploy :latest and call it the commit.

## 1312

**Question.** Service feature-flag service: the running container does not contain the commit you think you deployed. The orchestrator pulled :latest and the registry tag moved after the deploy. Which reference should have been in the manifest, and how do you find the digest that is actually running?

**Cause.** feature-flag service is running whatever :latest pointed at, not the commit you think you deployed. The tag moved after the deploy.

**Change.** Put the digest in the manifest. Find the running digest in the container status and compare it to the release record.

**Guard.** The running imageID is the digest CI produced for that commit.

**Do not.** Redeploy :latest and call it the commit.

## 1313

**Question.** Service audit logger: the running container does not contain the commit you think you deployed. The orchestrator pulled :latest and the registry tag moved after the deploy. Which reference should have been in the manifest, and how do you find the digest that is actually running?

**Cause.** audit logger is running whatever :latest pointed at, not the commit you think you deployed. The tag moved after the deploy.

**Change.** Put the digest in the manifest. Find the running digest in the container status and compare it to the release record.

**Guard.** The running imageID is the digest CI produced for that commit.

**Do not.** Redeploy :latest and call it the commit.

## 1314

**Question.** Service pdf renderer: the running container does not contain the commit you think you deployed. The orchestrator pulled :latest and the registry tag moved after the deploy. Which reference should have been in the manifest, and how do you find the digest that is actually running?

**Cause.** pdf renderer is running whatever :latest pointed at, not the commit you think you deployed. The tag moved after the deploy.

**Change.** Put the digest in the manifest. Find the running digest in the container status and compare it to the release record.

**Guard.** The running imageID is the digest CI produced for that commit.

**Do not.** Redeploy :latest and call it the commit.

## 1315

**Question.** Service catalog API: the running container does not contain the commit you think you deployed. The orchestrator pulled :latest and the registry tag moved after the deploy. Which reference should have been in the manifest, and how do you find the digest that is actually running?

**Cause.** catalog API is running whatever :latest pointed at, not the commit you think you deployed. The tag moved after the deploy.

**Change.** Put the digest in the manifest. Find the running digest in the container status and compare it to the release record.

**Guard.** The running imageID is the digest CI produced for that commit.

**Do not.** Redeploy :latest and call it the commit.

## 1316

**Question.** Service checkout API: docker logs is empty while users see errors. The process writes to a file under /var/log inside the container. What has to change so the platform log collector sees the errors without a sidecar tailing a file you forget to rotate?

**Cause.** checkout API writes errors to a file under /var/log. docker logs reads stdout and stderr, so the outage is invisible.

**Change.** Log to stdout from the process. A logging driver can ship that. A sidecar tail is a workaround, and the file still needs rotation.

**Guard.** The errors users see are in docker logs.

**Do not.** Change the logging driver and leave the process writing a file.

## 1317

**Question.** Service invoice worker: docker logs is empty while users see errors. The process writes to a file under /var/log inside the container. What has to change so the platform log collector sees the errors without a sidecar tailing a file you forget to rotate?

**Cause.** invoice worker writes errors to a file under /var/log. docker logs reads stdout and stderr, so the outage is invisible.

**Change.** Log to stdout from the process. A logging driver can ship that. A sidecar tail is a workaround, and the file still needs rotation.

**Guard.** The errors users see are in docker logs.

**Do not.** Change the logging driver and leave the process writing a file.

## 1318

**Question.** Service session service: docker logs is empty while users see errors. The process writes to a file under /var/log inside the container. What has to change so the platform log collector sees the errors without a sidecar tailing a file you forget to rotate?

**Cause.** session service writes errors to a file under /var/log. docker logs reads stdout and stderr, so the outage is invisible.

**Change.** Log to stdout from the process. A logging driver can ship that. A sidecar tail is a workaround, and the file still needs rotation.

**Guard.** The errors users see are in docker logs.

**Do not.** Change the logging driver and leave the process writing a file.

## 1319

**Question.** Service search indexer: docker logs is empty while users see errors. The process writes to a file under /var/log inside the container. What has to change so the platform log collector sees the errors without a sidecar tailing a file you forget to rotate?

**Cause.** search indexer writes errors to a file under /var/log. docker logs reads stdout and stderr, so the outage is invisible.

**Change.** Log to stdout from the process. A logging driver can ship that. A sidecar tail is a workaround, and the file still needs rotation.

**Guard.** The errors users see are in docker logs.

**Do not.** Change the logging driver and leave the process writing a file.

## 1320

**Question.** Service webhook receiver: docker logs is empty while users see errors. The process writes to a file under /var/log inside the container. What has to change so the platform log collector sees the errors without a sidecar tailing a file you forget to rotate?

**Cause.** webhook receiver writes errors to a file under /var/log. docker logs reads stdout and stderr, so the outage is invisible.

**Change.** Log to stdout from the process. A logging driver can ship that. A sidecar tail is a workaround, and the file still needs rotation.

**Guard.** The errors users see are in docker logs.

**Do not.** Change the logging driver and leave the process writing a file.

## 1321

**Question.** Service report exporter: docker logs is empty while users see errors. The process writes to a file under /var/log inside the container. What has to change so the platform log collector sees the errors without a sidecar tailing a file you forget to rotate?

**Cause.** report exporter writes errors to a file under /var/log. docker logs reads stdout and stderr, so the outage is invisible.

**Change.** Log to stdout from the process. A logging driver can ship that. A sidecar tail is a workaround, and the file still needs rotation.

**Guard.** The errors users see are in docker logs.

**Do not.** Change the logging driver and leave the process writing a file.

## 1322

**Question.** Service auth gateway: docker logs is empty while users see errors. The process writes to a file under /var/log inside the container. What has to change so the platform log collector sees the errors without a sidecar tailing a file you forget to rotate?

**Cause.** auth gateway writes errors to a file under /var/log. docker logs reads stdout and stderr, so the outage is invisible.

**Change.** Log to stdout from the process. A logging driver can ship that. A sidecar tail is a workaround, and the file still needs rotation.

**Guard.** The errors users see are in docker logs.

**Do not.** Change the logging driver and leave the process writing a file.

## 1323

**Question.** Service image resizer: docker logs is empty while users see errors. The process writes to a file under /var/log inside the container. What has to change so the platform log collector sees the errors without a sidecar tailing a file you forget to rotate?

**Cause.** image resizer writes errors to a file under /var/log. docker logs reads stdout and stderr, so the outage is invisible.

**Change.** Log to stdout from the process. A logging driver can ship that. A sidecar tail is a workaround, and the file still needs rotation.

**Guard.** The errors users see are in docker logs.

**Do not.** Change the logging driver and leave the process writing a file.

## 1324

**Question.** Service billing consumer: docker logs is empty while users see errors. The process writes to a file under /var/log inside the container. What has to change so the platform log collector sees the errors without a sidecar tailing a file you forget to rotate?

**Cause.** billing consumer writes errors to a file under /var/log. docker logs reads stdout and stderr, so the outage is invisible.

**Change.** Log to stdout from the process. A logging driver can ship that. A sidecar tail is a workaround, and the file still needs rotation.

**Guard.** The errors users see are in docker logs.

**Do not.** Change the logging driver and leave the process writing a file.

## 1325

**Question.** Service notification sender: docker logs is empty while users see errors. The process writes to a file under /var/log inside the container. What has to change so the platform log collector sees the errors without a sidecar tailing a file you forget to rotate?

**Cause.** notification sender writes errors to a file under /var/log. docker logs reads stdout and stderr, so the outage is invisible.

**Change.** Log to stdout from the process. A logging driver can ship that. A sidecar tail is a workaround, and the file still needs rotation.

**Guard.** The errors users see are in docker logs.

**Do not.** Change the logging driver and leave the process writing a file.

## 1326

**Question.** Service graphql gateway: docker logs is empty while users see errors. The process writes to a file under /var/log inside the container. What has to change so the platform log collector sees the errors without a sidecar tailing a file you forget to rotate?

**Cause.** graphql gateway writes errors to a file under /var/log. docker logs reads stdout and stderr, so the outage is invisible.

**Change.** Log to stdout from the process. A logging driver can ship that. A sidecar tail is a workaround, and the file still needs rotation.

**Guard.** The errors users see are in docker logs.

**Do not.** Change the logging driver and leave the process writing a file.

## 1327

**Question.** Service feature-flag service: docker logs is empty while users see errors. The process writes to a file under /var/log inside the container. What has to change so the platform log collector sees the errors without a sidecar tailing a file you forget to rotate?

**Cause.** feature-flag service writes errors to a file under /var/log. docker logs reads stdout and stderr, so the outage is invisible.

**Change.** Log to stdout from the process. A logging driver can ship that. A sidecar tail is a workaround, and the file still needs rotation.

**Guard.** The errors users see are in docker logs.

**Do not.** Change the logging driver and leave the process writing a file.

## 1328

**Question.** Service audit logger: docker logs is empty while users see errors. The process writes to a file under /var/log inside the container. What has to change so the platform log collector sees the errors without a sidecar tailing a file you forget to rotate?

**Cause.** audit logger writes errors to a file under /var/log. docker logs reads stdout and stderr, so the outage is invisible.

**Change.** Log to stdout from the process. A logging driver can ship that. A sidecar tail is a workaround, and the file still needs rotation.

**Guard.** The errors users see are in docker logs.

**Do not.** Change the logging driver and leave the process writing a file.

## 1329

**Question.** Service pdf renderer: docker logs is empty while users see errors. The process writes to a file under /var/log inside the container. What has to change so the platform log collector sees the errors without a sidecar tailing a file you forget to rotate?

**Cause.** pdf renderer writes errors to a file under /var/log. docker logs reads stdout and stderr, so the outage is invisible.

**Change.** Log to stdout from the process. A logging driver can ship that. A sidecar tail is a workaround, and the file still needs rotation.

**Guard.** The errors users see are in docker logs.

**Do not.** Change the logging driver and leave the process writing a file.

## 1330

**Question.** Service catalog API: docker logs is empty while users see errors. The process writes to a file under /var/log inside the container. What has to change so the platform log collector sees the errors without a sidecar tailing a file you forget to rotate?

**Cause.** catalog API writes errors to a file under /var/log. docker logs reads stdout and stderr, so the outage is invisible.

**Change.** Log to stdout from the process. A logging driver can ship that. A sidecar tail is a workaround, and the file still needs rotation.

**Guard.** The errors users see are in docker logs.

**Do not.** Change the logging driver and leave the process writing a file.

## 1331

**Question.** Service checkout API: docker stop hangs until SIGKILL and in-flight work is lost. PID 1 is a shell script that does not exec the app. What process tree do you want, and how do you test signal handling before the next release?

**Cause.** checkout API ignores SIGTERM because PID 1 is a shell script that does not exec the app. docker stop waits, then SIGKILL, and in-flight work is lost.

**Change.** exec the app so it is PID 1 and handles SIGTERM. Test a stop before the next release.

**Guard.** A stop test exits before the grace period and drains requests.

**Do not.** Lengthen the stop timeout and leave the shell as PID 1.

## 1332

**Question.** Service invoice worker: docker stop hangs until SIGKILL and in-flight work is lost. PID 1 is a shell script that does not exec the app. What process tree do you want, and how do you test signal handling before the next release?

**Cause.** invoice worker ignores SIGTERM because PID 1 is a shell script that does not exec the app. docker stop waits, then SIGKILL, and in-flight work is lost.

**Change.** exec the app so it is PID 1 and handles SIGTERM. Test a stop before the next release.

**Guard.** A stop test exits before the grace period and drains requests.

**Do not.** Lengthen the stop timeout and leave the shell as PID 1.

## 1333

**Question.** Service session service: docker stop hangs until SIGKILL and in-flight work is lost. PID 1 is a shell script that does not exec the app. What process tree do you want, and how do you test signal handling before the next release?

**Cause.** session service ignores SIGTERM because PID 1 is a shell script that does not exec the app. docker stop waits, then SIGKILL, and in-flight work is lost.

**Change.** exec the app so it is PID 1 and handles SIGTERM. Test a stop before the next release.

**Guard.** A stop test exits before the grace period and drains requests.

**Do not.** Lengthen the stop timeout and leave the shell as PID 1.

## 1334

**Question.** Service search indexer: docker stop hangs until SIGKILL and in-flight work is lost. PID 1 is a shell script that does not exec the app. What process tree do you want, and how do you test signal handling before the next release?

**Cause.** search indexer ignores SIGTERM because PID 1 is a shell script that does not exec the app. docker stop waits, then SIGKILL, and in-flight work is lost.

**Change.** exec the app so it is PID 1 and handles SIGTERM. Test a stop before the next release.

**Guard.** A stop test exits before the grace period and drains requests.

**Do not.** Lengthen the stop timeout and leave the shell as PID 1.

## 1335

**Question.** Service webhook receiver: docker stop hangs until SIGKILL and in-flight work is lost. PID 1 is a shell script that does not exec the app. What process tree do you want, and how do you test signal handling before the next release?

**Cause.** webhook receiver ignores SIGTERM because PID 1 is a shell script that does not exec the app. docker stop waits, then SIGKILL, and in-flight work is lost.

**Change.** exec the app so it is PID 1 and handles SIGTERM. Test a stop before the next release.

**Guard.** A stop test exits before the grace period and drains requests.

**Do not.** Lengthen the stop timeout and leave the shell as PID 1.

## 1336

**Question.** Service report exporter: docker stop hangs until SIGKILL and in-flight work is lost. PID 1 is a shell script that does not exec the app. What process tree do you want, and how do you test signal handling before the next release?

**Cause.** report exporter ignores SIGTERM because PID 1 is a shell script that does not exec the app. docker stop waits, then SIGKILL, and in-flight work is lost.

**Change.** exec the app so it is PID 1 and handles SIGTERM. Test a stop before the next release.

**Guard.** A stop test exits before the grace period and drains requests.

**Do not.** Lengthen the stop timeout and leave the shell as PID 1.

## 1337

**Question.** Service auth gateway: docker stop hangs until SIGKILL and in-flight work is lost. PID 1 is a shell script that does not exec the app. What process tree do you want, and how do you test signal handling before the next release?

**Cause.** auth gateway ignores SIGTERM because PID 1 is a shell script that does not exec the app. docker stop waits, then SIGKILL, and in-flight work is lost.

**Change.** exec the app so it is PID 1 and handles SIGTERM. Test a stop before the next release.

**Guard.** A stop test exits before the grace period and drains requests.

**Do not.** Lengthen the stop timeout and leave the shell as PID 1.

## 1338

**Question.** Service image resizer: docker stop hangs until SIGKILL and in-flight work is lost. PID 1 is a shell script that does not exec the app. What process tree do you want, and how do you test signal handling before the next release?

**Cause.** image resizer ignores SIGTERM because PID 1 is a shell script that does not exec the app. docker stop waits, then SIGKILL, and in-flight work is lost.

**Change.** exec the app so it is PID 1 and handles SIGTERM. Test a stop before the next release.

**Guard.** A stop test exits before the grace period and drains requests.

**Do not.** Lengthen the stop timeout and leave the shell as PID 1.

## 1339

**Question.** Service billing consumer: docker stop hangs until SIGKILL and in-flight work is lost. PID 1 is a shell script that does not exec the app. What process tree do you want, and how do you test signal handling before the next release?

**Cause.** billing consumer ignores SIGTERM because PID 1 is a shell script that does not exec the app. docker stop waits, then SIGKILL, and in-flight work is lost.

**Change.** exec the app so it is PID 1 and handles SIGTERM. Test a stop before the next release.

**Guard.** A stop test exits before the grace period and drains requests.

**Do not.** Lengthen the stop timeout and leave the shell as PID 1.

## 1340

**Question.** Service notification sender: docker stop hangs until SIGKILL and in-flight work is lost. PID 1 is a shell script that does not exec the app. What process tree do you want, and how do you test signal handling before the next release?

**Cause.** notification sender ignores SIGTERM because PID 1 is a shell script that does not exec the app. docker stop waits, then SIGKILL, and in-flight work is lost.

**Change.** exec the app so it is PID 1 and handles SIGTERM. Test a stop before the next release.

**Guard.** A stop test exits before the grace period and drains requests.

**Do not.** Lengthen the stop timeout and leave the shell as PID 1.

## 1341

**Question.** Service graphql gateway: docker stop hangs until SIGKILL and in-flight work is lost. PID 1 is a shell script that does not exec the app. What process tree do you want, and how do you test signal handling before the next release?

**Cause.** graphql gateway ignores SIGTERM because PID 1 is a shell script that does not exec the app. docker stop waits, then SIGKILL, and in-flight work is lost.

**Change.** exec the app so it is PID 1 and handles SIGTERM. Test a stop before the next release.

**Guard.** A stop test exits before the grace period and drains requests.

**Do not.** Lengthen the stop timeout and leave the shell as PID 1.

## 1342

**Question.** Service feature-flag service: docker stop hangs until SIGKILL and in-flight work is lost. PID 1 is a shell script that does not exec the app. What process tree do you want, and how do you test signal handling before the next release?

**Cause.** feature-flag service ignores SIGTERM because PID 1 is a shell script that does not exec the app. docker stop waits, then SIGKILL, and in-flight work is lost.

**Change.** exec the app so it is PID 1 and handles SIGTERM. Test a stop before the next release.

**Guard.** A stop test exits before the grace period and drains requests.

**Do not.** Lengthen the stop timeout and leave the shell as PID 1.

## 1343

**Question.** Service audit logger: docker stop hangs until SIGKILL and in-flight work is lost. PID 1 is a shell script that does not exec the app. What process tree do you want, and how do you test signal handling before the next release?

**Cause.** audit logger ignores SIGTERM because PID 1 is a shell script that does not exec the app. docker stop waits, then SIGKILL, and in-flight work is lost.

**Change.** exec the app so it is PID 1 and handles SIGTERM. Test a stop before the next release.

**Guard.** A stop test exits before the grace period and drains requests.

**Do not.** Lengthen the stop timeout and leave the shell as PID 1.

## 1344

**Question.** Service pdf renderer: docker stop hangs until SIGKILL and in-flight work is lost. PID 1 is a shell script that does not exec the app. What process tree do you want, and how do you test signal handling before the next release?

**Cause.** pdf renderer ignores SIGTERM because PID 1 is a shell script that does not exec the app. docker stop waits, then SIGKILL, and in-flight work is lost.

**Change.** exec the app so it is PID 1 and handles SIGTERM. Test a stop before the next release.

**Guard.** A stop test exits before the grace period and drains requests.

**Do not.** Lengthen the stop timeout and leave the shell as PID 1.

## 1345

**Question.** Service catalog API: docker stop hangs until SIGKILL and in-flight work is lost. PID 1 is a shell script that does not exec the app. What process tree do you want, and how do you test signal handling before the next release?

**Cause.** catalog API ignores SIGTERM because PID 1 is a shell script that does not exec the app. docker stop waits, then SIGKILL, and in-flight work is lost.

**Change.** exec the app so it is PID 1 and handles SIGTERM. Test a stop before the next release.

**Guard.** A stop test exits before the grace period and drains requests.

**Do not.** Lengthen the stop timeout and leave the shell as PID 1.

## 1346

**Question.** Service checkout API: a recreate after a new image loses uploads. Uploads were written to the container writable layer. Which mount should have held them, and what is already unrecoverable?

**Cause.** checkout API wrote uploads to the container writable layer. A recreate throws that layer away. The bytes are already unrecoverable if no volume had them.

**Change.** Mount a named volume at the upload path for the next run. Restore from a backup if you have one. The image will not grow the files back.

**Guard.** The upload directory is a volume you can name.

**Do not.** docker commit the dead container and call that the backup.

## 1347

**Question.** Service invoice worker: a recreate after a new image loses uploads. Uploads were written to the container writable layer. Which mount should have held them, and what is already unrecoverable?

**Cause.** invoice worker wrote uploads to the container writable layer. A recreate throws that layer away. The bytes are already unrecoverable if no volume had them.

**Change.** Mount a named volume at the upload path for the next run. Restore from a backup if you have one. The image will not grow the files back.

**Guard.** The upload directory is a volume you can name.

**Do not.** docker commit the dead container and call that the backup.

## 1348

**Question.** Service session service: a recreate after a new image loses uploads. Uploads were written to the container writable layer. Which mount should have held them, and what is already unrecoverable?

**Cause.** session service wrote uploads to the container writable layer. A recreate throws that layer away. The bytes are already unrecoverable if no volume had them.

**Change.** Mount a named volume at the upload path for the next run. Restore from a backup if you have one. The image will not grow the files back.

**Guard.** The upload directory is a volume you can name.

**Do not.** docker commit the dead container and call that the backup.

## 1349

**Question.** Service search indexer: a recreate after a new image loses uploads. Uploads were written to the container writable layer. Which mount should have held them, and what is already unrecoverable?

**Cause.** search indexer wrote uploads to the container writable layer. A recreate throws that layer away. The bytes are already unrecoverable if no volume had them.

**Change.** Mount a named volume at the upload path for the next run. Restore from a backup if you have one. The image will not grow the files back.

**Guard.** The upload directory is a volume you can name.

**Do not.** docker commit the dead container and call that the backup.

## 1350

**Question.** Service webhook receiver: a recreate after a new image loses uploads. Uploads were written to the container writable layer. Which mount should have held them, and what is already unrecoverable?

**Cause.** webhook receiver wrote uploads to the container writable layer. A recreate throws that layer away. The bytes are already unrecoverable if no volume had them.

**Change.** Mount a named volume at the upload path for the next run. Restore from a backup if you have one. The image will not grow the files back.

**Guard.** The upload directory is a volume you can name.

**Do not.** docker commit the dead container and call that the backup.

## 1351

**Question.** Service report exporter: a recreate after a new image loses uploads. Uploads were written to the container writable layer. Which mount should have held them, and what is already unrecoverable?

**Cause.** report exporter wrote uploads to the container writable layer. A recreate throws that layer away. The bytes are already unrecoverable if no volume had them.

**Change.** Mount a named volume at the upload path for the next run. Restore from a backup if you have one. The image will not grow the files back.

**Guard.** The upload directory is a volume you can name.

**Do not.** docker commit the dead container and call that the backup.

## 1352

**Question.** Service auth gateway: a recreate after a new image loses uploads. Uploads were written to the container writable layer. Which mount should have held them, and what is already unrecoverable?

**Cause.** auth gateway wrote uploads to the container writable layer. A recreate throws that layer away. The bytes are already unrecoverable if no volume had them.

**Change.** Mount a named volume at the upload path for the next run. Restore from a backup if you have one. The image will not grow the files back.

**Guard.** The upload directory is a volume you can name.

**Do not.** docker commit the dead container and call that the backup.

## 1353

**Question.** Service image resizer: a recreate after a new image loses uploads. Uploads were written to the container writable layer. Which mount should have held them, and what is already unrecoverable?

**Cause.** image resizer wrote uploads to the container writable layer. A recreate throws that layer away. The bytes are already unrecoverable if no volume had them.

**Change.** Mount a named volume at the upload path for the next run. Restore from a backup if you have one. The image will not grow the files back.

**Guard.** The upload directory is a volume you can name.

**Do not.** docker commit the dead container and call that the backup.

## 1354

**Question.** Service billing consumer: a recreate after a new image loses uploads. Uploads were written to the container writable layer. Which mount should have held them, and what is already unrecoverable?

**Cause.** billing consumer wrote uploads to the container writable layer. A recreate throws that layer away. The bytes are already unrecoverable if no volume had them.

**Change.** Mount a named volume at the upload path for the next run. Restore from a backup if you have one. The image will not grow the files back.

**Guard.** The upload directory is a volume you can name.

**Do not.** docker commit the dead container and call that the backup.

## 1355

**Question.** Service notification sender: a recreate after a new image loses uploads. Uploads were written to the container writable layer. Which mount should have held them, and what is already unrecoverable?

**Cause.** notification sender wrote uploads to the container writable layer. A recreate throws that layer away. The bytes are already unrecoverable if no volume had them.

**Change.** Mount a named volume at the upload path for the next run. Restore from a backup if you have one. The image will not grow the files back.

**Guard.** The upload directory is a volume you can name.

**Do not.** docker commit the dead container and call that the backup.

## 1356

**Question.** Service graphql gateway: a recreate after a new image loses uploads. Uploads were written to the container writable layer. Which mount should have held them, and what is already unrecoverable?

**Cause.** graphql gateway wrote uploads to the container writable layer. A recreate throws that layer away. The bytes are already unrecoverable if no volume had them.

**Change.** Mount a named volume at the upload path for the next run. Restore from a backup if you have one. The image will not grow the files back.

**Guard.** The upload directory is a volume you can name.

**Do not.** docker commit the dead container and call that the backup.

## 1357

**Question.** Service feature-flag service: a recreate after a new image loses uploads. Uploads were written to the container writable layer. Which mount should have held them, and what is already unrecoverable?

**Cause.** feature-flag service wrote uploads to the container writable layer. A recreate throws that layer away. The bytes are already unrecoverable if no volume had them.

**Change.** Mount a named volume at the upload path for the next run. Restore from a backup if you have one. The image will not grow the files back.

**Guard.** The upload directory is a volume you can name.

**Do not.** docker commit the dead container and call that the backup.

## 1358

**Question.** Service audit logger: a recreate after a new image loses uploads. Uploads were written to the container writable layer. Which mount should have held them, and what is already unrecoverable?

**Cause.** audit logger wrote uploads to the container writable layer. A recreate throws that layer away. The bytes are already unrecoverable if no volume had them.

**Change.** Mount a named volume at the upload path for the next run. Restore from a backup if you have one. The image will not grow the files back.

**Guard.** The upload directory is a volume you can name.

**Do not.** docker commit the dead container and call that the backup.

## 1359

**Question.** Service pdf renderer: a recreate after a new image loses uploads. Uploads were written to the container writable layer. Which mount should have held them, and what is already unrecoverable?

**Cause.** pdf renderer wrote uploads to the container writable layer. A recreate throws that layer away. The bytes are already unrecoverable if no volume had them.

**Change.** Mount a named volume at the upload path for the next run. Restore from a backup if you have one. The image will not grow the files back.

**Guard.** The upload directory is a volume you can name.

**Do not.** docker commit the dead container and call that the backup.

## 1360

**Question.** Service catalog API: a recreate after a new image loses uploads. Uploads were written to the container writable layer. Which mount should have held them, and what is already unrecoverable?

**Cause.** catalog API wrote uploads to the container writable layer. A recreate throws that layer away. The bytes are already unrecoverable if no volume had them.

**Change.** Mount a named volume at the upload path for the next run. Restore from a backup if you have one. The image will not grow the files back.

**Guard.** The upload directory is a volume you can name.

**Do not.** docker commit the dead container and call that the backup.

## 1361

**Question.** Service checkout API: two compose services cannot resolve each other. They are attached to different networks and one uses localhost in its config. What hostname and which shared network do you set?

**Cause.** checkout API has two Compose services on different networks, and one uses localhost. localhost is the container itself, and different networks do not share DNS.

**Change.** Attach both to one user-defined network and set the hostname to the Compose service name.

**Guard.** From the client container, the service name resolves.

**Do not.** Publish both ports and keep localhost.

## 1362

**Question.** Service invoice worker: two compose services cannot resolve each other. They are attached to different networks and one uses localhost in its config. What hostname and which shared network do you set?

**Cause.** invoice worker has two Compose services on different networks, and one uses localhost. localhost is the container itself, and different networks do not share DNS.

**Change.** Attach both to one user-defined network and set the hostname to the Compose service name.

**Guard.** From the client container, the service name resolves.

**Do not.** Publish both ports and keep localhost.

## 1363

**Question.** Service session service: two compose services cannot resolve each other. They are attached to different networks and one uses localhost in its config. What hostname and which shared network do you set?

**Cause.** session service has two Compose services on different networks, and one uses localhost. localhost is the container itself, and different networks do not share DNS.

**Change.** Attach both to one user-defined network and set the hostname to the Compose service name.

**Guard.** From the client container, the service name resolves.

**Do not.** Publish both ports and keep localhost.

## 1364

**Question.** Service search indexer: two compose services cannot resolve each other. They are attached to different networks and one uses localhost in its config. What hostname and which shared network do you set?

**Cause.** search indexer has two Compose services on different networks, and one uses localhost. localhost is the container itself, and different networks do not share DNS.

**Change.** Attach both to one user-defined network and set the hostname to the Compose service name.

**Guard.** From the client container, the service name resolves.

**Do not.** Publish both ports and keep localhost.

## 1365

**Question.** Service webhook receiver: two compose services cannot resolve each other. They are attached to different networks and one uses localhost in its config. What hostname and which shared network do you set?

**Cause.** webhook receiver has two Compose services on different networks, and one uses localhost. localhost is the container itself, and different networks do not share DNS.

**Change.** Attach both to one user-defined network and set the hostname to the Compose service name.

**Guard.** From the client container, the service name resolves.

**Do not.** Publish both ports and keep localhost.

## 1366

**Question.** Service report exporter: two compose services cannot resolve each other. They are attached to different networks and one uses localhost in its config. What hostname and which shared network do you set?

**Cause.** report exporter has two Compose services on different networks, and one uses localhost. localhost is the container itself, and different networks do not share DNS.

**Change.** Attach both to one user-defined network and set the hostname to the Compose service name.

**Guard.** From the client container, the service name resolves.

**Do not.** Publish both ports and keep localhost.

## 1367

**Question.** Service auth gateway: two compose services cannot resolve each other. They are attached to different networks and one uses localhost in its config. What hostname and which shared network do you set?

**Cause.** auth gateway has two Compose services on different networks, and one uses localhost. localhost is the container itself, and different networks do not share DNS.

**Change.** Attach both to one user-defined network and set the hostname to the Compose service name.

**Guard.** From the client container, the service name resolves.

**Do not.** Publish both ports and keep localhost.

## 1368

**Question.** Service image resizer: two compose services cannot resolve each other. They are attached to different networks and one uses localhost in its config. What hostname and which shared network do you set?

**Cause.** image resizer has two Compose services on different networks, and one uses localhost. localhost is the container itself, and different networks do not share DNS.

**Change.** Attach both to one user-defined network and set the hostname to the Compose service name.

**Guard.** From the client container, the service name resolves.

**Do not.** Publish both ports and keep localhost.

## 1369

**Question.** Service billing consumer: two compose services cannot resolve each other. They are attached to different networks and one uses localhost in its config. What hostname and which shared network do you set?

**Cause.** billing consumer has two Compose services on different networks, and one uses localhost. localhost is the container itself, and different networks do not share DNS.

**Change.** Attach both to one user-defined network and set the hostname to the Compose service name.

**Guard.** From the client container, the service name resolves.

**Do not.** Publish both ports and keep localhost.

## 1370

**Question.** Service notification sender: two compose services cannot resolve each other. They are attached to different networks and one uses localhost in its config. What hostname and which shared network do you set?

**Cause.** notification sender has two Compose services on different networks, and one uses localhost. localhost is the container itself, and different networks do not share DNS.

**Change.** Attach both to one user-defined network and set the hostname to the Compose service name.

**Guard.** From the client container, the service name resolves.

**Do not.** Publish both ports and keep localhost.

## 1371

**Question.** Service graphql gateway: two compose services cannot resolve each other. They are attached to different networks and one uses localhost in its config. What hostname and which shared network do you set?

**Cause.** graphql gateway has two Compose services on different networks, and one uses localhost. localhost is the container itself, and different networks do not share DNS.

**Change.** Attach both to one user-defined network and set the hostname to the Compose service name.

**Guard.** From the client container, the service name resolves.

**Do not.** Publish both ports and keep localhost.

## 1372

**Question.** Service feature-flag service: two compose services cannot resolve each other. They are attached to different networks and one uses localhost in its config. What hostname and which shared network do you set?

**Cause.** feature-flag service has two Compose services on different networks, and one uses localhost. localhost is the container itself, and different networks do not share DNS.

**Change.** Attach both to one user-defined network and set the hostname to the Compose service name.

**Guard.** From the client container, the service name resolves.

**Do not.** Publish both ports and keep localhost.

## 1373

**Question.** Service audit logger: two compose services cannot resolve each other. They are attached to different networks and one uses localhost in its config. What hostname and which shared network do you set?

**Cause.** audit logger has two Compose services on different networks, and one uses localhost. localhost is the container itself, and different networks do not share DNS.

**Change.** Attach both to one user-defined network and set the hostname to the Compose service name.

**Guard.** From the client container, the service name resolves.

**Do not.** Publish both ports and keep localhost.

## 1374

**Question.** Service pdf renderer: two compose services cannot resolve each other. They are attached to different networks and one uses localhost in its config. What hostname and which shared network do you set?

**Cause.** pdf renderer has two Compose services on different networks, and one uses localhost. localhost is the container itself, and different networks do not share DNS.

**Change.** Attach both to one user-defined network and set the hostname to the Compose service name.

**Guard.** From the client container, the service name resolves.

**Do not.** Publish both ports and keep localhost.

## 1375

**Question.** Service catalog API: two compose services cannot resolve each other. They are attached to different networks and one uses localhost in its config. What hostname and which shared network do you set?

**Cause.** catalog API has two Compose services on different networks, and one uses localhost. localhost is the container itself, and different networks do not share DNS.

**Change.** Attach both to one user-defined network and set the hostname to the Compose service name.

**Guard.** From the client container, the service name resolves.

**Do not.** Publish both ports and keep localhost.

## 1376

**Question.** Service checkout API: the host becomes unreachable and only then does the container die. No memory limit was set, so the host OOM killer picked sshd's neighbors at random. What limit contains the blast radius, and why can the process still see the host's RAM in /proc/meminfo?

**Cause.** checkout API has no memory limit. The leak is the host's problem, so ssh dies before the container is killed. /proc/meminfo inside the container still shows host RAM, which is how the runtime oversized itself.

**Change.** Set --memory. Point the runtime at that cgroup limit, not at /proc/meminfo. --oom-kill-disable would make the host stall worse.

**Guard.** A leak in this container cannot take ssh.

**Do not.** Add host RAM and leave the container uncapped.

## 1377

**Question.** Service invoice worker: the host becomes unreachable and only then does the container die. No memory limit was set, so the host OOM killer picked sshd's neighbors at random. What limit contains the blast radius, and why can the process still see the host's RAM in /proc/meminfo?

**Cause.** invoice worker has no memory limit. The leak is the host's problem, so ssh dies before the container is killed. /proc/meminfo inside the container still shows host RAM, which is how the runtime oversized itself.

**Change.** Set --memory. Point the runtime at that cgroup limit, not at /proc/meminfo. --oom-kill-disable would make the host stall worse.

**Guard.** A leak in this container cannot take ssh.

**Do not.** Add host RAM and leave the container uncapped.

## 1378

**Question.** Service session service: the host becomes unreachable and only then does the container die. No memory limit was set, so the host OOM killer picked sshd's neighbors at random. What limit contains the blast radius, and why can the process still see the host's RAM in /proc/meminfo?

**Cause.** session service has no memory limit. The leak is the host's problem, so ssh dies before the container is killed. /proc/meminfo inside the container still shows host RAM, which is how the runtime oversized itself.

**Change.** Set --memory. Point the runtime at that cgroup limit, not at /proc/meminfo. --oom-kill-disable would make the host stall worse.

**Guard.** A leak in this container cannot take ssh.

**Do not.** Add host RAM and leave the container uncapped.

## 1379

**Question.** Service search indexer: the host becomes unreachable and only then does the container die. No memory limit was set, so the host OOM killer picked sshd's neighbors at random. What limit contains the blast radius, and why can the process still see the host's RAM in /proc/meminfo?

**Cause.** search indexer has no memory limit. The leak is the host's problem, so ssh dies before the container is killed. /proc/meminfo inside the container still shows host RAM, which is how the runtime oversized itself.

**Change.** Set --memory. Point the runtime at that cgroup limit, not at /proc/meminfo. --oom-kill-disable would make the host stall worse.

**Guard.** A leak in this container cannot take ssh.

**Do not.** Add host RAM and leave the container uncapped.

## 1380

**Question.** Service webhook receiver: the host becomes unreachable and only then does the container die. No memory limit was set, so the host OOM killer picked sshd's neighbors at random. What limit contains the blast radius, and why can the process still see the host's RAM in /proc/meminfo?

**Cause.** webhook receiver has no memory limit. The leak is the host's problem, so ssh dies before the container is killed. /proc/meminfo inside the container still shows host RAM, which is how the runtime oversized itself.

**Change.** Set --memory. Point the runtime at that cgroup limit, not at /proc/meminfo. --oom-kill-disable would make the host stall worse.

**Guard.** A leak in this container cannot take ssh.

**Do not.** Add host RAM and leave the container uncapped.

## 1381

**Question.** Service report exporter: the host becomes unreachable and only then does the container die. No memory limit was set, so the host OOM killer picked sshd's neighbors at random. What limit contains the blast radius, and why can the process still see the host's RAM in /proc/meminfo?

**Cause.** report exporter has no memory limit. The leak is the host's problem, so ssh dies before the container is killed. /proc/meminfo inside the container still shows host RAM, which is how the runtime oversized itself.

**Change.** Set --memory. Point the runtime at that cgroup limit, not at /proc/meminfo. --oom-kill-disable would make the host stall worse.

**Guard.** A leak in this container cannot take ssh.

**Do not.** Add host RAM and leave the container uncapped.

## 1382

**Question.** Service auth gateway: the host becomes unreachable and only then does the container die. No memory limit was set, so the host OOM killer picked sshd's neighbors at random. What limit contains the blast radius, and why can the process still see the host's RAM in /proc/meminfo?

**Cause.** auth gateway has no memory limit. The leak is the host's problem, so ssh dies before the container is killed. /proc/meminfo inside the container still shows host RAM, which is how the runtime oversized itself.

**Change.** Set --memory. Point the runtime at that cgroup limit, not at /proc/meminfo. --oom-kill-disable would make the host stall worse.

**Guard.** A leak in this container cannot take ssh.

**Do not.** Add host RAM and leave the container uncapped.

## 1383

**Question.** Service image resizer: the host becomes unreachable and only then does the container die. No memory limit was set, so the host OOM killer picked sshd's neighbors at random. What limit contains the blast radius, and why can the process still see the host's RAM in /proc/meminfo?

**Cause.** image resizer has no memory limit. The leak is the host's problem, so ssh dies before the container is killed. /proc/meminfo inside the container still shows host RAM, which is how the runtime oversized itself.

**Change.** Set --memory. Point the runtime at that cgroup limit, not at /proc/meminfo. --oom-kill-disable would make the host stall worse.

**Guard.** A leak in this container cannot take ssh.

**Do not.** Add host RAM and leave the container uncapped.

## 1384

**Question.** Service billing consumer: the host becomes unreachable and only then does the container die. No memory limit was set, so the host OOM killer picked sshd's neighbors at random. What limit contains the blast radius, and why can the process still see the host's RAM in /proc/meminfo?

**Cause.** billing consumer has no memory limit. The leak is the host's problem, so ssh dies before the container is killed. /proc/meminfo inside the container still shows host RAM, which is how the runtime oversized itself.

**Change.** Set --memory. Point the runtime at that cgroup limit, not at /proc/meminfo. --oom-kill-disable would make the host stall worse.

**Guard.** A leak in this container cannot take ssh.

**Do not.** Add host RAM and leave the container uncapped.

## 1385

**Question.** Service notification sender: the host becomes unreachable and only then does the container die. No memory limit was set, so the host OOM killer picked sshd's neighbors at random. What limit contains the blast radius, and why can the process still see the host's RAM in /proc/meminfo?

**Cause.** notification sender has no memory limit. The leak is the host's problem, so ssh dies before the container is killed. /proc/meminfo inside the container still shows host RAM, which is how the runtime oversized itself.

**Change.** Set --memory. Point the runtime at that cgroup limit, not at /proc/meminfo. --oom-kill-disable would make the host stall worse.

**Guard.** A leak in this container cannot take ssh.

**Do not.** Add host RAM and leave the container uncapped.

## 1386

**Question.** Service graphql gateway: the host becomes unreachable and only then does the container die. No memory limit was set, so the host OOM killer picked sshd's neighbors at random. What limit contains the blast radius, and why can the process still see the host's RAM in /proc/meminfo?

**Cause.** graphql gateway has no memory limit. The leak is the host's problem, so ssh dies before the container is killed. /proc/meminfo inside the container still shows host RAM, which is how the runtime oversized itself.

**Change.** Set --memory. Point the runtime at that cgroup limit, not at /proc/meminfo. --oom-kill-disable would make the host stall worse.

**Guard.** A leak in this container cannot take ssh.

**Do not.** Add host RAM and leave the container uncapped.

## 1387

**Question.** Service feature-flag service: the host becomes unreachable and only then does the container die. No memory limit was set, so the host OOM killer picked sshd's neighbors at random. What limit contains the blast radius, and why can the process still see the host's RAM in /proc/meminfo?

**Cause.** feature-flag service has no memory limit. The leak is the host's problem, so ssh dies before the container is killed. /proc/meminfo inside the container still shows host RAM, which is how the runtime oversized itself.

**Change.** Set --memory. Point the runtime at that cgroup limit, not at /proc/meminfo. --oom-kill-disable would make the host stall worse.

**Guard.** A leak in this container cannot take ssh.

**Do not.** Add host RAM and leave the container uncapped.

## 1388

**Question.** Service audit logger: the host becomes unreachable and only then does the container die. No memory limit was set, so the host OOM killer picked sshd's neighbors at random. What limit contains the blast radius, and why can the process still see the host's RAM in /proc/meminfo?

**Cause.** audit logger has no memory limit. The leak is the host's problem, so ssh dies before the container is killed. /proc/meminfo inside the container still shows host RAM, which is how the runtime oversized itself.

**Change.** Set --memory. Point the runtime at that cgroup limit, not at /proc/meminfo. --oom-kill-disable would make the host stall worse.

**Guard.** A leak in this container cannot take ssh.

**Do not.** Add host RAM and leave the container uncapped.

## 1389

**Question.** Service pdf renderer: the host becomes unreachable and only then does the container die. No memory limit was set, so the host OOM killer picked sshd's neighbors at random. What limit contains the blast radius, and why can the process still see the host's RAM in /proc/meminfo?

**Cause.** pdf renderer has no memory limit. The leak is the host's problem, so ssh dies before the container is killed. /proc/meminfo inside the container still shows host RAM, which is how the runtime oversized itself.

**Change.** Set --memory. Point the runtime at that cgroup limit, not at /proc/meminfo. --oom-kill-disable would make the host stall worse.

**Guard.** A leak in this container cannot take ssh.

**Do not.** Add host RAM and leave the container uncapped.

## 1390

**Question.** Service catalog API: the host becomes unreachable and only then does the container die. No memory limit was set, so the host OOM killer picked sshd's neighbors at random. What limit contains the blast radius, and why can the process still see the host's RAM in /proc/meminfo?

**Cause.** catalog API has no memory limit. The leak is the host's problem, so ssh dies before the container is killed. /proc/meminfo inside the container still shows host RAM, which is how the runtime oversized itself.

**Change.** Set --memory. Point the runtime at that cgroup limit, not at /proc/meminfo. --oom-kill-disable would make the host stall worse.

**Guard.** A leak in this container cannot take ssh.

**Do not.** Add host RAM and leave the container uncapped.

## 1391

**Question.** Service checkout API: a low-severity app bug becomes a host compromise. The container is privileged and the docker socket is mounted. Which of those two grants was sufficient on its own, and what do you remove first?

**Cause.** checkout API is privileged and has the Docker socket mounted. Either grant is enough for a small app bug to become root on the host. The socket alone can start a privileged sibling.

**Change.** Remove the socket first, then drop privileged. Add back only the device or capability you can name.

**Guard.** This service has neither the socket nor privileged.

**Do not.** Make the socket read-only and call it contained.

## 1392

**Question.** Service invoice worker: a low-severity app bug becomes a host compromise. The container is privileged and the docker socket is mounted. Which of those two grants was sufficient on its own, and what do you remove first?

**Cause.** invoice worker is privileged and has the Docker socket mounted. Either grant is enough for a small app bug to become root on the host. The socket alone can start a privileged sibling.

**Change.** Remove the socket first, then drop privileged. Add back only the device or capability you can name.

**Guard.** This service has neither the socket nor privileged.

**Do not.** Make the socket read-only and call it contained.

## 1393

**Question.** Service session service: a low-severity app bug becomes a host compromise. The container is privileged and the docker socket is mounted. Which of those two grants was sufficient on its own, and what do you remove first?

**Cause.** session service is privileged and has the Docker socket mounted. Either grant is enough for a small app bug to become root on the host. The socket alone can start a privileged sibling.

**Change.** Remove the socket first, then drop privileged. Add back only the device or capability you can name.

**Guard.** This service has neither the socket nor privileged.

**Do not.** Make the socket read-only and call it contained.

## 1394

**Question.** Service search indexer: a low-severity app bug becomes a host compromise. The container is privileged and the docker socket is mounted. Which of those two grants was sufficient on its own, and what do you remove first?

**Cause.** search indexer is privileged and has the Docker socket mounted. Either grant is enough for a small app bug to become root on the host. The socket alone can start a privileged sibling.

**Change.** Remove the socket first, then drop privileged. Add back only the device or capability you can name.

**Guard.** This service has neither the socket nor privileged.

**Do not.** Make the socket read-only and call it contained.

## 1395

**Question.** Service webhook receiver: a low-severity app bug becomes a host compromise. The container is privileged and the docker socket is mounted. Which of those two grants was sufficient on its own, and what do you remove first?

**Cause.** webhook receiver is privileged and has the Docker socket mounted. Either grant is enough for a small app bug to become root on the host. The socket alone can start a privileged sibling.

**Change.** Remove the socket first, then drop privileged. Add back only the device or capability you can name.

**Guard.** This service has neither the socket nor privileged.

**Do not.** Make the socket read-only and call it contained.

## 1396

**Question.** Service report exporter: a low-severity app bug becomes a host compromise. The container is privileged and the docker socket is mounted. Which of those two grants was sufficient on its own, and what do you remove first?

**Cause.** report exporter is privileged and has the Docker socket mounted. Either grant is enough for a small app bug to become root on the host. The socket alone can start a privileged sibling.

**Change.** Remove the socket first, then drop privileged. Add back only the device or capability you can name.

**Guard.** This service has neither the socket nor privileged.

**Do not.** Make the socket read-only and call it contained.

## 1397

**Question.** Service auth gateway: a low-severity app bug becomes a host compromise. The container is privileged and the docker socket is mounted. Which of those two grants was sufficient on its own, and what do you remove first?

**Cause.** auth gateway is privileged and has the Docker socket mounted. Either grant is enough for a small app bug to become root on the host. The socket alone can start a privileged sibling.

**Change.** Remove the socket first, then drop privileged. Add back only the device or capability you can name.

**Guard.** This service has neither the socket nor privileged.

**Do not.** Make the socket read-only and call it contained.

## 1398

**Question.** Service image resizer: a low-severity app bug becomes a host compromise. The container is privileged and the docker socket is mounted. Which of those two grants was sufficient on its own, and what do you remove first?

**Cause.** image resizer is privileged and has the Docker socket mounted. Either grant is enough for a small app bug to become root on the host. The socket alone can start a privileged sibling.

**Change.** Remove the socket first, then drop privileged. Add back only the device or capability you can name.

**Guard.** This service has neither the socket nor privileged.

**Do not.** Make the socket read-only and call it contained.

## 1399

**Question.** Service billing consumer: a low-severity app bug becomes a host compromise. The container is privileged and the docker socket is mounted. Which of those two grants was sufficient on its own, and what do you remove first?

**Cause.** billing consumer is privileged and has the Docker socket mounted. Either grant is enough for a small app bug to become root on the host. The socket alone can start a privileged sibling.

**Change.** Remove the socket first, then drop privileged. Add back only the device or capability you can name.

**Guard.** This service has neither the socket nor privileged.

**Do not.** Make the socket read-only and call it contained.

## 1400

**Question.** Service notification sender: a low-severity app bug becomes a host compromise. The container is privileged and the docker socket is mounted. Which of those two grants was sufficient on its own, and what do you remove first?

**Cause.** notification sender is privileged and has the Docker socket mounted. Either grant is enough for a small app bug to become root on the host. The socket alone can start a privileged sibling.

**Change.** Remove the socket first, then drop privileged. Add back only the device or capability you can name.

**Guard.** This service has neither the socket nor privileged.

**Do not.** Make the socket read-only and call it contained.

## 1401

**Question.** Service graphql gateway: a low-severity app bug becomes a host compromise. The container is privileged and the docker socket is mounted. Which of those two grants was sufficient on its own, and what do you remove first?

**Cause.** graphql gateway is privileged and has the Docker socket mounted. Either grant is enough for a small app bug to become root on the host. The socket alone can start a privileged sibling.

**Change.** Remove the socket first, then drop privileged. Add back only the device or capability you can name.

**Guard.** This service has neither the socket nor privileged.

**Do not.** Make the socket read-only and call it contained.

## 1402

**Question.** Service feature-flag service: a low-severity app bug becomes a host compromise. The container is privileged and the docker socket is mounted. Which of those two grants was sufficient on its own, and what do you remove first?

**Cause.** feature-flag service is privileged and has the Docker socket mounted. Either grant is enough for a small app bug to become root on the host. The socket alone can start a privileged sibling.

**Change.** Remove the socket first, then drop privileged. Add back only the device or capability you can name.

**Guard.** This service has neither the socket nor privileged.

**Do not.** Make the socket read-only and call it contained.

## 1403

**Question.** Service audit logger: a low-severity app bug becomes a host compromise. The container is privileged and the docker socket is mounted. Which of those two grants was sufficient on its own, and what do you remove first?

**Cause.** audit logger is privileged and has the Docker socket mounted. Either grant is enough for a small app bug to become root on the host. The socket alone can start a privileged sibling.

**Change.** Remove the socket first, then drop privileged. Add back only the device or capability you can name.

**Guard.** This service has neither the socket nor privileged.

**Do not.** Make the socket read-only and call it contained.

## 1404

**Question.** Service pdf renderer: a low-severity app bug becomes a host compromise. The container is privileged and the docker socket is mounted. Which of those two grants was sufficient on its own, and what do you remove first?

**Cause.** pdf renderer is privileged and has the Docker socket mounted. Either grant is enough for a small app bug to become root on the host. The socket alone can start a privileged sibling.

**Change.** Remove the socket first, then drop privileged. Add back only the device or capability you can name.

**Guard.** This service has neither the socket nor privileged.

**Do not.** Make the socket read-only and call it contained.

## 1405

**Question.** Service catalog API: a low-severity app bug becomes a host compromise. The container is privileged and the docker socket is mounted. Which of those two grants was sufficient on its own, and what do you remove first?

**Cause.** catalog API is privileged and has the Docker socket mounted. Either grant is enough for a small app bug to become root on the host. The socket alone can start a privileged sibling.

**Change.** Remove the socket first, then drop privileged. Add back only the device or capability you can name.

**Guard.** This service has neither the socket nor privileged.

**Do not.** Make the socket read-only and call it contained.

## 1486

**Question.** On checkout API, the first response was: ran docker system prune -a on a live node. Result: running containers kept their mounts but the next restart could not find the image, and build cache was destroyed. The underlying fact: the disk was full of json-file logs. What should you have rotated, and what prune flags are unsafe on a shared builder versus a laptop?

**Cause.** docker system prune -a on the node that runs checkout API deleted images and build cache. Running containers kept their mounts, and the next restart could not find the image. The disk was full of json-file logs.

**Change.** Rotate the json-file logs (max-size and max-file). Prune -a belongs on a disposable builder, not on a live node.

**Guard.** Log rotation is on, and prune -a is not in the node runbook.

**Do not.** Prune again after the next restart fails to pull.

## 1487

**Question.** On invoice worker, the first response was: ran docker system prune -a on a live node. Result: running containers kept their mounts but the next restart could not find the image, and build cache was destroyed. The underlying fact: the disk was full of json-file logs. What should you have rotated, and what prune flags are unsafe on a shared builder versus a laptop?

**Cause.** docker system prune -a on the node that runs invoice worker deleted images and build cache. Running containers kept their mounts, and the next restart could not find the image. The disk was full of json-file logs.

**Change.** Rotate the json-file logs (max-size and max-file). Prune -a belongs on a disposable builder, not on a live node.

**Guard.** Log rotation is on, and prune -a is not in the node runbook.

**Do not.** Prune again after the next restart fails to pull.

## 1488

**Question.** On session service, the first response was: ran docker system prune -a on a live node. Result: running containers kept their mounts but the next restart could not find the image, and build cache was destroyed. The underlying fact: the disk was full of json-file logs. What should you have rotated, and what prune flags are unsafe on a shared builder versus a laptop?

**Cause.** docker system prune -a on the node that runs session service deleted images and build cache. Running containers kept their mounts, and the next restart could not find the image. The disk was full of json-file logs.

**Change.** Rotate the json-file logs (max-size and max-file). Prune -a belongs on a disposable builder, not on a live node.

**Guard.** Log rotation is on, and prune -a is not in the node runbook.

**Do not.** Prune again after the next restart fails to pull.

## 1489

**Question.** On search indexer, the first response was: ran docker system prune -a on a live node. Result: running containers kept their mounts but the next restart could not find the image, and build cache was destroyed. The underlying fact: the disk was full of json-file logs. What should you have rotated, and what prune flags are unsafe on a shared builder versus a laptop?

**Cause.** docker system prune -a on the node that runs search indexer deleted images and build cache. Running containers kept their mounts, and the next restart could not find the image. The disk was full of json-file logs.

**Change.** Rotate the json-file logs (max-size and max-file). Prune -a belongs on a disposable builder, not on a live node.

**Guard.** Log rotation is on, and prune -a is not in the node runbook.

**Do not.** Prune again after the next restart fails to pull.

## 1490

**Question.** On webhook receiver, the first response was: ran docker system prune -a on a live node. Result: running containers kept their mounts but the next restart could not find the image, and build cache was destroyed. The underlying fact: the disk was full of json-file logs. What should you have rotated, and what prune flags are unsafe on a shared builder versus a laptop?

**Cause.** docker system prune -a on the node that runs webhook receiver deleted images and build cache. Running containers kept their mounts, and the next restart could not find the image. The disk was full of json-file logs.

**Change.** Rotate the json-file logs (max-size and max-file). Prune -a belongs on a disposable builder, not on a live node.

**Guard.** Log rotation is on, and prune -a is not in the node runbook.

**Do not.** Prune again after the next restart fails to pull.

## 1491

**Question.** On report exporter, the first response was: ran docker system prune -a on a live node. Result: running containers kept their mounts but the next restart could not find the image, and build cache was destroyed. The underlying fact: the disk was full of json-file logs. What should you have rotated, and what prune flags are unsafe on a shared builder versus a laptop?

**Cause.** docker system prune -a on the node that runs report exporter deleted images and build cache. Running containers kept their mounts, and the next restart could not find the image. The disk was full of json-file logs.

**Change.** Rotate the json-file logs (max-size and max-file). Prune -a belongs on a disposable builder, not on a live node.

**Guard.** Log rotation is on, and prune -a is not in the node runbook.

**Do not.** Prune again after the next restart fails to pull.

## 1492

**Question.** On auth gateway, the first response was: ran docker system prune -a on a live node. Result: running containers kept their mounts but the next restart could not find the image, and build cache was destroyed. The underlying fact: the disk was full of json-file logs. What should you have rotated, and what prune flags are unsafe on a shared builder versus a laptop?

**Cause.** docker system prune -a on the node that runs auth gateway deleted images and build cache. Running containers kept their mounts, and the next restart could not find the image. The disk was full of json-file logs.

**Change.** Rotate the json-file logs (max-size and max-file). Prune -a belongs on a disposable builder, not on a live node.

**Guard.** Log rotation is on, and prune -a is not in the node runbook.

**Do not.** Prune again after the next restart fails to pull.

## 1493

**Question.** On image resizer, the first response was: ran docker system prune -a on a live node. Result: running containers kept their mounts but the next restart could not find the image, and build cache was destroyed. The underlying fact: the disk was full of json-file logs. What should you have rotated, and what prune flags are unsafe on a shared builder versus a laptop?

**Cause.** docker system prune -a on the node that runs image resizer deleted images and build cache. Running containers kept their mounts, and the next restart could not find the image. The disk was full of json-file logs.

**Change.** Rotate the json-file logs (max-size and max-file). Prune -a belongs on a disposable builder, not on a live node.

**Guard.** Log rotation is on, and prune -a is not in the node runbook.

**Do not.** Prune again after the next restart fails to pull.

## 1494

**Question.** On billing consumer, the first response was: ran docker system prune -a on a live node. Result: running containers kept their mounts but the next restart could not find the image, and build cache was destroyed. The underlying fact: the disk was full of json-file logs. What should you have rotated, and what prune flags are unsafe on a shared builder versus a laptop?

**Cause.** docker system prune -a on the node that runs billing consumer deleted images and build cache. Running containers kept their mounts, and the next restart could not find the image. The disk was full of json-file logs.

**Change.** Rotate the json-file logs (max-size and max-file). Prune -a belongs on a disposable builder, not on a live node.

**Guard.** Log rotation is on, and prune -a is not in the node runbook.

**Do not.** Prune again after the next restart fails to pull.

## 1495

**Question.** On notification sender, the first response was: ran docker system prune -a on a live node. Result: running containers kept their mounts but the next restart could not find the image, and build cache was destroyed. The underlying fact: the disk was full of json-file logs. What should you have rotated, and what prune flags are unsafe on a shared builder versus a laptop?

**Cause.** docker system prune -a on the node that runs notification sender deleted images and build cache. Running containers kept their mounts, and the next restart could not find the image. The disk was full of json-file logs.

**Change.** Rotate the json-file logs (max-size and max-file). Prune -a belongs on a disposable builder, not on a live node.

**Guard.** Log rotation is on, and prune -a is not in the node runbook.

**Do not.** Prune again after the next restart fails to pull.

## 1496

**Question.** On checkout API, the first response was: added --restart always to a migrate container. Result: the migration runs forever and keeps taking locks. The underlying fact: the migration exited 1 on a SQL error. Why is a restart policy the wrong response to a failed migration?

**Cause.** --restart always made the migration for checkout API run forever and hold locks. The migration had exited 1 on a SQL error. A restart policy does not fix SQL.

**Change.** Fix the SQL. Let the migration stay failed until it exits 0. A one-shot must not use always.

**Guard.** A failed migration stays stopped and visible.

**Do not.** Restart it until the lock timeout looks like progress.

## 1497

**Question.** On invoice worker, the first response was: added --restart always to a migrate container. Result: the migration runs forever and keeps taking locks. The underlying fact: the migration exited 1 on a SQL error. Why is a restart policy the wrong response to a failed migration?

**Cause.** --restart always made the migration for invoice worker run forever and hold locks. The migration had exited 1 on a SQL error. A restart policy does not fix SQL.

**Change.** Fix the SQL. Let the migration stay failed until it exits 0. A one-shot must not use always.

**Guard.** A failed migration stays stopped and visible.

**Do not.** Restart it until the lock timeout looks like progress.

## 1498

**Question.** On session service, the first response was: added --restart always to a migrate container. Result: the migration runs forever and keeps taking locks. The underlying fact: the migration exited 1 on a SQL error. Why is a restart policy the wrong response to a failed migration?

**Cause.** --restart always made the migration for session service run forever and hold locks. The migration had exited 1 on a SQL error. A restart policy does not fix SQL.

**Change.** Fix the SQL. Let the migration stay failed until it exits 0. A one-shot must not use always.

**Guard.** A failed migration stays stopped and visible.

**Do not.** Restart it until the lock timeout looks like progress.

## 1499

**Question.** On search indexer, the first response was: added --restart always to a migrate container. Result: the migration runs forever and keeps taking locks. The underlying fact: the migration exited 1 on a SQL error. Why is a restart policy the wrong response to a failed migration?

**Cause.** --restart always made the migration for search indexer run forever and hold locks. The migration had exited 1 on a SQL error. A restart policy does not fix SQL.

**Change.** Fix the SQL. Let the migration stay failed until it exits 0. A one-shot must not use always.

**Guard.** A failed migration stays stopped and visible.

**Do not.** Restart it until the lock timeout looks like progress.

## 1500

**Question.** On webhook receiver, the first response was: added --restart always to a migrate container. Result: the migration runs forever and keeps taking locks. The underlying fact: the migration exited 1 on a SQL error. Why is a restart policy the wrong response to a failed migration?

**Cause.** --restart always made the migration for webhook receiver run forever and hold locks. The migration had exited 1 on a SQL error. A restart policy does not fix SQL.

**Change.** Fix the SQL. Let the migration stay failed until it exits 0. A one-shot must not use always.

**Guard.** A failed migration stays stopped and visible.

**Do not.** Restart it until the lock timeout looks like progress.

## 1501

**Question.** On report exporter, the first response was: added --restart always to a migrate container. Result: the migration runs forever and keeps taking locks. The underlying fact: the migration exited 1 on a SQL error. Why is a restart policy the wrong response to a failed migration?

**Cause.** --restart always made the migration for report exporter run forever and hold locks. The migration had exited 1 on a SQL error. A restart policy does not fix SQL.

**Change.** Fix the SQL. Let the migration stay failed until it exits 0. A one-shot must not use always.

**Guard.** A failed migration stays stopped and visible.

**Do not.** Restart it until the lock timeout looks like progress.

## 1502

**Question.** On auth gateway, the first response was: added --restart always to a migrate container. Result: the migration runs forever and keeps taking locks. The underlying fact: the migration exited 1 on a SQL error. Why is a restart policy the wrong response to a failed migration?

**Cause.** --restart always made the migration for auth gateway run forever and hold locks. The migration had exited 1 on a SQL error. A restart policy does not fix SQL.

**Change.** Fix the SQL. Let the migration stay failed until it exits 0. A one-shot must not use always.

**Guard.** A failed migration stays stopped and visible.

**Do not.** Restart it until the lock timeout looks like progress.

## 1503

**Question.** On image resizer, the first response was: added --restart always to a migrate container. Result: the migration runs forever and keeps taking locks. The underlying fact: the migration exited 1 on a SQL error. Why is a restart policy the wrong response to a failed migration?

**Cause.** --restart always made the migration for image resizer run forever and hold locks. The migration had exited 1 on a SQL error. A restart policy does not fix SQL.

**Change.** Fix the SQL. Let the migration stay failed until it exits 0. A one-shot must not use always.

**Guard.** A failed migration stays stopped and visible.

**Do not.** Restart it until the lock timeout looks like progress.

## 1504

**Question.** On billing consumer, the first response was: added --restart always to a migrate container. Result: the migration runs forever and keeps taking locks. The underlying fact: the migration exited 1 on a SQL error. Why is a restart policy the wrong response to a failed migration?

**Cause.** --restart always made the migration for billing consumer run forever and hold locks. The migration had exited 1 on a SQL error. A restart policy does not fix SQL.

**Change.** Fix the SQL. Let the migration stay failed until it exits 0. A one-shot must not use always.

**Guard.** A failed migration stays stopped and visible.

**Do not.** Restart it until the lock timeout looks like progress.

## 1505

**Question.** On notification sender, the first response was: added --restart always to a migrate container. Result: the migration runs forever and keeps taking locks. The underlying fact: the migration exited 1 on a SQL error. Why is a restart policy the wrong response to a failed migration?

**Cause.** --restart always made the migration for notification sender run forever and hold locks. The migration had exited 1 on a SQL error. A restart policy does not fix SQL.

**Change.** Fix the SQL. Let the migration stay failed until it exits 0. A one-shot must not use always.

**Guard.** A failed migration stays stopped and visible.

**Do not.** Restart it until the lock timeout looks like progress.

## 1506

**Question.** On checkout API, the first response was: published the database port on 0.0.0.0. Result: the database is reachable from the LAN. The underlying fact: the API container could not resolve the database name. What network change was actually required, and what exposure did you add?

**Cause.** Publishing the database for checkout API on 0.0.0.0 put it on the LAN. The API could not resolve the database name. Those are different problems.

**Change.** Put both containers on one user-defined network and use the service name. Unpublish the database port.

**Guard.** The database port is not on the host, and the API resolves the service name.

**Do not.** Leave the publish because the API still cannot connect and you want a laptop client.

## 1507

**Question.** On invoice worker, the first response was: published the database port on 0.0.0.0. Result: the database is reachable from the LAN. The underlying fact: the API container could not resolve the database name. What network change was actually required, and what exposure did you add?

**Cause.** Publishing the database for invoice worker on 0.0.0.0 put it on the LAN. The API could not resolve the database name. Those are different problems.

**Change.** Put both containers on one user-defined network and use the service name. Unpublish the database port.

**Guard.** The database port is not on the host, and the API resolves the service name.

**Do not.** Leave the publish because the API still cannot connect and you want a laptop client.

## 1508

**Question.** On session service, the first response was: published the database port on 0.0.0.0. Result: the database is reachable from the LAN. The underlying fact: the API container could not resolve the database name. What network change was actually required, and what exposure did you add?

**Cause.** Publishing the database for session service on 0.0.0.0 put it on the LAN. The API could not resolve the database name. Those are different problems.

**Change.** Put both containers on one user-defined network and use the service name. Unpublish the database port.

**Guard.** The database port is not on the host, and the API resolves the service name.

**Do not.** Leave the publish because the API still cannot connect and you want a laptop client.

## 1509

**Question.** On search indexer, the first response was: published the database port on 0.0.0.0. Result: the database is reachable from the LAN. The underlying fact: the API container could not resolve the database name. What network change was actually required, and what exposure did you add?

**Cause.** Publishing the database for search indexer on 0.0.0.0 put it on the LAN. The API could not resolve the database name. Those are different problems.

**Change.** Put both containers on one user-defined network and use the service name. Unpublish the database port.

**Guard.** The database port is not on the host, and the API resolves the service name.

**Do not.** Leave the publish because the API still cannot connect and you want a laptop client.

## 1510

**Question.** On webhook receiver, the first response was: published the database port on 0.0.0.0. Result: the database is reachable from the LAN. The underlying fact: the API container could not resolve the database name. What network change was actually required, and what exposure did you add?

**Cause.** Publishing the database for webhook receiver on 0.0.0.0 put it on the LAN. The API could not resolve the database name. Those are different problems.

**Change.** Put both containers on one user-defined network and use the service name. Unpublish the database port.

**Guard.** The database port is not on the host, and the API resolves the service name.

**Do not.** Leave the publish because the API still cannot connect and you want a laptop client.

## 1511

**Question.** On report exporter, the first response was: published the database port on 0.0.0.0. Result: the database is reachable from the LAN. The underlying fact: the API container could not resolve the database name. What network change was actually required, and what exposure did you add?

**Cause.** Publishing the database for report exporter on 0.0.0.0 put it on the LAN. The API could not resolve the database name. Those are different problems.

**Change.** Put both containers on one user-defined network and use the service name. Unpublish the database port.

**Guard.** The database port is not on the host, and the API resolves the service name.

**Do not.** Leave the publish because the API still cannot connect and you want a laptop client.

## 1512

**Question.** On auth gateway, the first response was: published the database port on 0.0.0.0. Result: the database is reachable from the LAN. The underlying fact: the API container could not resolve the database name. What network change was actually required, and what exposure did you add?

**Cause.** Publishing the database for auth gateway on 0.0.0.0 put it on the LAN. The API could not resolve the database name. Those are different problems.

**Change.** Put both containers on one user-defined network and use the service name. Unpublish the database port.

**Guard.** The database port is not on the host, and the API resolves the service name.

**Do not.** Leave the publish because the API still cannot connect and you want a laptop client.

## 1513

**Question.** On image resizer, the first response was: published the database port on 0.0.0.0. Result: the database is reachable from the LAN. The underlying fact: the API container could not resolve the database name. What network change was actually required, and what exposure did you add?

**Cause.** Publishing the database for image resizer on 0.0.0.0 put it on the LAN. The API could not resolve the database name. Those are different problems.

**Change.** Put both containers on one user-defined network and use the service name. Unpublish the database port.

**Guard.** The database port is not on the host, and the API resolves the service name.

**Do not.** Leave the publish because the API still cannot connect and you want a laptop client.

## 1514

**Question.** On billing consumer, the first response was: published the database port on 0.0.0.0. Result: the database is reachable from the LAN. The underlying fact: the API container could not resolve the database name. What network change was actually required, and what exposure did you add?

**Cause.** Publishing the database for billing consumer on 0.0.0.0 put it on the LAN. The API could not resolve the database name. Those are different problems.

**Change.** Put both containers on one user-defined network and use the service name. Unpublish the database port.

**Guard.** The database port is not on the host, and the API resolves the service name.

**Do not.** Leave the publish because the API still cannot connect and you want a laptop client.

## 1515

**Question.** On notification sender, the first response was: published the database port on 0.0.0.0. Result: the database is reachable from the LAN. The underlying fact: the API container could not resolve the database name. What network change was actually required, and what exposure did you add?

**Cause.** Publishing the database for notification sender on 0.0.0.0 put it on the LAN. The API could not resolve the database name. Those are different problems.

**Change.** Put both containers on one user-defined network and use the service name. Unpublish the database port.

**Guard.** The database port is not on the host, and the API resolves the service name.

**Do not.** Leave the publish because the API still cannot connect and you want a laptop client.

## 1516

**Question.** On checkout API, the first response was: switched the final stage to ubuntu and installed curl. Result: the image is large again and the CVE set is back. The underlying fact: the probe needed a shell in a distroless image. How do you probe without putting a package manager in the runtime image?

**Cause.** The final stage of checkout API was switched to ubuntu and curl was installed so a probe had a shell. The image is large again and the CVE set is back. Distroless failed the probe because it has no shell.

**Change.** Probe with HTTP inside the process, or a binary that is already in the image. Keep the small final stage.

**Guard.** The runtime image has no package manager, and the probe still works.

**Do not.** Install curl and waive the CVEs.

## 1517

**Question.** On invoice worker, the first response was: switched the final stage to ubuntu and installed curl. Result: the image is large again and the CVE set is back. The underlying fact: the probe needed a shell in a distroless image. How do you probe without putting a package manager in the runtime image?

**Cause.** The final stage of invoice worker was switched to ubuntu and curl was installed so a probe had a shell. The image is large again and the CVE set is back. Distroless failed the probe because it has no shell.

**Change.** Probe with HTTP inside the process, or a binary that is already in the image. Keep the small final stage.

**Guard.** The runtime image has no package manager, and the probe still works.

**Do not.** Install curl and waive the CVEs.

## 1518

**Question.** On session service, the first response was: switched the final stage to ubuntu and installed curl. Result: the image is large again and the CVE set is back. The underlying fact: the probe needed a shell in a distroless image. How do you probe without putting a package manager in the runtime image?

**Cause.** The final stage of session service was switched to ubuntu and curl was installed so a probe had a shell. The image is large again and the CVE set is back. Distroless failed the probe because it has no shell.

**Change.** Probe with HTTP inside the process, or a binary that is already in the image. Keep the small final stage.

**Guard.** The runtime image has no package manager, and the probe still works.

**Do not.** Install curl and waive the CVEs.

## 1519

**Question.** On search indexer, the first response was: switched the final stage to ubuntu and installed curl. Result: the image is large again and the CVE set is back. The underlying fact: the probe needed a shell in a distroless image. How do you probe without putting a package manager in the runtime image?

**Cause.** The final stage of search indexer was switched to ubuntu and curl was installed so a probe had a shell. The image is large again and the CVE set is back. Distroless failed the probe because it has no shell.

**Change.** Probe with HTTP inside the process, or a binary that is already in the image. Keep the small final stage.

**Guard.** The runtime image has no package manager, and the probe still works.

**Do not.** Install curl and waive the CVEs.

## 1520

**Question.** On webhook receiver, the first response was: switched the final stage to ubuntu and installed curl. Result: the image is large again and the CVE set is back. The underlying fact: the probe needed a shell in a distroless image. How do you probe without putting a package manager in the runtime image?

**Cause.** The final stage of webhook receiver was switched to ubuntu and curl was installed so a probe had a shell. The image is large again and the CVE set is back. Distroless failed the probe because it has no shell.

**Change.** Probe with HTTP inside the process, or a binary that is already in the image. Keep the small final stage.

**Guard.** The runtime image has no package manager, and the probe still works.

**Do not.** Install curl and waive the CVEs.

## 1521

**Question.** On report exporter, the first response was: switched the final stage to ubuntu and installed curl. Result: the image is large again and the CVE set is back. The underlying fact: the probe needed a shell in a distroless image. How do you probe without putting a package manager in the runtime image?

**Cause.** The final stage of report exporter was switched to ubuntu and curl was installed so a probe had a shell. The image is large again and the CVE set is back. Distroless failed the probe because it has no shell.

**Change.** Probe with HTTP inside the process, or a binary that is already in the image. Keep the small final stage.

**Guard.** The runtime image has no package manager, and the probe still works.

**Do not.** Install curl and waive the CVEs.

## 1522

**Question.** On auth gateway, the first response was: switched the final stage to ubuntu and installed curl. Result: the image is large again and the CVE set is back. The underlying fact: the probe needed a shell in a distroless image. How do you probe without putting a package manager in the runtime image?

**Cause.** The final stage of auth gateway was switched to ubuntu and curl was installed so a probe had a shell. The image is large again and the CVE set is back. Distroless failed the probe because it has no shell.

**Change.** Probe with HTTP inside the process, or a binary that is already in the image. Keep the small final stage.

**Guard.** The runtime image has no package manager, and the probe still works.

**Do not.** Install curl and waive the CVEs.

## 1523

**Question.** On image resizer, the first response was: switched the final stage to ubuntu and installed curl. Result: the image is large again and the CVE set is back. The underlying fact: the probe needed a shell in a distroless image. How do you probe without putting a package manager in the runtime image?

**Cause.** The final stage of image resizer was switched to ubuntu and curl was installed so a probe had a shell. The image is large again and the CVE set is back. Distroless failed the probe because it has no shell.

**Change.** Probe with HTTP inside the process, or a binary that is already in the image. Keep the small final stage.

**Guard.** The runtime image has no package manager, and the probe still works.

**Do not.** Install curl and waive the CVEs.

## 1524

**Question.** On billing consumer, the first response was: switched the final stage to ubuntu and installed curl. Result: the image is large again and the CVE set is back. The underlying fact: the probe needed a shell in a distroless image. How do you probe without putting a package manager in the runtime image?

**Cause.** The final stage of billing consumer was switched to ubuntu and curl was installed so a probe had a shell. The image is large again and the CVE set is back. Distroless failed the probe because it has no shell.

**Change.** Probe with HTTP inside the process, or a binary that is already in the image. Keep the small final stage.

**Guard.** The runtime image has no package manager, and the probe still works.

**Do not.** Install curl and waive the CVEs.

## 1525

**Question.** On notification sender, the first response was: switched the final stage to ubuntu and installed curl. Result: the image is large again and the CVE set is back. The underlying fact: the probe needed a shell in a distroless image. How do you probe without putting a package manager in the runtime image?

**Cause.** The final stage of notification sender was switched to ubuntu and curl was installed so a probe had a shell. The image is large again and the CVE set is back. Distroless failed the probe because it has no shell.

**Change.** Probe with HTTP inside the process, or a binary that is already in the image. Keep the small final stage.

**Guard.** The runtime image has no package manager, and the probe still works.

**Do not.** Install curl and waive the CVEs.

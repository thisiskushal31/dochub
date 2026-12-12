# Kubernetes answer bank

Answers for the Kubernetes questions in [Docker_Kubernetes_Scenario_Bank.md](./Docker_Kubernetes_Scenario_Bank.md).

Questions **177–385** are the distinct Kubernetes situations. Questions **386–1285**, **1406–1485**, **1526–1539**, and **1540–1639** repeat those situations on named services, wrong first fixes, local clusters, managed clouds, Compose translations, and on-call reads. Docker-only questions are in [Docker_Answer_Bank.md](./Docker_Answer_Bank.md).

Each answer is the same loop: cause, change, guard, and the move that makes it worse.

Worked walkthroughs of the main shapes: [Core_Scenarios_Worked.md](./Core_Scenarios_Worked.md).

## 177

**Question.** A pod shows Pending for 20 minutes. That status means FailedScheduling. What is the first evidence you collect so you can read the event before you delete anything? What does deleting the pod fail to change?

**Cause.** Pending for 20 minutes with FailedScheduling means the scheduler has no legal node. The pod was never started.

**Change.** kubectl describe pod and read the Events line before you change anything. Fix the constraint that sentence names.

**Guard.** An unschedulable pod alerts, and the event text is what the on-call reads first.

**Do not.** Delete the pod. The controller writes the same spec back.

## 178

**Question.** A pod shows Pending with no FailedScheduling. That status means a PVC that is not bound, or an init container that has not finished, or a sandbox that cannot start. What is the first evidence you collect so you can decide whether this is the scheduler or something after bind? What does deleting the pod fail to change?

**Cause.** Pending with no FailedScheduling means the scheduler is not the blocker. A PVC is unbound, an init container has not finished, or the sandbox has not started.

**Change.** Describe the pod and see whether a node is already assigned. Then open the PVC, the init container status, or the CNI event.

**Guard.** You can say 'scheduled' or 'not scheduled' in the first minute.

**Do not.** Delete the pod and hope the next one skips the same wait.

## 179

**Question.** A pod shows ContainerCreating for a long time. That status means a volume attach or a secret projection or a CNI ADD that is stuck. What is the first evidence you collect so you can describe the pod and look at the event after Scheduled? What does deleting the pod fail to change?

**Cause.** ContainerCreating after Scheduled means the node has the pod and kubelet is stuck creating it: volume attach, a secret projection, or CNI ADD.

**Change.** Describe the pod and read the events after the Scheduled line. That event names the volume, the secret, or the CNI.

**Guard.** The stuck object is in the ticket, not 'the app'.

**Do not.** Roll the application image. It has not started.

## 180

**Question.** A pod shows ImagePullBackOff. That status means name, tag, digest, or credentials. What is the first evidence you collect so you can separate a missing image from a missing identity? What does deleting the pod fail to change?

**Cause.** ImagePullBackOff is the registry layer: name, tag, digest, or credentials. It is not a scheduling failure.

**Change.** Read the pull error in the events and separate 'manifest unknown' from 'pull access denied'. The first is the reference. The second is the identity on the node.

**Guard.** A pull is tested as the node identity, in the pod namespace.

**Do not.** Delete the pod. The next pull uses the same reference and the same missing secret.

## 181

**Question.** A pod shows ErrImagePull. That status means the first failure, before the backoff. What is the first evidence you collect so you can read it now; BackOff will hide the original message if you only skim status? What does deleting the pod fail to change?

**Cause.** ErrImagePull is the first failure. ImagePullBackOff is the retry wait that replaces it in the status line. The original reason is in the events.

**Change.** Read the event now, including the registry host and the error string, before the status line only says BackOff.

**Guard.** The first pull error is what gets pasted into the incident, not the word BackOff.

**Do not.** Skim STATUS and treat BackOff as the diagnosis.

## 182

**Question.** A pod shows CrashLoopBackOff. That status means the process exits and the kubelet is waiting longer between tries. What is the first evidence you collect so you can logs --previous and the exit code? What does deleting the pod fail to change?

**Cause.** CrashLoopBackOff means the process is exiting and the kubelet is waiting longer between restarts. The backoff is not the bug.

**Change.** kubectl logs POD --previous and lastState.terminated.exitCode. Fix the exit, not the wait.

**Guard.** Restart count and the previous exit code are both on the page.

**Do not.** Delete the pod. The controller starts the same command again.

## 183

**Question.** A pod shows Running but not Ready. That status means a readiness probe or a readiness gate. What is the first evidence you collect so you can traffic is withheld on purpose? What does deleting the pod fail to change?

**Cause.** Running but not Ready means the process is up and traffic is withheld. A readiness probe or a readiness gate is failing.

**Change.** Describe the Ready condition and the probe event. Then look at the EndpointSlice. The pod should be absent until the probe passes.

**Guard.** Ready and Serving are different from Running in the dashboard.

**Do not.** Restart it to make it Ready. If the probe is wrong, the new pod fails the same way.

## 184

**Question.** A pod shows OOMKilled. That status means the cgroup limit, not 'the node is small' by itself. What is the first evidence you collect so you can exit 137 plus the memory limit? What does deleting the pod fail to change?

**Cause.** OOMKilled means the cgroup memory limit killed the process. Exit 137. A small node is a different event (eviction, MemoryPressure).

**Change.** Read the limit and the usage at death. Fix the leak or set a limit the working set actually fits in.

**Guard.** OOMKilled names the container limit that was crossed.

**Do not.** Give the container 64Gi so the kill stops.

## 185

**Question.** A pod shows Completed. That status means a Job succeeded or the process exited 0 under restartPolicy Never. What is the first evidence you collect so you can do not treat it as a failure? What does deleting the pod fail to change?

**Cause.** Completed means the process exited 0 under restartPolicy Never, or a Job succeeded. It is not a crash.

**Change.** Read the Job status or the container exit code and leave a successful Job alone.

**Guard.** Completed is a success state in this runbook.

**Do not.** Roll the Job back because the pod is not Running.

## 186

**Question.** A pod shows Error. That status means restartPolicy is Never or OnFailure and the container exited non-zero. What is the first evidence you collect so you can this will not loop; CrashLoopBackOff is the other policy? What does deleting the pod fail to change?

**Cause.** Error means restartPolicy is Never or OnFailure and the container exited non-zero. It will not enter CrashLoopBackOff. That loop is for Always.

**Change.** Read the exit code and logs once. Fix the command. A new pod is required only after the spec changes, because this one will not retry forever.

**Guard.** The restartPolicy is checked before anyone calls it a crash loop.

**Do not.** Raise replicas on a Job.

## 187

**Question.** A pod shows Unknown. That status means the node stopped reporting. What is the first evidence you collect so you can the kubelet or the node, not the app manifest? What does deleting the pod fail to change?

**Cause.** Unknown means the node stopped reporting. The kubelet or the node is the problem. The pod manifest did not change.

**Change.** Check node Ready, kubelet logs, and the path from the node to the API. Do not edit the Deployment.

**Guard.** Unknown pods are tied to a node incident, not an app release.

**Do not.** Roll the application because its pods say Unknown.

## 188

**Question.** A pod shows Terminating for more than the grace period. That status means a finalizer or a volume detach or a process that ignores SIGTERM. What is the first evidence you collect so you can do not force-delete as the first move? What does deleting the pod fail to change?

**Cause.** Terminating past the grace period means a finalizer, a volume detach, or a process that ignores SIGTERM. Force delete hides which.

**Change.** Describe the pod, list finalizers, and see whether the volume is still attached. Fix the process signal handling if the grace period is the whole story.

**Guard.** Force delete is a last step, after the finalizer is understood.

**Do not.** kubectl delete --force --grace-period=0 as the first command.

## 189

**Question.** The last termination state is exit code 0 (the process exited cleanly; with restartPolicy Always it still restarts, which surprises people). Which field in the pod status shows that, and which fix matches this code rather than a neighboring code?

**Cause.** containerStatuses[].lastState.terminated.exitCode is 0. With restartPolicy Always the kubelet still restarts a clean exit, which looks like a crash.

**Change.** If a server exits 0, it finished or daemonized. Keep it in the foreground. If it is a Job, restartPolicy should not be Always.

**Guard.** Exit 0 plus Always is called out, so people do not chase a probe.

**Do not.** Treat 0 like 137.

## 190

**Question.** The last termination state is exit code 1 (application error; read the previous logs). Which field in the pod status shows that, and which fix matches this code rather than a neighboring code?

**Cause.** lastState.terminated.exitCode is 1. The application returned an error. The field is lastState.terminated, reason Error, and the previous logs.

**Change.** Read logs --previous and fix the exception or the missing config. Do not change the memory limit because a neighbor once OOMKilled.

**Guard.** Exit 1 routes to logs. Exit 137 routes to the limit.

**Do not.** Raise the memory limit for an exit 1.

## 191

**Question.** The last termination state is exit code 137 (SIGKILL; on Kubernetes this is usually the memory cgroup or an explicit kill). Which field in the pod status shows that, and which fix matches this code rather than a neighboring code?

**Cause.** lastState.terminated.exitCode is 137 and reason is often OOMKilled. 137 is SIGKILL from the memory cgroup or an explicit kill.

**Change.** If reason is OOMKilled, change the limit or the leak. If reason is Error and a probe event says Killing, the probe sent the kill. Those are different fixes.

**Guard.** The reason field is read, not only the number 137.

**Do not.** Add replicas so more pods get SIGKILL.

## 192

**Question.** The last termination state is exit code 139 (segfault in the application). Which field in the pod status shows that, and which fix matches this code rather than a neighboring code?

**Cause.** lastState.terminated.exitCode is 139. The process segfaulted. That is the application binary.

**Change.** Get a stack from that image. Do not change the Service, the probe, or the CNI until the fault is explained.

**Guard.** 139 is filed as an application bug.

**Do not.** Roll networking because the pod restarted.

## 193

**Question.** The last termination state is exit code 143 (SIGTERM; a probe, a rollout, or a human stopped it). Which field in the pod status shows that, and which fix matches this code rather than a neighboring code?

**Cause.** lastState.terminated.exitCode is 143, SIGTERM. A probe, a rollout, or a person stopped it. The process did not crash.

**Change.** Read events for a liveness kill or a shutdown. If the rollout sent it, look at the new ReplicaSet instead of the exit.

**Guard.** 143 points at who sent SIGTERM.

**Do not.** Ship a new image because the process 'crashed' with 143.

## 194

**Question.** The last termination state is exit code 127 (the command in the image was not found). Which field in the pod status shows that, and which fix matches this code rather than a neighboring code?

**Cause.** lastState.terminated.exitCode is 127. The command in the image was not found.

**Change.** Fix command, args, or the image so the binary exists on PATH. A config change will not create /app/server.

**Guard.** 127 fails the image build or the smoke start.

**Do not.** Change an environment variable and restart.

## 195

**Question.** The last termination state is exit code 126 (the command is not executable). Which field in the pod status shows that, and which fix matches this code rather than a neighboring code?

**Cause.** lastState.terminated.exitCode is 126. The command exists and is not executable, or the mount is noexec.

**Change.** Fix the bit in the image, or the volume mount options. Do not treat it as a missing file (127) or an OOM (137).

**Guard.** 126 and 127 are different checks in the runbook.

**Do not.** Rebuild the cluster.

## 196

**Question.** kubectl describe shows Reason CreateContainerConfigError. That means a referenced ConfigMap or Secret key is missing. What object do you open next, and what change to the pod template actually addresses it?

**Cause.** CreateContainerConfigError means a ConfigMap or Secret key named in the spec is missing, or the object is in another namespace.

**Change.** Open the ConfigMap or Secret and add the key, or fix env.valueFrom / volume key. The pod template reference has to match an object in this namespace.

**Guard.** A missing key fails admission of the container before the process starts, and the event names the key.

**Do not.** Debug the application code. It has not started.

## 197

**Question.** kubectl describe shows Reason CreateContainerError. That means the runtime rejected the spec, often a bad mount or command. What object do you open next, and what change to the pod template actually addresses it?

**Cause.** CreateContainerError means the runtime rejected the container spec after config resolve: a bad mount path, a device, or a command the runtime will not accept.

**Change.** Read the event message. Fix the mount or the command in the pod template. Pulling the image again does not change a mount.

**Guard.** The runtime error string is the change list.

**Do not.** Roll back the cluster.

## 198

**Question.** kubectl describe shows Reason RunContainerError. That means the process could not be started after create. What object do you open next, and what change to the pod template actually addresses it?

**Cause.** RunContainerError means create succeeded and the process could not be started.

**Change.** Read the runtime message. Typical fixes are the entrypoint path, a missing interpreter, or a read-only path the process must write. Change that field.

**Guard.** The message distinguishes run from create.

**Do not.** Treat it as ImagePullBackOff.

## 199

**Question.** kubectl describe shows Reason KillContainerError. That means the runtime could not kill; rare, look at the node. What object do you open next, and what change to the pod template actually addresses it?

**Cause.** KillContainerError means the runtime could not kill the container. It is rare and points at the node runtime, not the app spec.

**Change.** Look at containerd or cri-o on that node, and the kubelet log. Do not edit the Deployment until the node can kill a process.

**Guard.** A node runtime alert exists for this error.

**Do not.** Keep deleting the pod from the API and ignore the node.

## 200

**Question.** kubectl describe shows Reason PreStartHookError. That means a lifecycle hook failed. What object do you open next, and what change to the pod template actually addresses it?

**Cause.** PreStartHookError means a lifecycle preStart hook failed. The app may never have been allowed to run.

**Change.** Open the hook command in the pod template. Fix the command so it exists in the image and succeeds, or remove the hook.

**Guard.** Hook failures are not filed as application crashes.

**Do not.** Change the readiness path.

## 201

**Question.** kubectl describe shows Reason PostStartHookError. That means a lifecycle hook failed after start. What object do you open next, and what change to the pod template actually addresses it?

**Cause.** PostStartHookError means the container started and a postStart hook then failed. The kubelet may kill the container.

**Change.** Fix or remove the postStart command. Confirm it exists in the image and returns 0.

**Guard.** postStart is not the readiness probe. The event says which hook.

**Do not.** Tune the readiness timeout and leave the hook.

## 202

**Question.** kubectl describe shows Reason ImageInspectError. That means the runtime could not inspect a pulled image. What object do you open next, and what change to the pod template actually addresses it?

**Cause.** ImageInspectError means the runtime pulled or found an image and could not inspect it. The image is corrupt, the wrong media type, or the runtime is too old for the manifest.

**Change.** Delete the bad image on the node and pull a manifest this runtime supports. Fix the build if the manifest is invalid. Do not change the Service.

**Guard.** The image inspects on a node of this runtime before the rollout continues.

**Do not.** Raise replicas.

## 203

**Question.** kubectl describe shows Reason InvalidImageName. That means the image string is not a valid reference. What object do you open next, and what change to the pod template actually addresses it?

**Cause.** InvalidImageName means the image string is not a valid reference. The registry was never contacted.

**Change.** Fix the image field: registry host, path, tag or digest, no spaces, no uppercase in the wrong place.

**Guard.** CI rejects an image string that does not parse.

**Do not.** Create an imagePullSecret. The name never got that far.

## 204

**Question.** kubectl describe shows Reason CrashLoopBackOff. That means repeated exits; the reason is the previous termination, not the backoff itself. What object do you open next, and what change to the pod template actually addresses it?

**Cause.** The reason CrashLoopBackOff is the wait. The cause is lastState.terminated of the previous container.

**Change.** Open that terminated state and the previous logs. Change the command, the config, the limit, or the probe that the previous state names.

**Guard.** People are trained not to 'fix' the backoff itself.

**Do not.** Increase the backoff or delete pods in a loop.

## 205

**Question.** The pod uses an init container: an init container waits for a database TCP port. Where does that trap show up (the port is open before the database accepts logins, so the app still crashes)? How do you tell an init failure from an app failure in the describe output?

**Cause.** The init container waits on a TCP port. The port opens before the database accepts logins, so the init exits 0 and the app then crashes.

**Change.** Wait for a real readiness check, or retry inside the app. In describe, init container state is separate from app container state. An init that exited 0 is not the crash.

**Guard.** The init check matches what the app needs, not merely an open port.

**Do not.** Point the liveness probe at the database.

## 206

**Question.** The pod uses an init container: an init container runs a migration. Where does that trap show up (two replicas run the migration at once)? How do you tell an init failure from an app failure in the describe output?

**Cause.** Every replica runs an init migration at the same time. Two writers apply the same schema change.

**Change.** Run the migration as one Job, then start the Deployment. In describe, see more than one pod's init container running the migration.

**Guard.** Migrations are a single writer.

**Do not.** Scale the Deployment to get the migration done faster.

## 207

**Question.** The pod uses an init container: an init container uses an image that is not pulled yet. Where does that trap show up (the app container looks Pending and people debug the app)? How do you tell an init failure from an app failure in the describe output?

**Cause.** The init image is the one that is not pulled. The app container never starts, so the status looks like a pending app.

**Change.** Describe shows the init container in ImagePullBackOff or ErrImagePull and the app container as waiting. Fix the init image reference or pull secret.

**Guard.** The event names the init image, not the app image.

**Do not.** Debug the application image that has not been pulled yet.

## 208

**Question.** The pod uses an init container: an init container exits 0 without doing the work because the command was a shell string in exec form. Where does that trap show up (the shell syntax was not executed)? How do you tell an init failure from an app failure in the describe output?

**Cause.** The init command was a shell string in exec form, so the shell never ran. The container exits 0 without doing the work, or exits 127.

**Change.** Use a real argv, or exec form that calls sh -c with one string. Describe shows the init container terminated and the app started anyway.

**Guard.** Exec-form commands are a JSON array of argv, and a test shows the migration actually ran.

**Do not.** Add a sleep to the app.

## 209

**Question.** The pod uses an init container: an init container requests more memory than the namespace quota. Where does that trap show up (the pod stays Pending and the app image is never pulled)? How do you tell an init failure from an app failure in the describe output?

**Cause.** The init container's memory request exceeds the namespace quota. The pod stays Pending and the app image is never pulled.

**Change.** Describe shows a quota event, and the init container has not started. Lower the init request or raise the quota.

**Guard.** Quota failures are visible before anyone pulls the app image.

**Do not.** Debug ImagePullBackOff on the app container.

## 210

**Question.** A pod is Pending and the event says `0/6 nodes are available: insufficient cpu`. That means requests, not usage, do not fit. What is the fix (lower the request or add capacity; do not delete the pod)? Why is restarting the scheduler the wrong first action?

**Cause.** insufficient cpu means the CPU request does not fit allocatable CPU. Usage is irrelevant. The scheduler is telling the truth.

**Change.** Lower an honest request, or add nodes. Restarting the scheduler repeats the same decision on the same numbers.

**Guard.** Unschedulable CPU alerts on requests versus allocatable.

**Do not.** Restart kube-scheduler. It is not stuck. The math does not fit.

## 211

**Question.** A pod is Pending and the event says `0/6 nodes are available: insufficient memory`. That means the memory request does not fit allocatable. What is the fix (same rule as CPU; usage being low is irrelevant)? Why is restarting the scheduler the wrong first action?

**Cause.** insufficient memory means the memory request does not fit allocatable memory. A low usage graph does not schedule the pod.

**Change.** Lower the request if  the working set is really smaller, or add memory capacity. Do not delete the pod.

**Guard.** The event and the request are the inputs people quote.

**Do not.** Restart the scheduler, or scale the Deployment. More pods also do not fit.

## 212

**Question.** A pod is Pending and the event says `0/6 nodes are available: 6 node(s) had untolerated taint`. That means a taint such as NoSchedule on control-plane or a dedicated pool. What is the fix (add the toleration or pick a different pool)? Why is restarting the scheduler the wrong first action?

**Cause.** Every node has a taint the pod does not tolerate, often control-plane:NoSchedule or a dedicated pool.

**Change.** Add the toleration only if this pod belongs on that pool, or remove the selector that forces it there and let it land on the worker pool.

**Guard.** Tolerations are per workload, not a global 'tolerate everything'.

**Do not.** Restart the scheduler. It will keep refusing the tainted nodes.

## 213

**Question.** A pod is Pending and the event says `0/6 nodes are available: 6 node(s) didn't match Pod's node affinity/selector`. That means the selector names a label no node has. What is the fix (fix the label or the selector; do not remove all selectors blindly)? Why is restarting the scheduler the wrong first action?

**Cause.** The nodeSelector or required affinity names a label no node has.

**Change.** Fix the label or the selector. Do not delete every selector. Something else was using them to stay off the wrong nodes.

**Guard.** A selector that matches zero nodes fails CI against a cluster dump.

**Do not.** Restart the scheduler, or strip all affinity to make it Pending-go-away.

## 214

**Question.** A pod is Pending and the event says `0/6 nodes are available: 6 Insufficient ephemeral-storage`. That means the ephemeral request is larger than what nodes advertise. What is the fix (check emptyDir and the request)? Why is restarting the scheduler the wrong first action?

**Cause.** The ephemeral-storage request is larger than what any node advertises. emptyDir and the request both count.

**Change.** Lower the request or the emptyDir sizeLimit so it fits, or use nodes with a bigger allocatable ephemeral disk.

**Guard.** Ephemeral requests are sized, not left at a copy-pasted number.

**Do not.** Restart the scheduler.

## 215

**Question.** A pod is Pending and the event says `0/3 nodes are available: 3 node(s) didn't match pod topology spread constraints`. That means the skew would be violated. What is the fix (relax the constraint or add a domain)? Why is restarting the scheduler the wrong first action?

**Cause.** topologySpreadConstraints would be violated by placing this pod. The skew budget is already spent.

**Change.** Relax maxSkew, add a domain that is up, or drop the constraint for the duration of a zone failure. Restarting the scheduler cannot invent a domain.

**Guard.** Spread rules have a documented failure mode when a zone is gone.

**Do not.** Delete the pod in a loop.

## 216

**Question.** A pod is Pending and the event says `0/4 nodes are available: 4 node(s) had volume node affinity conflict`. That means the PV is pinned to a zone the pod's other rules exclude. What is the fix (the volume topology and the pod affinity disagree)? Why is restarting the scheduler the wrong first action?

**Cause.** The PersistentVolume is pinned to a zone the pod's other rules exclude. The scheduler will not split the pod from its disk.

**Change.** Change the pod rules so a node in the volume's zone is legal, or use a volume in a zone the pod can enter. Do not expect preemption to move a disk.

**Guard.** Zone and volume topology are reviewed together.

**Do not.** Restart the scheduler.

## 217

**Question.** A pod is Pending and the event says `preemption is not helping`. That means the priority is not higher, or PDB and other rules block the victims. What is the fix (priority is not a force-delete button)? Why is restarting the scheduler the wrong first action?

**Cause.** Preemption is not helping because this pod's priority is not high enough, or PDBs and other rules block every victim.

**Change.** Priority does not force-delete. Raise priority only if this workload should evict others, or free capacity. A PDB of zero disruptions will refuse to yield.

**Guard.** Preemption failures are read as 'no legal victim', not as a scheduler bug.

**Do not.** Restart the scheduler and expect it to kill random pods.

## 218

**Question.** A pod is Pending and the event says `the pod is nominated but still Pending`. That means the nominated node has not actually accepted it yet. What is the fix (wait for the bind event before you reschedule by hand)? Why is restarting the scheduler the wrong first action?

**Cause.** Nominated means a node was chosen as a preemption target. The pod is not bound until that node accepts it.

**Change.** Wait for the Scheduled event. Do not delete and resubmit. You can lose the nomination and start the wait over.

**Guard.** Nominated is not treated as stuck for the first scheduling cycle.

**Do not.** Delete the nominated pod immediately.

## 219

**Question.** A pod is Pending and the event says `a daemonset pod is Pending on one node only`. That means that node has a taint the daemonset does not tolerate. What is the fix (this is not a replica-count problem)? Why is restarting the scheduler the wrong first action?

**Cause.** One DaemonSet pod is Pending because that node has a taint the DaemonSet does not tolerate. Replica count is not the lever. DaemonSets are one per node.

**Change.** Add the toleration to the DaemonSet if it should run there, or accept that the tainted node does not get the agent. Do not scale a DaemonSet.

**Guard.** DaemonSet Pending is debugged as a one-node taint.

**Do not.** Restart the scheduler, or raise a replica field the DaemonSet does not use the way a Deployment does.

## 220

**Question.** Scheduling looks wrong for this resource setup: CPU request 2000m on a node with 2 allocatable CPUs and system reservations. What is the trap (allocatable is less than the cloud vCPU count)? Which number does the scheduler use?

**Cause.** A request of 2000m does not fit a node whose allocatable CPU is under 2. Allocatable is what remains after system reservations. It is less than the cloud vCPU count.

**Change.** The scheduler uses allocatable, minus other pods' requests. Lower the request or pick a bigger node. Do not use the cloud console's vCPU number.

**Guard.** Requests are compared to allocatable in review.

**Do not.** Schedule against the instance type's advertised CPU.

## 221

**Question.** Scheduling looks wrong for this resource setup: memory request equal to the limit on every pod. What is the trap (the node looks empty in metrics and still cannot schedule)? Which number does the scheduler use?

**Cause.** Request equals limit on every pod, so the node looks idle in a usage graph and is still full of reservations. The scheduler uses the sum of requests.

**Change.** Size requests to the reserved share you mean, not to the limit. Usage does not create free schedule room.

**Guard.** A full node with low usage is explained as reserved, not as a bug.

**Do not.** Trust kubectl top over the requests.

## 222

**Question.** Scheduling looks wrong for this resource setup: no requests at all. What is the trap (BestEffort pods schedule, then get evicted first under pressure)? Which number does the scheduler use?

**Cause.** With no requests the pod is BestEffort. It schedules easily. Under pressure it is the first eviction candidate.

**Change.** The scheduler uses requests, and this pod reserved nothing. Set requests so it has a place in the eviction order and so the scheduler accounts for it.

**Guard.** BestEffort is a choice you can see in the pod QoS class.

**Do not.** Leave requests empty because the pod 'fits everywhere'.

## 223

**Question.** Scheduling looks wrong for this resource setup: a limit and no request. What is the trap (Kubernetes copies the limit into the request and you over-subscribe less than you think)? Which number does the scheduler use?

**Cause.** A limit and no request makes Kubernetes copy the limit into the request. You reserve the ceiling, so you over-subscribe less than a small request would.

**Change.** Set the request explicitly to the share you mean to reserve. The scheduler uses that request, which is currently the limit.

**Guard.** Pods do not rely on the default copy unless you want Guaranteed-like reservation.

**Do not.** Set only a limit and expect a small reservation.

## 224

**Question.** Scheduling looks wrong for this resource setup: Guaranteed class by accident. What is the trap (request equals limit for every container, including sidecars, and the node fills with idle guaranteed pods)? Which number does the scheduler use?

**Cause.** Request equals limit on every container, including sidecars, so the QoS class is Guaranteed. Idle guaranteed pods fill the node with reservations.

**Change.** The scheduler sums those requests. Drop sidecar requests to what they need, or stop setting limit equal to request on containers that are idle.

**Guard.** QoS class is checked when a node fills with quiet pods.

**Do not.** Add nodes before looking at the sidecars' requests.

## 225

**Question.** Scheduling looks wrong for this resource setup: Burstable with a huge limit and a tiny request. What is the trap (it schedules anywhere and then OOMs the node or gets evicted)? Which number does the scheduler use?

**Cause.** A tiny request and a huge limit schedules almost anywhere, then the pod can use up to the limit and OOM the node or get evicted when it exceeds the request under pressure.

**Change.** The scheduler used the tiny request. Set the request near the real steady state and the limit near the burst you will actually allow.

**Guard.** Request and limit are both reviewed, not only the limit.

**Do not.** Celebrate that it scheduled.

## 226

**Question.** The taint `node-role.kubernetes.io/control-plane:NoSchedule` is on the node. The affected workload is an app pod with no toleration. Should this pod tolerate it? What breaks if you toleration-everything on every Deployment?

**Cause.** An app pod should not tolerate node-role.kubernetes.io/control-plane:NoSchedule. That taint keeps workloads off the control plane.

**Change.** Leave the toleration off. If you tolerate every taint on every Deployment, app pods land on control planes and on DiskPressure nodes.

**Guard.** App charts do not contain a blanket toleration.

**Do not.** Add operator: Exists and call the pod scheduled.

## 227

**Question.** The taint `node.kubernetes.io/disk-pressure:NoSchedule` is on the node. The affected workload is any new pod, until the pressure clears. Should this pod tolerate it? What breaks if you toleration-everything on every Deployment?

**Cause.** node.kubernetes.io/disk-pressure:NoSchedule means the kubelet is protecting a full disk. New pods should not tolerate it.

**Change.** Free the disk. Do not tolerate the taint. A blanket toleration schedules more writers onto a node that is already evicting.

**Guard.** DiskPressure is fixed on the node, not in the pod spec.

**Do not.** Tolerate it so the deploy goes green.

## 228

**Question.** The taint `node.kubernetes.io/unreachable:NoExecute` is on the node. The affected workload is pods that do not tolerate it, after the grace period. Should this pod tolerate it? What breaks if you toleration-everything on every Deployment?

**Cause.** unreachable:NoExecute evicts pods that do not tolerate it after the grace period, because the node is not heartbeating. An ordinary app should not tolerate it.

**Change.** Let the pod be evicted and rescheduled if the node is really gone. Tolerating every NoExecute keeps traffic on a node the control plane cannot see.

**Guard.** NoExecute tolerations are limited to agents that must stay.

**Do not.** Copy a toleration for unreachable onto every Deployment.

## 229

**Question.** The taint `dedicated=gpu:NoSchedule` is on the node. The affected workload is a GPU pod that forgot the toleration and a non-GPU pod that added it by copy-paste. Should this pod tolerate it? What breaks if you toleration-everything on every Deployment?

**Cause.** dedicated=gpu:NoSchedule is the pool fence. A GPU pod that forgot the toleration stays Pending. A non-GPU pod that copied the toleration steals a GPU node.

**Change.** The GPU workload tolerates that taint and requests a GPU. Everyone else does not. A global toleration removes the fence.

**Guard.** The GPU pool runs only pods that request GPUs.

**Do not.** Tolerate all taints in the template 'so scheduling works'.

## 230

**Question.** The taint `node.kubernetes.io/not-ready:NoExecute` is on the node. The affected workload is pods when the kubelet stops heartbeating. Should this pod tolerate it? What breaks if you toleration-everything on every Deployment?

**Cause.** not-ready:NoExecute drops pods when the kubelet stops heartbeating. An app should not sit on a NotReady node.

**Change.** Do not tolerate it on the Deployment. Fix the kubelet. A blanket toleration keeps serving pods on a node that is NotReady and can split brain a writer.

**Guard.** NotReady is a node incident.

**Do not.** Add the toleration so kubectl stops showing evictions.

## 231

**Question.** The pod spec has requiredDuringSchedulingIgnoredDuringExecution node affinity on a label that exists only in dev. Why does that keep the pod Pending or packed into one place? What do you change, and what availability property were you trying to keep?

**Cause.** requiredDuringSchedulingIgnoredDuringExecution on a label that exists only in dev can never be satisfied in prod. The pod stays Pending. IgnoredDuringExecution means a later label change does not evict it.

**Change.** Use a label that exists in the target cluster, or drop the required term. You were trying to keep the pod on a class of node. A label that is not there provides no availability.

**Guard.** Required affinity is checked against the cluster it deploys to.

**Do not.** Restart the scheduler.

## 232

**Question.** The pod spec has preferredDuringScheduling that everyone treats as required. Why does that keep the pod Pending or packed into one place? What do you change, and what availability property were you trying to keep?

**Cause.** preferredDuringScheduling is a preference. It does not keep a pod Pending. Treating it as required leads people to 'debug' a soft rule while the real required rule is elsewhere, or to pack pods because the preference is the only signal.

**Change.** Read the spec. If you need the constraint, make it required. If you need spread, use topology spread. A preference will not refuse a node.

**Guard.** Soft and hard affinity are different words in review.

**Do not.** Delete pods until they land on the preferred node.

## 233

**Question.** The pod spec has pod anti-affinity required on hostname with replicas greater than the node count. Why does that keep the pod Pending or packed into one place? What do you change, and what availability property were you trying to keep?

**Cause.** Required pod anti-affinity on hostname cannot place more pods than you have nodes. Extra replicas stay Pending.

**Change.** Add nodes, lower replicas, or relax the anti-affinity. You were trying to keep replicas on different machines. The rule is stronger than the cluster.

**Guard.** Replica count and anti-affinity domain count are compared before rollout.

**Do not.** Restart the scheduler.

## 234

**Question.** The pod spec has pod affinity to a database pod that lives in one zone. Why does that keep the pod Pending or packed into one place? What do you change, and what availability property were you trying to keep?

**Cause.** Required pod affinity to a database that lives in one zone packs this app into that zone, or leaves it Pending where the database pod is absent.

**Change.** Prefer a Service and a retry over required pod affinity, unless co-location is the availability property you measured. Affinity to one pod is affinity to one zone.

**Guard.** Zone failure does not depend on a single database pod's presence.

**Do not.** Tighten the affinity after a zone incident.

## 235

**Question.** The pod spec has topologySpreadConstraints on topology.kubernetes.io/zone with maxSkew 1 and only one zone currently up. Why does that keep the pod Pending or packed into one place? What do you change, and what availability property were you trying to keep?

**Cause.** topologySpreadConstraints on zone with maxSkew 1 and one zone up cannot place a pod that would skew the only live zone. Pods stay Pending instead of packing onto the survivors.

**Change.** Relax maxSkew or set whenUnsatisfiable: ScheduleAnyway for a zone-failure policy. You were trying to spread across zones. With one zone up, strict skew fights the outage.

**Guard.** Spread constraints have an outage setting.

**Do not.** Cordon more nodes.

## 236

**Question.** Probe setup: liveness probe calls /health which queries the database. Effect: a two-minute database failover restarts every pod and the outage lasts ten. What is the rule (liveness must mean 'restart this process', not 'my dependency is down')? How do you confirm from events which probe is failing?

**Cause.** The liveness probe calls the database. A two-minute failover fails the probe on every pod. The kubelet restarts them all, and the outage outlasts the database.

**Change.** Liveness must mean 'this process is stuck and only a restart fixes it'. Take the database call out. Confirm the probe name in the Killing event.

**Guard.** A dependency outage does not restart the fleet. The event says Liveness probe failed when a restart was a probe.

**Do not.** Point liveness at a deeper check so 'we notice outages'.

## 237

**Question.** Probe setup: readiness probe hits the same deep dependency. Effect: pods leave the endpoints and traffic shifts, which may be what you want, until every pod is unready and the Service has no backends. What is the rule (decide whether a dependency failure should shed this pod or just error)? How do you confirm from events which probe is failing?

**Cause.** Readiness that depends on the database removes pods from the Service. That is right for one bad pod and wrong when every pod fails and the Service has no backends.

**Change.** Decide whether a dependency failure should shed this pod or whether the pod should stay Ready and return errors. Do not share that handler with liveness. The event names Readiness probe failed.

**Guard.** You can say what the Service does when the database is down, before the incident.

**Do not.** Use one handler for both probes.

## 238

**Question.** Probe setup: there is no startup probe and liveness failureThreshold is 3 with period 10s. Effect: a 45-second JVM boot is killed forever. What is the rule (startupProbe holds liveness off until the app has booted)? How do you confirm from events which probe is failing?

**Cause.** There is no startup probe. Liveness allows 3 times 10 seconds. A 45-second JVM boot is killed, then killed again, forever.

**Change.** Add a startupProbe that covers boot. Liveness starts only after startup succeeds. The event during boot should be startup, not liveness.

**Guard.** Slow starts have a startup budget, not a short liveness budget.

**Do not.** Raise replicas so more JVMs get killed.

## 239

**Question.** Probe setup: readiness and liveness share one handler that always returns 200 if the process is up. Effect: bad pods stay in rotation. What is the rule (readiness has to mean 'send me traffic')? How do you confirm from events which probe is failing?

**Cause.** Both probes return 200 whenever the process is up. A wedged app stays Ready and keeps traffic.

**Change.** Readiness has to mean 'send me traffic': the listener is serving, not merely that PID 1 exists. Split the handlers. Events will not show probe failures if the handler is always 200. Test by hanging the handler.

**Guard.** A hung process is removed from endpoints.

**Do not.** Add a TCP probe on a port that stays open after the app wedges.

## 240

**Question.** Probe setup: the probe TCP-checks a port the admin interface listens on. Effect: the data port is dead and the pod stays Ready. What is the rule (probe the port you serve)? How do you confirm from events which probe is failing?

**Cause.** The probe talks to the admin port. The data port can be dead and the pod stays Ready, so the Service keeps sending users to it.

**Change.** Probe the port you serve. The event shows the probed port. Compare it to the container's listen port.

**Guard.** The probe port and the Service targetPort are the same port.

**Do not.** Probe the admin port because it always answers.

## 241

**Question.** Probe setup: httpGet probe path is /healthz but the app only has /health. Effect: every pod is unready after a correct deploy. What is the rule (diff the path against the binary you actually shipped)? How do you confirm from events which probe is failing?

**Cause.** The probe path is /healthz and the binary only serves /health. Every new pod is unready after a correct deploy. The old pods remain.

**Change.** Diff the probe path against the binary you shipped. The event shows the path and a 404. Change the probe or the route so they match.

**Guard.** The probe path is a test against the image, not a copied annotation.

**Do not.** Roll back a good image because the probe path is wrong. Fix the probe.

## 242

**Question.** Probe setup: timeoutSeconds is 1 and the app is in a cold zone. Effect: spurious failures restart or unready the pod. What is the rule (timeout is not the same as period)? How do you confirm from events which probe is failing?

**Cause.** timeoutSeconds is how long one check may take. periodSeconds is the gap between checks. A 1 second timeout in a cold zone fails probes that would have passed.

**Change.** Raise timeoutSeconds to what a healthy check takes from that zone. Do not shrink period and call it the same knob. The event shows a probe timeout.

**Guard.** Timeout and period are set separately.

**Do not.** Restart the pod. The next probe times out too.

## 243

**Question.** Probe setup: the probe uses https against a pod that is plain http. Effect: probe connection errors look like app crashes. What is the rule (scheme and port have to match the process)? How do you confirm from events which probe is failing?

**Cause.** The probe uses HTTPS against a plain HTTP port, or the reverse. The connection error looks like a crash. The process may be fine.

**Change.** Match scheme and port to the process. The event shows a connection or TLS error, not an application exit, until liveness then kills it.

**Guard.** Scheme is reviewed with the listen port.

**Do not.** Rebuild the app because the probe cannot speak TLS to an HTTP port.

## 244

**Question.** Probe setup: initialDelaySeconds is 60 and startup is usually 5 seconds, and there is no startup probe. Effect: a deadlock in the first minute is invisible, or a slow day still gets killed after the delay. What is the rule (prefer a startup probe with a high failureThreshold)? How do you confirm from events which probe is failing?

**Cause.** initialDelaySeconds is a blind wait. A deadlock in that minute is invisible, and a slow day still gets killed when the delay ends. There is no startup probe.

**Change.** Prefer a startupProbe with a high failureThreshold. It retries until boot finishes or the budget is spent, and it does not hide a deadlock behind a fixed sleep.

**Guard.** Boot is a startup probe, not an initial delay.

**Do not.** Set initialDelaySeconds to 300 and leave liveness aggressive.

## 245

**Question.** Probe setup: exec probe runs a shell that is not in the distroless image. Effect: the probe fails closed and the pod is killed. What is the rule (the probe binary has to exist in the image)? How do you confirm from events which probe is failing?

**Cause.** The exec probe runs a shell. The distroless image has no shell. The probe fails closed and liveness kills a healthy process.

**Change.** The probe binary has to exist in the image. Use an HTTP probe in-process, or a binary you copied. The event says the exec failed, often with a not-found error.

**Guard.** Probes are tested against the runtime image, not against a debug image.

**Do not.** Install bash in the prod image so the probe works.

## 246

**Question.** During a rollout: maxUnavailable 0 and maxSurge 0. What you see: the rollout cannot move. What is the rule (at least one of them must allow a new pod or a missing pod)? What command shows whether the new ReplicaSet is the one failing?

**Cause.** maxUnavailable 0 and maxSurge 0 means the rollout may not add a pod and may not remove one. It cannot move.

**Change.** Set one of them above 0. kubectl rollout status and kubectl get rs show the new ReplicaSet stuck at 0 ready.

**Guard.** A strategy with both at 0 fails review.

**Do not.** Delete the old ReplicaSet.

## 247

**Question.** During a rollout: maxSurge 100% and the cluster has no free CPU. What you see: new pods Pending and the rollout hits ProgressDeadlineExceeded. What is the rule (surge needs spare schedulable capacity)? What command shows whether the new ReplicaSet is the one failing?

**Cause.** maxSurge 100% asks for a full extra copy. There is no free CPU, so the new pods stay Pending and progressDeadlineSeconds fires.

**Change.** Surge needs spare schedulable requests. Lower surge or free capacity. The new ReplicaSet's pods are the Pending ones.

**Guard.** Rollouts are checked against free allocatable, not against current usage.

**Do not.** Delete the old pods first and drop the service to zero.

## 248

**Question.** During a rollout: maxUnavailable 50% on a two-replica service behind a PDB of minAvailable 2. What you see: the PDB and the strategy deadlock. What is the rule (the disruption budget and the rollout strategy have to agree)? What command shows whether the new ReplicaSet is the one failing?

**Cause.** maxUnavailable 50% on two replicas wants to take one down. A PDB of minAvailable 2 allows zero disruptions. They deadlock.

**Change.** Make the PDB and the strategy agree. For two replicas that must keep two, you need surge, not unavailability, or you need a third replica. The new ReplicaSet does not advance, and drain or rollout events say the PDB blocked it.

**Guard.** PDB minAvailable is strictly looser than the replica count when the strategy needs a hole.

**Do not.** Remove the PDB and call the deadlock fixed without deciding how many pods may be down.

## 249

**Question.** During a rollout: the new pods fail readiness. What you see: the old pods stay, which is correct, and the rollout waits. What is the rule (do not delete the old ReplicaSet to 'unstick' it)? What command shows whether the new ReplicaSet is the one failing?

**Cause.** New pods fail readiness, so the Deployment keeps the old pods. That is the strategy working. The rollout waits.

**Change.** Do not delete the old ReplicaSet. Fix the new pods' probe, image, or config. kubectl get rs shows the new one not ready and the old one still fully available.

**Guard.** A bad rollout does not delete the working ReplicaSet.

**Do not.** Delete the old ReplicaSet to unstick the rollout.

## 250

**Question.** During a rollout: progressDeadlineSeconds is 60 and the image pull takes 90. What you see: the Deployment is marked failed even though it would have worked. What is the rule (the deadline has to cover pull plus startup probe)? What command shows whether the new ReplicaSet is the one failing?

**Cause.** progressDeadlineSeconds is 60 and the pull takes 90. The Deployment is marked ProgressDeadlineExceeded even though the pods would have become ready.

**Change.** Set the deadline above pull plus startup probe. The new ReplicaSet is the one that was still pulling when the deadline fired.

**Guard.** The deadline covers the slowest pull you allow.

**Do not.** Roll back a release that only needed more time, without noting the deadline.

## 251

**Question.** During a rollout: you kubectl rollout undo. What you see: the previous ReplicaSet is scaled up, including its old env and probes. What is the rule (undo is only as good as the revision history)? What command shows whether the new ReplicaSet is the one failing?

**Cause.** kubectl rollout undo scales up the previous ReplicaSet, including that revision's env and probes. It does not undo a ConfigMap edited in place.

**Change.** Undo is only as good as revisionHistoryLimit and as good as what was in the pod template. kubectl rollout history shows whether there is a previous revision.

**Guard.** Config that must roll back is part of the pod template.

**Do not.** Undo and expect an in-place ConfigMap edit to revert.

## 252

**Question.** During a rollout: revisionHistoryLimit is 0. What you see: undo has nothing to return to. What is the rule (keep enough revisions to roll back)? What command shows whether the new ReplicaSet is the one failing?

**Cause.** revisionHistoryLimit is 0, so old ReplicaSets are deleted. Undo has nothing to scale up.

**Change.** Keep enough revisions to roll back the last known good pod template. History will show only the current revision until you do.

**Guard.** The limit is at least 2 in production.

**Do not.** Recreate the old spec from memory and call it undo.

## 253

**Question.** During a rollout: a shared ConfigMap is changed in place. What you see: pods do not restart, so some run old config in memory and the mount is eventually updated. What is the rule (decide how config rolls: new pod template, not a silent file swap)? What command shows whether the new ReplicaSet is the one failing?

**Cause.** A ConfigMap edited in place does not change the pod template, so pods are not recreated. Env vars stay at the old values. A mounted file may update later, and the process may ignore the file.

**Change.** Roll config by pointing the pod template at a new object, or by changing an annotation so a new ReplicaSet is created. kubectl get rs will show no new revision for an in-place edit.

**Guard.** Config rollouts show a new ReplicaSet.

**Do not.** Edit the live ConfigMap and assume every pod restarted.

## 254

**Question.** During a rollout: you change only the image of a sidecar. What you see: the whole pod recreates and the app restarts too. What is the rule (a pod is the restart boundary)? What command shows whether the new ReplicaSet is the one failing?

**Cause.** A pod is the restart boundary. Changing the sidecar image changes the pod template, so the app container is recreated too.

**Change.** Expect the app to restart, or split the sidecar into its own pod if it must roll alone. The new ReplicaSet replaces pods, not containers in isolation.

**Guard.** Sidecar image bumps are announced as an app restart.

**Do not.** Patch the sidecar and expect the app process to keep its PID.

## 255

**Question.** During a rollout: blue/green by two Deployments and one Service selector. What you see: the selector matches both and traffic splits by accident. What is the rule (the selector has to be the color you mean)? What command shows whether the new ReplicaSet is the one failing?

**Cause.** Two Deployments and one Service whose selector matches both colors split traffic by accident.

**Change.** The selector has to match only the color you mean to serve. kubectl get endpoints shows pods from both Deployments until it does.

**Guard.** A color switch changes the selector and then verifies endpoints.

**Do not.** Share labels between blue and green.

## 256

**Question.** a Deployment and a bare pod with the same labels. Effect: the ReplicaSet fights the bare pod or the Service selects both. What should you do (owned pods only; labels are not free)?

**Cause.** A bare pod uses the same labels as the Deployment. The ReplicaSet may fight it, and the Service selects both.

**Change.** Delete the bare pod and own pods only through the workload. Labels are an identity, not a free tag.

**Guard.** Debugging pods are not given production selectors.

**Do not.** Leave the bare pod because it is 'the same app'.

## 257

**Question.** replicas: 1 and a PDB minAvailable: 1. Effect: drain never finishes. What should you do (a budget needs a spare)?

**Cause.** replicas is 1 and PDB minAvailable is 1. Voluntary disruption is allowed zero times. Drain never finishes.

**Change.** A budget needs a spare. Raise replicas above minAvailable, or drop the PDB on a single replica.

**Guard.** PDBs are compared to replica count before a node upgrade.

**Do not.** kubectl delete the pod and call the drain done. That skips the budget.

## 258

**Question.** a StatefulSet with a RollingUpdate and a broken pod-1. Effect: pod-2 is never updated because order is strict. What should you do (partition or fix pod-1; do not delete pod-2 to hurry)?

**Cause.** StatefulSet RollingUpdate is ordered. pod-1 is broken, so pod-2 is never updated.

**Change.** Fix pod-1, or set partition so you are not pretending the rest should move. Do not delete pod-2 to hurry. That pod is the one still on the old version on purpose.

**Guard.** A stuck ordinal is the incident, not the later ordinals.

**Do not.** Delete the healthy later pods.

## 259

**Question.** a StatefulSet volumeClaimTemplate size is changed. Effect: existing PVCs do not resize just because the template changed. What should you do (know which fields are immutable)?

**Cause.** volumeClaimTemplates are applied when a PVC is created. Changing the template size does not resize PVCs that already exist. Some fields are immutable.

**Change.** Resize the existing PVC if the StorageClass allows expansion, or replace the volume with a plan. Do not expect a rolling restart to grow the disk.

**Guard.** Template changes and existing PVCs are checked as different objects.

**Do not.** Delete the StatefulSet and assume the disks resize. You may delete the claims too if you are careless.

## 260

**Question.** parallel pod management on a StatefulSet. Effect: you lose the ordered guarantee you chose StatefulSet for. What should you do (if you do not need order or identity, use a Deployment)?

**Cause.** podManagementPolicy Parallel starts and updates all ordinals at once. You gave up the ordered guarantee you picked a StatefulSet for.

**Change.** If you do not need order or stable identity, use a Deployment. If you need order, set OrderedReady.

**Guard.** Parallel is a written exception.

**Do not.** Set Parallel and also document that failover is ordered.

## 261

**Question.** a DaemonSet update strategy OnDelete. Effect: nodes keep the old agent until someone deletes the pod. What should you do (that is how you get a silent version skew)?

**Cause.** OnDelete waits until someone deletes the pod. Nodes keep the old agent, and you get silent version skew.

**Change.** Use RollingUpdate for an agent that should move, or schedule the deletes. Do not assume a DaemonSet edit rolled the cluster.

**Guard.** DaemonSet status shows how many nodes are still on the old revision.

**Do not.** Tell people the agent is upgraded because the spec changed.

## 262

**Question.** a DaemonSet with a resource request larger than a small node. Effect: that node never gets the agent and you lose logs or CNI there. What should you do (size the daemon for the smallest node)?

**Cause.** The DaemonSet request is larger than a small node's allocatable. That node never gets the agent, so logs or CNI are missing there.

**Change.** Size the daemon for the smallest node, or do not put that node in the cluster. A pending DaemonSet pod is this, not a replica bug.

**Guard.** The smallest node is in the DaemonSet sizing check.

**Do not.** Raise the request further and add a toleration.

## 263

**Question.** a Job with backoffLimit 6 and a bug that always fails. Effect: it retries six times and then stops. What should you do (look at the Job status, not a Deployment rollout)?

**Cause.** backoffLimit 6 means six failures, then the Job stops. It is not a Deployment rollout.

**Change.** kubectl describe job shows the failed count. Fix the bug. Do not look at Deployment conditions.

**Guard.** Job failure is read from the Job status.

**Do not.** kubectl rollout undo on a Job.

## 264

**Question.** a Job with completions 10 and parallelism 10 that is not idempotent. Effect: double side effects. What should you do (what does the work item key have to be?)?

**Cause.** completions 10 and parallelism 10 on work that is not idempotent runs the same side effect twice when a pod retries or two pods take the same item.

**Change.** Give each work item a key and a completion record so a second run is a no-op. Lower parallelism until that exists.

**Guard.** Retries cannot double-charge or double-send.

**Do not.** Raise parallelism on a non-idempotent script.

## 265

**Question.** a CronJob with concurrencyPolicy Allow and a job that runs longer than the interval. Effect: overlapping jobs pile up. What should you do (Forbid or Replace, on purpose)?

**Cause.** concurrencyPolicy Allow lets the next CronJob start while the previous Job is still running. They pile up.

**Change.** Set Forbid or Replace on purpose. Allow is only if overlap is safe.

**Guard.** Long jobs cannot stack unless the policy says so.

**Do not.** Leave Allow because it is the default.

## 266

**Question.** startingDeadlineSeconds is short and the controller was down. Effect: missed runs are skipped or counted failed. What should you do (know which misses you still want)?

**Cause.** startingDeadlineSeconds counts a missed schedule as failed once the controller notices, or skips it, depending on the miss. A short deadline plus a controller outage marks or drops runs you may have wanted.

**Change.** Set the deadline only if you know which missed runs should not start late. Read the CronJob events after an outage before you assume the jobs ran.

**Guard.** Missed schedules are an explicit policy.

**Do not.** Shorten the deadline so a late run 'fails faster' without deciding you wanted the run.

## 267

**Question.** a bare pod on a node that is drained. Effect: it is gone and nothing recreates it. What should you do (that is why workloads exist)?

**Cause.** A bare pod is not recreated when the node drains. Nothing owns it.

**Change.** Put it in a Deployment, StatefulSet, DaemonSet, or Job. That is why those objects exist.

**Guard.** Production processes have an owner reference.

**Do not.** kubectl run a bare pod in prod and leave it.

## 268

**Question.** The team picked a Deployment for this workload. When is that the right object (stateless replicas behind a Service)? When is it the wrong object (stable network identity or per-replica disks)?

**Cause.** A Deployment is right for stateless replicas behind a Service.

**Change.** It is wrong when you need a stable network identity or a disk per replica. Use a StatefulSet for that.

**Guard.** Stateless and stateful are chosen on purpose.

**Do not.** Put a database on a Deployment with one shared RWO volume.

## 269

**Question.** The team picked a StatefulSet for this workload. When is that the right object (stable DNS names and a PVC per ordinal)? When is it the wrong object (a stateless API)?

**Cause.** A StatefulSet is right for stable DNS names and a PVC per ordinal.

**Change.** It is wrong for a stateless API. You pay for order and identity you will not use.

**Guard.** StatefulSet is not the default for every workload.

**Do not.** Use a StatefulSet because it 'sounds safer'.

## 270

**Question.** The team picked a DaemonSet for this workload. When is that the right object (one agent per node)? When is it the wrong object (a replicated API)?

**Cause.** A DaemonSet is right for one agent per node.

**Change.** It is wrong for a replicated API. You would get one pod per node and no replica control.

**Guard.** Agents are DaemonSets. APIs are Deployments.

**Do not.** Run the API as a DaemonSet to 'cover the nodes'.

## 271

**Question.** The team picked a Job for this workload. When is that the right object (run to completion)? When is it the wrong object (a long-running server)?

**Cause.** A Job is right for work that should run to completion.

**Change.** It is wrong for a long-running server. A completed container will not keep listening.

**Guard.** Servers are Deployments. Batch is a Job.

**Do not.** Wrap the API in a Job so it restarts cleanly. It will exit and stay completed.

## 272

**Question.** The team picked a CronJob for this workload. When is that the right object (a schedule of Jobs)? When is it the wrong object (a queue consumer that should be a Deployment)?

**Cause.** A CronJob is right for a schedule of Jobs.

**Change.** It is wrong for a queue consumer. That should be a Deployment that stays up. A CronJob that polls every minute is a slow, overlapping consumer.

**Guard.** Consumers are deployments. Schedules are CronJobs.

**Do not.** Consume the queue from a CronJob with concurrencyPolicy Allow.

## 273

**Question.** The team picked a ReplicaSet by hand for this workload. When is that the right object (almost never; the Deployment owns it)? When is it the wrong object (day-to-day releases)?

**Cause.** A hand-written ReplicaSet is almost never right. A Deployment owns the ReplicaSet and stores rollout history.

**Change.** Use a Deployment for day-to-day releases. A bare ReplicaSet has no rollout undo.

**Guard.** People apply Deployments, not ReplicaSets.

**Do not.** Edit the ReplicaSet the Deployment owns. The Deployment will fight you.

## 274

**Question.** the Service has no Endpoints. Effect: the selector matches nothing, or no pods are Ready. What do you check (compare selector to pod labels and Ready conditions)?

**Cause.** The Service has no endpoints. Either the selector matches no pods, or no matching pod is Ready.

**Change.** Compare the Service selector to the pod labels, then the Ready condition. kubectl get endpointslices -o wide shows the empty set.

**Guard.** An alert fires when a Service that should have traffic has zero ready endpoints.

**Do not.** Restart CoreDNS first. The selector is local and cheaper to check.

## 275

**Question.** Endpoints exist but clients still time out. Effect: NetworkPolicy, the wrong containerPort, or the app bound to localhost. What do you check (the Service is not the only hop)?

**Cause.** Endpoints exist, so the selector and Ready succeeded. Clients still time out because of NetworkPolicy, a wrong target port, or a process bound to 127.0.0.1.

**Change.** The Service is not the only hop. Check policy, the process listen address, and targetPort.

**Guard.** A timeout with healthy endpoints sends you past the Service object.

**Do not.** Recreate the Service. The endpoints were already right.

## 276

**Question.** containerPort is 80 and the app listens on 8080. Effect: the Endpoints port is the one clients use and it is forwarded to the wrong port. What do you check (targetPort has to be the process port)?

**Cause.** containerPort is documentary. The app listens on 8080 and the Service sends to 80, so the endpoint port is wrong.

**Change.** Set targetPort to the port the process listens on. containerPort does not have to match, but targetPort does.

**Guard.** A connection test uses the Service port and reaches the process port.

**Do not.** Change only containerPort and expect kube-proxy to follow it.

## 277

**Question.** two Services select the same pods. Effect: you are splitting traffic by accident or double-counting metrics. What do you check (labels need a purpose)?

**Cause.** Two Services select the same pods, so traffic is split by accident or metrics are double-counted.

**Change.** Give each Service a selector that means one thing. Labels need a purpose.

**Guard.** Overlapping selectors are a review failure.

**Do not.** Add another Service to 'be safe' with the same labels.

## 278

**Question.** ClusterIP from outside the cluster. Effect: it is not routed there. What do you check (that type is in-cluster only)?

**Cause.** ClusterIP is routed only inside the cluster. From a laptop or the public internet it is not a destination.

**Change.** Use an Ingress, a LoadBalancer, or a port-forward, and know which one you are testing. Do not expose ClusterIP on a router.

**Guard.** The Service type is named in the client path.

**Do not.** Give the ClusterIP to an external user.

## 279

**Question.** NodePort works on the node IP and not on localhost of your laptop. Effect: you are not on the node network. What do you check (use a port-forward or an Ingress for local dev, and know which one you are testing)?

**Cause.** NodePort listens on the node IPs. Your laptop is not on that network, so localhost on the laptop is a different machine.

**Change.** Use kubectl port-forward or an Ingress for local dev, and say which one you tested. A NodePort success on the node does not mean localhost works.

**Guard.** The test host is written down.

**Do not.** Debug the app because localhost refused a NodePort.

## 280

**Question.** LoadBalancer stays Pending. Effect: no cloud controller allocated an address. What do you check (on bare metal nothing will, unless you installed one)?

**Cause.** LoadBalancer stays Pending when no controller allocates an address. Bare metal does not have one unless you installed it.

**Change.** Install a controller or use NodePort/Ingress. On a cloud cluster, check the cloud-controller-manager.

**Guard.** Pending LoadBalancers are expected on bare metal without a controller.

**Do not.** Delete the Service in a loop and wait for an external IP.

## 281

**Question.** externalTrafficPolicy Local. Effect: nodes without a local pod drop the flow or the balancer only uses some nodes. What do you check (you kept the client IP and lost even spreading)?

**Cause.** externalTrafficPolicy Local keeps the client source IP and does not SNAT onto other nodes. Nodes without a local ready pod drop the flow, and the balancer may only use some nodes.

**Change.** You traded even spreading for the real client IP. Put a ready pod on the nodes you expect to receive traffic, or use Cluster policy if you do not need the source IP.

**Guard.** The policy and the node coverage are reviewed together.

**Do not.** Expect every node to answer when only two have pods.

## 282

**Question.** a headless Service. Effect: clients get pod IPs, not a VIP, and must handle some of those IPs being down. What do you check (that is for StatefulSet identity, not for a simple HTTP API)?

**Cause.** A headless Service (clusterIP: None) returns pod IPs. There is no VIP. Clients must tolerate some of those IPs being down.

**Change.** Use it for StatefulSet identity. A simple HTTP API wants a normal ClusterIP.

**Guard.** Headless is a choice you can see in the spec.

**Do not.** Point a browser-facing API at a headless Service and expect one stable address.

## 283

**Question.** sessionAffinity ClientIP. Effect: one NAT hides many clients behind one IP and pins them all. What do you check (affinity is a hint, not a transaction boundary)?

**Cause.** sessionAffinity ClientIP pins on the source IP the Service sees. One NAT hides many clients behind one address, so they all stick to one pod.

**Change.** Affinity is a hint, not a transaction boundary. Do not use it as the only session store. A NAT makes it wrong.

**Guard.** Sessions live in a store, not in ClientIP, when clients share an address.

**Do not.** Turn on ClientIP and remove the shared session store.

## 284

**Question.** DNS: the app calls http://api and it works in one namespace and not another. Effect: short names only search the local namespace. What is going on (use api.other.svc.cluster.local or run it in the same namespace on purpose)?

**Cause.** Short names search only the local namespace. http://api from another namespace does not find payments/api.

**Change.** Call api.payments.svc.cluster.local, or run the client in the same namespace on purpose.

**Guard.** Cross-namespace calls use the full DNS name.

**Do not.** Change CoreDNS because a short name failed in one namespace and worked in another.

## 285

**Question.** DNS: ndots:5 and a name with fewer dots. Effect: every lookup tries cluster search domains first and adds latency. What is going on (know your search list)?

**Cause.** ndots:5 makes a name with fewer than 5 dots try every cluster search domain first. Each lookup pays that latency before it tries the name as absolute.

**Change.** Know the search list. Use a trailing dot or a name that will not walk the search list when you mean an external host.

**Guard.** External lookups are measured, not assumed instant.

**Do not.** Raise ndots further.

## 286

**Question.** DNS: CoreDNS is CrashLooping. Effect: every Service name fails and people debug the application. What is going on (check kube-system DNS before the app)?

**Cause.** CoreDNS is CrashLooping, so every Service name fails. People then debug each application.

**Change.** Check kube-system DNS before the app. If CoreDNS cannot start, no amount of app config will resolve kubernetes.default.

**Guard.** A cluster DNS alert pages before app teams do.

**Do not.** Roll every Deployment.

## 287

**Question.** DNS: a pod sets dnsPolicy Default. Effect: it uses the node's resolver and not CoreDNS. What is going on (Service names stop resolving)?

**Cause.** dnsPolicy Default uses the node's resolver, not CoreDNS. Service names stop resolving.

**Change.** Use ClusterFirst unless this pod must see only node DNS. Default is not the Kubernetes default for pods. The Kubernetes default is ClusterFirst.

**Guard.** dnsPolicy is explicit when it is not ClusterFirst.

**Do not.** Edit /etc/resolv.conf in the image.

## 288

**Question.** DNS: stale DNS after a rollout. Effect: a client cached the old pod IP past the TTL. What is going on (who cached it, and for how long)?

**Cause.** A client cached the old pod IP past the TTL. The new pod is Ready and the client still connects to the dead IP.

**Change.** Find who cached it and for how long. Java and some HTTP clients cache DNS independently of the Kubernetes TTL.

**Guard.** Clients honor a short TTL, or reconnect by name.

**Do not.** Restart CoreDNS to flush a cache that lives inside the client.

## 289

**Question.** DNS: ExternalName pointing at a third party. Effect: no proxying happens; the client connects directly and NetworkPolicy may not see what you think. What is going on (ExternalName is a CNAME, not a gateway)?

**Cause.** ExternalName is a CNAME. The client connects directly to the third party. kube-proxy does not proxy the bytes, and NetworkPolicy on the Service does not see the path you think.

**Change.** Treat it as DNS, not as a gateway. Policy has to allow the egress to the real address.

**Guard.** ExternalName is not used as an egress firewall.

**Do not.** Write a NetworkPolicy on the ExternalName and expect it to filter the third-party connection.

## 290

**Question.** Ingress: Ingress returns 503. Effect: the backend Service has no ready endpoints. Where is the failure (the Ingress is telling the truth; debug the pods)?

**Cause.** Ingress 503 with a backend that has no ready endpoints is the Ingress telling the truth.

**Change.** Debug the pods: Ready, selector, and the probe. The failure is not the Ingress rule.

**Guard.** 503 routes to endpoints first.

**Do not.** Edit the Ingress path while endpoints are empty.

## 291

**Question.** Ingress: Ingress returns 404 from the controller. Effect: no rule matched the host or path. Where is the failure (the request never reached the app)?

**Cause.** 404 from the controller means no rule matched host or path. The app never saw the request.

**Change.** Fix host, path, and ingress class. Do not read the app logs for this request. They will not contain it.

**Guard.** Controller 404 and app 404 are distinguished.

**Do not.** Roll the app because the controller returned 404.

## 292

**Question.** Ingress: two Ingresses claim the same host and path. Effect: one wins by a controller-specific rule and the other looks 'broken'. Where is the failure (know which object is admitted)?

**Cause.** Two Ingress objects claim the same host and path. The controller admits one by its own rule. The other looks broken and is simply not the winner.

**Change.** Find which object was admitted. Merge the rule or change the host. Do not debug the pod of the loser.

**Guard.** One host and path has one owner.

**Do not.** Keep both and raise replicas.

## 293

**Question.** Ingress: path is /api and the app expects /. Effect: the app generates wrong redirects. Where is the failure (rewrite or teach the app its prefix)?

**Cause.** The Ingress path is /api and the app expects /. Redirects and asset URLs are generated for the wrong prefix.

**Change.** Rewrite the path at the controller, or teach the app its external prefix. The failure is in front of the app's router or inside URL generation.

**Guard.** The external prefix is configuration, not an accident.

**Do not.** Change the Service port.

## 294

**Question.** Ingress: TLS secret is in the wrong namespace. Effect: the controller serves the default cert and clients see a name mismatch. Where is the failure (secrets are namespace-local)?

**Cause.** TLS secrets are namespace-local. A secret in another namespace is invisible, so the controller serves its default certificate and clients see a name mismatch.

**Change.** Put the secret in the Ingress namespace and name it in the spec.

**Guard.** The certificate's names match the host, and the secret is in the same namespace.

**Do not.** Copy only the Ingress object into the new namespace.

## 295

**Question.** Ingress: the Ingress class is unset and two controllers are installed. Effect: nothing or the wrong one picks it up. Where is the failure (set the class)?

**Cause.** No ingress class and two controllers means nothing, or the wrong controller, picks the object up.

**Change.** Set the class. Confirm which controller has the route.

**Guard.** Every Ingress names a class when more than one controller exists.

**Do not.** Install a third controller.

## 296

**Question.** Ingress: Gateway API and Ingress both exist. Effect: only one of them has the route. Where is the failure (know which data plane you are looking at)?

**Cause.** Gateway API and Ingress are both installed. Only one of them has this route. You may be looking at the other data plane.

**Change.** Find which object the address is actually programmed from. Do not assume the Ingress you edited is the one serving.

**Guard.** The live route has one API.

**Do not.** Edit both and hope they merge.

## 297

**Question.** Ingress: proxy-body-size default. Effect: uploads fail at the controller and the app logs show nothing. Where is the failure (the failure is in front of the pod)?

**Cause.** Uploads fail at the controller's default body size. The app logs show nothing because the request never arrived.

**Change.** Raise the proxy body size on the controller, or reject the large body on purpose. The failure is in front of the pod.

**Guard.** Upload limits are set where the bytes stop.

**Do not.** Debug the app handler for a request it did not receive.

## 298

**Question.** a deny-all ingress policy is applied and the allow rule selects the wrong pod labels. Effect: the Service has endpoints and every connection still times out. What is the rule (policy is on pods, not on Services)?

**Cause.** A deny-all ingress policy plus an allow rule on the wrong labels drops the packets. The Service still has endpoints. Policy selects pods, not Services.

**Change.** Fix the pod selector. Test from the real client. Endpoints staying populated does not mean the policy allowed the flow.

**Guard.** A deny test and an allow test exist for this policy.

**Do not.** Recreate the Service.

## 299

**Question.** egress is default deny and DNS was not allowed. Effect: the app cannot resolve names and the error looks like a bad hostname. What is the rule (UDP and TCP 53 to the DNS pods have to be explicit)?

**Cause.** Egress default-deny without DNS blocks UDP and TCP 53 to the DNS pods. The app reports a bad hostname.

**Change.** Allow DNS to the DNS pods explicitly, both protocols. Then allow the application egress.

**Guard.** A new default-deny is tested with a name lookup.

**Do not.** Change the application hostname.

## 300

**Question.** the policy allows the namespace and the client moves to a new namespace. Effect: traffic stops after a 'harmless' move. What is the rule (selectors are the contract)?

**Cause.** The policy allows a namespace by label. Moving the client to a new namespace drops it out of the selector. Traffic stops after a move that looked harmless.

**Change.** Selectors are the contract. Update the policy in the same change as the move.

**Guard.** Namespace moves list the policies that name the old namespace.

**Do not.** Call it an application outage and roll back the image.

## 301

**Question.** the CNI does not implement NetworkPolicy. Effect: the objects apply and enforce nothing. What is the rule (test a deny, do not trust the YAML)?

**Cause.** The CNI does not implement NetworkPolicy. The objects apply and enforce nothing. A deny that still connects proves it.

**Change.** Test a deny before you trust the YAML. Install a provider that enforces, or stop telling people the cluster has policy.

**Guard.** A deny test runs in CI against this CNI.

**Do not.** Add more policy objects to a CNI that ignores them.

## 302

**Question.** you allow ingress from the Ingress controller namespace. Effect: health checks from the controller work and pod-to-pod from the app namespace still fails. What is the rule (each caller needs a rule)?

**Cause.** Allowing the ingress-controller namespace lets health checks through. Pod-to-pod calls from the app namespace still fail. Each caller needs a rule.

**Change.** Add a rule for the app namespace. Do not expect the controller rule to cover other clients.

**Guard.** Each client identity is in the policy.

**Do not.** Widen the rule to all namespaces because one test failed.

## 303

**Question.** a policy selects pods but the port is the Service port not the pod port. Effect: the allow does not match the packet. What is the rule (policies see the pod port)?

**Cause.** The policy port is the Service port. The packet the kubelet sees is to the pod port. The allow does not match.

**Change.** Policies see the pod port. Put that port in the rule.

**Guard.** Policy ports are compared to container ports, not Service ports.

**Do not.** Copy the Service port into every NetworkPolicy.

## 304

**Question.** IPv6 and IPv4. Effect: you allowed only one family. What is the rule (dual stack needs both if you use ipBlock)?

**Cause.** An ipBlock or a rule that names only one IP family drops the other. Dual stack needs both if you use ipBlock.

**Change.** Allow the IPv4 and IPv6 ranges you actually route.

**Guard.** Dual-stack policy tests use both families.

**Do not.** Allow 0.0.0.0/0 and assume ::/0 went with it.

## 305

**Question.** a debug curl pod in the same namespace works. Effect: it matches a broad podSelector and production clients in another namespace do not. What is the rule (your test used a different identity)?

**Cause.** A debug curl pod in the same namespace matches a broad podSelector. Production clients in another namespace do not. The test used a different identity.

**Change.** Test as the real client. A success from a debug pod is not an allow for prod.

**Guard.** Tests use the client namespace and labels that production uses.

**Do not.** Mark the policy done because curl from the same namespace worked.

## 306

**Question.** Storage: PVC is Pending. Effect: no StorageClass, a class that does not match, or the provisioner is down. What do you change (describe the PVC, not just the pod)?

**Cause.** The PVC is Pending: no StorageClass, the class does not match, or the provisioner is down. The pod cannot mount what does not exist.

**Change.** Describe the PVC, not only the pod. Fix the class or the provisioner.

**Guard.** Pending PVCs page on the provisioner, not on the app.

**Do not.** Delete the pod.

## 307

**Question.** Storage: two pods mount one ReadWriteOnce volume. Effect: the second stays ContainerCreating or the attach fails. What do you change (RWO means one node)?

**Cause.** ReadWriteOnce attaches to one node. A second pod on another node stays ContainerCreating or fails the attach.

**Change.** Keep a single attaching pod, or use an access mode the class actually offers. RWO means one node.

**Guard.** RWO volumes are not mounted by two nodes in the design.

**Do not.** Scale the Deployment that shares one RWO claim.

## 308

**Question.** Storage: ReadWriteMany is requested and the class only offers RWO. Effect: the PVC stays Pending forever. What do you change (the access mode has to exist in the class)?

**Cause.** The claim asks for ReadWriteMany and the class only offers RWO. The PVC stays Pending forever. Nothing is broken in the pod spec's containers.

**Change.** Request an access mode the class provides, or pick a class that provides RWX.

**Guard.** Access mode and StorageClass are a pair in review.

**Do not.** Delete the pod and wait.

## 309

**Question.** Storage: the pod is in zone A and the PV is in zone B. Effect: volume node affinity conflict. What do you change (topology is part of scheduling)?

**Cause.** The pod is scheduled, or wants to schedule, in zone A and the PV is in zone B. The event is volume node affinity conflict.

**Change.** Topology is part of scheduling. Let the pod run in the volume's zone, or create the volume in the pod's zone.

**Guard.** Zone constraints and volumes are drawn on one diagram.

**Do not.** Force the pod onto zone A with a nodeSelector and keep the zone B disk.

## 310

**Question.** Storage: a hostPath volume. Effect: it exists on one node and is empty or dangerous on another. What do you change (hostPath is not a PVC)?

**Cause.** hostPath is a directory on one node. The next node has a different directory, an empty one, or a sensitive host path.

**Change.** hostPath is not a PVC. Use a volume the provisioner creates, unless you are an agent that must see that exact node path.

**Guard.** hostPath is an exception with a node-local reason.

**Do not.** Use hostPath for a database so it is 'fast'.

## 311

**Question.** Storage: emptyDir fills the node disk. Effect: the node gets DiskPressure and evicts unrelated pods. What do you change (set a sizeLimit)?

**Cause.** emptyDir with no sizeLimit can fill the node disk. The kubelet sets DiskPressure and evicts unrelated pods.

**Change.** Set a sizeLimit on the emptyDir.

**Guard.** Every emptyDir that can grow has a limit.

**Do not.** Raise the node's disk alert threshold and leave the emptyDir uncapped.

## 312

**Question.** Storage: the Deployment template uses one PVC for many replicas. Effect: only one replica can attach, or they corrupt shared state. What do you change (that is a StatefulSet claim template or an RWX design, on purpose)?

**Cause.** A Deployment of many replicas naming one PVC either fails to attach or corrupts shared state on one RWO disk.

**Change.** Use a StatefulSet volumeClaimTemplate for a disk per ordinal, or a class that is actually RWX, and choose that on purpose.

**Guard.** Shared disks are an explicit design, not a Deployment shortcut.

**Do not.** Scale the Deployment and hope the cloud disk goes multi-attach.

## 313

**Question.** Storage: you delete a PVC with a reclaim policy Delete. Effect: the cloud disk is deleted. What do you change (know the policy before you clean up)?

**Cause.** Reclaim policy Delete means deleting the PVC deletes the cloud disk.

**Change.** Know the policy before you clean up. If you needed the bytes, the policy should have been Retain, and you should have snapshotted first.

**Guard.** Cleanup commands name the reclaim policy.

**Do not.** Delete the PVC to 'recreate a stuck pod' on a Delete class.

## 314

**Question.** Storage: reclaim policy Retain. Effect: the PV sticks around Released and will not bind to a new claim. What do you change (you must recycle or replace it on purpose)?

**Cause.** Retain leaves the PV Released after the PVC is gone. It will not bind to a new claim by itself.

**Change.** Recycle or replace it on purpose: clear the claimRef only if you mean this new claim to take that disk, or provision a new volume.

**Guard.** Released PVs are a queue someone owns.

**Do not.** Delete the PV object and expect the cloud disk to stay attached to a new claim automatically.

## 315

**Question.** Storage: fsGroup is unset and the volume is root-owned. Effect: the non-root process cannot write. What do you change (securityContext has to match the volume)?

**Cause.** fsGroup is unset and the volume is root-owned. The non-root process cannot write.

**Change.** Set securityContext.fsGroup to the runtime group, or chown the volume to that uid. The security context has to match the volume.

**Guard.** A non-root pod can write its data directory on first start.

**Do not.** Run the container as root so the volume is writable.

## 316

**Question.** Storage: a subPath mount. Effect: it does not get fsGroup the way a whole-volume mount does. What do you change (permissions surprise)?

**Cause.** A subPath mount does not receive the fsGroup ownership change the way a whole-volume mount does. Permissions surprise you.

**Change.** Chown the file, or mount the volume without subPath if you need fsGroup. Do not assume fsGroup applied.

**Guard.** subPath and fsGroup are tested together.

**Do not.** Raise fsGroup and expect the subPath file to change owner.

## 317

**Question.** Storage: CSI attach succeeds and mount fails. Effect: the filesystem is corrupt or the mount option is wrong. What do you change (attach and mount are different events)?

**Cause.** CSI attach succeeded and mount failed. The disk is on the node and the filesystem or the mount option is wrong.

**Change.** Treat attach and mount as different events. Check the filesystem and the mount options in the kubelet event, not the provisioner.

**Guard.** The runbook splits attach from mount.

**Do not.** Reprovision the disk because the mount option was wrong.

## 318

**Question.** Storage: volume expansion is requested on a class that does not allow it. Effect: the PVC stays at the old size. What do you change (allowVolumeExpansion is a property of the class)?

**Cause.** The StorageClass does not set allowVolumeExpansion. The PVC stays at the old size. The request is ignored.

**Change.** Enable expansion on a class that supports it, or create a new volume and migrate. allowVolumeExpansion is a property of the class.

**Guard.** A resize is rejected or stuck visibly, not silently hoped for.

**Do not.** Edit the PVC size on a class that does not expand and restart the pod.

## 319

**Question.** Storage: a snapshot is restored over a running writer. Effect: the database sees a torn disk. What do you change (quiesce or use the database's own backup)?

**Cause.** A disk snapshot restored over a running writer is a torn filesystem. The database sees partial pages.

**Change.** Quiesce the writer, or use the database's own backup. Do not snapshot a live data directory and call it a consistent backup.

**Guard.** Backups are database-aware, or the writer is frozen.

**Do not.** Restore a crash-consistent disk snapshot over the primary.

## 320

**Question.** Config: a pod references a Secret key that does not exist. Effect: CreateContainerConfigError. What is the actual rule (the key name, not the app code)?

**Cause.** The pod names a Secret key that does not exist. The kubelet reports CreateContainerConfigError. The process has not started.

**Change.** Fix the key name, or add the key. This is not an application exception.

**Guard.** Missing keys fail before the process starts, and the event names the key.

**Do not.** Read application logs that do not exist yet.

## 321

**Question.** Config: the Secret is in another namespace. Effect: the pod cannot see it. What is the actual rule (references do not cross namespaces)?

**Cause.** Secrets do not cross namespaces. The pod cannot see a Secret in another namespace.

**Change.** Create the Secret in the pod's namespace, or change the reference. References do not follow a Deployment when you move it.

**Guard.** A namespace move includes the Secret and ConfigMap list.

**Do not.** Copy only the Deployment YAML.

## 322

**Question.** Config: you edit a ConfigMap and expect a restart. Effect: the process keeps its old env vars. What is the actual rule (env is a copy at start; a mounted file can update, and the app may still ignore it)?

**Cause.** Env vars are copied when the container starts. Editing a ConfigMap does not restart the process. A mounted file can update later, and the app may still ignore it.

**Change.** Roll the pod template if you need a restart. Do not expect an env var to change under a running process.

**Guard.** Config changes that must take effect show a new pod.

**Do not.** Edit the ConfigMap and wait for env to update.

## 323

**Question.** Config: optional: false on a missing ConfigMap. Effect: the pod cannot start. What is the actual rule (optional is how you express a soft dependency)?

**Cause.** optional: false is the default. A missing ConfigMap means the pod cannot start.

**Change.** Set optional: true only when the dependency is soft. Otherwise create the object. optional is how you express that choice.

**Guard.** Required config is present before the rollout.

**Do not.** Mark a required ConfigMap optional so the pod starts empty.

## 324

**Question.** Config: a Secret is mounted and also passed as an env var. Effect: the env var is in the process list and in crash dumps. What is the actual rule (prefer a file if the app can read one)?

**Cause.** The same Secret is in a file and in an environment variable. The env var is in the process list and in crash dumps.

**Change.** Prefer the file if the app can read one. Drop the env entry.

**Guard.** Secrets are not in the environment of new pods.

**Do not.** Also echo the env var in the entrypoint so it is 'easy to see'.

## 325

**Question.** Config: the Secret is world-readable in the image instead. Effect: every node that pulled the image has it, and so does the registry. What is the actual rule (rotate it; the mount will not scrub the layer)?

**Cause.** The Secret was copied into the image. Every node that pulled it, and the registry, have the bytes. A newer mounted Secret does not scrub the layer.

**Change.** Rotate the credential. Rebuild the image without it. Stop using the old digest.

**Guard.** Images do not contain live secrets. A scan fails the build if they do.

**Do not.** Mount the new Secret and leave the old image in the registry.

## 326

**Question.** Config: immutable ConfigMap is changed. Effect: the API rejects the update. What is the actual rule (that is the point; make a new one and roll the pod template)?

**Cause.** The ConfigMap is immutable. The API rejects the update. That is the point.

**Change.** Create a new ConfigMap and point the pod template at it so the rollout is a new revision.

**Guard.** Immutable config is replaced, not edited.

**Do not.** Flip the object back to mutable and edit it in place.

## 327

**Question.** Config: two keys differ only by case. Effect: some clients collapse them. What is the actual rule (name keys so a case-insensitive consumer cannot mix them up)?

**Cause.** Two keys differ only by case. Some clients and some filesystems collapse them, so one value hides the other.

**Change.** Name keys so a case-insensitive consumer cannot mix them up.

**Guard.** Key names survive a case-insensitive mount.

**Do not.** Rely on Foo and foo being different in the pod.

## 328

**Question.** Config: a projected volume mixes a ConfigMap and a Secret. Effect: one bad key blocks the whole container create. What is the actual rule (describe shows which source)?

**Cause.** A projected volume mixes a ConfigMap and a Secret. One bad key fails the whole container create.

**Change.** Describe shows which source. Fix that key. Do not debug the other source first.

**Guard.** Projected volumes are split in the error message before anyone edits both.

**Do not.** Recreate both objects because one key is missing.

## 329

**Question.** Config: you commit the Secret manifest with the data. Effect: the git history is the leak. What is the actual rule (seal it, use an external store, and rotate what leaked)?

**Cause.** The Secret manifest with data was committed. The git history is the leak, not only the current file.

**Change.** Remove it, rewrite history if the repo is shared, rotate what leaked, and store the value in a sealed secret or an external store.

**Guard.** Git has no raw Secret data. The leaked value is revoked.

**Do not.** Delete the file in a new commit and leave the old token valid.

## 330

**Question.** Access control: a Deployment is forbidden. Effect: the deployer's Role cannot create pods/replicasets, or the namespace is wrong. What do you fix (whoami and auth can-i, in that namespace)?

**Cause.** The API said forbidden. The deployer's Role cannot create the resource, or the command ran in the wrong namespace.

**Change.** kubectl auth whoami and kubectl auth can-i create deploy -n that-namespace. Fix the Role or the namespace. Do not widen the binding to cluster-admin to get past one verb.

**Guard.** The error text and can-i are the first check.

**Do not.** Give the user cluster-admin.

## 331

**Question.** Access control: the app's ServiceAccount is default. Effect: a compromised pod can do whatever default can, which may be nothing or may be too much if you bound roles to it. What do you fix (give the workload its own account)?

**Cause.** The pod uses the default ServiceAccount. Whatever is bound to default, including things someone bound years ago, is now the app's credential. If nothing is bound, the app also cannot call the API when it later needs to.

**Change.** Give the workload its own ServiceAccount and the verbs it needs. Leave default empty.

**Guard.** default has no RoleBindings in application namespaces.

**Do not.** Bind Roles to default so every pod can use them.

## 332

**Question.** Access control: a RoleBinding points at a Role in another namespace. Effect: Role is namespace-local; that bind is wrong. What do you fix (ClusterRole plus a namespaced RoleBinding is the cross-namespace pattern)?

**Cause.** A Role is namespace-local. A RoleBinding cannot point at a Role in another namespace. That binding is wrong.

**Change.** Use a ClusterRole and a RoleBinding in the namespace that should receive it. That is the cross-namespace pattern.

**Guard.** Role references in a RoleBinding are in the same namespace.

**Do not.** Copy the Role name and hope the other namespace's Role is visible.

## 333

**Question.** Access control: wildcard verbs on wildcard resources. Effect: you built cluster-admin by accident. What do you fix (list the verbs you need)?

**Cause.** Wildcard verbs on wildcard resources are cluster-admin, even if the name of the role sounds narrow.

**Change.** List the verbs and resources you need. Delete the stars.

**Guard.** A binding review rejects '*.'.

**Do not.** Add '*' so the next forbidden error goes away.

## 334

**Question.** Access control: PodSecurity is restricted and the pod is privileged. Effect: the API rejects it. What do you fix (the workload has to change, or it belongs in a different namespace on purpose)?

**Cause.** The namespace enforces the restricted Pod Security standard. The pod is privileged, so the API rejects it.

**Change.** Change the workload so it is not privileged, or run it in a namespace that is privileged on purpose. Do not label prod restricted and then exempt one deployment ad hoc without a decision.

**Guard.** Restricted namespaces reject privileged pods in CI.

**Do not.** Drop the namespace label to privileged so the deploy succeeds.

## 335

**Question.** Access control: a validating webhook times out. Effect: depending on failurePolicy, all creates fail or the check is skipped. What do you fix (know which failure mode you chose)?

**Cause.** A validating webhook timed out. failurePolicy Fail rejects the create. Ignore skips the check. You get either a total outage of creates or a silent hole.

**Change.** Know which failure mode you chose. Fix the webhook's availability if the policy is Fail. Do not flip to Ignore during an incident and leave it there.

**Guard.** Webhook timeouts are an alert, and the policy is written down.

**Do not.** Delete the webhook configuration as the first move.

## 336

**Question.** Access control: the webhook calls back into the API and deadlocks admission. Effect: creates hang. What do you fix (the webhook needs network and a timeout that fits)?

**Cause.** The webhook calls back into the API as part of admission, and admission is waiting on the webhook. Creates hang.

**Change.** Give the webhook a timeout that fits, and a network path that does not depend on the object being admitted. Break the deadlock. Do not raise the client timeout forever.

**Guard.** Admission webhooks do not require the API call they are blocking.

**Do not.** Scale the webhook without giving it a way out of the deadlock.

## 337

**Question.** Access control: an image is signed by the CI robot and the policy expects the release robot. Effect: admission denies a good image. What do you fix (identities have to match the policy, not just 'someone signed it')?

**Cause.** The image is signed by the CI robot. The policy expects the release robot. Admission denies a good image because the identity does not match. 'Someone signed it' is not the check.

**Change.** Align the signing identity and the policy: issuer and subject. Re-sign or update the policy on purpose.

**Guard.** The policy names an identity, and CI signs as that identity.

**Do not.** Turn verification off.

## 338

**Question.** Access control: latest is admitted. Effect: policy that only checks the tag exists is not a pin. What do you fix (require a digest)?

**Cause.** The policy checks that a tag exists. latest exists. That is not a pin. The bytes can move.

**Change.** Require a digest. Reject floating tags.

**Guard.** Admission rejects :latest.

**Do not.** Allow latest because the tag resolves today.

## 339

**Question.** Access control: a privileged debug pod is allowed in prod. Effect: it is a host-admin console. What do you fix (separate the break-glass path from the default)?

**Cause.** A privileged debug pod in prod is a host-admin console. Anyone who can create it can take the node.

**Change.** Keep break-glass in a separate path with its own audit and a short lifetime. The default prod namespace should not admit it.

**Guard.** Privileged pods in prod are an exception with a name and a time.

**Do not.** Leave a privileged debug Deployment in the prod namespace.

## 340

**Question.** Access control: automountServiceAccountToken is true and the pod does not call the API. Effect: a stolen token is still a credential. What do you fix (turn it off when unused)?

**Cause.** automountServiceAccountToken is true and the pod never calls the API. A stolen token is still a credential.

**Change.** Set automountServiceAccountToken: false when the pod does not need the API.

**Guard.** Workloads that do not call the API do not mount a token.

**Do not.** Mount the token 'in case the app grows'.

## 341

**Question.** Access control: a ClusterRoleBinding to system:anonymous. Effect: unauthenticated users got rights. What do you fix (this should be rare and reviewed)?

**Cause.** A ClusterRoleBinding to system:anonymous grants rights to unauthenticated users.

**Change.** Remove the binding. Anonymous access should be rare and reviewed. system:unauthenticated is the group name to look for as well.

**Guard.** Anonymous subjects are a paging alert in the audit log.

**Do not.** Leave it because a health check once needed it.

## 342

**Question.** The namespace Pod Security label is privileged. What does that allow and block (almost no restrictions; a namespace left here is a hole)? Which pod field will fail admission first?

**Cause.** The privileged Pod Security label allows almost everything, including host namespaces, host paths, and privileged containers. A namespace left here is a hole. Almost no pod field fails admission.

**Change.** Do not use privileged for an application namespace. The field that will not save you is securityContext.privileged. It is allowed.

**Guard.** Application namespaces are not privileged.

**Do not.** Label prod privileged so vendor charts install.

## 343

**Question.** The namespace Pod Security label is baseline. What does that allow and block (blocks known dangerous defaults but still allows root)? Which pod field will fail admission first?

**Cause.** baseline blocks known dangerous defaults such as privileged containers and host namespaces. It still allows root. The first fields that fail are privileged: true, hostNetwork, hostPID, and hostPath, not runAsNonRoot.

**Change.** baseline is a floor, not a lockdown. A root process still passes. Move to restricted when the images can.

**Guard.** baseline failures are the known-dangerous list, and root is not on it.

**Do not.** Tell people baseline means non-root.

## 344

**Question.** The namespace Pod Security label is restricted. What does that allow and block (requires non-root, drops caps, and blocks privilege escalation; many vendor images fail it)? Which pod field will fail admission first?

**Cause.** restricted requires non-root, drops capabilities, and sets allowPrivilegeEscalation false, plus a seccomp profile. Many vendor images fail it. The first field that fails is often runAsNonRoot, a missing seccompProfile, or a container that runs as uid 0.

**Change.** Fix the image and the securityContext, or keep that vendor workload in a different namespace on purpose.

**Guard.** restricted is what prod runs, and vendor exceptions are named.

**Do not.** Run the vendor image as root in a restricted namespace and waive the namespace.

## 345

**Question.** Autoscaling: HPA shows targets unknown. Effect: metrics-server is down or the pod has no CPU request for a utilization target. What is the rule (utilization math needs a request)?

**Cause.** HPA targets show unknown. metrics-server is down, or the pod has no CPU request so a utilization percentage cannot be computed.

**Change.** Utilization math needs a request. Restore metrics-server or set the request. kubectl get hpa and the FailedGetResourceMetric event say which.

**Guard.** Every scaled container has the request the metric is a percentage of.

**Do not.** Raise maxReplicas and hope unknown becomes a number.

## 346

**Question.** Autoscaling: HPA scales on CPU and the bottleneck is a database pool. Effect: you add pods that all wait on the same pool. What is the rule (the metric has to be the scarce resource)?

**Cause.** The HPA scales on CPU while the scarce resource is a database pool. New pods all wait on the same pool.

**Change.** Scale on the scarce resource, or fix the pool. More CPU-idle pods do not add database connections that do not exist.

**Guard.** The metric is the thing that saturates first.

**Do not.** Lower the CPU target so it adds pods even earlier.

## 347

**Question.** Autoscaling: minReplicas equals maxReplicas. Effect: the HPA is a no-op. What is the rule (the range has to be real)?

**Cause.** minReplicas equals maxReplicas. The HPA is a no-op. It will compute a desired count and then clamp it to the only allowed number.

**Change.** Give it a real range, or delete it and set replicas yourself.

**Guard.** min and max are different numbers when autoscaling is the point.

**Do not.** Tune the target utilization and leave min equal to max.

## 348

**Question.** Autoscaling: scale-up works and new pods stay Pending. Effect: the cluster autoscaler cannot get nodes, or quota is exhausted, or affinity forbids them. What is the rule (pod autoscaling is not node autoscaling)?

**Cause.** The HPA added replicas. They stay Pending because nodes, quota, or affinity cannot place them. Pod autoscaling worked. Node autoscaling did not.

**Change.** Read the Pending event. Raise cluster capacity, quota, or fix affinity. Do not raise the HPA max again. More unschedulable pods do not help.

**Guard.** Pending pods from an HPA scale-up point at the cluster autoscaler or quota.

**Do not.** Delete the HPA because the new pods are Pending.

## 349

**Question.** Autoscaling: scale-down kills a pod mid-request. Effect: the grace period and the preStop hook are too short, or the app does not handle SIGTERM. What is the rule (draining a pod is an application concern)?

**Cause.** Scale-down sends SIGTERM. The grace period or preStop is shorter than the request, or the process ignores the signal, so the request is cut.

**Change.** Draining a pod is an application concern. Handle SIGTERM and set terminationGracePeriodSeconds and preStop long enough to finish or shift the request.

**Guard.** Scale-down does not increase the error rate.

**Do not.** Raise minReplicas so scale-down never happens, and leave the process unable to stop.

## 350

**Question.** Autoscaling: VPA and HPA both change the same resource. Effect: they fight. What is the rule (do not let two controllers own the same knob)?

**Cause.** VPA and HPA both change the same resource. One changes the request, the other changes the replica count from that request. They fight.

**Change.** One controller owns a given knob. Do not run VPA in Auto on the resource an HPA utilization target uses.

**Guard.** The owner of CPU requests is written down.

**Do not.** Turn both on because they 'both help CPU'.

## 351

**Question.** Autoscaling: KEDA scales to zero. Effect: the first request pays a cold start and a liveness probe may kill the cold pod. What is the rule (startup probe plus a trigger that is real)?

**Cause.** KEDA scaled to zero. The first request pays a cold start, and a liveness probe kills the pod before it finishes starting.

**Change.** Use a startup probe and a trigger that is real. Do not use a liveness budget sized for a warm process.

**Guard.** Scale-from-zero survives its own startup probe.

**Do not.** Disable probes so the cold start is not killed.

## 352

**Question.** Autoscaling: a custom metric stays high after the backlog is gone. Effect: the scaler never scales down. What is the rule (look at the metric query, not just replicas)?

**Cause.** The custom metric stays high after the backlog is gone, so the desired replica count never falls.

**Change.** Look at the metric query, not at the replica field. Fix the query or the series. The HPA is following the number you gave it.

**Guard.** A drained backlog produces a metric that falls.

**Do not.** Set minReplicas to the current count and call it scaled down.

## 353

**Question.** Autoscaling: cluster autoscaler will not remove a node. Effect: a pod with a local volume, a restrictive PDB, or kube-system pods that are not evictable. What is the rule (the blocker is on the node, in the autoscaler logs)?

**Cause.** The cluster autoscaler will not remove a node. A pod with a local volume, a PDB that allows nothing, or a kube-system pod that is not evictable is the blocker. The log says which.

**Change.** Read the autoscaler log. Move or tolerate that blocker on purpose. Do not cordon random nodes.

**Guard.** Scale-down blocks are visible in the autoscaler status.

**Do not.** Delete the node from the cloud console and skip the blocker.

## 354

**Question.** Autoscaling: HPA on a DaemonSet. Effect: DaemonSets are not scaled by replica count this way. What is the rule (the object model does not work like a Deployment)?

**Cause.** An HPA targets a DaemonSet. DaemonSets are not scaled by a replica count the way a Deployment is. The object model does not work.

**Change.** Remove the HPA. Size the agent for the node, or scale nodes, not DaemonSet replicas.

**Guard.** HPAs point at Deployments or StatefulSets, not DaemonSets.

**Do not.** Give the DaemonSet an HPA because CPU is high on one node.

## 355

**Question.** Node: Node NotReady. Effect: kubelet stopped, or the node cannot reach the API, or the CNI is down. What do you do (do not reschedule blindly; find why the heartbeats stopped)?

**Cause.** Node NotReady means heartbeats stopped. The kubelet stopped, the node cannot reach the API, or the CNI is down. Pods may still be running.

**Change.** Find why heartbeats stopped. Do not reschedule blindly or cordon every NotReady node. You can remove the capacity you need to recover.

**Guard.** NotReady is a node debug, and the data plane is checked before pods are deleted.

**Do not.** Delete all pods on the node as the first command.

## 356

**Question.** Node: MemoryPressure. Effect: the kubelet is evicting pods. What do you do (find the cgroup that grew; requests decide eviction order)?

**Cause.** MemoryPressure means the kubelet is evicting pods. Requests decide the order: pods above their requests and BestEffort go first.

**Change.** Find the cgroup that grew. Fix that workload. Do not only reboot. The same cgroup grows again.

**Guard.** A node memory alert names the cgroup.

**Do not.** Add a toleration for MemoryPressure.

## 357

**Question.** Node: DiskPressure. Effect: image GC and pod eviction. What do you do (overlay or container logs filled the filesystem)?

**Cause.** DiskPressure means image GC and then pod eviction. overlay or container logs filled the filesystem.

**Change.** Free the data-root disk and cap log files. Do not only delete pods. The files remain.

**Guard.** Node disk includes the container runtime mount.

**Do not.** Evacuate the cluster and leave the full disk.

## 358

**Question.** Node: PIDPressure. Effect: the node cannot fork. What do you do (a fork-heavy container or a missed pids limit)?

**Cause.** PIDPressure means the node cannot fork. A fork-heavy container or a missed pids limit is the usual cause.

**Change.** Find the process count by cgroup and set a pids limit. Restarting one pod without a limit lets it fork again.

**Guard.** Pods have a PID cap when they can fork without bound.

**Do not.** Raise the host pid_max and walk away.

## 359

**Question.** Node: drain hangs. Effect: a PDB allows zero disruptions, or a pod has an emptyDir you did not confirm, or a daemonset. What do you do (read the drain error; do not force as the first move)?

**Cause.** Drain hangs because a PDB allows zero disruptions, a pod has an emptyDir you have not confirmed, or a DaemonSet is still there.

**Change.** Read the drain error. Scale the PDB workload or decide the emptyDir can die. Do not --force as the first move.

**Guard.** Drain errors are the runbook, not a stuck kubectl.

**Do not.** Force-delete every pod on the node.

## 360

**Question.** Node: you drain with --ignore-daemonsets and --delete-emptydir-data without looking. Effect: node-local caches and daemon-backed functions drop. What do you do (know what is local to the node)?

**Cause.** --ignore-daemonsets and --delete-emptydir-data without looking drops node-local caches and any daemon-backed function.

**Change.** Know what is local to the node before you pass those flags. They are acknowledgements, not defaults you paste.

**Guard.** The flags are used only when the local data is named and disposable.

**Do not.** Alias drain to include both flags.

## 361

**Question.** Node: cordon without drain. Effect: existing pods keep running and new ones are not scheduled. What do you do (that is useful, and it is not a restart)?

**Cause.** Cordon marks the node unschedulable. Existing pods keep running. New pods go elsewhere. It is not a restart and it does not drain.

**Change.** Use it when you want to stop new placement and keep current pods. Drain when you want the pods to leave.

**Guard.** Cordon and drain are different verbs in the runbook.

**Do not.** Cordon and expect the node to empty itself.

## 362

**Question.** Node: the kubelet disk is full so it cannot update status. Effect: the node flips NotReady and pods look Unknown. What do you do (free the disk; the pods may still be alive)?

**Cause.** The kubelet disk is full, so it cannot update status. The node flips NotReady and pods look Unknown. The processes may still be running.

**Change.** Free the disk. Do not start by deleting pods from the API. You may be killing work that is still serving, and the kubelet may not see the deletes cleanly until the disk has space.

**Guard.** A full kubelet disk is on the node page.

**Do not.** Reimage the node because it said NotReady.

## 363

**Question.** Node: clock skew. Effect: TLS and leases fail in odd ways. What do you do (time sync is a cluster dependency)?

**Cause.** Clock skew breaks TLS and leader-election leases in ways that look like random auth failures.

**Change.** Fix time sync. Time is a cluster dependency, like DNS.

**Guard.** Nodes alert on skew before certificates 'randomly' fail.

**Do not.** Roll the certificates first. They may be fine.

## 364

**Question.** Node: a node reboot without drain. Effect: every pod on it is killed at once and PDBs are not consulted. What do you do (the voluntary path is drain)?

**Cause.** A reboot without drain kills every pod on the node at once. PDBs are not consulted. The voluntary path is drain.

**Change.** Drain, wait for eviction, then reboot. A hard reboot is for a node that cannot drain.

**Guard.** Node reboots go through drain unless the node is already dead.

**Do not.** Reboot the node from the cloud console during a deploy.

## 365

**Question.** Node: image GC removes an image a static pod needs. Effect: the static pod fails to start after a restart. What do you do (GC thresholds and the images you pin locally)?

**Cause.** Image GC deleted an image a static pod needs. After a restart the static pod cannot start. GC does not ask the static manifest.

**Change.** Pin that image locally or lower GC so the image the static pod needs is kept. Static pods do not pull the way a Deployment you just applied does if the image is gone and pull policy is Never.

**Guard.** Images required by static pods are protected from GC.

**Do not.** Raise GC until the disk is empty of images.

## 366

**Question.** Node: containerd and the kubelet disagree on the pause image. Effect: sandboxes fail to start. What do you do (the pause image has to be pullable and the runtime config has to match)?

**Cause.** containerd and the kubelet disagree on the pause image. Sandboxes fail to start. Pods never reach the app container.

**Change.** Make the pause image pullable and make the runtime config match the kubelet's expected pause image.

**Guard.** Sandbox failures are checked before app logs.

**Do not.** Debug the application command. There is no sandbox yet.

## 367

**Question.** Control plane: kubectl times out and pods keep serving. Effect: the data plane can be fine while the control plane is not. What is the safe move (do not restart every workload)?

**Cause.** kubectl times out and the pods keep serving. The data plane can be healthy while the control plane is not.

**Change.** Do not restart every workload. Restore the API. Clients that only need their existing pods do not need a rollout.

**Guard.** A control-plane outage and an application outage are different pages.

**Do not.** Roll every Deployment because kubectl is slow.

## 368

**Question.** Control plane: etcd is out of quorum. Effect: the API becomes read-only or unavailable. What is the safe move (restore quorum from a member you still trust; do not wipe the data directory)?

**Cause.** etcd is out of quorum. The API becomes read-only or unavailable.

**Change.** Restore quorum from a member you still trust. Do not wipe the data directory. You would be choosing an empty cluster.

**Guard.** Quorum loss is a documented restore, not a delete.

**Do not.** Delete the etcd data on every member and start fresh.

## 369

**Question.** Control plane: etcd database hits the quota. Effect: writes fail with a space error and compact/defrag is the recovery. What is the safe move (watch db size before the day it fills)?

**Cause.** The etcd database hit its quota. Writes fail with a space error. Reads may still work.

**Change.** Compact and defrag, and raise the quota only with a reason. Watch db size before the day it fills.

**Guard.** etcd db size is an alert that fires early.

**Do not.** Restart etcd in a loop and hope the quota moves.

## 370

**Question.** Control plane: a certificate expires on the apiserver. Effect: clients fail TLS and a renewal path has to run before you rotate by hand in a panic. What is the safe move (know kubeadm certs or the managed equivalent)?

**Cause.** An apiserver certificate expired. Clients fail TLS. A renewal path has to exist before this day.

**Change.** Use kubeadm certs renew, or the managed equivalent, from the procedure you already tested. Do not invent a new CA in the middle of the outage.

**Guard.** Certificate expiry is alerted weeks ahead.

**Do not.** Generate a new CA and paste it into the kubeconfigs by hand with no record.

## 371

**Question.** Control plane: the kubelet certificate expires. Effect: the node goes NotReady while workloads may still run. What is the safe move (renew the kubelet client cert)?

**Cause.** The kubelet client certificate expired. The node goes NotReady. Workloads may still run.

**Change.** Renew the kubelet client cert and confirm the node becomes Ready. Do not drain a node whose only problem is its client cert until you know the pods are unhealthy.

**Guard.** Kubelet cert expiry is on the same calendar as the apiserver certs.

**Do not.** Reimage the node.

## 372

**Question.** Control plane: you upgrade the kubelet before the control plane. Effect: skew is unsupported and odd refusals start. What is the safe move (control plane first, then nodes)?

**Cause.** You upgraded the kubelet before the control plane. Version skew is unsupported and odd refusals start.

**Change.** Upgrade the control plane first, then the nodes, one supported skew step at a time.

**Guard.** The upgrade order is control plane, then workers.

**Do not.** Upgrade the busiest worker first because it 'needs the fix'.

## 373

**Question.** Control plane: you skip minor versions. Effect: the supported path is one minor at a time. What is the safe move (step through)?

**Cause.** You skipped a minor version. The supported path is one minor at a time.

**Change.** Step through the missed minor. Do not jump because the release notes look small.

**Guard.** Upgrades are one minor in the runbook.

**Do not.** Skip to the latest because CI passed on a fresh cluster of that version.

## 374

**Question.** Control plane: a static pod manifest is invalid. Effect: that control plane component does not start and there is no Deployment to roll back. What is the safe move (the manifest on disk is the source)?

**Cause.** A static pod manifest on disk is invalid. That control-plane component does not start. There is no Deployment to roll back.

**Change.** Fix the manifest on disk. That file is the source. kubelet will retry it. Keep a copy of the last valid file.

**Guard.** Static pod edits are a reviewed file change, not kubectl edit.

**Do not.** kubectl rollout undo the static pod. There is no such rollout.

## 375

**Question.** Control plane: you restore etcd over a cluster that has kept scheduling. Effect: the data plane and the restored state disagree. What is the safe move (stop the world you are restoring into)?

**Cause.** You restore an etcd snapshot over a cluster that has kept scheduling. The data plane has pods the restored state does not, and the restored state has pods the data plane already deleted.

**Change.** Stop writers, including controllers, before you restore. Quiesce the world you are restoring into.

**Guard.** A restore has a clock-stop step.

**Do not.** Restore the snapshot onto a live, still-scheduling cluster and reconcile by hand.

## 376

**Question.** Control plane: audit logs are off. Effect: you cannot answer who deleted the namespace. What is the safe move (turn them on before the incident)?

**Cause.** Audit logs are off. You cannot answer who deleted the namespace.

**Change.** Turn audit on before the incident. After the fact you only have what the apiserver still has in other logs, which is not a substitute.

**Guard.** Audit is on in prod, and the retention is known.

**Do not.** Enable audit after the delete and expect the old event to appear.

## 377

**Question.** Control plane: a leader election lease is stuck. Effect: a controller does nothing while replicas of it are up. What is the safe move (look at the lease holder and its logs)?

**Cause.** A leader-election lease is stuck. Replicas of the controller are up and none of them is doing the work, or the wrong one still holds the lease.

**Change.** Look at the lease holder and that pod's logs. Restart the holder if it is dead and the lease will not expire. Do not scale the Deployment and assume a new leader appeared.

**Guard.** Leases are checked when a controller is idle while its pods are Ready.

**Do not.** Roll the workload the controller manages. The controller is the thing that is stuck.

## 378

**Question.** Control plane: aggregated APIService is down. Effect: kubectl get apiservice shows it and unrelated API calls can fail if it is required. What is the safe move (a broken extension can look like a broken cluster)?

**Cause.** An aggregated APIService is down. kubectl get apiservice shows it unavailable. If the APIService is required, unrelated API calls fail too. A broken extension looks like a broken cluster.

**Change.** Fix or remove that APIService. Check apiservice conditions before you rebuild the control plane.

**Guard.** Extension API availability is a cluster health check.

**Do not.** Restore etcd because one aggregated API returns errors.

## 379

**Question.** Quota: a namespace ResourceQuota on pods is exhausted. Effect: new pods stay Pending with a quota event. What do you change (the scheduler is not the blocker)?

**Cause.** A ResourceQuota on pods or requests is exhausted. New pods stay Pending with a quota event. The scheduler is not the blocker.

**Change.** Raise the quota or free objects in the namespace. Describe shows the quota, not FailedScheduling for CPU.

**Guard.** Quota events are distinguished from scheduling events.

**Do not.** Add nodes. The quota will still refuse.

## 380

**Question.** Quota: a LimitRange injects a default request larger than the node. Effect: pods that set no resources become unschedulable. What do you change (defaults are not free)?

**Cause.** A LimitRange injects a default request larger than any node. Pods that set no resources become unschedulable.

**Change.** Defaults are not free. Set the default to a size that fits, and set explicit requests on real workloads.

**Guard.** A LimitRange default is compared to allocatable.

**Do not.** Delete the pods and let the default inject again.

## 381

**Question.** Quota: a LimitRange max is below the pod's request. Effect: the API rejects the pod. What do you change (admission, not scheduling)?

**Cause.** The LimitRange max is below the pod's request. The API rejects the pod. This is admission, not scheduling. The pod object may not exist.

**Change.** Lower the request or raise the max. You will not find a FailedScheduling event if the API never stored the pod.

**Guard.** Admission rejects are read from the kubectl apply error.

**Do not.** Look at node capacity for a pod the API refused.

## 382

**Question.** Quota: objects are created in default. Effect: a noisy neighbor shares the quota and the RBAC of a dumping ground. What do you change (give the app a namespace)?

**Cause.** Objects were created in default. They share default's quota and whatever RBAC was bound there. default becomes a dumping ground.

**Change.** Give the app a namespace. Move the objects. Stop deploying into default.

**Guard.** default has no application workloads.

**Do not.** Add more quota to default so the next team can share it too.

## 383

**Question.** Quota: you delete a namespace and it sticks in Terminating. Effect: a finalizer, often on a CRD whose controller is gone. What do you change (find the finalizer; do not patch it away until you know what it was protecting)?

**Cause.** The namespace stays Terminating because a finalizer remains, often on a CRD whose controller is gone.

**Change.** Find the finalizer and the object. Restore the controller or remove the object the way that controller would have. Do not patch the finalizer off until you know what it was protecting.

**Guard.** Terminating namespaces have an owner and a listed finalizer.

**Do not.** Strip every finalizer in the namespace as the first command.

## 384

**Question.** Quota: ResourceQuota counts services and someone adds a LoadBalancer. Effect: the quota blocks it and the cloud bill is not the only limit. What do you change (quotas are part of the design)?

**Cause.** ResourceQuota counts Services of type LoadBalancer. The new balancer is refused. The cloud bill is not the only limit.

**Change.** Quotas are part of the design. Raise the quota if this balancer is intended, or do not create it.

**Guard.** Load balancers are quota objects, not only a cloud invoice.

**Do not.** Delete the quota because it blocked one Service.

## 385

**Question.** Quota: LimitRange default CPU is 100m and the JVM needs more just to start. Effect: it is throttled into a probe death. What do you change (defaults have to match the runtime)?

**Cause.** The LimitRange default CPU is 100m. The JVM is throttled so hard it cannot start before the probe kills it.

**Change.** Defaults have to match the runtime. Set a default or an explicit request the JVM can start with, and a startup probe.

**Guard.** A default request is tested by starting the real binary.

**Do not.** Lower the probe timeout and keep 100m.

## 386

**Question.** The checkout API in namespace prod: pods stay Pending with insufficient memory. The memory request is 4Gi and the largest allocatable node has 3Gi after daemonsets. Usage graphs show the process at 400Mi. What do you change in the request, what capacity do you add only if the request is honest, and why is 'the graph shows 400Mi' not a scheduling input?

**Cause.** The checkout API in `prod` requests 4Gi. The largest allocatable node has 3Gi after DaemonSets. The scheduler adds requests, not the 400Mi the graph shows, so the pod stays Pending.

**Change.** If 4Gi is honest, add a node with more than 4Gi allocatable. If the process really sits at 400Mi, lower the request. Deleting the pod recreates the same request.

**Guard.** Unschedulable pods are alerted with the request and the allocatable number in the text.

**Do not.** Add replicas or restart the scheduler. Usage at 400Mi is not spare schedule room.

## 387

**Question.** The checkout API in namespace payments: pods stay Pending with insufficient memory. The memory request is 4Gi and the largest allocatable node has 3Gi after daemonsets. Usage graphs show the process at 400Mi. What do you change in the request, what capacity do you add only if the request is honest, and why is 'the graph shows 400Mi' not a scheduling input?

**Cause.** The checkout API in `payments` requests 4Gi. The largest allocatable node has 3Gi after DaemonSets. The scheduler adds requests, not the 400Mi the graph shows, so the pod stays Pending.

**Change.** If 4Gi is honest, add a node with more than 4Gi allocatable. If the process really sits at 400Mi, lower the request. Deleting the pod recreates the same request.

**Guard.** Unschedulable pods are alerted with the request and the allocatable number in the text.

**Do not.** Add replicas or restart the scheduler. Usage at 400Mi is not spare schedule room.

## 388

**Question.** The checkout API in namespace edge: pods stay Pending with insufficient memory. The memory request is 4Gi and the largest allocatable node has 3Gi after daemonsets. Usage graphs show the process at 400Mi. What do you change in the request, what capacity do you add only if the request is honest, and why is 'the graph shows 400Mi' not a scheduling input?

**Cause.** The checkout API in `edge` requests 4Gi. The largest allocatable node has 3Gi after DaemonSets. The scheduler adds requests, not the 400Mi the graph shows, so the pod stays Pending.

**Change.** If 4Gi is honest, add a node with more than 4Gi allocatable. If the process really sits at 400Mi, lower the request. Deleting the pod recreates the same request.

**Guard.** Unschedulable pods are alerted with the request and the allocatable number in the text.

**Do not.** Add replicas or restart the scheduler. Usage at 400Mi is not spare schedule room.

## 389

**Question.** The checkout API in namespace batch: pods stay Pending with insufficient memory. The memory request is 4Gi and the largest allocatable node has 3Gi after daemonsets. Usage graphs show the process at 400Mi. What do you change in the request, what capacity do you add only if the request is honest, and why is 'the graph shows 400Mi' not a scheduling input?

**Cause.** The checkout API in `batch` requests 4Gi. The largest allocatable node has 3Gi after DaemonSets. The scheduler adds requests, not the 400Mi the graph shows, so the pod stays Pending.

**Change.** If 4Gi is honest, add a node with more than 4Gi allocatable. If the process really sits at 400Mi, lower the request. Deleting the pod recreates the same request.

**Guard.** Unschedulable pods are alerted with the request and the allocatable number in the text.

**Do not.** Add replicas or restart the scheduler. Usage at 400Mi is not spare schedule room.

## 390

**Question.** The checkout API in namespace identity: pods stay Pending with insufficient memory. The memory request is 4Gi and the largest allocatable node has 3Gi after daemonsets. Usage graphs show the process at 400Mi. What do you change in the request, what capacity do you add only if the request is honest, and why is 'the graph shows 400Mi' not a scheduling input?

**Cause.** The checkout API in `identity` requests 4Gi. The largest allocatable node has 3Gi after DaemonSets. The scheduler adds requests, not the 400Mi the graph shows, so the pod stays Pending.

**Change.** If 4Gi is honest, add a node with more than 4Gi allocatable. If the process really sits at 400Mi, lower the request. Deleting the pod recreates the same request.

**Guard.** Unschedulable pods are alerted with the request and the allocatable number in the text.

**Do not.** Add replicas or restart the scheduler. Usage at 400Mi is not spare schedule room.

## 391

**Question.** The invoice worker in namespace prod: pods stay Pending with insufficient memory. The memory request is 4Gi and the largest allocatable node has 3Gi after daemonsets. Usage graphs show the process at 400Mi. What do you change in the request, what capacity do you add only if the request is honest, and why is 'the graph shows 400Mi' not a scheduling input?

**Cause.** The invoice worker in `prod` requests 4Gi. The largest allocatable node has 3Gi after DaemonSets. The scheduler adds requests, not the 400Mi the graph shows, so the pod stays Pending.

**Change.** If 4Gi is honest, add a node with more than 4Gi allocatable. If the process really sits at 400Mi, lower the request. Deleting the pod recreates the same request.

**Guard.** Unschedulable pods are alerted with the request and the allocatable number in the text.

**Do not.** Add replicas or restart the scheduler. Usage at 400Mi is not spare schedule room.

## 392

**Question.** The invoice worker in namespace payments: pods stay Pending with insufficient memory. The memory request is 4Gi and the largest allocatable node has 3Gi after daemonsets. Usage graphs show the process at 400Mi. What do you change in the request, what capacity do you add only if the request is honest, and why is 'the graph shows 400Mi' not a scheduling input?

**Cause.** The invoice worker in `payments` requests 4Gi. The largest allocatable node has 3Gi after DaemonSets. The scheduler adds requests, not the 400Mi the graph shows, so the pod stays Pending.

**Change.** If 4Gi is honest, add a node with more than 4Gi allocatable. If the process really sits at 400Mi, lower the request. Deleting the pod recreates the same request.

**Guard.** Unschedulable pods are alerted with the request and the allocatable number in the text.

**Do not.** Add replicas or restart the scheduler. Usage at 400Mi is not spare schedule room.

## 393

**Question.** The invoice worker in namespace edge: pods stay Pending with insufficient memory. The memory request is 4Gi and the largest allocatable node has 3Gi after daemonsets. Usage graphs show the process at 400Mi. What do you change in the request, what capacity do you add only if the request is honest, and why is 'the graph shows 400Mi' not a scheduling input?

**Cause.** The invoice worker in `edge` requests 4Gi. The largest allocatable node has 3Gi after DaemonSets. The scheduler adds requests, not the 400Mi the graph shows, so the pod stays Pending.

**Change.** If 4Gi is honest, add a node with more than 4Gi allocatable. If the process really sits at 400Mi, lower the request. Deleting the pod recreates the same request.

**Guard.** Unschedulable pods are alerted with the request and the allocatable number in the text.

**Do not.** Add replicas or restart the scheduler. Usage at 400Mi is not spare schedule room.

## 394

**Question.** The invoice worker in namespace batch: pods stay Pending with insufficient memory. The memory request is 4Gi and the largest allocatable node has 3Gi after daemonsets. Usage graphs show the process at 400Mi. What do you change in the request, what capacity do you add only if the request is honest, and why is 'the graph shows 400Mi' not a scheduling input?

**Cause.** The invoice worker in `batch` requests 4Gi. The largest allocatable node has 3Gi after DaemonSets. The scheduler adds requests, not the 400Mi the graph shows, so the pod stays Pending.

**Change.** If 4Gi is honest, add a node with more than 4Gi allocatable. If the process really sits at 400Mi, lower the request. Deleting the pod recreates the same request.

**Guard.** Unschedulable pods are alerted with the request and the allocatable number in the text.

**Do not.** Add replicas or restart the scheduler. Usage at 400Mi is not spare schedule room.

## 395

**Question.** The invoice worker in namespace identity: pods stay Pending with insufficient memory. The memory request is 4Gi and the largest allocatable node has 3Gi after daemonsets. Usage graphs show the process at 400Mi. What do you change in the request, what capacity do you add only if the request is honest, and why is 'the graph shows 400Mi' not a scheduling input?

**Cause.** The invoice worker in `identity` requests 4Gi. The largest allocatable node has 3Gi after DaemonSets. The scheduler adds requests, not the 400Mi the graph shows, so the pod stays Pending.

**Change.** If 4Gi is honest, add a node with more than 4Gi allocatable. If the process really sits at 400Mi, lower the request. Deleting the pod recreates the same request.

**Guard.** Unschedulable pods are alerted with the request and the allocatable number in the text.

**Do not.** Add replicas or restart the scheduler. Usage at 400Mi is not spare schedule room.

## 396

**Question.** The session service in namespace prod: pods stay Pending with insufficient memory. The memory request is 4Gi and the largest allocatable node has 3Gi after daemonsets. Usage graphs show the process at 400Mi. What do you change in the request, what capacity do you add only if the request is honest, and why is 'the graph shows 400Mi' not a scheduling input?

**Cause.** The session service in `prod` requests 4Gi. The largest allocatable node has 3Gi after DaemonSets. The scheduler adds requests, not the 400Mi the graph shows, so the pod stays Pending.

**Change.** If 4Gi is honest, add a node with more than 4Gi allocatable. If the process really sits at 400Mi, lower the request. Deleting the pod recreates the same request.

**Guard.** Unschedulable pods are alerted with the request and the allocatable number in the text.

**Do not.** Add replicas or restart the scheduler. Usage at 400Mi is not spare schedule room.

## 397

**Question.** The session service in namespace payments: pods stay Pending with insufficient memory. The memory request is 4Gi and the largest allocatable node has 3Gi after daemonsets. Usage graphs show the process at 400Mi. What do you change in the request, what capacity do you add only if the request is honest, and why is 'the graph shows 400Mi' not a scheduling input?

**Cause.** The session service in `payments` requests 4Gi. The largest allocatable node has 3Gi after DaemonSets. The scheduler adds requests, not the 400Mi the graph shows, so the pod stays Pending.

**Change.** If 4Gi is honest, add a node with more than 4Gi allocatable. If the process really sits at 400Mi, lower the request. Deleting the pod recreates the same request.

**Guard.** Unschedulable pods are alerted with the request and the allocatable number in the text.

**Do not.** Add replicas or restart the scheduler. Usage at 400Mi is not spare schedule room.

## 398

**Question.** The session service in namespace edge: pods stay Pending with insufficient memory. The memory request is 4Gi and the largest allocatable node has 3Gi after daemonsets. Usage graphs show the process at 400Mi. What do you change in the request, what capacity do you add only if the request is honest, and why is 'the graph shows 400Mi' not a scheduling input?

**Cause.** The session service in `edge` requests 4Gi. The largest allocatable node has 3Gi after DaemonSets. The scheduler adds requests, not the 400Mi the graph shows, so the pod stays Pending.

**Change.** If 4Gi is honest, add a node with more than 4Gi allocatable. If the process really sits at 400Mi, lower the request. Deleting the pod recreates the same request.

**Guard.** Unschedulable pods are alerted with the request and the allocatable number in the text.

**Do not.** Add replicas or restart the scheduler. Usage at 400Mi is not spare schedule room.

## 399

**Question.** The session service in namespace batch: pods stay Pending with insufficient memory. The memory request is 4Gi and the largest allocatable node has 3Gi after daemonsets. Usage graphs show the process at 400Mi. What do you change in the request, what capacity do you add only if the request is honest, and why is 'the graph shows 400Mi' not a scheduling input?

**Cause.** The session service in `batch` requests 4Gi. The largest allocatable node has 3Gi after DaemonSets. The scheduler adds requests, not the 400Mi the graph shows, so the pod stays Pending.

**Change.** If 4Gi is honest, add a node with more than 4Gi allocatable. If the process really sits at 400Mi, lower the request. Deleting the pod recreates the same request.

**Guard.** Unschedulable pods are alerted with the request and the allocatable number in the text.

**Do not.** Add replicas or restart the scheduler. Usage at 400Mi is not spare schedule room.

## 400

**Question.** The session service in namespace identity: pods stay Pending with insufficient memory. The memory request is 4Gi and the largest allocatable node has 3Gi after daemonsets. Usage graphs show the process at 400Mi. What do you change in the request, what capacity do you add only if the request is honest, and why is 'the graph shows 400Mi' not a scheduling input?

**Cause.** The session service in `identity` requests 4Gi. The largest allocatable node has 3Gi after DaemonSets. The scheduler adds requests, not the 400Mi the graph shows, so the pod stays Pending.

**Change.** If 4Gi is honest, add a node with more than 4Gi allocatable. If the process really sits at 400Mi, lower the request. Deleting the pod recreates the same request.

**Guard.** Unschedulable pods are alerted with the request and the allocatable number in the text.

**Do not.** Add replicas or restart the scheduler. Usage at 400Mi is not spare schedule room.

## 401

**Question.** The search indexer in namespace prod: pods stay Pending with insufficient memory. The memory request is 4Gi and the largest allocatable node has 3Gi after daemonsets. Usage graphs show the process at 400Mi. What do you change in the request, what capacity do you add only if the request is honest, and why is 'the graph shows 400Mi' not a scheduling input?

**Cause.** The search indexer in `prod` requests 4Gi. The largest allocatable node has 3Gi after DaemonSets. The scheduler adds requests, not the 400Mi the graph shows, so the pod stays Pending.

**Change.** If 4Gi is honest, add a node with more than 4Gi allocatable. If the process really sits at 400Mi, lower the request. Deleting the pod recreates the same request.

**Guard.** Unschedulable pods are alerted with the request and the allocatable number in the text.

**Do not.** Add replicas or restart the scheduler. Usage at 400Mi is not spare schedule room.

## 402

**Question.** The search indexer in namespace payments: pods stay Pending with insufficient memory. The memory request is 4Gi and the largest allocatable node has 3Gi after daemonsets. Usage graphs show the process at 400Mi. What do you change in the request, what capacity do you add only if the request is honest, and why is 'the graph shows 400Mi' not a scheduling input?

**Cause.** The search indexer in `payments` requests 4Gi. The largest allocatable node has 3Gi after DaemonSets. The scheduler adds requests, not the 400Mi the graph shows, so the pod stays Pending.

**Change.** If 4Gi is honest, add a node with more than 4Gi allocatable. If the process really sits at 400Mi, lower the request. Deleting the pod recreates the same request.

**Guard.** Unschedulable pods are alerted with the request and the allocatable number in the text.

**Do not.** Add replicas or restart the scheduler. Usage at 400Mi is not spare schedule room.

## 403

**Question.** The search indexer in namespace edge: pods stay Pending with insufficient memory. The memory request is 4Gi and the largest allocatable node has 3Gi after daemonsets. Usage graphs show the process at 400Mi. What do you change in the request, what capacity do you add only if the request is honest, and why is 'the graph shows 400Mi' not a scheduling input?

**Cause.** The search indexer in `edge` requests 4Gi. The largest allocatable node has 3Gi after DaemonSets. The scheduler adds requests, not the 400Mi the graph shows, so the pod stays Pending.

**Change.** If 4Gi is honest, add a node with more than 4Gi allocatable. If the process really sits at 400Mi, lower the request. Deleting the pod recreates the same request.

**Guard.** Unschedulable pods are alerted with the request and the allocatable number in the text.

**Do not.** Add replicas or restart the scheduler. Usage at 400Mi is not spare schedule room.

## 404

**Question.** The search indexer in namespace batch: pods stay Pending with insufficient memory. The memory request is 4Gi and the largest allocatable node has 3Gi after daemonsets. Usage graphs show the process at 400Mi. What do you change in the request, what capacity do you add only if the request is honest, and why is 'the graph shows 400Mi' not a scheduling input?

**Cause.** The search indexer in `batch` requests 4Gi. The largest allocatable node has 3Gi after DaemonSets. The scheduler adds requests, not the 400Mi the graph shows, so the pod stays Pending.

**Change.** If 4Gi is honest, add a node with more than 4Gi allocatable. If the process really sits at 400Mi, lower the request. Deleting the pod recreates the same request.

**Guard.** Unschedulable pods are alerted with the request and the allocatable number in the text.

**Do not.** Add replicas or restart the scheduler. Usage at 400Mi is not spare schedule room.

## 405

**Question.** The search indexer in namespace identity: pods stay Pending with insufficient memory. The memory request is 4Gi and the largest allocatable node has 3Gi after daemonsets. Usage graphs show the process at 400Mi. What do you change in the request, what capacity do you add only if the request is honest, and why is 'the graph shows 400Mi' not a scheduling input?

**Cause.** The search indexer in `identity` requests 4Gi. The largest allocatable node has 3Gi after DaemonSets. The scheduler adds requests, not the 400Mi the graph shows, so the pod stays Pending.

**Change.** If 4Gi is honest, add a node with more than 4Gi allocatable. If the process really sits at 400Mi, lower the request. Deleting the pod recreates the same request.

**Guard.** Unschedulable pods are alerted with the request and the allocatable number in the text.

**Do not.** Add replicas or restart the scheduler. Usage at 400Mi is not spare schedule room.

## 406

**Question.** The webhook receiver in namespace prod: pods stay Pending with insufficient memory. The memory request is 4Gi and the largest allocatable node has 3Gi after daemonsets. Usage graphs show the process at 400Mi. What do you change in the request, what capacity do you add only if the request is honest, and why is 'the graph shows 400Mi' not a scheduling input?

**Cause.** The webhook receiver in `prod` requests 4Gi. The largest allocatable node has 3Gi after DaemonSets. The scheduler adds requests, not the 400Mi the graph shows, so the pod stays Pending.

**Change.** If 4Gi is honest, add a node with more than 4Gi allocatable. If the process really sits at 400Mi, lower the request. Deleting the pod recreates the same request.

**Guard.** Unschedulable pods are alerted with the request and the allocatable number in the text.

**Do not.** Add replicas or restart the scheduler. Usage at 400Mi is not spare schedule room.

## 407

**Question.** The webhook receiver in namespace payments: pods stay Pending with insufficient memory. The memory request is 4Gi and the largest allocatable node has 3Gi after daemonsets. Usage graphs show the process at 400Mi. What do you change in the request, what capacity do you add only if the request is honest, and why is 'the graph shows 400Mi' not a scheduling input?

**Cause.** The webhook receiver in `payments` requests 4Gi. The largest allocatable node has 3Gi after DaemonSets. The scheduler adds requests, not the 400Mi the graph shows, so the pod stays Pending.

**Change.** If 4Gi is honest, add a node with more than 4Gi allocatable. If the process really sits at 400Mi, lower the request. Deleting the pod recreates the same request.

**Guard.** Unschedulable pods are alerted with the request and the allocatable number in the text.

**Do not.** Add replicas or restart the scheduler. Usage at 400Mi is not spare schedule room.

## 408

**Question.** The webhook receiver in namespace edge: pods stay Pending with insufficient memory. The memory request is 4Gi and the largest allocatable node has 3Gi after daemonsets. Usage graphs show the process at 400Mi. What do you change in the request, what capacity do you add only if the request is honest, and why is 'the graph shows 400Mi' not a scheduling input?

**Cause.** The webhook receiver in `edge` requests 4Gi. The largest allocatable node has 3Gi after DaemonSets. The scheduler adds requests, not the 400Mi the graph shows, so the pod stays Pending.

**Change.** If 4Gi is honest, add a node with more than 4Gi allocatable. If the process really sits at 400Mi, lower the request. Deleting the pod recreates the same request.

**Guard.** Unschedulable pods are alerted with the request and the allocatable number in the text.

**Do not.** Add replicas or restart the scheduler. Usage at 400Mi is not spare schedule room.

## 409

**Question.** The webhook receiver in namespace batch: pods stay Pending with insufficient memory. The memory request is 4Gi and the largest allocatable node has 3Gi after daemonsets. Usage graphs show the process at 400Mi. What do you change in the request, what capacity do you add only if the request is honest, and why is 'the graph shows 400Mi' not a scheduling input?

**Cause.** The webhook receiver in `batch` requests 4Gi. The largest allocatable node has 3Gi after DaemonSets. The scheduler adds requests, not the 400Mi the graph shows, so the pod stays Pending.

**Change.** If 4Gi is honest, add a node with more than 4Gi allocatable. If the process really sits at 400Mi, lower the request. Deleting the pod recreates the same request.

**Guard.** Unschedulable pods are alerted with the request and the allocatable number in the text.

**Do not.** Add replicas or restart the scheduler. Usage at 400Mi is not spare schedule room.

## 410

**Question.** The webhook receiver in namespace identity: pods stay Pending with insufficient memory. The memory request is 4Gi and the largest allocatable node has 3Gi after daemonsets. Usage graphs show the process at 400Mi. What do you change in the request, what capacity do you add only if the request is honest, and why is 'the graph shows 400Mi' not a scheduling input?

**Cause.** The webhook receiver in `identity` requests 4Gi. The largest allocatable node has 3Gi after DaemonSets. The scheduler adds requests, not the 400Mi the graph shows, so the pod stays Pending.

**Change.** If 4Gi is honest, add a node with more than 4Gi allocatable. If the process really sits at 400Mi, lower the request. Deleting the pod recreates the same request.

**Guard.** Unschedulable pods are alerted with the request and the allocatable number in the text.

**Do not.** Add replicas or restart the scheduler. Usage at 400Mi is not spare schedule room.

## 411

**Question.** The report exporter in namespace prod: pods stay Pending with insufficient memory. The memory request is 4Gi and the largest allocatable node has 3Gi after daemonsets. Usage graphs show the process at 400Mi. What do you change in the request, what capacity do you add only if the request is honest, and why is 'the graph shows 400Mi' not a scheduling input?

**Cause.** The report exporter in `prod` requests 4Gi. The largest allocatable node has 3Gi after DaemonSets. The scheduler adds requests, not the 400Mi the graph shows, so the pod stays Pending.

**Change.** If 4Gi is honest, add a node with more than 4Gi allocatable. If the process really sits at 400Mi, lower the request. Deleting the pod recreates the same request.

**Guard.** Unschedulable pods are alerted with the request and the allocatable number in the text.

**Do not.** Add replicas or restart the scheduler. Usage at 400Mi is not spare schedule room.

## 412

**Question.** The report exporter in namespace payments: pods stay Pending with insufficient memory. The memory request is 4Gi and the largest allocatable node has 3Gi after daemonsets. Usage graphs show the process at 400Mi. What do you change in the request, what capacity do you add only if the request is honest, and why is 'the graph shows 400Mi' not a scheduling input?

**Cause.** The report exporter in `payments` requests 4Gi. The largest allocatable node has 3Gi after DaemonSets. The scheduler adds requests, not the 400Mi the graph shows, so the pod stays Pending.

**Change.** If 4Gi is honest, add a node with more than 4Gi allocatable. If the process really sits at 400Mi, lower the request. Deleting the pod recreates the same request.

**Guard.** Unschedulable pods are alerted with the request and the allocatable number in the text.

**Do not.** Add replicas or restart the scheduler. Usage at 400Mi is not spare schedule room.

## 413

**Question.** The report exporter in namespace edge: pods stay Pending with insufficient memory. The memory request is 4Gi and the largest allocatable node has 3Gi after daemonsets. Usage graphs show the process at 400Mi. What do you change in the request, what capacity do you add only if the request is honest, and why is 'the graph shows 400Mi' not a scheduling input?

**Cause.** The report exporter in `edge` requests 4Gi. The largest allocatable node has 3Gi after DaemonSets. The scheduler adds requests, not the 400Mi the graph shows, so the pod stays Pending.

**Change.** If 4Gi is honest, add a node with more than 4Gi allocatable. If the process really sits at 400Mi, lower the request. Deleting the pod recreates the same request.

**Guard.** Unschedulable pods are alerted with the request and the allocatable number in the text.

**Do not.** Add replicas or restart the scheduler. Usage at 400Mi is not spare schedule room.

## 414

**Question.** The report exporter in namespace batch: pods stay Pending with insufficient memory. The memory request is 4Gi and the largest allocatable node has 3Gi after daemonsets. Usage graphs show the process at 400Mi. What do you change in the request, what capacity do you add only if the request is honest, and why is 'the graph shows 400Mi' not a scheduling input?

**Cause.** The report exporter in `batch` requests 4Gi. The largest allocatable node has 3Gi after DaemonSets. The scheduler adds requests, not the 400Mi the graph shows, so the pod stays Pending.

**Change.** If 4Gi is honest, add a node with more than 4Gi allocatable. If the process really sits at 400Mi, lower the request. Deleting the pod recreates the same request.

**Guard.** Unschedulable pods are alerted with the request and the allocatable number in the text.

**Do not.** Add replicas or restart the scheduler. Usage at 400Mi is not spare schedule room.

## 415

**Question.** The report exporter in namespace identity: pods stay Pending with insufficient memory. The memory request is 4Gi and the largest allocatable node has 3Gi after daemonsets. Usage graphs show the process at 400Mi. What do you change in the request, what capacity do you add only if the request is honest, and why is 'the graph shows 400Mi' not a scheduling input?

**Cause.** The report exporter in `identity` requests 4Gi. The largest allocatable node has 3Gi after DaemonSets. The scheduler adds requests, not the 400Mi the graph shows, so the pod stays Pending.

**Change.** If 4Gi is honest, add a node with more than 4Gi allocatable. If the process really sits at 400Mi, lower the request. Deleting the pod recreates the same request.

**Guard.** Unschedulable pods are alerted with the request and the allocatable number in the text.

**Do not.** Add replicas or restart the scheduler. Usage at 400Mi is not spare schedule room.

## 416

**Question.** The auth gateway in namespace prod: pods stay Pending with insufficient memory. The memory request is 4Gi and the largest allocatable node has 3Gi after daemonsets. Usage graphs show the process at 400Mi. What do you change in the request, what capacity do you add only if the request is honest, and why is 'the graph shows 400Mi' not a scheduling input?

**Cause.** The auth gateway in `prod` requests 4Gi. The largest allocatable node has 3Gi after DaemonSets. The scheduler adds requests, not the 400Mi the graph shows, so the pod stays Pending.

**Change.** If 4Gi is honest, add a node with more than 4Gi allocatable. If the process really sits at 400Mi, lower the request. Deleting the pod recreates the same request.

**Guard.** Unschedulable pods are alerted with the request and the allocatable number in the text.

**Do not.** Add replicas or restart the scheduler. Usage at 400Mi is not spare schedule room.

## 417

**Question.** The auth gateway in namespace payments: pods stay Pending with insufficient memory. The memory request is 4Gi and the largest allocatable node has 3Gi after daemonsets. Usage graphs show the process at 400Mi. What do you change in the request, what capacity do you add only if the request is honest, and why is 'the graph shows 400Mi' not a scheduling input?

**Cause.** The auth gateway in `payments` requests 4Gi. The largest allocatable node has 3Gi after DaemonSets. The scheduler adds requests, not the 400Mi the graph shows, so the pod stays Pending.

**Change.** If 4Gi is honest, add a node with more than 4Gi allocatable. If the process really sits at 400Mi, lower the request. Deleting the pod recreates the same request.

**Guard.** Unschedulable pods are alerted with the request and the allocatable number in the text.

**Do not.** Add replicas or restart the scheduler. Usage at 400Mi is not spare schedule room.

## 418

**Question.** The auth gateway in namespace edge: pods stay Pending with insufficient memory. The memory request is 4Gi and the largest allocatable node has 3Gi after daemonsets. Usage graphs show the process at 400Mi. What do you change in the request, what capacity do you add only if the request is honest, and why is 'the graph shows 400Mi' not a scheduling input?

**Cause.** The auth gateway in `edge` requests 4Gi. The largest allocatable node has 3Gi after DaemonSets. The scheduler adds requests, not the 400Mi the graph shows, so the pod stays Pending.

**Change.** If 4Gi is honest, add a node with more than 4Gi allocatable. If the process really sits at 400Mi, lower the request. Deleting the pod recreates the same request.

**Guard.** Unschedulable pods are alerted with the request and the allocatable number in the text.

**Do not.** Add replicas or restart the scheduler. Usage at 400Mi is not spare schedule room.

## 419

**Question.** The auth gateway in namespace batch: pods stay Pending with insufficient memory. The memory request is 4Gi and the largest allocatable node has 3Gi after daemonsets. Usage graphs show the process at 400Mi. What do you change in the request, what capacity do you add only if the request is honest, and why is 'the graph shows 400Mi' not a scheduling input?

**Cause.** The auth gateway in `batch` requests 4Gi. The largest allocatable node has 3Gi after DaemonSets. The scheduler adds requests, not the 400Mi the graph shows, so the pod stays Pending.

**Change.** If 4Gi is honest, add a node with more than 4Gi allocatable. If the process really sits at 400Mi, lower the request. Deleting the pod recreates the same request.

**Guard.** Unschedulable pods are alerted with the request and the allocatable number in the text.

**Do not.** Add replicas or restart the scheduler. Usage at 400Mi is not spare schedule room.

## 420

**Question.** The auth gateway in namespace identity: pods stay Pending with insufficient memory. The memory request is 4Gi and the largest allocatable node has 3Gi after daemonsets. Usage graphs show the process at 400Mi. What do you change in the request, what capacity do you add only if the request is honest, and why is 'the graph shows 400Mi' not a scheduling input?

**Cause.** The auth gateway in `identity` requests 4Gi. The largest allocatable node has 3Gi after DaemonSets. The scheduler adds requests, not the 400Mi the graph shows, so the pod stays Pending.

**Change.** If 4Gi is honest, add a node with more than 4Gi allocatable. If the process really sits at 400Mi, lower the request. Deleting the pod recreates the same request.

**Guard.** Unschedulable pods are alerted with the request and the allocatable number in the text.

**Do not.** Add replicas or restart the scheduler. Usage at 400Mi is not spare schedule room.

## 421

**Question.** The image resizer in namespace prod: pods stay Pending with insufficient memory. The memory request is 4Gi and the largest allocatable node has 3Gi after daemonsets. Usage graphs show the process at 400Mi. What do you change in the request, what capacity do you add only if the request is honest, and why is 'the graph shows 400Mi' not a scheduling input?

**Cause.** The image resizer in `prod` requests 4Gi. The largest allocatable node has 3Gi after DaemonSets. The scheduler adds requests, not the 400Mi the graph shows, so the pod stays Pending.

**Change.** If 4Gi is honest, add a node with more than 4Gi allocatable. If the process really sits at 400Mi, lower the request. Deleting the pod recreates the same request.

**Guard.** Unschedulable pods are alerted with the request and the allocatable number in the text.

**Do not.** Add replicas or restart the scheduler. Usage at 400Mi is not spare schedule room.

## 422

**Question.** The image resizer in namespace payments: pods stay Pending with insufficient memory. The memory request is 4Gi and the largest allocatable node has 3Gi after daemonsets. Usage graphs show the process at 400Mi. What do you change in the request, what capacity do you add only if the request is honest, and why is 'the graph shows 400Mi' not a scheduling input?

**Cause.** The image resizer in `payments` requests 4Gi. The largest allocatable node has 3Gi after DaemonSets. The scheduler adds requests, not the 400Mi the graph shows, so the pod stays Pending.

**Change.** If 4Gi is honest, add a node with more than 4Gi allocatable. If the process really sits at 400Mi, lower the request. Deleting the pod recreates the same request.

**Guard.** Unschedulable pods are alerted with the request and the allocatable number in the text.

**Do not.** Add replicas or restart the scheduler. Usage at 400Mi is not spare schedule room.

## 423

**Question.** The image resizer in namespace edge: pods stay Pending with insufficient memory. The memory request is 4Gi and the largest allocatable node has 3Gi after daemonsets. Usage graphs show the process at 400Mi. What do you change in the request, what capacity do you add only if the request is honest, and why is 'the graph shows 400Mi' not a scheduling input?

**Cause.** The image resizer in `edge` requests 4Gi. The largest allocatable node has 3Gi after DaemonSets. The scheduler adds requests, not the 400Mi the graph shows, so the pod stays Pending.

**Change.** If 4Gi is honest, add a node with more than 4Gi allocatable. If the process really sits at 400Mi, lower the request. Deleting the pod recreates the same request.

**Guard.** Unschedulable pods are alerted with the request and the allocatable number in the text.

**Do not.** Add replicas or restart the scheduler. Usage at 400Mi is not spare schedule room.

## 424

**Question.** The image resizer in namespace batch: pods stay Pending with insufficient memory. The memory request is 4Gi and the largest allocatable node has 3Gi after daemonsets. Usage graphs show the process at 400Mi. What do you change in the request, what capacity do you add only if the request is honest, and why is 'the graph shows 400Mi' not a scheduling input?

**Cause.** The image resizer in `batch` requests 4Gi. The largest allocatable node has 3Gi after DaemonSets. The scheduler adds requests, not the 400Mi the graph shows, so the pod stays Pending.

**Change.** If 4Gi is honest, add a node with more than 4Gi allocatable. If the process really sits at 400Mi, lower the request. Deleting the pod recreates the same request.

**Guard.** Unschedulable pods are alerted with the request and the allocatable number in the text.

**Do not.** Add replicas or restart the scheduler. Usage at 400Mi is not spare schedule room.

## 425

**Question.** The image resizer in namespace identity: pods stay Pending with insufficient memory. The memory request is 4Gi and the largest allocatable node has 3Gi after daemonsets. Usage graphs show the process at 400Mi. What do you change in the request, what capacity do you add only if the request is honest, and why is 'the graph shows 400Mi' not a scheduling input?

**Cause.** The image resizer in `identity` requests 4Gi. The largest allocatable node has 3Gi after DaemonSets. The scheduler adds requests, not the 400Mi the graph shows, so the pod stays Pending.

**Change.** If 4Gi is honest, add a node with more than 4Gi allocatable. If the process really sits at 400Mi, lower the request. Deleting the pod recreates the same request.

**Guard.** Unschedulable pods are alerted with the request and the allocatable number in the text.

**Do not.** Add replicas or restart the scheduler. Usage at 400Mi is not spare schedule room.

## 426

**Question.** The billing consumer in namespace prod: pods stay Pending with insufficient memory. The memory request is 4Gi and the largest allocatable node has 3Gi after daemonsets. Usage graphs show the process at 400Mi. What do you change in the request, what capacity do you add only if the request is honest, and why is 'the graph shows 400Mi' not a scheduling input?

**Cause.** The billing consumer in `prod` requests 4Gi. The largest allocatable node has 3Gi after DaemonSets. The scheduler adds requests, not the 400Mi the graph shows, so the pod stays Pending.

**Change.** If 4Gi is honest, add a node with more than 4Gi allocatable. If the process really sits at 400Mi, lower the request. Deleting the pod recreates the same request.

**Guard.** Unschedulable pods are alerted with the request and the allocatable number in the text.

**Do not.** Add replicas or restart the scheduler. Usage at 400Mi is not spare schedule room.

## 427

**Question.** The billing consumer in namespace payments: pods stay Pending with insufficient memory. The memory request is 4Gi and the largest allocatable node has 3Gi after daemonsets. Usage graphs show the process at 400Mi. What do you change in the request, what capacity do you add only if the request is honest, and why is 'the graph shows 400Mi' not a scheduling input?

**Cause.** The billing consumer in `payments` requests 4Gi. The largest allocatable node has 3Gi after DaemonSets. The scheduler adds requests, not the 400Mi the graph shows, so the pod stays Pending.

**Change.** If 4Gi is honest, add a node with more than 4Gi allocatable. If the process really sits at 400Mi, lower the request. Deleting the pod recreates the same request.

**Guard.** Unschedulable pods are alerted with the request and the allocatable number in the text.

**Do not.** Add replicas or restart the scheduler. Usage at 400Mi is not spare schedule room.

## 428

**Question.** The billing consumer in namespace edge: pods stay Pending with insufficient memory. The memory request is 4Gi and the largest allocatable node has 3Gi after daemonsets. Usage graphs show the process at 400Mi. What do you change in the request, what capacity do you add only if the request is honest, and why is 'the graph shows 400Mi' not a scheduling input?

**Cause.** The billing consumer in `edge` requests 4Gi. The largest allocatable node has 3Gi after DaemonSets. The scheduler adds requests, not the 400Mi the graph shows, so the pod stays Pending.

**Change.** If 4Gi is honest, add a node with more than 4Gi allocatable. If the process really sits at 400Mi, lower the request. Deleting the pod recreates the same request.

**Guard.** Unschedulable pods are alerted with the request and the allocatable number in the text.

**Do not.** Add replicas or restart the scheduler. Usage at 400Mi is not spare schedule room.

## 429

**Question.** The billing consumer in namespace batch: pods stay Pending with insufficient memory. The memory request is 4Gi and the largest allocatable node has 3Gi after daemonsets. Usage graphs show the process at 400Mi. What do you change in the request, what capacity do you add only if the request is honest, and why is 'the graph shows 400Mi' not a scheduling input?

**Cause.** The billing consumer in `batch` requests 4Gi. The largest allocatable node has 3Gi after DaemonSets. The scheduler adds requests, not the 400Mi the graph shows, so the pod stays Pending.

**Change.** If 4Gi is honest, add a node with more than 4Gi allocatable. If the process really sits at 400Mi, lower the request. Deleting the pod recreates the same request.

**Guard.** Unschedulable pods are alerted with the request and the allocatable number in the text.

**Do not.** Add replicas or restart the scheduler. Usage at 400Mi is not spare schedule room.

## 430

**Question.** The billing consumer in namespace identity: pods stay Pending with insufficient memory. The memory request is 4Gi and the largest allocatable node has 3Gi after daemonsets. Usage graphs show the process at 400Mi. What do you change in the request, what capacity do you add only if the request is honest, and why is 'the graph shows 400Mi' not a scheduling input?

**Cause.** The billing consumer in `identity` requests 4Gi. The largest allocatable node has 3Gi after DaemonSets. The scheduler adds requests, not the 400Mi the graph shows, so the pod stays Pending.

**Change.** If 4Gi is honest, add a node with more than 4Gi allocatable. If the process really sits at 400Mi, lower the request. Deleting the pod recreates the same request.

**Guard.** Unschedulable pods are alerted with the request and the allocatable number in the text.

**Do not.** Add replicas or restart the scheduler. Usage at 400Mi is not spare schedule room.

## 431

**Question.** The notification sender in namespace prod: pods stay Pending with insufficient memory. The memory request is 4Gi and the largest allocatable node has 3Gi after daemonsets. Usage graphs show the process at 400Mi. What do you change in the request, what capacity do you add only if the request is honest, and why is 'the graph shows 400Mi' not a scheduling input?

**Cause.** The notification sender in `prod` requests 4Gi. The largest allocatable node has 3Gi after DaemonSets. The scheduler adds requests, not the 400Mi the graph shows, so the pod stays Pending.

**Change.** If 4Gi is honest, add a node with more than 4Gi allocatable. If the process really sits at 400Mi, lower the request. Deleting the pod recreates the same request.

**Guard.** Unschedulable pods are alerted with the request and the allocatable number in the text.

**Do not.** Add replicas or restart the scheduler. Usage at 400Mi is not spare schedule room.

## 432

**Question.** The notification sender in namespace payments: pods stay Pending with insufficient memory. The memory request is 4Gi and the largest allocatable node has 3Gi after daemonsets. Usage graphs show the process at 400Mi. What do you change in the request, what capacity do you add only if the request is honest, and why is 'the graph shows 400Mi' not a scheduling input?

**Cause.** The notification sender in `payments` requests 4Gi. The largest allocatable node has 3Gi after DaemonSets. The scheduler adds requests, not the 400Mi the graph shows, so the pod stays Pending.

**Change.** If 4Gi is honest, add a node with more than 4Gi allocatable. If the process really sits at 400Mi, lower the request. Deleting the pod recreates the same request.

**Guard.** Unschedulable pods are alerted with the request and the allocatable number in the text.

**Do not.** Add replicas or restart the scheduler. Usage at 400Mi is not spare schedule room.

## 433

**Question.** The notification sender in namespace edge: pods stay Pending with insufficient memory. The memory request is 4Gi and the largest allocatable node has 3Gi after daemonsets. Usage graphs show the process at 400Mi. What do you change in the request, what capacity do you add only if the request is honest, and why is 'the graph shows 400Mi' not a scheduling input?

**Cause.** The notification sender in `edge` requests 4Gi. The largest allocatable node has 3Gi after DaemonSets. The scheduler adds requests, not the 400Mi the graph shows, so the pod stays Pending.

**Change.** If 4Gi is honest, add a node with more than 4Gi allocatable. If the process really sits at 400Mi, lower the request. Deleting the pod recreates the same request.

**Guard.** Unschedulable pods are alerted with the request and the allocatable number in the text.

**Do not.** Add replicas or restart the scheduler. Usage at 400Mi is not spare schedule room.

## 434

**Question.** The notification sender in namespace batch: pods stay Pending with insufficient memory. The memory request is 4Gi and the largest allocatable node has 3Gi after daemonsets. Usage graphs show the process at 400Mi. What do you change in the request, what capacity do you add only if the request is honest, and why is 'the graph shows 400Mi' not a scheduling input?

**Cause.** The notification sender in `batch` requests 4Gi. The largest allocatable node has 3Gi after DaemonSets. The scheduler adds requests, not the 400Mi the graph shows, so the pod stays Pending.

**Change.** If 4Gi is honest, add a node with more than 4Gi allocatable. If the process really sits at 400Mi, lower the request. Deleting the pod recreates the same request.

**Guard.** Unschedulable pods are alerted with the request and the allocatable number in the text.

**Do not.** Add replicas or restart the scheduler. Usage at 400Mi is not spare schedule room.

## 435

**Question.** The notification sender in namespace identity: pods stay Pending with insufficient memory. The memory request is 4Gi and the largest allocatable node has 3Gi after daemonsets. Usage graphs show the process at 400Mi. What do you change in the request, what capacity do you add only if the request is honest, and why is 'the graph shows 400Mi' not a scheduling input?

**Cause.** The notification sender in `identity` requests 4Gi. The largest allocatable node has 3Gi after DaemonSets. The scheduler adds requests, not the 400Mi the graph shows, so the pod stays Pending.

**Change.** If 4Gi is honest, add a node with more than 4Gi allocatable. If the process really sits at 400Mi, lower the request. Deleting the pod recreates the same request.

**Guard.** Unschedulable pods are alerted with the request and the allocatable number in the text.

**Do not.** Add replicas or restart the scheduler. Usage at 400Mi is not spare schedule room.

## 436

**Question.** The graphql gateway in namespace prod: pods stay Pending with insufficient memory. The memory request is 4Gi and the largest allocatable node has 3Gi after daemonsets. Usage graphs show the process at 400Mi. What do you change in the request, what capacity do you add only if the request is honest, and why is 'the graph shows 400Mi' not a scheduling input?

**Cause.** The graphql gateway in `prod` requests 4Gi. The largest allocatable node has 3Gi after DaemonSets. The scheduler adds requests, not the 400Mi the graph shows, so the pod stays Pending.

**Change.** If 4Gi is honest, add a node with more than 4Gi allocatable. If the process really sits at 400Mi, lower the request. Deleting the pod recreates the same request.

**Guard.** Unschedulable pods are alerted with the request and the allocatable number in the text.

**Do not.** Add replicas or restart the scheduler. Usage at 400Mi is not spare schedule room.

## 437

**Question.** The graphql gateway in namespace payments: pods stay Pending with insufficient memory. The memory request is 4Gi and the largest allocatable node has 3Gi after daemonsets. Usage graphs show the process at 400Mi. What do you change in the request, what capacity do you add only if the request is honest, and why is 'the graph shows 400Mi' not a scheduling input?

**Cause.** The graphql gateway in `payments` requests 4Gi. The largest allocatable node has 3Gi after DaemonSets. The scheduler adds requests, not the 400Mi the graph shows, so the pod stays Pending.

**Change.** If 4Gi is honest, add a node with more than 4Gi allocatable. If the process really sits at 400Mi, lower the request. Deleting the pod recreates the same request.

**Guard.** Unschedulable pods are alerted with the request and the allocatable number in the text.

**Do not.** Add replicas or restart the scheduler. Usage at 400Mi is not spare schedule room.

## 438

**Question.** The graphql gateway in namespace edge: pods stay Pending with insufficient memory. The memory request is 4Gi and the largest allocatable node has 3Gi after daemonsets. Usage graphs show the process at 400Mi. What do you change in the request, what capacity do you add only if the request is honest, and why is 'the graph shows 400Mi' not a scheduling input?

**Cause.** The graphql gateway in `edge` requests 4Gi. The largest allocatable node has 3Gi after DaemonSets. The scheduler adds requests, not the 400Mi the graph shows, so the pod stays Pending.

**Change.** If 4Gi is honest, add a node with more than 4Gi allocatable. If the process really sits at 400Mi, lower the request. Deleting the pod recreates the same request.

**Guard.** Unschedulable pods are alerted with the request and the allocatable number in the text.

**Do not.** Add replicas or restart the scheduler. Usage at 400Mi is not spare schedule room.

## 439

**Question.** The graphql gateway in namespace batch: pods stay Pending with insufficient memory. The memory request is 4Gi and the largest allocatable node has 3Gi after daemonsets. Usage graphs show the process at 400Mi. What do you change in the request, what capacity do you add only if the request is honest, and why is 'the graph shows 400Mi' not a scheduling input?

**Cause.** The graphql gateway in `batch` requests 4Gi. The largest allocatable node has 3Gi after DaemonSets. The scheduler adds requests, not the 400Mi the graph shows, so the pod stays Pending.

**Change.** If 4Gi is honest, add a node with more than 4Gi allocatable. If the process really sits at 400Mi, lower the request. Deleting the pod recreates the same request.

**Guard.** Unschedulable pods are alerted with the request and the allocatable number in the text.

**Do not.** Add replicas or restart the scheduler. Usage at 400Mi is not spare schedule room.

## 440

**Question.** The graphql gateway in namespace identity: pods stay Pending with insufficient memory. The memory request is 4Gi and the largest allocatable node has 3Gi after daemonsets. Usage graphs show the process at 400Mi. What do you change in the request, what capacity do you add only if the request is honest, and why is 'the graph shows 400Mi' not a scheduling input?

**Cause.** The graphql gateway in `identity` requests 4Gi. The largest allocatable node has 3Gi after DaemonSets. The scheduler adds requests, not the 400Mi the graph shows, so the pod stays Pending.

**Change.** If 4Gi is honest, add a node with more than 4Gi allocatable. If the process really sits at 400Mi, lower the request. Deleting the pod recreates the same request.

**Guard.** Unschedulable pods are alerted with the request and the allocatable number in the text.

**Do not.** Add replicas or restart the scheduler. Usage at 400Mi is not spare schedule room.

## 441

**Question.** The feature-flag service in namespace prod: pods stay Pending with insufficient memory. The memory request is 4Gi and the largest allocatable node has 3Gi after daemonsets. Usage graphs show the process at 400Mi. What do you change in the request, what capacity do you add only if the request is honest, and why is 'the graph shows 400Mi' not a scheduling input?

**Cause.** The feature-flag service in `prod` requests 4Gi. The largest allocatable node has 3Gi after DaemonSets. The scheduler adds requests, not the 400Mi the graph shows, so the pod stays Pending.

**Change.** If 4Gi is honest, add a node with more than 4Gi allocatable. If the process really sits at 400Mi, lower the request. Deleting the pod recreates the same request.

**Guard.** Unschedulable pods are alerted with the request and the allocatable number in the text.

**Do not.** Add replicas or restart the scheduler. Usage at 400Mi is not spare schedule room.

## 442

**Question.** The feature-flag service in namespace payments: pods stay Pending with insufficient memory. The memory request is 4Gi and the largest allocatable node has 3Gi after daemonsets. Usage graphs show the process at 400Mi. What do you change in the request, what capacity do you add only if the request is honest, and why is 'the graph shows 400Mi' not a scheduling input?

**Cause.** The feature-flag service in `payments` requests 4Gi. The largest allocatable node has 3Gi after DaemonSets. The scheduler adds requests, not the 400Mi the graph shows, so the pod stays Pending.

**Change.** If 4Gi is honest, add a node with more than 4Gi allocatable. If the process really sits at 400Mi, lower the request. Deleting the pod recreates the same request.

**Guard.** Unschedulable pods are alerted with the request and the allocatable number in the text.

**Do not.** Add replicas or restart the scheduler. Usage at 400Mi is not spare schedule room.

## 443

**Question.** The feature-flag service in namespace edge: pods stay Pending with insufficient memory. The memory request is 4Gi and the largest allocatable node has 3Gi after daemonsets. Usage graphs show the process at 400Mi. What do you change in the request, what capacity do you add only if the request is honest, and why is 'the graph shows 400Mi' not a scheduling input?

**Cause.** The feature-flag service in `edge` requests 4Gi. The largest allocatable node has 3Gi after DaemonSets. The scheduler adds requests, not the 400Mi the graph shows, so the pod stays Pending.

**Change.** If 4Gi is honest, add a node with more than 4Gi allocatable. If the process really sits at 400Mi, lower the request. Deleting the pod recreates the same request.

**Guard.** Unschedulable pods are alerted with the request and the allocatable number in the text.

**Do not.** Add replicas or restart the scheduler. Usage at 400Mi is not spare schedule room.

## 444

**Question.** The feature-flag service in namespace batch: pods stay Pending with insufficient memory. The memory request is 4Gi and the largest allocatable node has 3Gi after daemonsets. Usage graphs show the process at 400Mi. What do you change in the request, what capacity do you add only if the request is honest, and why is 'the graph shows 400Mi' not a scheduling input?

**Cause.** The feature-flag service in `batch` requests 4Gi. The largest allocatable node has 3Gi after DaemonSets. The scheduler adds requests, not the 400Mi the graph shows, so the pod stays Pending.

**Change.** If 4Gi is honest, add a node with more than 4Gi allocatable. If the process really sits at 400Mi, lower the request. Deleting the pod recreates the same request.

**Guard.** Unschedulable pods are alerted with the request and the allocatable number in the text.

**Do not.** Add replicas or restart the scheduler. Usage at 400Mi is not spare schedule room.

## 445

**Question.** The feature-flag service in namespace identity: pods stay Pending with insufficient memory. The memory request is 4Gi and the largest allocatable node has 3Gi after daemonsets. Usage graphs show the process at 400Mi. What do you change in the request, what capacity do you add only if the request is honest, and why is 'the graph shows 400Mi' not a scheduling input?

**Cause.** The feature-flag service in `identity` requests 4Gi. The largest allocatable node has 3Gi after DaemonSets. The scheduler adds requests, not the 400Mi the graph shows, so the pod stays Pending.

**Change.** If 4Gi is honest, add a node with more than 4Gi allocatable. If the process really sits at 400Mi, lower the request. Deleting the pod recreates the same request.

**Guard.** Unschedulable pods are alerted with the request and the allocatable number in the text.

**Do not.** Add replicas or restart the scheduler. Usage at 400Mi is not spare schedule room.

## 446

**Question.** The audit logger in namespace prod: pods stay Pending with insufficient memory. The memory request is 4Gi and the largest allocatable node has 3Gi after daemonsets. Usage graphs show the process at 400Mi. What do you change in the request, what capacity do you add only if the request is honest, and why is 'the graph shows 400Mi' not a scheduling input?

**Cause.** The audit logger in `prod` requests 4Gi. The largest allocatable node has 3Gi after DaemonSets. The scheduler adds requests, not the 400Mi the graph shows, so the pod stays Pending.

**Change.** If 4Gi is honest, add a node with more than 4Gi allocatable. If the process really sits at 400Mi, lower the request. Deleting the pod recreates the same request.

**Guard.** Unschedulable pods are alerted with the request and the allocatable number in the text.

**Do not.** Add replicas or restart the scheduler. Usage at 400Mi is not spare schedule room.

## 447

**Question.** The audit logger in namespace payments: pods stay Pending with insufficient memory. The memory request is 4Gi and the largest allocatable node has 3Gi after daemonsets. Usage graphs show the process at 400Mi. What do you change in the request, what capacity do you add only if the request is honest, and why is 'the graph shows 400Mi' not a scheduling input?

**Cause.** The audit logger in `payments` requests 4Gi. The largest allocatable node has 3Gi after DaemonSets. The scheduler adds requests, not the 400Mi the graph shows, so the pod stays Pending.

**Change.** If 4Gi is honest, add a node with more than 4Gi allocatable. If the process really sits at 400Mi, lower the request. Deleting the pod recreates the same request.

**Guard.** Unschedulable pods are alerted with the request and the allocatable number in the text.

**Do not.** Add replicas or restart the scheduler. Usage at 400Mi is not spare schedule room.

## 448

**Question.** The audit logger in namespace edge: pods stay Pending with insufficient memory. The memory request is 4Gi and the largest allocatable node has 3Gi after daemonsets. Usage graphs show the process at 400Mi. What do you change in the request, what capacity do you add only if the request is honest, and why is 'the graph shows 400Mi' not a scheduling input?

**Cause.** The audit logger in `edge` requests 4Gi. The largest allocatable node has 3Gi after DaemonSets. The scheduler adds requests, not the 400Mi the graph shows, so the pod stays Pending.

**Change.** If 4Gi is honest, add a node with more than 4Gi allocatable. If the process really sits at 400Mi, lower the request. Deleting the pod recreates the same request.

**Guard.** Unschedulable pods are alerted with the request and the allocatable number in the text.

**Do not.** Add replicas or restart the scheduler. Usage at 400Mi is not spare schedule room.

## 449

**Question.** The audit logger in namespace batch: pods stay Pending with insufficient memory. The memory request is 4Gi and the largest allocatable node has 3Gi after daemonsets. Usage graphs show the process at 400Mi. What do you change in the request, what capacity do you add only if the request is honest, and why is 'the graph shows 400Mi' not a scheduling input?

**Cause.** The audit logger in `batch` requests 4Gi. The largest allocatable node has 3Gi after DaemonSets. The scheduler adds requests, not the 400Mi the graph shows, so the pod stays Pending.

**Change.** If 4Gi is honest, add a node with more than 4Gi allocatable. If the process really sits at 400Mi, lower the request. Deleting the pod recreates the same request.

**Guard.** Unschedulable pods are alerted with the request and the allocatable number in the text.

**Do not.** Add replicas or restart the scheduler. Usage at 400Mi is not spare schedule room.

## 450

**Question.** The audit logger in namespace identity: pods stay Pending with insufficient memory. The memory request is 4Gi and the largest allocatable node has 3Gi after daemonsets. Usage graphs show the process at 400Mi. What do you change in the request, what capacity do you add only if the request is honest, and why is 'the graph shows 400Mi' not a scheduling input?

**Cause.** The audit logger in `identity` requests 4Gi. The largest allocatable node has 3Gi after DaemonSets. The scheduler adds requests, not the 400Mi the graph shows, so the pod stays Pending.

**Change.** If 4Gi is honest, add a node with more than 4Gi allocatable. If the process really sits at 400Mi, lower the request. Deleting the pod recreates the same request.

**Guard.** Unschedulable pods are alerted with the request and the allocatable number in the text.

**Do not.** Add replicas or restart the scheduler. Usage at 400Mi is not spare schedule room.

## 451

**Question.** The pdf renderer in namespace prod: pods stay Pending with insufficient memory. The memory request is 4Gi and the largest allocatable node has 3Gi after daemonsets. Usage graphs show the process at 400Mi. What do you change in the request, what capacity do you add only if the request is honest, and why is 'the graph shows 400Mi' not a scheduling input?

**Cause.** The pdf renderer in `prod` requests 4Gi. The largest allocatable node has 3Gi after DaemonSets. The scheduler adds requests, not the 400Mi the graph shows, so the pod stays Pending.

**Change.** If 4Gi is honest, add a node with more than 4Gi allocatable. If the process really sits at 400Mi, lower the request. Deleting the pod recreates the same request.

**Guard.** Unschedulable pods are alerted with the request and the allocatable number in the text.

**Do not.** Add replicas or restart the scheduler. Usage at 400Mi is not spare schedule room.

## 452

**Question.** The pdf renderer in namespace payments: pods stay Pending with insufficient memory. The memory request is 4Gi and the largest allocatable node has 3Gi after daemonsets. Usage graphs show the process at 400Mi. What do you change in the request, what capacity do you add only if the request is honest, and why is 'the graph shows 400Mi' not a scheduling input?

**Cause.** The pdf renderer in `payments` requests 4Gi. The largest allocatable node has 3Gi after DaemonSets. The scheduler adds requests, not the 400Mi the graph shows, so the pod stays Pending.

**Change.** If 4Gi is honest, add a node with more than 4Gi allocatable. If the process really sits at 400Mi, lower the request. Deleting the pod recreates the same request.

**Guard.** Unschedulable pods are alerted with the request and the allocatable number in the text.

**Do not.** Add replicas or restart the scheduler. Usage at 400Mi is not spare schedule room.

## 453

**Question.** The pdf renderer in namespace edge: pods stay Pending with insufficient memory. The memory request is 4Gi and the largest allocatable node has 3Gi after daemonsets. Usage graphs show the process at 400Mi. What do you change in the request, what capacity do you add only if the request is honest, and why is 'the graph shows 400Mi' not a scheduling input?

**Cause.** The pdf renderer in `edge` requests 4Gi. The largest allocatable node has 3Gi after DaemonSets. The scheduler adds requests, not the 400Mi the graph shows, so the pod stays Pending.

**Change.** If 4Gi is honest, add a node with more than 4Gi allocatable. If the process really sits at 400Mi, lower the request. Deleting the pod recreates the same request.

**Guard.** Unschedulable pods are alerted with the request and the allocatable number in the text.

**Do not.** Add replicas or restart the scheduler. Usage at 400Mi is not spare schedule room.

## 454

**Question.** The pdf renderer in namespace batch: pods stay Pending with insufficient memory. The memory request is 4Gi and the largest allocatable node has 3Gi after daemonsets. Usage graphs show the process at 400Mi. What do you change in the request, what capacity do you add only if the request is honest, and why is 'the graph shows 400Mi' not a scheduling input?

**Cause.** The pdf renderer in `batch` requests 4Gi. The largest allocatable node has 3Gi after DaemonSets. The scheduler adds requests, not the 400Mi the graph shows, so the pod stays Pending.

**Change.** If 4Gi is honest, add a node with more than 4Gi allocatable. If the process really sits at 400Mi, lower the request. Deleting the pod recreates the same request.

**Guard.** Unschedulable pods are alerted with the request and the allocatable number in the text.

**Do not.** Add replicas or restart the scheduler. Usage at 400Mi is not spare schedule room.

## 455

**Question.** The pdf renderer in namespace identity: pods stay Pending with insufficient memory. The memory request is 4Gi and the largest allocatable node has 3Gi after daemonsets. Usage graphs show the process at 400Mi. What do you change in the request, what capacity do you add only if the request is honest, and why is 'the graph shows 400Mi' not a scheduling input?

**Cause.** The pdf renderer in `identity` requests 4Gi. The largest allocatable node has 3Gi after DaemonSets. The scheduler adds requests, not the 400Mi the graph shows, so the pod stays Pending.

**Change.** If 4Gi is honest, add a node with more than 4Gi allocatable. If the process really sits at 400Mi, lower the request. Deleting the pod recreates the same request.

**Guard.** Unschedulable pods are alerted with the request and the allocatable number in the text.

**Do not.** Add replicas or restart the scheduler. Usage at 400Mi is not spare schedule room.

## 456

**Question.** The catalog API in namespace prod: pods stay Pending with insufficient memory. The memory request is 4Gi and the largest allocatable node has 3Gi after daemonsets. Usage graphs show the process at 400Mi. What do you change in the request, what capacity do you add only if the request is honest, and why is 'the graph shows 400Mi' not a scheduling input?

**Cause.** The catalog API in `prod` requests 4Gi. The largest allocatable node has 3Gi after DaemonSets. The scheduler adds requests, not the 400Mi the graph shows, so the pod stays Pending.

**Change.** If 4Gi is honest, add a node with more than 4Gi allocatable. If the process really sits at 400Mi, lower the request. Deleting the pod recreates the same request.

**Guard.** Unschedulable pods are alerted with the request and the allocatable number in the text.

**Do not.** Add replicas or restart the scheduler. Usage at 400Mi is not spare schedule room.

## 457

**Question.** The catalog API in namespace payments: pods stay Pending with insufficient memory. The memory request is 4Gi and the largest allocatable node has 3Gi after daemonsets. Usage graphs show the process at 400Mi. What do you change in the request, what capacity do you add only if the request is honest, and why is 'the graph shows 400Mi' not a scheduling input?

**Cause.** The catalog API in `payments` requests 4Gi. The largest allocatable node has 3Gi after DaemonSets. The scheduler adds requests, not the 400Mi the graph shows, so the pod stays Pending.

**Change.** If 4Gi is honest, add a node with more than 4Gi allocatable. If the process really sits at 400Mi, lower the request. Deleting the pod recreates the same request.

**Guard.** Unschedulable pods are alerted with the request and the allocatable number in the text.

**Do not.** Add replicas or restart the scheduler. Usage at 400Mi is not spare schedule room.

## 458

**Question.** The catalog API in namespace edge: pods stay Pending with insufficient memory. The memory request is 4Gi and the largest allocatable node has 3Gi after daemonsets. Usage graphs show the process at 400Mi. What do you change in the request, what capacity do you add only if the request is honest, and why is 'the graph shows 400Mi' not a scheduling input?

**Cause.** The catalog API in `edge` requests 4Gi. The largest allocatable node has 3Gi after DaemonSets. The scheduler adds requests, not the 400Mi the graph shows, so the pod stays Pending.

**Change.** If 4Gi is honest, add a node with more than 4Gi allocatable. If the process really sits at 400Mi, lower the request. Deleting the pod recreates the same request.

**Guard.** Unschedulable pods are alerted with the request and the allocatable number in the text.

**Do not.** Add replicas or restart the scheduler. Usage at 400Mi is not spare schedule room.

## 459

**Question.** The catalog API in namespace batch: pods stay Pending with insufficient memory. The memory request is 4Gi and the largest allocatable node has 3Gi after daemonsets. Usage graphs show the process at 400Mi. What do you change in the request, what capacity do you add only if the request is honest, and why is 'the graph shows 400Mi' not a scheduling input?

**Cause.** The catalog API in `batch` requests 4Gi. The largest allocatable node has 3Gi after DaemonSets. The scheduler adds requests, not the 400Mi the graph shows, so the pod stays Pending.

**Change.** If 4Gi is honest, add a node with more than 4Gi allocatable. If the process really sits at 400Mi, lower the request. Deleting the pod recreates the same request.

**Guard.** Unschedulable pods are alerted with the request and the allocatable number in the text.

**Do not.** Add replicas or restart the scheduler. Usage at 400Mi is not spare schedule room.

## 460

**Question.** The catalog API in namespace identity: pods stay Pending with insufficient memory. The memory request is 4Gi and the largest allocatable node has 3Gi after daemonsets. Usage graphs show the process at 400Mi. What do you change in the request, what capacity do you add only if the request is honest, and why is 'the graph shows 400Mi' not a scheduling input?

**Cause.** The catalog API in `identity` requests 4Gi. The largest allocatable node has 3Gi after DaemonSets. The scheduler adds requests, not the 400Mi the graph shows, so the pod stays Pending.

**Change.** If 4Gi is honest, add a node with more than 4Gi allocatable. If the process really sits at 400Mi, lower the request. Deleting the pod recreates the same request.

**Guard.** Unschedulable pods are alerted with the request and the allocatable number in the text.

**Do not.** Add replicas or restart the scheduler. Usage at 400Mi is not spare schedule room.

## 461

**Question.** The checkout API in namespace prod: pods stay Pending with a control-plane taint. Someone added a toleration for every taint to 'make it schedule'. Which toleration is legitimate here, and what lands on the control plane if you tolerate all taints?

**Cause.** The checkout API in `prod` is Pending because it does not tolerate the control-plane taint, or someone added a toleration for every taint to force it.

**Change.** Do not tolerate every taint. Either leave the pod on workers, or tolerate only the dedicated-pool taint this workload is supposed to land on. A global toleration puts this service on the control plane.

**Guard.** Charts for this namespace do not contain a blanket toleration.

**Do not.** Add operator: Exists to the Deployment and call the page closed.

## 462

**Question.** The checkout API in namespace payments: pods stay Pending with a control-plane taint. Someone added a toleration for every taint to 'make it schedule'. Which toleration is legitimate here, and what lands on the control plane if you tolerate all taints?

**Cause.** The checkout API in `payments` is Pending because it does not tolerate the control-plane taint, or someone added a toleration for every taint to force it.

**Change.** Do not tolerate every taint. Either leave the pod on workers, or tolerate only the dedicated-pool taint this workload is supposed to land on. A global toleration puts this service on the control plane.

**Guard.** Charts for this namespace do not contain a blanket toleration.

**Do not.** Add operator: Exists to the Deployment and call the page closed.

## 463

**Question.** The checkout API in namespace edge: pods stay Pending with a control-plane taint. Someone added a toleration for every taint to 'make it schedule'. Which toleration is legitimate here, and what lands on the control plane if you tolerate all taints?

**Cause.** The checkout API in `edge` is Pending because it does not tolerate the control-plane taint, or someone added a toleration for every taint to force it.

**Change.** Do not tolerate every taint. Either leave the pod on workers, or tolerate only the dedicated-pool taint this workload is supposed to land on. A global toleration puts this service on the control plane.

**Guard.** Charts for this namespace do not contain a blanket toleration.

**Do not.** Add operator: Exists to the Deployment and call the page closed.

## 464

**Question.** The checkout API in namespace batch: pods stay Pending with a control-plane taint. Someone added a toleration for every taint to 'make it schedule'. Which toleration is legitimate here, and what lands on the control plane if you tolerate all taints?

**Cause.** The checkout API in `batch` is Pending because it does not tolerate the control-plane taint, or someone added a toleration for every taint to force it.

**Change.** Do not tolerate every taint. Either leave the pod on workers, or tolerate only the dedicated-pool taint this workload is supposed to land on. A global toleration puts this service on the control plane.

**Guard.** Charts for this namespace do not contain a blanket toleration.

**Do not.** Add operator: Exists to the Deployment and call the page closed.

## 465

**Question.** The checkout API in namespace identity: pods stay Pending with a control-plane taint. Someone added a toleration for every taint to 'make it schedule'. Which toleration is legitimate here, and what lands on the control plane if you tolerate all taints?

**Cause.** The checkout API in `identity` is Pending because it does not tolerate the control-plane taint, or someone added a toleration for every taint to force it.

**Change.** Do not tolerate every taint. Either leave the pod on workers, or tolerate only the dedicated-pool taint this workload is supposed to land on. A global toleration puts this service on the control plane.

**Guard.** Charts for this namespace do not contain a blanket toleration.

**Do not.** Add operator: Exists to the Deployment and call the page closed.

## 466

**Question.** The invoice worker in namespace prod: pods stay Pending with a control-plane taint. Someone added a toleration for every taint to 'make it schedule'. Which toleration is legitimate here, and what lands on the control plane if you tolerate all taints?

**Cause.** The invoice worker in `prod` is Pending because it does not tolerate the control-plane taint, or someone added a toleration for every taint to force it.

**Change.** Do not tolerate every taint. Either leave the pod on workers, or tolerate only the dedicated-pool taint this workload is supposed to land on. A global toleration puts this service on the control plane.

**Guard.** Charts for this namespace do not contain a blanket toleration.

**Do not.** Add operator: Exists to the Deployment and call the page closed.

## 467

**Question.** The invoice worker in namespace payments: pods stay Pending with a control-plane taint. Someone added a toleration for every taint to 'make it schedule'. Which toleration is legitimate here, and what lands on the control plane if you tolerate all taints?

**Cause.** The invoice worker in `payments` is Pending because it does not tolerate the control-plane taint, or someone added a toleration for every taint to force it.

**Change.** Do not tolerate every taint. Either leave the pod on workers, or tolerate only the dedicated-pool taint this workload is supposed to land on. A global toleration puts this service on the control plane.

**Guard.** Charts for this namespace do not contain a blanket toleration.

**Do not.** Add operator: Exists to the Deployment and call the page closed.

## 468

**Question.** The invoice worker in namespace edge: pods stay Pending with a control-plane taint. Someone added a toleration for every taint to 'make it schedule'. Which toleration is legitimate here, and what lands on the control plane if you tolerate all taints?

**Cause.** The invoice worker in `edge` is Pending because it does not tolerate the control-plane taint, or someone added a toleration for every taint to force it.

**Change.** Do not tolerate every taint. Either leave the pod on workers, or tolerate only the dedicated-pool taint this workload is supposed to land on. A global toleration puts this service on the control plane.

**Guard.** Charts for this namespace do not contain a blanket toleration.

**Do not.** Add operator: Exists to the Deployment and call the page closed.

## 469

**Question.** The invoice worker in namespace batch: pods stay Pending with a control-plane taint. Someone added a toleration for every taint to 'make it schedule'. Which toleration is legitimate here, and what lands on the control plane if you tolerate all taints?

**Cause.** The invoice worker in `batch` is Pending because it does not tolerate the control-plane taint, or someone added a toleration for every taint to force it.

**Change.** Do not tolerate every taint. Either leave the pod on workers, or tolerate only the dedicated-pool taint this workload is supposed to land on. A global toleration puts this service on the control plane.

**Guard.** Charts for this namespace do not contain a blanket toleration.

**Do not.** Add operator: Exists to the Deployment and call the page closed.

## 470

**Question.** The invoice worker in namespace identity: pods stay Pending with a control-plane taint. Someone added a toleration for every taint to 'make it schedule'. Which toleration is legitimate here, and what lands on the control plane if you tolerate all taints?

**Cause.** The invoice worker in `identity` is Pending because it does not tolerate the control-plane taint, or someone added a toleration for every taint to force it.

**Change.** Do not tolerate every taint. Either leave the pod on workers, or tolerate only the dedicated-pool taint this workload is supposed to land on. A global toleration puts this service on the control plane.

**Guard.** Charts for this namespace do not contain a blanket toleration.

**Do not.** Add operator: Exists to the Deployment and call the page closed.

## 471

**Question.** The session service in namespace prod: pods stay Pending with a control-plane taint. Someone added a toleration for every taint to 'make it schedule'. Which toleration is legitimate here, and what lands on the control plane if you tolerate all taints?

**Cause.** The session service in `prod` is Pending because it does not tolerate the control-plane taint, or someone added a toleration for every taint to force it.

**Change.** Do not tolerate every taint. Either leave the pod on workers, or tolerate only the dedicated-pool taint this workload is supposed to land on. A global toleration puts this service on the control plane.

**Guard.** Charts for this namespace do not contain a blanket toleration.

**Do not.** Add operator: Exists to the Deployment and call the page closed.

## 472

**Question.** The session service in namespace payments: pods stay Pending with a control-plane taint. Someone added a toleration for every taint to 'make it schedule'. Which toleration is legitimate here, and what lands on the control plane if you tolerate all taints?

**Cause.** The session service in `payments` is Pending because it does not tolerate the control-plane taint, or someone added a toleration for every taint to force it.

**Change.** Do not tolerate every taint. Either leave the pod on workers, or tolerate only the dedicated-pool taint this workload is supposed to land on. A global toleration puts this service on the control plane.

**Guard.** Charts for this namespace do not contain a blanket toleration.

**Do not.** Add operator: Exists to the Deployment and call the page closed.

## 473

**Question.** The session service in namespace edge: pods stay Pending with a control-plane taint. Someone added a toleration for every taint to 'make it schedule'. Which toleration is legitimate here, and what lands on the control plane if you tolerate all taints?

**Cause.** The session service in `edge` is Pending because it does not tolerate the control-plane taint, or someone added a toleration for every taint to force it.

**Change.** Do not tolerate every taint. Either leave the pod on workers, or tolerate only the dedicated-pool taint this workload is supposed to land on. A global toleration puts this service on the control plane.

**Guard.** Charts for this namespace do not contain a blanket toleration.

**Do not.** Add operator: Exists to the Deployment and call the page closed.

## 474

**Question.** The session service in namespace batch: pods stay Pending with a control-plane taint. Someone added a toleration for every taint to 'make it schedule'. Which toleration is legitimate here, and what lands on the control plane if you tolerate all taints?

**Cause.** The session service in `batch` is Pending because it does not tolerate the control-plane taint, or someone added a toleration for every taint to force it.

**Change.** Do not tolerate every taint. Either leave the pod on workers, or tolerate only the dedicated-pool taint this workload is supposed to land on. A global toleration puts this service on the control plane.

**Guard.** Charts for this namespace do not contain a blanket toleration.

**Do not.** Add operator: Exists to the Deployment and call the page closed.

## 475

**Question.** The session service in namespace identity: pods stay Pending with a control-plane taint. Someone added a toleration for every taint to 'make it schedule'. Which toleration is legitimate here, and what lands on the control plane if you tolerate all taints?

**Cause.** The session service in `identity` is Pending because it does not tolerate the control-plane taint, or someone added a toleration for every taint to force it.

**Change.** Do not tolerate every taint. Either leave the pod on workers, or tolerate only the dedicated-pool taint this workload is supposed to land on. A global toleration puts this service on the control plane.

**Guard.** Charts for this namespace do not contain a blanket toleration.

**Do not.** Add operator: Exists to the Deployment and call the page closed.

## 476

**Question.** The search indexer in namespace prod: pods stay Pending with a control-plane taint. Someone added a toleration for every taint to 'make it schedule'. Which toleration is legitimate here, and what lands on the control plane if you tolerate all taints?

**Cause.** The search indexer in `prod` is Pending because it does not tolerate the control-plane taint, or someone added a toleration for every taint to force it.

**Change.** Do not tolerate every taint. Either leave the pod on workers, or tolerate only the dedicated-pool taint this workload is supposed to land on. A global toleration puts this service on the control plane.

**Guard.** Charts for this namespace do not contain a blanket toleration.

**Do not.** Add operator: Exists to the Deployment and call the page closed.

## 477

**Question.** The search indexer in namespace payments: pods stay Pending with a control-plane taint. Someone added a toleration for every taint to 'make it schedule'. Which toleration is legitimate here, and what lands on the control plane if you tolerate all taints?

**Cause.** The search indexer in `payments` is Pending because it does not tolerate the control-plane taint, or someone added a toleration for every taint to force it.

**Change.** Do not tolerate every taint. Either leave the pod on workers, or tolerate only the dedicated-pool taint this workload is supposed to land on. A global toleration puts this service on the control plane.

**Guard.** Charts for this namespace do not contain a blanket toleration.

**Do not.** Add operator: Exists to the Deployment and call the page closed.

## 478

**Question.** The search indexer in namespace edge: pods stay Pending with a control-plane taint. Someone added a toleration for every taint to 'make it schedule'. Which toleration is legitimate here, and what lands on the control plane if you tolerate all taints?

**Cause.** The search indexer in `edge` is Pending because it does not tolerate the control-plane taint, or someone added a toleration for every taint to force it.

**Change.** Do not tolerate every taint. Either leave the pod on workers, or tolerate only the dedicated-pool taint this workload is supposed to land on. A global toleration puts this service on the control plane.

**Guard.** Charts for this namespace do not contain a blanket toleration.

**Do not.** Add operator: Exists to the Deployment and call the page closed.

## 479

**Question.** The search indexer in namespace batch: pods stay Pending with a control-plane taint. Someone added a toleration for every taint to 'make it schedule'. Which toleration is legitimate here, and what lands on the control plane if you tolerate all taints?

**Cause.** The search indexer in `batch` is Pending because it does not tolerate the control-plane taint, or someone added a toleration for every taint to force it.

**Change.** Do not tolerate every taint. Either leave the pod on workers, or tolerate only the dedicated-pool taint this workload is supposed to land on. A global toleration puts this service on the control plane.

**Guard.** Charts for this namespace do not contain a blanket toleration.

**Do not.** Add operator: Exists to the Deployment and call the page closed.

## 480

**Question.** The search indexer in namespace identity: pods stay Pending with a control-plane taint. Someone added a toleration for every taint to 'make it schedule'. Which toleration is legitimate here, and what lands on the control plane if you tolerate all taints?

**Cause.** The search indexer in `identity` is Pending because it does not tolerate the control-plane taint, or someone added a toleration for every taint to force it.

**Change.** Do not tolerate every taint. Either leave the pod on workers, or tolerate only the dedicated-pool taint this workload is supposed to land on. A global toleration puts this service on the control plane.

**Guard.** Charts for this namespace do not contain a blanket toleration.

**Do not.** Add operator: Exists to the Deployment and call the page closed.

## 481

**Question.** The webhook receiver in namespace prod: pods stay Pending with a control-plane taint. Someone added a toleration for every taint to 'make it schedule'. Which toleration is legitimate here, and what lands on the control plane if you tolerate all taints?

**Cause.** The webhook receiver in `prod` is Pending because it does not tolerate the control-plane taint, or someone added a toleration for every taint to force it.

**Change.** Do not tolerate every taint. Either leave the pod on workers, or tolerate only the dedicated-pool taint this workload is supposed to land on. A global toleration puts this service on the control plane.

**Guard.** Charts for this namespace do not contain a blanket toleration.

**Do not.** Add operator: Exists to the Deployment and call the page closed.

## 482

**Question.** The webhook receiver in namespace payments: pods stay Pending with a control-plane taint. Someone added a toleration for every taint to 'make it schedule'. Which toleration is legitimate here, and what lands on the control plane if you tolerate all taints?

**Cause.** The webhook receiver in `payments` is Pending because it does not tolerate the control-plane taint, or someone added a toleration for every taint to force it.

**Change.** Do not tolerate every taint. Either leave the pod on workers, or tolerate only the dedicated-pool taint this workload is supposed to land on. A global toleration puts this service on the control plane.

**Guard.** Charts for this namespace do not contain a blanket toleration.

**Do not.** Add operator: Exists to the Deployment and call the page closed.

## 483

**Question.** The webhook receiver in namespace edge: pods stay Pending with a control-plane taint. Someone added a toleration for every taint to 'make it schedule'. Which toleration is legitimate here, and what lands on the control plane if you tolerate all taints?

**Cause.** The webhook receiver in `edge` is Pending because it does not tolerate the control-plane taint, or someone added a toleration for every taint to force it.

**Change.** Do not tolerate every taint. Either leave the pod on workers, or tolerate only the dedicated-pool taint this workload is supposed to land on. A global toleration puts this service on the control plane.

**Guard.** Charts for this namespace do not contain a blanket toleration.

**Do not.** Add operator: Exists to the Deployment and call the page closed.

## 484

**Question.** The webhook receiver in namespace batch: pods stay Pending with a control-plane taint. Someone added a toleration for every taint to 'make it schedule'. Which toleration is legitimate here, and what lands on the control plane if you tolerate all taints?

**Cause.** The webhook receiver in `batch` is Pending because it does not tolerate the control-plane taint, or someone added a toleration for every taint to force it.

**Change.** Do not tolerate every taint. Either leave the pod on workers, or tolerate only the dedicated-pool taint this workload is supposed to land on. A global toleration puts this service on the control plane.

**Guard.** Charts for this namespace do not contain a blanket toleration.

**Do not.** Add operator: Exists to the Deployment and call the page closed.

## 485

**Question.** The webhook receiver in namespace identity: pods stay Pending with a control-plane taint. Someone added a toleration for every taint to 'make it schedule'. Which toleration is legitimate here, and what lands on the control plane if you tolerate all taints?

**Cause.** The webhook receiver in `identity` is Pending because it does not tolerate the control-plane taint, or someone added a toleration for every taint to force it.

**Change.** Do not tolerate every taint. Either leave the pod on workers, or tolerate only the dedicated-pool taint this workload is supposed to land on. A global toleration puts this service on the control plane.

**Guard.** Charts for this namespace do not contain a blanket toleration.

**Do not.** Add operator: Exists to the Deployment and call the page closed.

## 486

**Question.** The report exporter in namespace prod: pods stay Pending with a control-plane taint. Someone added a toleration for every taint to 'make it schedule'. Which toleration is legitimate here, and what lands on the control plane if you tolerate all taints?

**Cause.** The report exporter in `prod` is Pending because it does not tolerate the control-plane taint, or someone added a toleration for every taint to force it.

**Change.** Do not tolerate every taint. Either leave the pod on workers, or tolerate only the dedicated-pool taint this workload is supposed to land on. A global toleration puts this service on the control plane.

**Guard.** Charts for this namespace do not contain a blanket toleration.

**Do not.** Add operator: Exists to the Deployment and call the page closed.

## 487

**Question.** The report exporter in namespace payments: pods stay Pending with a control-plane taint. Someone added a toleration for every taint to 'make it schedule'. Which toleration is legitimate here, and what lands on the control plane if you tolerate all taints?

**Cause.** The report exporter in `payments` is Pending because it does not tolerate the control-plane taint, or someone added a toleration for every taint to force it.

**Change.** Do not tolerate every taint. Either leave the pod on workers, or tolerate only the dedicated-pool taint this workload is supposed to land on. A global toleration puts this service on the control plane.

**Guard.** Charts for this namespace do not contain a blanket toleration.

**Do not.** Add operator: Exists to the Deployment and call the page closed.

## 488

**Question.** The report exporter in namespace edge: pods stay Pending with a control-plane taint. Someone added a toleration for every taint to 'make it schedule'. Which toleration is legitimate here, and what lands on the control plane if you tolerate all taints?

**Cause.** The report exporter in `edge` is Pending because it does not tolerate the control-plane taint, or someone added a toleration for every taint to force it.

**Change.** Do not tolerate every taint. Either leave the pod on workers, or tolerate only the dedicated-pool taint this workload is supposed to land on. A global toleration puts this service on the control plane.

**Guard.** Charts for this namespace do not contain a blanket toleration.

**Do not.** Add operator: Exists to the Deployment and call the page closed.

## 489

**Question.** The report exporter in namespace batch: pods stay Pending with a control-plane taint. Someone added a toleration for every taint to 'make it schedule'. Which toleration is legitimate here, and what lands on the control plane if you tolerate all taints?

**Cause.** The report exporter in `batch` is Pending because it does not tolerate the control-plane taint, or someone added a toleration for every taint to force it.

**Change.** Do not tolerate every taint. Either leave the pod on workers, or tolerate only the dedicated-pool taint this workload is supposed to land on. A global toleration puts this service on the control plane.

**Guard.** Charts for this namespace do not contain a blanket toleration.

**Do not.** Add operator: Exists to the Deployment and call the page closed.

## 490

**Question.** The report exporter in namespace identity: pods stay Pending with a control-plane taint. Someone added a toleration for every taint to 'make it schedule'. Which toleration is legitimate here, and what lands on the control plane if you tolerate all taints?

**Cause.** The report exporter in `identity` is Pending because it does not tolerate the control-plane taint, or someone added a toleration for every taint to force it.

**Change.** Do not tolerate every taint. Either leave the pod on workers, or tolerate only the dedicated-pool taint this workload is supposed to land on. A global toleration puts this service on the control plane.

**Guard.** Charts for this namespace do not contain a blanket toleration.

**Do not.** Add operator: Exists to the Deployment and call the page closed.

## 491

**Question.** The auth gateway in namespace prod: pods stay Pending with a control-plane taint. Someone added a toleration for every taint to 'make it schedule'. Which toleration is legitimate here, and what lands on the control plane if you tolerate all taints?

**Cause.** The auth gateway in `prod` is Pending because it does not tolerate the control-plane taint, or someone added a toleration for every taint to force it.

**Change.** Do not tolerate every taint. Either leave the pod on workers, or tolerate only the dedicated-pool taint this workload is supposed to land on. A global toleration puts this service on the control plane.

**Guard.** Charts for this namespace do not contain a blanket toleration.

**Do not.** Add operator: Exists to the Deployment and call the page closed.

## 492

**Question.** The auth gateway in namespace payments: pods stay Pending with a control-plane taint. Someone added a toleration for every taint to 'make it schedule'. Which toleration is legitimate here, and what lands on the control plane if you tolerate all taints?

**Cause.** The auth gateway in `payments` is Pending because it does not tolerate the control-plane taint, or someone added a toleration for every taint to force it.

**Change.** Do not tolerate every taint. Either leave the pod on workers, or tolerate only the dedicated-pool taint this workload is supposed to land on. A global toleration puts this service on the control plane.

**Guard.** Charts for this namespace do not contain a blanket toleration.

**Do not.** Add operator: Exists to the Deployment and call the page closed.

## 493

**Question.** The auth gateway in namespace edge: pods stay Pending with a control-plane taint. Someone added a toleration for every taint to 'make it schedule'. Which toleration is legitimate here, and what lands on the control plane if you tolerate all taints?

**Cause.** The auth gateway in `edge` is Pending because it does not tolerate the control-plane taint, or someone added a toleration for every taint to force it.

**Change.** Do not tolerate every taint. Either leave the pod on workers, or tolerate only the dedicated-pool taint this workload is supposed to land on. A global toleration puts this service on the control plane.

**Guard.** Charts for this namespace do not contain a blanket toleration.

**Do not.** Add operator: Exists to the Deployment and call the page closed.

## 494

**Question.** The auth gateway in namespace batch: pods stay Pending with a control-plane taint. Someone added a toleration for every taint to 'make it schedule'. Which toleration is legitimate here, and what lands on the control plane if you tolerate all taints?

**Cause.** The auth gateway in `batch` is Pending because it does not tolerate the control-plane taint, or someone added a toleration for every taint to force it.

**Change.** Do not tolerate every taint. Either leave the pod on workers, or tolerate only the dedicated-pool taint this workload is supposed to land on. A global toleration puts this service on the control plane.

**Guard.** Charts for this namespace do not contain a blanket toleration.

**Do not.** Add operator: Exists to the Deployment and call the page closed.

## 495

**Question.** The auth gateway in namespace identity: pods stay Pending with a control-plane taint. Someone added a toleration for every taint to 'make it schedule'. Which toleration is legitimate here, and what lands on the control plane if you tolerate all taints?

**Cause.** The auth gateway in `identity` is Pending because it does not tolerate the control-plane taint, or someone added a toleration for every taint to force it.

**Change.** Do not tolerate every taint. Either leave the pod on workers, or tolerate only the dedicated-pool taint this workload is supposed to land on. A global toleration puts this service on the control plane.

**Guard.** Charts for this namespace do not contain a blanket toleration.

**Do not.** Add operator: Exists to the Deployment and call the page closed.

## 496

**Question.** The image resizer in namespace prod: pods stay Pending with a control-plane taint. Someone added a toleration for every taint to 'make it schedule'. Which toleration is legitimate here, and what lands on the control plane if you tolerate all taints?

**Cause.** The image resizer in `prod` is Pending because it does not tolerate the control-plane taint, or someone added a toleration for every taint to force it.

**Change.** Do not tolerate every taint. Either leave the pod on workers, or tolerate only the dedicated-pool taint this workload is supposed to land on. A global toleration puts this service on the control plane.

**Guard.** Charts for this namespace do not contain a blanket toleration.

**Do not.** Add operator: Exists to the Deployment and call the page closed.

## 497

**Question.** The image resizer in namespace payments: pods stay Pending with a control-plane taint. Someone added a toleration for every taint to 'make it schedule'. Which toleration is legitimate here, and what lands on the control plane if you tolerate all taints?

**Cause.** The image resizer in `payments` is Pending because it does not tolerate the control-plane taint, or someone added a toleration for every taint to force it.

**Change.** Do not tolerate every taint. Either leave the pod on workers, or tolerate only the dedicated-pool taint this workload is supposed to land on. A global toleration puts this service on the control plane.

**Guard.** Charts for this namespace do not contain a blanket toleration.

**Do not.** Add operator: Exists to the Deployment and call the page closed.

## 498

**Question.** The image resizer in namespace edge: pods stay Pending with a control-plane taint. Someone added a toleration for every taint to 'make it schedule'. Which toleration is legitimate here, and what lands on the control plane if you tolerate all taints?

**Cause.** The image resizer in `edge` is Pending because it does not tolerate the control-plane taint, or someone added a toleration for every taint to force it.

**Change.** Do not tolerate every taint. Either leave the pod on workers, or tolerate only the dedicated-pool taint this workload is supposed to land on. A global toleration puts this service on the control plane.

**Guard.** Charts for this namespace do not contain a blanket toleration.

**Do not.** Add operator: Exists to the Deployment and call the page closed.

## 499

**Question.** The image resizer in namespace batch: pods stay Pending with a control-plane taint. Someone added a toleration for every taint to 'make it schedule'. Which toleration is legitimate here, and what lands on the control plane if you tolerate all taints?

**Cause.** The image resizer in `batch` is Pending because it does not tolerate the control-plane taint, or someone added a toleration for every taint to force it.

**Change.** Do not tolerate every taint. Either leave the pod on workers, or tolerate only the dedicated-pool taint this workload is supposed to land on. A global toleration puts this service on the control plane.

**Guard.** Charts for this namespace do not contain a blanket toleration.

**Do not.** Add operator: Exists to the Deployment and call the page closed.

## 500

**Question.** The image resizer in namespace identity: pods stay Pending with a control-plane taint. Someone added a toleration for every taint to 'make it schedule'. Which toleration is legitimate here, and what lands on the control plane if you tolerate all taints?

**Cause.** The image resizer in `identity` is Pending because it does not tolerate the control-plane taint, or someone added a toleration for every taint to force it.

**Change.** Do not tolerate every taint. Either leave the pod on workers, or tolerate only the dedicated-pool taint this workload is supposed to land on. A global toleration puts this service on the control plane.

**Guard.** Charts for this namespace do not contain a blanket toleration.

**Do not.** Add operator: Exists to the Deployment and call the page closed.

## 501

**Question.** The billing consumer in namespace prod: pods stay Pending with a control-plane taint. Someone added a toleration for every taint to 'make it schedule'. Which toleration is legitimate here, and what lands on the control plane if you tolerate all taints?

**Cause.** The billing consumer in `prod` is Pending because it does not tolerate the control-plane taint, or someone added a toleration for every taint to force it.

**Change.** Do not tolerate every taint. Either leave the pod on workers, or tolerate only the dedicated-pool taint this workload is supposed to land on. A global toleration puts this service on the control plane.

**Guard.** Charts for this namespace do not contain a blanket toleration.

**Do not.** Add operator: Exists to the Deployment and call the page closed.

## 502

**Question.** The billing consumer in namespace payments: pods stay Pending with a control-plane taint. Someone added a toleration for every taint to 'make it schedule'. Which toleration is legitimate here, and what lands on the control plane if you tolerate all taints?

**Cause.** The billing consumer in `payments` is Pending because it does not tolerate the control-plane taint, or someone added a toleration for every taint to force it.

**Change.** Do not tolerate every taint. Either leave the pod on workers, or tolerate only the dedicated-pool taint this workload is supposed to land on. A global toleration puts this service on the control plane.

**Guard.** Charts for this namespace do not contain a blanket toleration.

**Do not.** Add operator: Exists to the Deployment and call the page closed.

## 503

**Question.** The billing consumer in namespace edge: pods stay Pending with a control-plane taint. Someone added a toleration for every taint to 'make it schedule'. Which toleration is legitimate here, and what lands on the control plane if you tolerate all taints?

**Cause.** The billing consumer in `edge` is Pending because it does not tolerate the control-plane taint, or someone added a toleration for every taint to force it.

**Change.** Do not tolerate every taint. Either leave the pod on workers, or tolerate only the dedicated-pool taint this workload is supposed to land on. A global toleration puts this service on the control plane.

**Guard.** Charts for this namespace do not contain a blanket toleration.

**Do not.** Add operator: Exists to the Deployment and call the page closed.

## 504

**Question.** The billing consumer in namespace batch: pods stay Pending with a control-plane taint. Someone added a toleration for every taint to 'make it schedule'. Which toleration is legitimate here, and what lands on the control plane if you tolerate all taints?

**Cause.** The billing consumer in `batch` is Pending because it does not tolerate the control-plane taint, or someone added a toleration for every taint to force it.

**Change.** Do not tolerate every taint. Either leave the pod on workers, or tolerate only the dedicated-pool taint this workload is supposed to land on. A global toleration puts this service on the control plane.

**Guard.** Charts for this namespace do not contain a blanket toleration.

**Do not.** Add operator: Exists to the Deployment and call the page closed.

## 505

**Question.** The billing consumer in namespace identity: pods stay Pending with a control-plane taint. Someone added a toleration for every taint to 'make it schedule'. Which toleration is legitimate here, and what lands on the control plane if you tolerate all taints?

**Cause.** The billing consumer in `identity` is Pending because it does not tolerate the control-plane taint, or someone added a toleration for every taint to force it.

**Change.** Do not tolerate every taint. Either leave the pod on workers, or tolerate only the dedicated-pool taint this workload is supposed to land on. A global toleration puts this service on the control plane.

**Guard.** Charts for this namespace do not contain a blanket toleration.

**Do not.** Add operator: Exists to the Deployment and call the page closed.

## 506

**Question.** The notification sender in namespace prod: pods stay Pending with a control-plane taint. Someone added a toleration for every taint to 'make it schedule'. Which toleration is legitimate here, and what lands on the control plane if you tolerate all taints?

**Cause.** The notification sender in `prod` is Pending because it does not tolerate the control-plane taint, or someone added a toleration for every taint to force it.

**Change.** Do not tolerate every taint. Either leave the pod on workers, or tolerate only the dedicated-pool taint this workload is supposed to land on. A global toleration puts this service on the control plane.

**Guard.** Charts for this namespace do not contain a blanket toleration.

**Do not.** Add operator: Exists to the Deployment and call the page closed.

## 507

**Question.** The notification sender in namespace payments: pods stay Pending with a control-plane taint. Someone added a toleration for every taint to 'make it schedule'. Which toleration is legitimate here, and what lands on the control plane if you tolerate all taints?

**Cause.** The notification sender in `payments` is Pending because it does not tolerate the control-plane taint, or someone added a toleration for every taint to force it.

**Change.** Do not tolerate every taint. Either leave the pod on workers, or tolerate only the dedicated-pool taint this workload is supposed to land on. A global toleration puts this service on the control plane.

**Guard.** Charts for this namespace do not contain a blanket toleration.

**Do not.** Add operator: Exists to the Deployment and call the page closed.

## 508

**Question.** The notification sender in namespace edge: pods stay Pending with a control-plane taint. Someone added a toleration for every taint to 'make it schedule'. Which toleration is legitimate here, and what lands on the control plane if you tolerate all taints?

**Cause.** The notification sender in `edge` is Pending because it does not tolerate the control-plane taint, or someone added a toleration for every taint to force it.

**Change.** Do not tolerate every taint. Either leave the pod on workers, or tolerate only the dedicated-pool taint this workload is supposed to land on. A global toleration puts this service on the control plane.

**Guard.** Charts for this namespace do not contain a blanket toleration.

**Do not.** Add operator: Exists to the Deployment and call the page closed.

## 509

**Question.** The notification sender in namespace batch: pods stay Pending with a control-plane taint. Someone added a toleration for every taint to 'make it schedule'. Which toleration is legitimate here, and what lands on the control plane if you tolerate all taints?

**Cause.** The notification sender in `batch` is Pending because it does not tolerate the control-plane taint, or someone added a toleration for every taint to force it.

**Change.** Do not tolerate every taint. Either leave the pod on workers, or tolerate only the dedicated-pool taint this workload is supposed to land on. A global toleration puts this service on the control plane.

**Guard.** Charts for this namespace do not contain a blanket toleration.

**Do not.** Add operator: Exists to the Deployment and call the page closed.

## 510

**Question.** The notification sender in namespace identity: pods stay Pending with a control-plane taint. Someone added a toleration for every taint to 'make it schedule'. Which toleration is legitimate here, and what lands on the control plane if you tolerate all taints?

**Cause.** The notification sender in `identity` is Pending because it does not tolerate the control-plane taint, or someone added a toleration for every taint to force it.

**Change.** Do not tolerate every taint. Either leave the pod on workers, or tolerate only the dedicated-pool taint this workload is supposed to land on. A global toleration puts this service on the control plane.

**Guard.** Charts for this namespace do not contain a blanket toleration.

**Do not.** Add operator: Exists to the Deployment and call the page closed.

## 511

**Question.** The graphql gateway in namespace prod: pods stay Pending with a control-plane taint. Someone added a toleration for every taint to 'make it schedule'. Which toleration is legitimate here, and what lands on the control plane if you tolerate all taints?

**Cause.** The graphql gateway in `prod` is Pending because it does not tolerate the control-plane taint, or someone added a toleration for every taint to force it.

**Change.** Do not tolerate every taint. Either leave the pod on workers, or tolerate only the dedicated-pool taint this workload is supposed to land on. A global toleration puts this service on the control plane.

**Guard.** Charts for this namespace do not contain a blanket toleration.

**Do not.** Add operator: Exists to the Deployment and call the page closed.

## 512

**Question.** The graphql gateway in namespace payments: pods stay Pending with a control-plane taint. Someone added a toleration for every taint to 'make it schedule'. Which toleration is legitimate here, and what lands on the control plane if you tolerate all taints?

**Cause.** The graphql gateway in `payments` is Pending because it does not tolerate the control-plane taint, or someone added a toleration for every taint to force it.

**Change.** Do not tolerate every taint. Either leave the pod on workers, or tolerate only the dedicated-pool taint this workload is supposed to land on. A global toleration puts this service on the control plane.

**Guard.** Charts for this namespace do not contain a blanket toleration.

**Do not.** Add operator: Exists to the Deployment and call the page closed.

## 513

**Question.** The graphql gateway in namespace edge: pods stay Pending with a control-plane taint. Someone added a toleration for every taint to 'make it schedule'. Which toleration is legitimate here, and what lands on the control plane if you tolerate all taints?

**Cause.** The graphql gateway in `edge` is Pending because it does not tolerate the control-plane taint, or someone added a toleration for every taint to force it.

**Change.** Do not tolerate every taint. Either leave the pod on workers, or tolerate only the dedicated-pool taint this workload is supposed to land on. A global toleration puts this service on the control plane.

**Guard.** Charts for this namespace do not contain a blanket toleration.

**Do not.** Add operator: Exists to the Deployment and call the page closed.

## 514

**Question.** The graphql gateway in namespace batch: pods stay Pending with a control-plane taint. Someone added a toleration for every taint to 'make it schedule'. Which toleration is legitimate here, and what lands on the control plane if you tolerate all taints?

**Cause.** The graphql gateway in `batch` is Pending because it does not tolerate the control-plane taint, or someone added a toleration for every taint to force it.

**Change.** Do not tolerate every taint. Either leave the pod on workers, or tolerate only the dedicated-pool taint this workload is supposed to land on. A global toleration puts this service on the control plane.

**Guard.** Charts for this namespace do not contain a blanket toleration.

**Do not.** Add operator: Exists to the Deployment and call the page closed.

## 515

**Question.** The graphql gateway in namespace identity: pods stay Pending with a control-plane taint. Someone added a toleration for every taint to 'make it schedule'. Which toleration is legitimate here, and what lands on the control plane if you tolerate all taints?

**Cause.** The graphql gateway in `identity` is Pending because it does not tolerate the control-plane taint, or someone added a toleration for every taint to force it.

**Change.** Do not tolerate every taint. Either leave the pod on workers, or tolerate only the dedicated-pool taint this workload is supposed to land on. A global toleration puts this service on the control plane.

**Guard.** Charts for this namespace do not contain a blanket toleration.

**Do not.** Add operator: Exists to the Deployment and call the page closed.

## 516

**Question.** The feature-flag service in namespace prod: pods stay Pending with a control-plane taint. Someone added a toleration for every taint to 'make it schedule'. Which toleration is legitimate here, and what lands on the control plane if you tolerate all taints?

**Cause.** The feature-flag service in `prod` is Pending because it does not tolerate the control-plane taint, or someone added a toleration for every taint to force it.

**Change.** Do not tolerate every taint. Either leave the pod on workers, or tolerate only the dedicated-pool taint this workload is supposed to land on. A global toleration puts this service on the control plane.

**Guard.** Charts for this namespace do not contain a blanket toleration.

**Do not.** Add operator: Exists to the Deployment and call the page closed.

## 517

**Question.** The feature-flag service in namespace payments: pods stay Pending with a control-plane taint. Someone added a toleration for every taint to 'make it schedule'. Which toleration is legitimate here, and what lands on the control plane if you tolerate all taints?

**Cause.** The feature-flag service in `payments` is Pending because it does not tolerate the control-plane taint, or someone added a toleration for every taint to force it.

**Change.** Do not tolerate every taint. Either leave the pod on workers, or tolerate only the dedicated-pool taint this workload is supposed to land on. A global toleration puts this service on the control plane.

**Guard.** Charts for this namespace do not contain a blanket toleration.

**Do not.** Add operator: Exists to the Deployment and call the page closed.

## 518

**Question.** The feature-flag service in namespace edge: pods stay Pending with a control-plane taint. Someone added a toleration for every taint to 'make it schedule'. Which toleration is legitimate here, and what lands on the control plane if you tolerate all taints?

**Cause.** The feature-flag service in `edge` is Pending because it does not tolerate the control-plane taint, or someone added a toleration for every taint to force it.

**Change.** Do not tolerate every taint. Either leave the pod on workers, or tolerate only the dedicated-pool taint this workload is supposed to land on. A global toleration puts this service on the control plane.

**Guard.** Charts for this namespace do not contain a blanket toleration.

**Do not.** Add operator: Exists to the Deployment and call the page closed.

## 519

**Question.** The feature-flag service in namespace batch: pods stay Pending with a control-plane taint. Someone added a toleration for every taint to 'make it schedule'. Which toleration is legitimate here, and what lands on the control plane if you tolerate all taints?

**Cause.** The feature-flag service in `batch` is Pending because it does not tolerate the control-plane taint, or someone added a toleration for every taint to force it.

**Change.** Do not tolerate every taint. Either leave the pod on workers, or tolerate only the dedicated-pool taint this workload is supposed to land on. A global toleration puts this service on the control plane.

**Guard.** Charts for this namespace do not contain a blanket toleration.

**Do not.** Add operator: Exists to the Deployment and call the page closed.

## 520

**Question.** The feature-flag service in namespace identity: pods stay Pending with a control-plane taint. Someone added a toleration for every taint to 'make it schedule'. Which toleration is legitimate here, and what lands on the control plane if you tolerate all taints?

**Cause.** The feature-flag service in `identity` is Pending because it does not tolerate the control-plane taint, or someone added a toleration for every taint to force it.

**Change.** Do not tolerate every taint. Either leave the pod on workers, or tolerate only the dedicated-pool taint this workload is supposed to land on. A global toleration puts this service on the control plane.

**Guard.** Charts for this namespace do not contain a blanket toleration.

**Do not.** Add operator: Exists to the Deployment and call the page closed.

## 521

**Question.** The audit logger in namespace prod: pods stay Pending with a control-plane taint. Someone added a toleration for every taint to 'make it schedule'. Which toleration is legitimate here, and what lands on the control plane if you tolerate all taints?

**Cause.** The audit logger in `prod` is Pending because it does not tolerate the control-plane taint, or someone added a toleration for every taint to force it.

**Change.** Do not tolerate every taint. Either leave the pod on workers, or tolerate only the dedicated-pool taint this workload is supposed to land on. A global toleration puts this service on the control plane.

**Guard.** Charts for this namespace do not contain a blanket toleration.

**Do not.** Add operator: Exists to the Deployment and call the page closed.

## 522

**Question.** The audit logger in namespace payments: pods stay Pending with a control-plane taint. Someone added a toleration for every taint to 'make it schedule'. Which toleration is legitimate here, and what lands on the control plane if you tolerate all taints?

**Cause.** The audit logger in `payments` is Pending because it does not tolerate the control-plane taint, or someone added a toleration for every taint to force it.

**Change.** Do not tolerate every taint. Either leave the pod on workers, or tolerate only the dedicated-pool taint this workload is supposed to land on. A global toleration puts this service on the control plane.

**Guard.** Charts for this namespace do not contain a blanket toleration.

**Do not.** Add operator: Exists to the Deployment and call the page closed.

## 523

**Question.** The audit logger in namespace edge: pods stay Pending with a control-plane taint. Someone added a toleration for every taint to 'make it schedule'. Which toleration is legitimate here, and what lands on the control plane if you tolerate all taints?

**Cause.** The audit logger in `edge` is Pending because it does not tolerate the control-plane taint, or someone added a toleration for every taint to force it.

**Change.** Do not tolerate every taint. Either leave the pod on workers, or tolerate only the dedicated-pool taint this workload is supposed to land on. A global toleration puts this service on the control plane.

**Guard.** Charts for this namespace do not contain a blanket toleration.

**Do not.** Add operator: Exists to the Deployment and call the page closed.

## 524

**Question.** The audit logger in namespace batch: pods stay Pending with a control-plane taint. Someone added a toleration for every taint to 'make it schedule'. Which toleration is legitimate here, and what lands on the control plane if you tolerate all taints?

**Cause.** The audit logger in `batch` is Pending because it does not tolerate the control-plane taint, or someone added a toleration for every taint to force it.

**Change.** Do not tolerate every taint. Either leave the pod on workers, or tolerate only the dedicated-pool taint this workload is supposed to land on. A global toleration puts this service on the control plane.

**Guard.** Charts for this namespace do not contain a blanket toleration.

**Do not.** Add operator: Exists to the Deployment and call the page closed.

## 525

**Question.** The audit logger in namespace identity: pods stay Pending with a control-plane taint. Someone added a toleration for every taint to 'make it schedule'. Which toleration is legitimate here, and what lands on the control plane if you tolerate all taints?

**Cause.** The audit logger in `identity` is Pending because it does not tolerate the control-plane taint, or someone added a toleration for every taint to force it.

**Change.** Do not tolerate every taint. Either leave the pod on workers, or tolerate only the dedicated-pool taint this workload is supposed to land on. A global toleration puts this service on the control plane.

**Guard.** Charts for this namespace do not contain a blanket toleration.

**Do not.** Add operator: Exists to the Deployment and call the page closed.

## 526

**Question.** The pdf renderer in namespace prod: pods stay Pending with a control-plane taint. Someone added a toleration for every taint to 'make it schedule'. Which toleration is legitimate here, and what lands on the control plane if you tolerate all taints?

**Cause.** The pdf renderer in `prod` is Pending because it does not tolerate the control-plane taint, or someone added a toleration for every taint to force it.

**Change.** Do not tolerate every taint. Either leave the pod on workers, or tolerate only the dedicated-pool taint this workload is supposed to land on. A global toleration puts this service on the control plane.

**Guard.** Charts for this namespace do not contain a blanket toleration.

**Do not.** Add operator: Exists to the Deployment and call the page closed.

## 527

**Question.** The pdf renderer in namespace payments: pods stay Pending with a control-plane taint. Someone added a toleration for every taint to 'make it schedule'. Which toleration is legitimate here, and what lands on the control plane if you tolerate all taints?

**Cause.** The pdf renderer in `payments` is Pending because it does not tolerate the control-plane taint, or someone added a toleration for every taint to force it.

**Change.** Do not tolerate every taint. Either leave the pod on workers, or tolerate only the dedicated-pool taint this workload is supposed to land on. A global toleration puts this service on the control plane.

**Guard.** Charts for this namespace do not contain a blanket toleration.

**Do not.** Add operator: Exists to the Deployment and call the page closed.

## 528

**Question.** The pdf renderer in namespace edge: pods stay Pending with a control-plane taint. Someone added a toleration for every taint to 'make it schedule'. Which toleration is legitimate here, and what lands on the control plane if you tolerate all taints?

**Cause.** The pdf renderer in `edge` is Pending because it does not tolerate the control-plane taint, or someone added a toleration for every taint to force it.

**Change.** Do not tolerate every taint. Either leave the pod on workers, or tolerate only the dedicated-pool taint this workload is supposed to land on. A global toleration puts this service on the control plane.

**Guard.** Charts for this namespace do not contain a blanket toleration.

**Do not.** Add operator: Exists to the Deployment and call the page closed.

## 529

**Question.** The pdf renderer in namespace batch: pods stay Pending with a control-plane taint. Someone added a toleration for every taint to 'make it schedule'. Which toleration is legitimate here, and what lands on the control plane if you tolerate all taints?

**Cause.** The pdf renderer in `batch` is Pending because it does not tolerate the control-plane taint, or someone added a toleration for every taint to force it.

**Change.** Do not tolerate every taint. Either leave the pod on workers, or tolerate only the dedicated-pool taint this workload is supposed to land on. A global toleration puts this service on the control plane.

**Guard.** Charts for this namespace do not contain a blanket toleration.

**Do not.** Add operator: Exists to the Deployment and call the page closed.

## 530

**Question.** The pdf renderer in namespace identity: pods stay Pending with a control-plane taint. Someone added a toleration for every taint to 'make it schedule'. Which toleration is legitimate here, and what lands on the control plane if you tolerate all taints?

**Cause.** The pdf renderer in `identity` is Pending because it does not tolerate the control-plane taint, or someone added a toleration for every taint to force it.

**Change.** Do not tolerate every taint. Either leave the pod on workers, or tolerate only the dedicated-pool taint this workload is supposed to land on. A global toleration puts this service on the control plane.

**Guard.** Charts for this namespace do not contain a blanket toleration.

**Do not.** Add operator: Exists to the Deployment and call the page closed.

## 531

**Question.** The catalog API in namespace prod: pods stay Pending with a control-plane taint. Someone added a toleration for every taint to 'make it schedule'. Which toleration is legitimate here, and what lands on the control plane if you tolerate all taints?

**Cause.** The catalog API in `prod` is Pending because it does not tolerate the control-plane taint, or someone added a toleration for every taint to force it.

**Change.** Do not tolerate every taint. Either leave the pod on workers, or tolerate only the dedicated-pool taint this workload is supposed to land on. A global toleration puts this service on the control plane.

**Guard.** Charts for this namespace do not contain a blanket toleration.

**Do not.** Add operator: Exists to the Deployment and call the page closed.

## 532

**Question.** The catalog API in namespace payments: pods stay Pending with a control-plane taint. Someone added a toleration for every taint to 'make it schedule'. Which toleration is legitimate here, and what lands on the control plane if you tolerate all taints?

**Cause.** The catalog API in `payments` is Pending because it does not tolerate the control-plane taint, or someone added a toleration for every taint to force it.

**Change.** Do not tolerate every taint. Either leave the pod on workers, or tolerate only the dedicated-pool taint this workload is supposed to land on. A global toleration puts this service on the control plane.

**Guard.** Charts for this namespace do not contain a blanket toleration.

**Do not.** Add operator: Exists to the Deployment and call the page closed.

## 533

**Question.** The catalog API in namespace edge: pods stay Pending with a control-plane taint. Someone added a toleration for every taint to 'make it schedule'. Which toleration is legitimate here, and what lands on the control plane if you tolerate all taints?

**Cause.** The catalog API in `edge` is Pending because it does not tolerate the control-plane taint, or someone added a toleration for every taint to force it.

**Change.** Do not tolerate every taint. Either leave the pod on workers, or tolerate only the dedicated-pool taint this workload is supposed to land on. A global toleration puts this service on the control plane.

**Guard.** Charts for this namespace do not contain a blanket toleration.

**Do not.** Add operator: Exists to the Deployment and call the page closed.

## 534

**Question.** The catalog API in namespace batch: pods stay Pending with a control-plane taint. Someone added a toleration for every taint to 'make it schedule'. Which toleration is legitimate here, and what lands on the control plane if you tolerate all taints?

**Cause.** The catalog API in `batch` is Pending because it does not tolerate the control-plane taint, or someone added a toleration for every taint to force it.

**Change.** Do not tolerate every taint. Either leave the pod on workers, or tolerate only the dedicated-pool taint this workload is supposed to land on. A global toleration puts this service on the control plane.

**Guard.** Charts for this namespace do not contain a blanket toleration.

**Do not.** Add operator: Exists to the Deployment and call the page closed.

## 535

**Question.** The catalog API in namespace identity: pods stay Pending with a control-plane taint. Someone added a toleration for every taint to 'make it schedule'. Which toleration is legitimate here, and what lands on the control plane if you tolerate all taints?

**Cause.** The catalog API in `identity` is Pending because it does not tolerate the control-plane taint, or someone added a toleration for every taint to force it.

**Change.** Do not tolerate every taint. Either leave the pod on workers, or tolerate only the dedicated-pool taint this workload is supposed to land on. A global toleration puts this service on the control plane.

**Guard.** Charts for this namespace do not contain a blanket toleration.

**Do not.** Add operator: Exists to the Deployment and call the page closed.

## 536

**Question.** The checkout API in namespace prod: only one of three zones receives pods. topologySpreadConstraints maxSkew is 1 and one zone is cordoned. Why do the remaining pods Pending instead of packing into the live zones, and which constraint do you relax for a zone failure?

**Cause.** The checkout API in `prod` has topologySpreadConstraints maxSkew 1, and one zone is cordoned. The scheduler will not pack the remaining pods into the live zones, so they stay Pending.

**Change.** Relax maxSkew or set whenUnsatisfiable: ScheduleAnyway for a zone failure. The spread rule is doing what it says. Adding replicas does not create a third zone.

**Guard.** Zone-loss behavior of the spread constraint is written down for this service.

**Do not.** Cordon another zone, or delete pods until the skew math changes.

## 537

**Question.** The checkout API in namespace payments: only one of three zones receives pods. topologySpreadConstraints maxSkew is 1 and one zone is cordoned. Why do the remaining pods Pending instead of packing into the live zones, and which constraint do you relax for a zone failure?

**Cause.** The checkout API in `payments` has topologySpreadConstraints maxSkew 1, and one zone is cordoned. The scheduler will not pack the remaining pods into the live zones, so they stay Pending.

**Change.** Relax maxSkew or set whenUnsatisfiable: ScheduleAnyway for a zone failure. The spread rule is doing what it says. Adding replicas does not create a third zone.

**Guard.** Zone-loss behavior of the spread constraint is written down for this service.

**Do not.** Cordon another zone, or delete pods until the skew math changes.

## 538

**Question.** The checkout API in namespace edge: only one of three zones receives pods. topologySpreadConstraints maxSkew is 1 and one zone is cordoned. Why do the remaining pods Pending instead of packing into the live zones, and which constraint do you relax for a zone failure?

**Cause.** The checkout API in `edge` has topologySpreadConstraints maxSkew 1, and one zone is cordoned. The scheduler will not pack the remaining pods into the live zones, so they stay Pending.

**Change.** Relax maxSkew or set whenUnsatisfiable: ScheduleAnyway for a zone failure. The spread rule is doing what it says. Adding replicas does not create a third zone.

**Guard.** Zone-loss behavior of the spread constraint is written down for this service.

**Do not.** Cordon another zone, or delete pods until the skew math changes.

## 539

**Question.** The checkout API in namespace batch: only one of three zones receives pods. topologySpreadConstraints maxSkew is 1 and one zone is cordoned. Why do the remaining pods Pending instead of packing into the live zones, and which constraint do you relax for a zone failure?

**Cause.** The checkout API in `batch` has topologySpreadConstraints maxSkew 1, and one zone is cordoned. The scheduler will not pack the remaining pods into the live zones, so they stay Pending.

**Change.** Relax maxSkew or set whenUnsatisfiable: ScheduleAnyway for a zone failure. The spread rule is doing what it says. Adding replicas does not create a third zone.

**Guard.** Zone-loss behavior of the spread constraint is written down for this service.

**Do not.** Cordon another zone, or delete pods until the skew math changes.

## 540

**Question.** The checkout API in namespace identity: only one of three zones receives pods. topologySpreadConstraints maxSkew is 1 and one zone is cordoned. Why do the remaining pods Pending instead of packing into the live zones, and which constraint do you relax for a zone failure?

**Cause.** The checkout API in `identity` has topologySpreadConstraints maxSkew 1, and one zone is cordoned. The scheduler will not pack the remaining pods into the live zones, so they stay Pending.

**Change.** Relax maxSkew or set whenUnsatisfiable: ScheduleAnyway for a zone failure. The spread rule is doing what it says. Adding replicas does not create a third zone.

**Guard.** Zone-loss behavior of the spread constraint is written down for this service.

**Do not.** Cordon another zone, or delete pods until the skew math changes.

## 541

**Question.** The invoice worker in namespace prod: only one of three zones receives pods. topologySpreadConstraints maxSkew is 1 and one zone is cordoned. Why do the remaining pods Pending instead of packing into the live zones, and which constraint do you relax for a zone failure?

**Cause.** The invoice worker in `prod` has topologySpreadConstraints maxSkew 1, and one zone is cordoned. The scheduler will not pack the remaining pods into the live zones, so they stay Pending.

**Change.** Relax maxSkew or set whenUnsatisfiable: ScheduleAnyway for a zone failure. The spread rule is doing what it says. Adding replicas does not create a third zone.

**Guard.** Zone-loss behavior of the spread constraint is written down for this service.

**Do not.** Cordon another zone, or delete pods until the skew math changes.

## 542

**Question.** The invoice worker in namespace payments: only one of three zones receives pods. topologySpreadConstraints maxSkew is 1 and one zone is cordoned. Why do the remaining pods Pending instead of packing into the live zones, and which constraint do you relax for a zone failure?

**Cause.** The invoice worker in `payments` has topologySpreadConstraints maxSkew 1, and one zone is cordoned. The scheduler will not pack the remaining pods into the live zones, so they stay Pending.

**Change.** Relax maxSkew or set whenUnsatisfiable: ScheduleAnyway for a zone failure. The spread rule is doing what it says. Adding replicas does not create a third zone.

**Guard.** Zone-loss behavior of the spread constraint is written down for this service.

**Do not.** Cordon another zone, or delete pods until the skew math changes.

## 543

**Question.** The invoice worker in namespace edge: only one of three zones receives pods. topologySpreadConstraints maxSkew is 1 and one zone is cordoned. Why do the remaining pods Pending instead of packing into the live zones, and which constraint do you relax for a zone failure?

**Cause.** The invoice worker in `edge` has topologySpreadConstraints maxSkew 1, and one zone is cordoned. The scheduler will not pack the remaining pods into the live zones, so they stay Pending.

**Change.** Relax maxSkew or set whenUnsatisfiable: ScheduleAnyway for a zone failure. The spread rule is doing what it says. Adding replicas does not create a third zone.

**Guard.** Zone-loss behavior of the spread constraint is written down for this service.

**Do not.** Cordon another zone, or delete pods until the skew math changes.

## 544

**Question.** The invoice worker in namespace batch: only one of three zones receives pods. topologySpreadConstraints maxSkew is 1 and one zone is cordoned. Why do the remaining pods Pending instead of packing into the live zones, and which constraint do you relax for a zone failure?

**Cause.** The invoice worker in `batch` has topologySpreadConstraints maxSkew 1, and one zone is cordoned. The scheduler will not pack the remaining pods into the live zones, so they stay Pending.

**Change.** Relax maxSkew or set whenUnsatisfiable: ScheduleAnyway for a zone failure. The spread rule is doing what it says. Adding replicas does not create a third zone.

**Guard.** Zone-loss behavior of the spread constraint is written down for this service.

**Do not.** Cordon another zone, or delete pods until the skew math changes.

## 545

**Question.** The invoice worker in namespace identity: only one of three zones receives pods. topologySpreadConstraints maxSkew is 1 and one zone is cordoned. Why do the remaining pods Pending instead of packing into the live zones, and which constraint do you relax for a zone failure?

**Cause.** The invoice worker in `identity` has topologySpreadConstraints maxSkew 1, and one zone is cordoned. The scheduler will not pack the remaining pods into the live zones, so they stay Pending.

**Change.** Relax maxSkew or set whenUnsatisfiable: ScheduleAnyway for a zone failure. The spread rule is doing what it says. Adding replicas does not create a third zone.

**Guard.** Zone-loss behavior of the spread constraint is written down for this service.

**Do not.** Cordon another zone, or delete pods until the skew math changes.

## 546

**Question.** The session service in namespace prod: only one of three zones receives pods. topologySpreadConstraints maxSkew is 1 and one zone is cordoned. Why do the remaining pods Pending instead of packing into the live zones, and which constraint do you relax for a zone failure?

**Cause.** The session service in `prod` has topologySpreadConstraints maxSkew 1, and one zone is cordoned. The scheduler will not pack the remaining pods into the live zones, so they stay Pending.

**Change.** Relax maxSkew or set whenUnsatisfiable: ScheduleAnyway for a zone failure. The spread rule is doing what it says. Adding replicas does not create a third zone.

**Guard.** Zone-loss behavior of the spread constraint is written down for this service.

**Do not.** Cordon another zone, or delete pods until the skew math changes.

## 547

**Question.** The session service in namespace payments: only one of three zones receives pods. topologySpreadConstraints maxSkew is 1 and one zone is cordoned. Why do the remaining pods Pending instead of packing into the live zones, and which constraint do you relax for a zone failure?

**Cause.** The session service in `payments` has topologySpreadConstraints maxSkew 1, and one zone is cordoned. The scheduler will not pack the remaining pods into the live zones, so they stay Pending.

**Change.** Relax maxSkew or set whenUnsatisfiable: ScheduleAnyway for a zone failure. The spread rule is doing what it says. Adding replicas does not create a third zone.

**Guard.** Zone-loss behavior of the spread constraint is written down for this service.

**Do not.** Cordon another zone, or delete pods until the skew math changes.

## 548

**Question.** The session service in namespace edge: only one of three zones receives pods. topologySpreadConstraints maxSkew is 1 and one zone is cordoned. Why do the remaining pods Pending instead of packing into the live zones, and which constraint do you relax for a zone failure?

**Cause.** The session service in `edge` has topologySpreadConstraints maxSkew 1, and one zone is cordoned. The scheduler will not pack the remaining pods into the live zones, so they stay Pending.

**Change.** Relax maxSkew or set whenUnsatisfiable: ScheduleAnyway for a zone failure. The spread rule is doing what it says. Adding replicas does not create a third zone.

**Guard.** Zone-loss behavior of the spread constraint is written down for this service.

**Do not.** Cordon another zone, or delete pods until the skew math changes.

## 549

**Question.** The session service in namespace batch: only one of three zones receives pods. topologySpreadConstraints maxSkew is 1 and one zone is cordoned. Why do the remaining pods Pending instead of packing into the live zones, and which constraint do you relax for a zone failure?

**Cause.** The session service in `batch` has topologySpreadConstraints maxSkew 1, and one zone is cordoned. The scheduler will not pack the remaining pods into the live zones, so they stay Pending.

**Change.** Relax maxSkew or set whenUnsatisfiable: ScheduleAnyway for a zone failure. The spread rule is doing what it says. Adding replicas does not create a third zone.

**Guard.** Zone-loss behavior of the spread constraint is written down for this service.

**Do not.** Cordon another zone, or delete pods until the skew math changes.

## 550

**Question.** The session service in namespace identity: only one of three zones receives pods. topologySpreadConstraints maxSkew is 1 and one zone is cordoned. Why do the remaining pods Pending instead of packing into the live zones, and which constraint do you relax for a zone failure?

**Cause.** The session service in `identity` has topologySpreadConstraints maxSkew 1, and one zone is cordoned. The scheduler will not pack the remaining pods into the live zones, so they stay Pending.

**Change.** Relax maxSkew or set whenUnsatisfiable: ScheduleAnyway for a zone failure. The spread rule is doing what it says. Adding replicas does not create a third zone.

**Guard.** Zone-loss behavior of the spread constraint is written down for this service.

**Do not.** Cordon another zone, or delete pods until the skew math changes.

## 551

**Question.** The search indexer in namespace prod: only one of three zones receives pods. topologySpreadConstraints maxSkew is 1 and one zone is cordoned. Why do the remaining pods Pending instead of packing into the live zones, and which constraint do you relax for a zone failure?

**Cause.** The search indexer in `prod` has topologySpreadConstraints maxSkew 1, and one zone is cordoned. The scheduler will not pack the remaining pods into the live zones, so they stay Pending.

**Change.** Relax maxSkew or set whenUnsatisfiable: ScheduleAnyway for a zone failure. The spread rule is doing what it says. Adding replicas does not create a third zone.

**Guard.** Zone-loss behavior of the spread constraint is written down for this service.

**Do not.** Cordon another zone, or delete pods until the skew math changes.

## 552

**Question.** The search indexer in namespace payments: only one of three zones receives pods. topologySpreadConstraints maxSkew is 1 and one zone is cordoned. Why do the remaining pods Pending instead of packing into the live zones, and which constraint do you relax for a zone failure?

**Cause.** The search indexer in `payments` has topologySpreadConstraints maxSkew 1, and one zone is cordoned. The scheduler will not pack the remaining pods into the live zones, so they stay Pending.

**Change.** Relax maxSkew or set whenUnsatisfiable: ScheduleAnyway for a zone failure. The spread rule is doing what it says. Adding replicas does not create a third zone.

**Guard.** Zone-loss behavior of the spread constraint is written down for this service.

**Do not.** Cordon another zone, or delete pods until the skew math changes.

## 553

**Question.** The search indexer in namespace edge: only one of three zones receives pods. topologySpreadConstraints maxSkew is 1 and one zone is cordoned. Why do the remaining pods Pending instead of packing into the live zones, and which constraint do you relax for a zone failure?

**Cause.** The search indexer in `edge` has topologySpreadConstraints maxSkew 1, and one zone is cordoned. The scheduler will not pack the remaining pods into the live zones, so they stay Pending.

**Change.** Relax maxSkew or set whenUnsatisfiable: ScheduleAnyway for a zone failure. The spread rule is doing what it says. Adding replicas does not create a third zone.

**Guard.** Zone-loss behavior of the spread constraint is written down for this service.

**Do not.** Cordon another zone, or delete pods until the skew math changes.

## 554

**Question.** The search indexer in namespace batch: only one of three zones receives pods. topologySpreadConstraints maxSkew is 1 and one zone is cordoned. Why do the remaining pods Pending instead of packing into the live zones, and which constraint do you relax for a zone failure?

**Cause.** The search indexer in `batch` has topologySpreadConstraints maxSkew 1, and one zone is cordoned. The scheduler will not pack the remaining pods into the live zones, so they stay Pending.

**Change.** Relax maxSkew or set whenUnsatisfiable: ScheduleAnyway for a zone failure. The spread rule is doing what it says. Adding replicas does not create a third zone.

**Guard.** Zone-loss behavior of the spread constraint is written down for this service.

**Do not.** Cordon another zone, or delete pods until the skew math changes.

## 555

**Question.** The search indexer in namespace identity: only one of three zones receives pods. topologySpreadConstraints maxSkew is 1 and one zone is cordoned. Why do the remaining pods Pending instead of packing into the live zones, and which constraint do you relax for a zone failure?

**Cause.** The search indexer in `identity` has topologySpreadConstraints maxSkew 1, and one zone is cordoned. The scheduler will not pack the remaining pods into the live zones, so they stay Pending.

**Change.** Relax maxSkew or set whenUnsatisfiable: ScheduleAnyway for a zone failure. The spread rule is doing what it says. Adding replicas does not create a third zone.

**Guard.** Zone-loss behavior of the spread constraint is written down for this service.

**Do not.** Cordon another zone, or delete pods until the skew math changes.

## 556

**Question.** The webhook receiver in namespace prod: only one of three zones receives pods. topologySpreadConstraints maxSkew is 1 and one zone is cordoned. Why do the remaining pods Pending instead of packing into the live zones, and which constraint do you relax for a zone failure?

**Cause.** The webhook receiver in `prod` has topologySpreadConstraints maxSkew 1, and one zone is cordoned. The scheduler will not pack the remaining pods into the live zones, so they stay Pending.

**Change.** Relax maxSkew or set whenUnsatisfiable: ScheduleAnyway for a zone failure. The spread rule is doing what it says. Adding replicas does not create a third zone.

**Guard.** Zone-loss behavior of the spread constraint is written down for this service.

**Do not.** Cordon another zone, or delete pods until the skew math changes.

## 557

**Question.** The webhook receiver in namespace payments: only one of three zones receives pods. topologySpreadConstraints maxSkew is 1 and one zone is cordoned. Why do the remaining pods Pending instead of packing into the live zones, and which constraint do you relax for a zone failure?

**Cause.** The webhook receiver in `payments` has topologySpreadConstraints maxSkew 1, and one zone is cordoned. The scheduler will not pack the remaining pods into the live zones, so they stay Pending.

**Change.** Relax maxSkew or set whenUnsatisfiable: ScheduleAnyway for a zone failure. The spread rule is doing what it says. Adding replicas does not create a third zone.

**Guard.** Zone-loss behavior of the spread constraint is written down for this service.

**Do not.** Cordon another zone, or delete pods until the skew math changes.

## 558

**Question.** The webhook receiver in namespace edge: only one of three zones receives pods. topologySpreadConstraints maxSkew is 1 and one zone is cordoned. Why do the remaining pods Pending instead of packing into the live zones, and which constraint do you relax for a zone failure?

**Cause.** The webhook receiver in `edge` has topologySpreadConstraints maxSkew 1, and one zone is cordoned. The scheduler will not pack the remaining pods into the live zones, so they stay Pending.

**Change.** Relax maxSkew or set whenUnsatisfiable: ScheduleAnyway for a zone failure. The spread rule is doing what it says. Adding replicas does not create a third zone.

**Guard.** Zone-loss behavior of the spread constraint is written down for this service.

**Do not.** Cordon another zone, or delete pods until the skew math changes.

## 559

**Question.** The webhook receiver in namespace batch: only one of three zones receives pods. topologySpreadConstraints maxSkew is 1 and one zone is cordoned. Why do the remaining pods Pending instead of packing into the live zones, and which constraint do you relax for a zone failure?

**Cause.** The webhook receiver in `batch` has topologySpreadConstraints maxSkew 1, and one zone is cordoned. The scheduler will not pack the remaining pods into the live zones, so they stay Pending.

**Change.** Relax maxSkew or set whenUnsatisfiable: ScheduleAnyway for a zone failure. The spread rule is doing what it says. Adding replicas does not create a third zone.

**Guard.** Zone-loss behavior of the spread constraint is written down for this service.

**Do not.** Cordon another zone, or delete pods until the skew math changes.

## 560

**Question.** The webhook receiver in namespace identity: only one of three zones receives pods. topologySpreadConstraints maxSkew is 1 and one zone is cordoned. Why do the remaining pods Pending instead of packing into the live zones, and which constraint do you relax for a zone failure?

**Cause.** The webhook receiver in `identity` has topologySpreadConstraints maxSkew 1, and one zone is cordoned. The scheduler will not pack the remaining pods into the live zones, so they stay Pending.

**Change.** Relax maxSkew or set whenUnsatisfiable: ScheduleAnyway for a zone failure. The spread rule is doing what it says. Adding replicas does not create a third zone.

**Guard.** Zone-loss behavior of the spread constraint is written down for this service.

**Do not.** Cordon another zone, or delete pods until the skew math changes.

## 561

**Question.** The report exporter in namespace prod: only one of three zones receives pods. topologySpreadConstraints maxSkew is 1 and one zone is cordoned. Why do the remaining pods Pending instead of packing into the live zones, and which constraint do you relax for a zone failure?

**Cause.** The report exporter in `prod` has topologySpreadConstraints maxSkew 1, and one zone is cordoned. The scheduler will not pack the remaining pods into the live zones, so they stay Pending.

**Change.** Relax maxSkew or set whenUnsatisfiable: ScheduleAnyway for a zone failure. The spread rule is doing what it says. Adding replicas does not create a third zone.

**Guard.** Zone-loss behavior of the spread constraint is written down for this service.

**Do not.** Cordon another zone, or delete pods until the skew math changes.

## 562

**Question.** The report exporter in namespace payments: only one of three zones receives pods. topologySpreadConstraints maxSkew is 1 and one zone is cordoned. Why do the remaining pods Pending instead of packing into the live zones, and which constraint do you relax for a zone failure?

**Cause.** The report exporter in `payments` has topologySpreadConstraints maxSkew 1, and one zone is cordoned. The scheduler will not pack the remaining pods into the live zones, so they stay Pending.

**Change.** Relax maxSkew or set whenUnsatisfiable: ScheduleAnyway for a zone failure. The spread rule is doing what it says. Adding replicas does not create a third zone.

**Guard.** Zone-loss behavior of the spread constraint is written down for this service.

**Do not.** Cordon another zone, or delete pods until the skew math changes.

## 563

**Question.** The report exporter in namespace edge: only one of three zones receives pods. topologySpreadConstraints maxSkew is 1 and one zone is cordoned. Why do the remaining pods Pending instead of packing into the live zones, and which constraint do you relax for a zone failure?

**Cause.** The report exporter in `edge` has topologySpreadConstraints maxSkew 1, and one zone is cordoned. The scheduler will not pack the remaining pods into the live zones, so they stay Pending.

**Change.** Relax maxSkew or set whenUnsatisfiable: ScheduleAnyway for a zone failure. The spread rule is doing what it says. Adding replicas does not create a third zone.

**Guard.** Zone-loss behavior of the spread constraint is written down for this service.

**Do not.** Cordon another zone, or delete pods until the skew math changes.

## 564

**Question.** The report exporter in namespace batch: only one of three zones receives pods. topologySpreadConstraints maxSkew is 1 and one zone is cordoned. Why do the remaining pods Pending instead of packing into the live zones, and which constraint do you relax for a zone failure?

**Cause.** The report exporter in `batch` has topologySpreadConstraints maxSkew 1, and one zone is cordoned. The scheduler will not pack the remaining pods into the live zones, so they stay Pending.

**Change.** Relax maxSkew or set whenUnsatisfiable: ScheduleAnyway for a zone failure. The spread rule is doing what it says. Adding replicas does not create a third zone.

**Guard.** Zone-loss behavior of the spread constraint is written down for this service.

**Do not.** Cordon another zone, or delete pods until the skew math changes.

## 565

**Question.** The report exporter in namespace identity: only one of three zones receives pods. topologySpreadConstraints maxSkew is 1 and one zone is cordoned. Why do the remaining pods Pending instead of packing into the live zones, and which constraint do you relax for a zone failure?

**Cause.** The report exporter in `identity` has topologySpreadConstraints maxSkew 1, and one zone is cordoned. The scheduler will not pack the remaining pods into the live zones, so they stay Pending.

**Change.** Relax maxSkew or set whenUnsatisfiable: ScheduleAnyway for a zone failure. The spread rule is doing what it says. Adding replicas does not create a third zone.

**Guard.** Zone-loss behavior of the spread constraint is written down for this service.

**Do not.** Cordon another zone, or delete pods until the skew math changes.

## 566

**Question.** The auth gateway in namespace prod: only one of three zones receives pods. topologySpreadConstraints maxSkew is 1 and one zone is cordoned. Why do the remaining pods Pending instead of packing into the live zones, and which constraint do you relax for a zone failure?

**Cause.** The auth gateway in `prod` has topologySpreadConstraints maxSkew 1, and one zone is cordoned. The scheduler will not pack the remaining pods into the live zones, so they stay Pending.

**Change.** Relax maxSkew or set whenUnsatisfiable: ScheduleAnyway for a zone failure. The spread rule is doing what it says. Adding replicas does not create a third zone.

**Guard.** Zone-loss behavior of the spread constraint is written down for this service.

**Do not.** Cordon another zone, or delete pods until the skew math changes.

## 567

**Question.** The auth gateway in namespace payments: only one of three zones receives pods. topologySpreadConstraints maxSkew is 1 and one zone is cordoned. Why do the remaining pods Pending instead of packing into the live zones, and which constraint do you relax for a zone failure?

**Cause.** The auth gateway in `payments` has topologySpreadConstraints maxSkew 1, and one zone is cordoned. The scheduler will not pack the remaining pods into the live zones, so they stay Pending.

**Change.** Relax maxSkew or set whenUnsatisfiable: ScheduleAnyway for a zone failure. The spread rule is doing what it says. Adding replicas does not create a third zone.

**Guard.** Zone-loss behavior of the spread constraint is written down for this service.

**Do not.** Cordon another zone, or delete pods until the skew math changes.

## 568

**Question.** The auth gateway in namespace edge: only one of three zones receives pods. topologySpreadConstraints maxSkew is 1 and one zone is cordoned. Why do the remaining pods Pending instead of packing into the live zones, and which constraint do you relax for a zone failure?

**Cause.** The auth gateway in `edge` has topologySpreadConstraints maxSkew 1, and one zone is cordoned. The scheduler will not pack the remaining pods into the live zones, so they stay Pending.

**Change.** Relax maxSkew or set whenUnsatisfiable: ScheduleAnyway for a zone failure. The spread rule is doing what it says. Adding replicas does not create a third zone.

**Guard.** Zone-loss behavior of the spread constraint is written down for this service.

**Do not.** Cordon another zone, or delete pods until the skew math changes.

## 569

**Question.** The auth gateway in namespace batch: only one of three zones receives pods. topologySpreadConstraints maxSkew is 1 and one zone is cordoned. Why do the remaining pods Pending instead of packing into the live zones, and which constraint do you relax for a zone failure?

**Cause.** The auth gateway in `batch` has topologySpreadConstraints maxSkew 1, and one zone is cordoned. The scheduler will not pack the remaining pods into the live zones, so they stay Pending.

**Change.** Relax maxSkew or set whenUnsatisfiable: ScheduleAnyway for a zone failure. The spread rule is doing what it says. Adding replicas does not create a third zone.

**Guard.** Zone-loss behavior of the spread constraint is written down for this service.

**Do not.** Cordon another zone, or delete pods until the skew math changes.

## 570

**Question.** The auth gateway in namespace identity: only one of three zones receives pods. topologySpreadConstraints maxSkew is 1 and one zone is cordoned. Why do the remaining pods Pending instead of packing into the live zones, and which constraint do you relax for a zone failure?

**Cause.** The auth gateway in `identity` has topologySpreadConstraints maxSkew 1, and one zone is cordoned. The scheduler will not pack the remaining pods into the live zones, so they stay Pending.

**Change.** Relax maxSkew or set whenUnsatisfiable: ScheduleAnyway for a zone failure. The spread rule is doing what it says. Adding replicas does not create a third zone.

**Guard.** Zone-loss behavior of the spread constraint is written down for this service.

**Do not.** Cordon another zone, or delete pods until the skew math changes.

## 571

**Question.** The image resizer in namespace prod: only one of three zones receives pods. topologySpreadConstraints maxSkew is 1 and one zone is cordoned. Why do the remaining pods Pending instead of packing into the live zones, and which constraint do you relax for a zone failure?

**Cause.** The image resizer in `prod` has topologySpreadConstraints maxSkew 1, and one zone is cordoned. The scheduler will not pack the remaining pods into the live zones, so they stay Pending.

**Change.** Relax maxSkew or set whenUnsatisfiable: ScheduleAnyway for a zone failure. The spread rule is doing what it says. Adding replicas does not create a third zone.

**Guard.** Zone-loss behavior of the spread constraint is written down for this service.

**Do not.** Cordon another zone, or delete pods until the skew math changes.

## 572

**Question.** The image resizer in namespace payments: only one of three zones receives pods. topologySpreadConstraints maxSkew is 1 and one zone is cordoned. Why do the remaining pods Pending instead of packing into the live zones, and which constraint do you relax for a zone failure?

**Cause.** The image resizer in `payments` has topologySpreadConstraints maxSkew 1, and one zone is cordoned. The scheduler will not pack the remaining pods into the live zones, so they stay Pending.

**Change.** Relax maxSkew or set whenUnsatisfiable: ScheduleAnyway for a zone failure. The spread rule is doing what it says. Adding replicas does not create a third zone.

**Guard.** Zone-loss behavior of the spread constraint is written down for this service.

**Do not.** Cordon another zone, or delete pods until the skew math changes.

## 573

**Question.** The image resizer in namespace edge: only one of three zones receives pods. topologySpreadConstraints maxSkew is 1 and one zone is cordoned. Why do the remaining pods Pending instead of packing into the live zones, and which constraint do you relax for a zone failure?

**Cause.** The image resizer in `edge` has topologySpreadConstraints maxSkew 1, and one zone is cordoned. The scheduler will not pack the remaining pods into the live zones, so they stay Pending.

**Change.** Relax maxSkew or set whenUnsatisfiable: ScheduleAnyway for a zone failure. The spread rule is doing what it says. Adding replicas does not create a third zone.

**Guard.** Zone-loss behavior of the spread constraint is written down for this service.

**Do not.** Cordon another zone, or delete pods until the skew math changes.

## 574

**Question.** The image resizer in namespace batch: only one of three zones receives pods. topologySpreadConstraints maxSkew is 1 and one zone is cordoned. Why do the remaining pods Pending instead of packing into the live zones, and which constraint do you relax for a zone failure?

**Cause.** The image resizer in `batch` has topologySpreadConstraints maxSkew 1, and one zone is cordoned. The scheduler will not pack the remaining pods into the live zones, so they stay Pending.

**Change.** Relax maxSkew or set whenUnsatisfiable: ScheduleAnyway for a zone failure. The spread rule is doing what it says. Adding replicas does not create a third zone.

**Guard.** Zone-loss behavior of the spread constraint is written down for this service.

**Do not.** Cordon another zone, or delete pods until the skew math changes.

## 575

**Question.** The image resizer in namespace identity: only one of three zones receives pods. topologySpreadConstraints maxSkew is 1 and one zone is cordoned. Why do the remaining pods Pending instead of packing into the live zones, and which constraint do you relax for a zone failure?

**Cause.** The image resizer in `identity` has topologySpreadConstraints maxSkew 1, and one zone is cordoned. The scheduler will not pack the remaining pods into the live zones, so they stay Pending.

**Change.** Relax maxSkew or set whenUnsatisfiable: ScheduleAnyway for a zone failure. The spread rule is doing what it says. Adding replicas does not create a third zone.

**Guard.** Zone-loss behavior of the spread constraint is written down for this service.

**Do not.** Cordon another zone, or delete pods until the skew math changes.

## 576

**Question.** The billing consumer in namespace prod: only one of three zones receives pods. topologySpreadConstraints maxSkew is 1 and one zone is cordoned. Why do the remaining pods Pending instead of packing into the live zones, and which constraint do you relax for a zone failure?

**Cause.** The billing consumer in `prod` has topologySpreadConstraints maxSkew 1, and one zone is cordoned. The scheduler will not pack the remaining pods into the live zones, so they stay Pending.

**Change.** Relax maxSkew or set whenUnsatisfiable: ScheduleAnyway for a zone failure. The spread rule is doing what it says. Adding replicas does not create a third zone.

**Guard.** Zone-loss behavior of the spread constraint is written down for this service.

**Do not.** Cordon another zone, or delete pods until the skew math changes.

## 577

**Question.** The billing consumer in namespace payments: only one of three zones receives pods. topologySpreadConstraints maxSkew is 1 and one zone is cordoned. Why do the remaining pods Pending instead of packing into the live zones, and which constraint do you relax for a zone failure?

**Cause.** The billing consumer in `payments` has topologySpreadConstraints maxSkew 1, and one zone is cordoned. The scheduler will not pack the remaining pods into the live zones, so they stay Pending.

**Change.** Relax maxSkew or set whenUnsatisfiable: ScheduleAnyway for a zone failure. The spread rule is doing what it says. Adding replicas does not create a third zone.

**Guard.** Zone-loss behavior of the spread constraint is written down for this service.

**Do not.** Cordon another zone, or delete pods until the skew math changes.

## 578

**Question.** The billing consumer in namespace edge: only one of three zones receives pods. topologySpreadConstraints maxSkew is 1 and one zone is cordoned. Why do the remaining pods Pending instead of packing into the live zones, and which constraint do you relax for a zone failure?

**Cause.** The billing consumer in `edge` has topologySpreadConstraints maxSkew 1, and one zone is cordoned. The scheduler will not pack the remaining pods into the live zones, so they stay Pending.

**Change.** Relax maxSkew or set whenUnsatisfiable: ScheduleAnyway for a zone failure. The spread rule is doing what it says. Adding replicas does not create a third zone.

**Guard.** Zone-loss behavior of the spread constraint is written down for this service.

**Do not.** Cordon another zone, or delete pods until the skew math changes.

## 579

**Question.** The billing consumer in namespace batch: only one of three zones receives pods. topologySpreadConstraints maxSkew is 1 and one zone is cordoned. Why do the remaining pods Pending instead of packing into the live zones, and which constraint do you relax for a zone failure?

**Cause.** The billing consumer in `batch` has topologySpreadConstraints maxSkew 1, and one zone is cordoned. The scheduler will not pack the remaining pods into the live zones, so they stay Pending.

**Change.** Relax maxSkew or set whenUnsatisfiable: ScheduleAnyway for a zone failure. The spread rule is doing what it says. Adding replicas does not create a third zone.

**Guard.** Zone-loss behavior of the spread constraint is written down for this service.

**Do not.** Cordon another zone, or delete pods until the skew math changes.

## 580

**Question.** The billing consumer in namespace identity: only one of three zones receives pods. topologySpreadConstraints maxSkew is 1 and one zone is cordoned. Why do the remaining pods Pending instead of packing into the live zones, and which constraint do you relax for a zone failure?

**Cause.** The billing consumer in `identity` has topologySpreadConstraints maxSkew 1, and one zone is cordoned. The scheduler will not pack the remaining pods into the live zones, so they stay Pending.

**Change.** Relax maxSkew or set whenUnsatisfiable: ScheduleAnyway for a zone failure. The spread rule is doing what it says. Adding replicas does not create a third zone.

**Guard.** Zone-loss behavior of the spread constraint is written down for this service.

**Do not.** Cordon another zone, or delete pods until the skew math changes.

## 581

**Question.** The notification sender in namespace prod: only one of three zones receives pods. topologySpreadConstraints maxSkew is 1 and one zone is cordoned. Why do the remaining pods Pending instead of packing into the live zones, and which constraint do you relax for a zone failure?

**Cause.** The notification sender in `prod` has topologySpreadConstraints maxSkew 1, and one zone is cordoned. The scheduler will not pack the remaining pods into the live zones, so they stay Pending.

**Change.** Relax maxSkew or set whenUnsatisfiable: ScheduleAnyway for a zone failure. The spread rule is doing what it says. Adding replicas does not create a third zone.

**Guard.** Zone-loss behavior of the spread constraint is written down for this service.

**Do not.** Cordon another zone, or delete pods until the skew math changes.

## 582

**Question.** The notification sender in namespace payments: only one of three zones receives pods. topologySpreadConstraints maxSkew is 1 and one zone is cordoned. Why do the remaining pods Pending instead of packing into the live zones, and which constraint do you relax for a zone failure?

**Cause.** The notification sender in `payments` has topologySpreadConstraints maxSkew 1, and one zone is cordoned. The scheduler will not pack the remaining pods into the live zones, so they stay Pending.

**Change.** Relax maxSkew or set whenUnsatisfiable: ScheduleAnyway for a zone failure. The spread rule is doing what it says. Adding replicas does not create a third zone.

**Guard.** Zone-loss behavior of the spread constraint is written down for this service.

**Do not.** Cordon another zone, or delete pods until the skew math changes.

## 583

**Question.** The notification sender in namespace edge: only one of three zones receives pods. topologySpreadConstraints maxSkew is 1 and one zone is cordoned. Why do the remaining pods Pending instead of packing into the live zones, and which constraint do you relax for a zone failure?

**Cause.** The notification sender in `edge` has topologySpreadConstraints maxSkew 1, and one zone is cordoned. The scheduler will not pack the remaining pods into the live zones, so they stay Pending.

**Change.** Relax maxSkew or set whenUnsatisfiable: ScheduleAnyway for a zone failure. The spread rule is doing what it says. Adding replicas does not create a third zone.

**Guard.** Zone-loss behavior of the spread constraint is written down for this service.

**Do not.** Cordon another zone, or delete pods until the skew math changes.

## 584

**Question.** The notification sender in namespace batch: only one of three zones receives pods. topologySpreadConstraints maxSkew is 1 and one zone is cordoned. Why do the remaining pods Pending instead of packing into the live zones, and which constraint do you relax for a zone failure?

**Cause.** The notification sender in `batch` has topologySpreadConstraints maxSkew 1, and one zone is cordoned. The scheduler will not pack the remaining pods into the live zones, so they stay Pending.

**Change.** Relax maxSkew or set whenUnsatisfiable: ScheduleAnyway for a zone failure. The spread rule is doing what it says. Adding replicas does not create a third zone.

**Guard.** Zone-loss behavior of the spread constraint is written down for this service.

**Do not.** Cordon another zone, or delete pods until the skew math changes.

## 585

**Question.** The notification sender in namespace identity: only one of three zones receives pods. topologySpreadConstraints maxSkew is 1 and one zone is cordoned. Why do the remaining pods Pending instead of packing into the live zones, and which constraint do you relax for a zone failure?

**Cause.** The notification sender in `identity` has topologySpreadConstraints maxSkew 1, and one zone is cordoned. The scheduler will not pack the remaining pods into the live zones, so they stay Pending.

**Change.** Relax maxSkew or set whenUnsatisfiable: ScheduleAnyway for a zone failure. The spread rule is doing what it says. Adding replicas does not create a third zone.

**Guard.** Zone-loss behavior of the spread constraint is written down for this service.

**Do not.** Cordon another zone, or delete pods until the skew math changes.

## 586

**Question.** The graphql gateway in namespace prod: only one of three zones receives pods. topologySpreadConstraints maxSkew is 1 and one zone is cordoned. Why do the remaining pods Pending instead of packing into the live zones, and which constraint do you relax for a zone failure?

**Cause.** The graphql gateway in `prod` has topologySpreadConstraints maxSkew 1, and one zone is cordoned. The scheduler will not pack the remaining pods into the live zones, so they stay Pending.

**Change.** Relax maxSkew or set whenUnsatisfiable: ScheduleAnyway for a zone failure. The spread rule is doing what it says. Adding replicas does not create a third zone.

**Guard.** Zone-loss behavior of the spread constraint is written down for this service.

**Do not.** Cordon another zone, or delete pods until the skew math changes.

## 587

**Question.** The graphql gateway in namespace payments: only one of three zones receives pods. topologySpreadConstraints maxSkew is 1 and one zone is cordoned. Why do the remaining pods Pending instead of packing into the live zones, and which constraint do you relax for a zone failure?

**Cause.** The graphql gateway in `payments` has topologySpreadConstraints maxSkew 1, and one zone is cordoned. The scheduler will not pack the remaining pods into the live zones, so they stay Pending.

**Change.** Relax maxSkew or set whenUnsatisfiable: ScheduleAnyway for a zone failure. The spread rule is doing what it says. Adding replicas does not create a third zone.

**Guard.** Zone-loss behavior of the spread constraint is written down for this service.

**Do not.** Cordon another zone, or delete pods until the skew math changes.

## 588

**Question.** The graphql gateway in namespace edge: only one of three zones receives pods. topologySpreadConstraints maxSkew is 1 and one zone is cordoned. Why do the remaining pods Pending instead of packing into the live zones, and which constraint do you relax for a zone failure?

**Cause.** The graphql gateway in `edge` has topologySpreadConstraints maxSkew 1, and one zone is cordoned. The scheduler will not pack the remaining pods into the live zones, so they stay Pending.

**Change.** Relax maxSkew or set whenUnsatisfiable: ScheduleAnyway for a zone failure. The spread rule is doing what it says. Adding replicas does not create a third zone.

**Guard.** Zone-loss behavior of the spread constraint is written down for this service.

**Do not.** Cordon another zone, or delete pods until the skew math changes.

## 589

**Question.** The graphql gateway in namespace batch: only one of three zones receives pods. topologySpreadConstraints maxSkew is 1 and one zone is cordoned. Why do the remaining pods Pending instead of packing into the live zones, and which constraint do you relax for a zone failure?

**Cause.** The graphql gateway in `batch` has topologySpreadConstraints maxSkew 1, and one zone is cordoned. The scheduler will not pack the remaining pods into the live zones, so they stay Pending.

**Change.** Relax maxSkew or set whenUnsatisfiable: ScheduleAnyway for a zone failure. The spread rule is doing what it says. Adding replicas does not create a third zone.

**Guard.** Zone-loss behavior of the spread constraint is written down for this service.

**Do not.** Cordon another zone, or delete pods until the skew math changes.

## 590

**Question.** The graphql gateway in namespace identity: only one of three zones receives pods. topologySpreadConstraints maxSkew is 1 and one zone is cordoned. Why do the remaining pods Pending instead of packing into the live zones, and which constraint do you relax for a zone failure?

**Cause.** The graphql gateway in `identity` has topologySpreadConstraints maxSkew 1, and one zone is cordoned. The scheduler will not pack the remaining pods into the live zones, so they stay Pending.

**Change.** Relax maxSkew or set whenUnsatisfiable: ScheduleAnyway for a zone failure. The spread rule is doing what it says. Adding replicas does not create a third zone.

**Guard.** Zone-loss behavior of the spread constraint is written down for this service.

**Do not.** Cordon another zone, or delete pods until the skew math changes.

## 591

**Question.** The feature-flag service in namespace prod: only one of three zones receives pods. topologySpreadConstraints maxSkew is 1 and one zone is cordoned. Why do the remaining pods Pending instead of packing into the live zones, and which constraint do you relax for a zone failure?

**Cause.** The feature-flag service in `prod` has topologySpreadConstraints maxSkew 1, and one zone is cordoned. The scheduler will not pack the remaining pods into the live zones, so they stay Pending.

**Change.** Relax maxSkew or set whenUnsatisfiable: ScheduleAnyway for a zone failure. The spread rule is doing what it says. Adding replicas does not create a third zone.

**Guard.** Zone-loss behavior of the spread constraint is written down for this service.

**Do not.** Cordon another zone, or delete pods until the skew math changes.

## 592

**Question.** The feature-flag service in namespace payments: only one of three zones receives pods. topologySpreadConstraints maxSkew is 1 and one zone is cordoned. Why do the remaining pods Pending instead of packing into the live zones, and which constraint do you relax for a zone failure?

**Cause.** The feature-flag service in `payments` has topologySpreadConstraints maxSkew 1, and one zone is cordoned. The scheduler will not pack the remaining pods into the live zones, so they stay Pending.

**Change.** Relax maxSkew or set whenUnsatisfiable: ScheduleAnyway for a zone failure. The spread rule is doing what it says. Adding replicas does not create a third zone.

**Guard.** Zone-loss behavior of the spread constraint is written down for this service.

**Do not.** Cordon another zone, or delete pods until the skew math changes.

## 593

**Question.** The feature-flag service in namespace edge: only one of three zones receives pods. topologySpreadConstraints maxSkew is 1 and one zone is cordoned. Why do the remaining pods Pending instead of packing into the live zones, and which constraint do you relax for a zone failure?

**Cause.** The feature-flag service in `edge` has topologySpreadConstraints maxSkew 1, and one zone is cordoned. The scheduler will not pack the remaining pods into the live zones, so they stay Pending.

**Change.** Relax maxSkew or set whenUnsatisfiable: ScheduleAnyway for a zone failure. The spread rule is doing what it says. Adding replicas does not create a third zone.

**Guard.** Zone-loss behavior of the spread constraint is written down for this service.

**Do not.** Cordon another zone, or delete pods until the skew math changes.

## 594

**Question.** The feature-flag service in namespace batch: only one of three zones receives pods. topologySpreadConstraints maxSkew is 1 and one zone is cordoned. Why do the remaining pods Pending instead of packing into the live zones, and which constraint do you relax for a zone failure?

**Cause.** The feature-flag service in `batch` has topologySpreadConstraints maxSkew 1, and one zone is cordoned. The scheduler will not pack the remaining pods into the live zones, so they stay Pending.

**Change.** Relax maxSkew or set whenUnsatisfiable: ScheduleAnyway for a zone failure. The spread rule is doing what it says. Adding replicas does not create a third zone.

**Guard.** Zone-loss behavior of the spread constraint is written down for this service.

**Do not.** Cordon another zone, or delete pods until the skew math changes.

## 595

**Question.** The feature-flag service in namespace identity: only one of three zones receives pods. topologySpreadConstraints maxSkew is 1 and one zone is cordoned. Why do the remaining pods Pending instead of packing into the live zones, and which constraint do you relax for a zone failure?

**Cause.** The feature-flag service in `identity` has topologySpreadConstraints maxSkew 1, and one zone is cordoned. The scheduler will not pack the remaining pods into the live zones, so they stay Pending.

**Change.** Relax maxSkew or set whenUnsatisfiable: ScheduleAnyway for a zone failure. The spread rule is doing what it says. Adding replicas does not create a third zone.

**Guard.** Zone-loss behavior of the spread constraint is written down for this service.

**Do not.** Cordon another zone, or delete pods until the skew math changes.

## 596

**Question.** The audit logger in namespace prod: only one of three zones receives pods. topologySpreadConstraints maxSkew is 1 and one zone is cordoned. Why do the remaining pods Pending instead of packing into the live zones, and which constraint do you relax for a zone failure?

**Cause.** The audit logger in `prod` has topologySpreadConstraints maxSkew 1, and one zone is cordoned. The scheduler will not pack the remaining pods into the live zones, so they stay Pending.

**Change.** Relax maxSkew or set whenUnsatisfiable: ScheduleAnyway for a zone failure. The spread rule is doing what it says. Adding replicas does not create a third zone.

**Guard.** Zone-loss behavior of the spread constraint is written down for this service.

**Do not.** Cordon another zone, or delete pods until the skew math changes.

## 597

**Question.** The audit logger in namespace payments: only one of three zones receives pods. topologySpreadConstraints maxSkew is 1 and one zone is cordoned. Why do the remaining pods Pending instead of packing into the live zones, and which constraint do you relax for a zone failure?

**Cause.** The audit logger in `payments` has topologySpreadConstraints maxSkew 1, and one zone is cordoned. The scheduler will not pack the remaining pods into the live zones, so they stay Pending.

**Change.** Relax maxSkew or set whenUnsatisfiable: ScheduleAnyway for a zone failure. The spread rule is doing what it says. Adding replicas does not create a third zone.

**Guard.** Zone-loss behavior of the spread constraint is written down for this service.

**Do not.** Cordon another zone, or delete pods until the skew math changes.

## 598

**Question.** The audit logger in namespace edge: only one of three zones receives pods. topologySpreadConstraints maxSkew is 1 and one zone is cordoned. Why do the remaining pods Pending instead of packing into the live zones, and which constraint do you relax for a zone failure?

**Cause.** The audit logger in `edge` has topologySpreadConstraints maxSkew 1, and one zone is cordoned. The scheduler will not pack the remaining pods into the live zones, so they stay Pending.

**Change.** Relax maxSkew or set whenUnsatisfiable: ScheduleAnyway for a zone failure. The spread rule is doing what it says. Adding replicas does not create a third zone.

**Guard.** Zone-loss behavior of the spread constraint is written down for this service.

**Do not.** Cordon another zone, or delete pods until the skew math changes.

## 599

**Question.** The audit logger in namespace batch: only one of three zones receives pods. topologySpreadConstraints maxSkew is 1 and one zone is cordoned. Why do the remaining pods Pending instead of packing into the live zones, and which constraint do you relax for a zone failure?

**Cause.** The audit logger in `batch` has topologySpreadConstraints maxSkew 1, and one zone is cordoned. The scheduler will not pack the remaining pods into the live zones, so they stay Pending.

**Change.** Relax maxSkew or set whenUnsatisfiable: ScheduleAnyway for a zone failure. The spread rule is doing what it says. Adding replicas does not create a third zone.

**Guard.** Zone-loss behavior of the spread constraint is written down for this service.

**Do not.** Cordon another zone, or delete pods until the skew math changes.

## 600

**Question.** The audit logger in namespace identity: only one of three zones receives pods. topologySpreadConstraints maxSkew is 1 and one zone is cordoned. Why do the remaining pods Pending instead of packing into the live zones, and which constraint do you relax for a zone failure?

**Cause.** The audit logger in `identity` has topologySpreadConstraints maxSkew 1, and one zone is cordoned. The scheduler will not pack the remaining pods into the live zones, so they stay Pending.

**Change.** Relax maxSkew or set whenUnsatisfiable: ScheduleAnyway for a zone failure. The spread rule is doing what it says. Adding replicas does not create a third zone.

**Guard.** Zone-loss behavior of the spread constraint is written down for this service.

**Do not.** Cordon another zone, or delete pods until the skew math changes.

## 601

**Question.** The pdf renderer in namespace prod: only one of three zones receives pods. topologySpreadConstraints maxSkew is 1 and one zone is cordoned. Why do the remaining pods Pending instead of packing into the live zones, and which constraint do you relax for a zone failure?

**Cause.** The pdf renderer in `prod` has topologySpreadConstraints maxSkew 1, and one zone is cordoned. The scheduler will not pack the remaining pods into the live zones, so they stay Pending.

**Change.** Relax maxSkew or set whenUnsatisfiable: ScheduleAnyway for a zone failure. The spread rule is doing what it says. Adding replicas does not create a third zone.

**Guard.** Zone-loss behavior of the spread constraint is written down for this service.

**Do not.** Cordon another zone, or delete pods until the skew math changes.

## 602

**Question.** The pdf renderer in namespace payments: only one of three zones receives pods. topologySpreadConstraints maxSkew is 1 and one zone is cordoned. Why do the remaining pods Pending instead of packing into the live zones, and which constraint do you relax for a zone failure?

**Cause.** The pdf renderer in `payments` has topologySpreadConstraints maxSkew 1, and one zone is cordoned. The scheduler will not pack the remaining pods into the live zones, so they stay Pending.

**Change.** Relax maxSkew or set whenUnsatisfiable: ScheduleAnyway for a zone failure. The spread rule is doing what it says. Adding replicas does not create a third zone.

**Guard.** Zone-loss behavior of the spread constraint is written down for this service.

**Do not.** Cordon another zone, or delete pods until the skew math changes.

## 603

**Question.** The pdf renderer in namespace edge: only one of three zones receives pods. topologySpreadConstraints maxSkew is 1 and one zone is cordoned. Why do the remaining pods Pending instead of packing into the live zones, and which constraint do you relax for a zone failure?

**Cause.** The pdf renderer in `edge` has topologySpreadConstraints maxSkew 1, and one zone is cordoned. The scheduler will not pack the remaining pods into the live zones, so they stay Pending.

**Change.** Relax maxSkew or set whenUnsatisfiable: ScheduleAnyway for a zone failure. The spread rule is doing what it says. Adding replicas does not create a third zone.

**Guard.** Zone-loss behavior of the spread constraint is written down for this service.

**Do not.** Cordon another zone, or delete pods until the skew math changes.

## 604

**Question.** The pdf renderer in namespace batch: only one of three zones receives pods. topologySpreadConstraints maxSkew is 1 and one zone is cordoned. Why do the remaining pods Pending instead of packing into the live zones, and which constraint do you relax for a zone failure?

**Cause.** The pdf renderer in `batch` has topologySpreadConstraints maxSkew 1, and one zone is cordoned. The scheduler will not pack the remaining pods into the live zones, so they stay Pending.

**Change.** Relax maxSkew or set whenUnsatisfiable: ScheduleAnyway for a zone failure. The spread rule is doing what it says. Adding replicas does not create a third zone.

**Guard.** Zone-loss behavior of the spread constraint is written down for this service.

**Do not.** Cordon another zone, or delete pods until the skew math changes.

## 605

**Question.** The pdf renderer in namespace identity: only one of three zones receives pods. topologySpreadConstraints maxSkew is 1 and one zone is cordoned. Why do the remaining pods Pending instead of packing into the live zones, and which constraint do you relax for a zone failure?

**Cause.** The pdf renderer in `identity` has topologySpreadConstraints maxSkew 1, and one zone is cordoned. The scheduler will not pack the remaining pods into the live zones, so they stay Pending.

**Change.** Relax maxSkew or set whenUnsatisfiable: ScheduleAnyway for a zone failure. The spread rule is doing what it says. Adding replicas does not create a third zone.

**Guard.** Zone-loss behavior of the spread constraint is written down for this service.

**Do not.** Cordon another zone, or delete pods until the skew math changes.

## 606

**Question.** The catalog API in namespace prod: only one of three zones receives pods. topologySpreadConstraints maxSkew is 1 and one zone is cordoned. Why do the remaining pods Pending instead of packing into the live zones, and which constraint do you relax for a zone failure?

**Cause.** The catalog API in `prod` has topologySpreadConstraints maxSkew 1, and one zone is cordoned. The scheduler will not pack the remaining pods into the live zones, so they stay Pending.

**Change.** Relax maxSkew or set whenUnsatisfiable: ScheduleAnyway for a zone failure. The spread rule is doing what it says. Adding replicas does not create a third zone.

**Guard.** Zone-loss behavior of the spread constraint is written down for this service.

**Do not.** Cordon another zone, or delete pods until the skew math changes.

## 607

**Question.** The catalog API in namespace payments: only one of three zones receives pods. topologySpreadConstraints maxSkew is 1 and one zone is cordoned. Why do the remaining pods Pending instead of packing into the live zones, and which constraint do you relax for a zone failure?

**Cause.** The catalog API in `payments` has topologySpreadConstraints maxSkew 1, and one zone is cordoned. The scheduler will not pack the remaining pods into the live zones, so they stay Pending.

**Change.** Relax maxSkew or set whenUnsatisfiable: ScheduleAnyway for a zone failure. The spread rule is doing what it says. Adding replicas does not create a third zone.

**Guard.** Zone-loss behavior of the spread constraint is written down for this service.

**Do not.** Cordon another zone, or delete pods until the skew math changes.

## 608

**Question.** The catalog API in namespace edge: only one of three zones receives pods. topologySpreadConstraints maxSkew is 1 and one zone is cordoned. Why do the remaining pods Pending instead of packing into the live zones, and which constraint do you relax for a zone failure?

**Cause.** The catalog API in `edge` has topologySpreadConstraints maxSkew 1, and one zone is cordoned. The scheduler will not pack the remaining pods into the live zones, so they stay Pending.

**Change.** Relax maxSkew or set whenUnsatisfiable: ScheduleAnyway for a zone failure. The spread rule is doing what it says. Adding replicas does not create a third zone.

**Guard.** Zone-loss behavior of the spread constraint is written down for this service.

**Do not.** Cordon another zone, or delete pods until the skew math changes.

## 609

**Question.** The catalog API in namespace batch: only one of three zones receives pods. topologySpreadConstraints maxSkew is 1 and one zone is cordoned. Why do the remaining pods Pending instead of packing into the live zones, and which constraint do you relax for a zone failure?

**Cause.** The catalog API in `batch` has topologySpreadConstraints maxSkew 1, and one zone is cordoned. The scheduler will not pack the remaining pods into the live zones, so they stay Pending.

**Change.** Relax maxSkew or set whenUnsatisfiable: ScheduleAnyway for a zone failure. The spread rule is doing what it says. Adding replicas does not create a third zone.

**Guard.** Zone-loss behavior of the spread constraint is written down for this service.

**Do not.** Cordon another zone, or delete pods until the skew math changes.

## 610

**Question.** The catalog API in namespace identity: only one of three zones receives pods. topologySpreadConstraints maxSkew is 1 and one zone is cordoned. Why do the remaining pods Pending instead of packing into the live zones, and which constraint do you relax for a zone failure?

**Cause.** The catalog API in `identity` has topologySpreadConstraints maxSkew 1, and one zone is cordoned. The scheduler will not pack the remaining pods into the live zones, so they stay Pending.

**Change.** Relax maxSkew or set whenUnsatisfiable: ScheduleAnyway for a zone failure. The spread rule is doing what it says. Adding replicas does not create a third zone.

**Guard.** Zone-loss behavior of the spread constraint is written down for this service.

**Do not.** Cordon another zone, or delete pods until the skew math changes.

## 611

**Question.** The checkout API in namespace prod: every replica restarts together. The liveness probe depends on a shared database. Why did a dependency failure become a thundering herd of restarts, and which probe should have failed instead?

**Cause.** The checkout API in `prod` restarts every replica together because the liveness probe depends on a shared database. The database blip fails liveness on all pods, and the kubelet kills them.

**Change.** Take the dependency out of liveness. Liveness should mean this process is stuck. Readiness is the traffic gate if you must shed load. Confirm the Killing event says liveness.

**Guard.** A database failover does not restart this Deployment.

**Do not.** Raise the replica count so more pods restart together.

## 612

**Question.** The checkout API in namespace payments: every replica restarts together. The liveness probe depends on a shared database. Why did a dependency failure become a thundering herd of restarts, and which probe should have failed instead?

**Cause.** The checkout API in `payments` restarts every replica together because the liveness probe depends on a shared database. The database blip fails liveness on all pods, and the kubelet kills them.

**Change.** Take the dependency out of liveness. Liveness should mean this process is stuck. Readiness is the traffic gate if you must shed load. Confirm the Killing event says liveness.

**Guard.** A database failover does not restart this Deployment.

**Do not.** Raise the replica count so more pods restart together.

## 613

**Question.** The checkout API in namespace edge: every replica restarts together. The liveness probe depends on a shared database. Why did a dependency failure become a thundering herd of restarts, and which probe should have failed instead?

**Cause.** The checkout API in `edge` restarts every replica together because the liveness probe depends on a shared database. The database blip fails liveness on all pods, and the kubelet kills them.

**Change.** Take the dependency out of liveness. Liveness should mean this process is stuck. Readiness is the traffic gate if you must shed load. Confirm the Killing event says liveness.

**Guard.** A database failover does not restart this Deployment.

**Do not.** Raise the replica count so more pods restart together.

## 614

**Question.** The checkout API in namespace batch: every replica restarts together. The liveness probe depends on a shared database. Why did a dependency failure become a thundering herd of restarts, and which probe should have failed instead?

**Cause.** The checkout API in `batch` restarts every replica together because the liveness probe depends on a shared database. The database blip fails liveness on all pods, and the kubelet kills them.

**Change.** Take the dependency out of liveness. Liveness should mean this process is stuck. Readiness is the traffic gate if you must shed load. Confirm the Killing event says liveness.

**Guard.** A database failover does not restart this Deployment.

**Do not.** Raise the replica count so more pods restart together.

## 615

**Question.** The checkout API in namespace identity: every replica restarts together. The liveness probe depends on a shared database. Why did a dependency failure become a thundering herd of restarts, and which probe should have failed instead?

**Cause.** The checkout API in `identity` restarts every replica together because the liveness probe depends on a shared database. The database blip fails liveness on all pods, and the kubelet kills them.

**Change.** Take the dependency out of liveness. Liveness should mean this process is stuck. Readiness is the traffic gate if you must shed load. Confirm the Killing event says liveness.

**Guard.** A database failover does not restart this Deployment.

**Do not.** Raise the replica count so more pods restart together.

## 616

**Question.** The invoice worker in namespace prod: every replica restarts together. The liveness probe depends on a shared database. Why did a dependency failure become a thundering herd of restarts, and which probe should have failed instead?

**Cause.** The invoice worker in `prod` restarts every replica together because the liveness probe depends on a shared database. The database blip fails liveness on all pods, and the kubelet kills them.

**Change.** Take the dependency out of liveness. Liveness should mean this process is stuck. Readiness is the traffic gate if you must shed load. Confirm the Killing event says liveness.

**Guard.** A database failover does not restart this Deployment.

**Do not.** Raise the replica count so more pods restart together.

## 617

**Question.** The invoice worker in namespace payments: every replica restarts together. The liveness probe depends on a shared database. Why did a dependency failure become a thundering herd of restarts, and which probe should have failed instead?

**Cause.** The invoice worker in `payments` restarts every replica together because the liveness probe depends on a shared database. The database blip fails liveness on all pods, and the kubelet kills them.

**Change.** Take the dependency out of liveness. Liveness should mean this process is stuck. Readiness is the traffic gate if you must shed load. Confirm the Killing event says liveness.

**Guard.** A database failover does not restart this Deployment.

**Do not.** Raise the replica count so more pods restart together.

## 618

**Question.** The invoice worker in namespace edge: every replica restarts together. The liveness probe depends on a shared database. Why did a dependency failure become a thundering herd of restarts, and which probe should have failed instead?

**Cause.** The invoice worker in `edge` restarts every replica together because the liveness probe depends on a shared database. The database blip fails liveness on all pods, and the kubelet kills them.

**Change.** Take the dependency out of liveness. Liveness should mean this process is stuck. Readiness is the traffic gate if you must shed load. Confirm the Killing event says liveness.

**Guard.** A database failover does not restart this Deployment.

**Do not.** Raise the replica count so more pods restart together.

## 619

**Question.** The invoice worker in namespace batch: every replica restarts together. The liveness probe depends on a shared database. Why did a dependency failure become a thundering herd of restarts, and which probe should have failed instead?

**Cause.** The invoice worker in `batch` restarts every replica together because the liveness probe depends on a shared database. The database blip fails liveness on all pods, and the kubelet kills them.

**Change.** Take the dependency out of liveness. Liveness should mean this process is stuck. Readiness is the traffic gate if you must shed load. Confirm the Killing event says liveness.

**Guard.** A database failover does not restart this Deployment.

**Do not.** Raise the replica count so more pods restart together.

## 620

**Question.** The invoice worker in namespace identity: every replica restarts together. The liveness probe depends on a shared database. Why did a dependency failure become a thundering herd of restarts, and which probe should have failed instead?

**Cause.** The invoice worker in `identity` restarts every replica together because the liveness probe depends on a shared database. The database blip fails liveness on all pods, and the kubelet kills them.

**Change.** Take the dependency out of liveness. Liveness should mean this process is stuck. Readiness is the traffic gate if you must shed load. Confirm the Killing event says liveness.

**Guard.** A database failover does not restart this Deployment.

**Do not.** Raise the replica count so more pods restart together.

## 621

**Question.** The session service in namespace prod: every replica restarts together. The liveness probe depends on a shared database. Why did a dependency failure become a thundering herd of restarts, and which probe should have failed instead?

**Cause.** The session service in `prod` restarts every replica together because the liveness probe depends on a shared database. The database blip fails liveness on all pods, and the kubelet kills them.

**Change.** Take the dependency out of liveness. Liveness should mean this process is stuck. Readiness is the traffic gate if you must shed load. Confirm the Killing event says liveness.

**Guard.** A database failover does not restart this Deployment.

**Do not.** Raise the replica count so more pods restart together.

## 622

**Question.** The session service in namespace payments: every replica restarts together. The liveness probe depends on a shared database. Why did a dependency failure become a thundering herd of restarts, and which probe should have failed instead?

**Cause.** The session service in `payments` restarts every replica together because the liveness probe depends on a shared database. The database blip fails liveness on all pods, and the kubelet kills them.

**Change.** Take the dependency out of liveness. Liveness should mean this process is stuck. Readiness is the traffic gate if you must shed load. Confirm the Killing event says liveness.

**Guard.** A database failover does not restart this Deployment.

**Do not.** Raise the replica count so more pods restart together.

## 623

**Question.** The session service in namespace edge: every replica restarts together. The liveness probe depends on a shared database. Why did a dependency failure become a thundering herd of restarts, and which probe should have failed instead?

**Cause.** The session service in `edge` restarts every replica together because the liveness probe depends on a shared database. The database blip fails liveness on all pods, and the kubelet kills them.

**Change.** Take the dependency out of liveness. Liveness should mean this process is stuck. Readiness is the traffic gate if you must shed load. Confirm the Killing event says liveness.

**Guard.** A database failover does not restart this Deployment.

**Do not.** Raise the replica count so more pods restart together.

## 624

**Question.** The session service in namespace batch: every replica restarts together. The liveness probe depends on a shared database. Why did a dependency failure become a thundering herd of restarts, and which probe should have failed instead?

**Cause.** The session service in `batch` restarts every replica together because the liveness probe depends on a shared database. The database blip fails liveness on all pods, and the kubelet kills them.

**Change.** Take the dependency out of liveness. Liveness should mean this process is stuck. Readiness is the traffic gate if you must shed load. Confirm the Killing event says liveness.

**Guard.** A database failover does not restart this Deployment.

**Do not.** Raise the replica count so more pods restart together.

## 625

**Question.** The session service in namespace identity: every replica restarts together. The liveness probe depends on a shared database. Why did a dependency failure become a thundering herd of restarts, and which probe should have failed instead?

**Cause.** The session service in `identity` restarts every replica together because the liveness probe depends on a shared database. The database blip fails liveness on all pods, and the kubelet kills them.

**Change.** Take the dependency out of liveness. Liveness should mean this process is stuck. Readiness is the traffic gate if you must shed load. Confirm the Killing event says liveness.

**Guard.** A database failover does not restart this Deployment.

**Do not.** Raise the replica count so more pods restart together.

## 626

**Question.** The search indexer in namespace prod: every replica restarts together. The liveness probe depends on a shared database. Why did a dependency failure become a thundering herd of restarts, and which probe should have failed instead?

**Cause.** The search indexer in `prod` restarts every replica together because the liveness probe depends on a shared database. The database blip fails liveness on all pods, and the kubelet kills them.

**Change.** Take the dependency out of liveness. Liveness should mean this process is stuck. Readiness is the traffic gate if you must shed load. Confirm the Killing event says liveness.

**Guard.** A database failover does not restart this Deployment.

**Do not.** Raise the replica count so more pods restart together.

## 627

**Question.** The search indexer in namespace payments: every replica restarts together. The liveness probe depends on a shared database. Why did a dependency failure become a thundering herd of restarts, and which probe should have failed instead?

**Cause.** The search indexer in `payments` restarts every replica together because the liveness probe depends on a shared database. The database blip fails liveness on all pods, and the kubelet kills them.

**Change.** Take the dependency out of liveness. Liveness should mean this process is stuck. Readiness is the traffic gate if you must shed load. Confirm the Killing event says liveness.

**Guard.** A database failover does not restart this Deployment.

**Do not.** Raise the replica count so more pods restart together.

## 628

**Question.** The search indexer in namespace edge: every replica restarts together. The liveness probe depends on a shared database. Why did a dependency failure become a thundering herd of restarts, and which probe should have failed instead?

**Cause.** The search indexer in `edge` restarts every replica together because the liveness probe depends on a shared database. The database blip fails liveness on all pods, and the kubelet kills them.

**Change.** Take the dependency out of liveness. Liveness should mean this process is stuck. Readiness is the traffic gate if you must shed load. Confirm the Killing event says liveness.

**Guard.** A database failover does not restart this Deployment.

**Do not.** Raise the replica count so more pods restart together.

## 629

**Question.** The search indexer in namespace batch: every replica restarts together. The liveness probe depends on a shared database. Why did a dependency failure become a thundering herd of restarts, and which probe should have failed instead?

**Cause.** The search indexer in `batch` restarts every replica together because the liveness probe depends on a shared database. The database blip fails liveness on all pods, and the kubelet kills them.

**Change.** Take the dependency out of liveness. Liveness should mean this process is stuck. Readiness is the traffic gate if you must shed load. Confirm the Killing event says liveness.

**Guard.** A database failover does not restart this Deployment.

**Do not.** Raise the replica count so more pods restart together.

## 630

**Question.** The search indexer in namespace identity: every replica restarts together. The liveness probe depends on a shared database. Why did a dependency failure become a thundering herd of restarts, and which probe should have failed instead?

**Cause.** The search indexer in `identity` restarts every replica together because the liveness probe depends on a shared database. The database blip fails liveness on all pods, and the kubelet kills them.

**Change.** Take the dependency out of liveness. Liveness should mean this process is stuck. Readiness is the traffic gate if you must shed load. Confirm the Killing event says liveness.

**Guard.** A database failover does not restart this Deployment.

**Do not.** Raise the replica count so more pods restart together.

## 631

**Question.** The webhook receiver in namespace prod: every replica restarts together. The liveness probe depends on a shared database. Why did a dependency failure become a thundering herd of restarts, and which probe should have failed instead?

**Cause.** The webhook receiver in `prod` restarts every replica together because the liveness probe depends on a shared database. The database blip fails liveness on all pods, and the kubelet kills them.

**Change.** Take the dependency out of liveness. Liveness should mean this process is stuck. Readiness is the traffic gate if you must shed load. Confirm the Killing event says liveness.

**Guard.** A database failover does not restart this Deployment.

**Do not.** Raise the replica count so more pods restart together.

## 632

**Question.** The webhook receiver in namespace payments: every replica restarts together. The liveness probe depends on a shared database. Why did a dependency failure become a thundering herd of restarts, and which probe should have failed instead?

**Cause.** The webhook receiver in `payments` restarts every replica together because the liveness probe depends on a shared database. The database blip fails liveness on all pods, and the kubelet kills them.

**Change.** Take the dependency out of liveness. Liveness should mean this process is stuck. Readiness is the traffic gate if you must shed load. Confirm the Killing event says liveness.

**Guard.** A database failover does not restart this Deployment.

**Do not.** Raise the replica count so more pods restart together.

## 633

**Question.** The webhook receiver in namespace edge: every replica restarts together. The liveness probe depends on a shared database. Why did a dependency failure become a thundering herd of restarts, and which probe should have failed instead?

**Cause.** The webhook receiver in `edge` restarts every replica together because the liveness probe depends on a shared database. The database blip fails liveness on all pods, and the kubelet kills them.

**Change.** Take the dependency out of liveness. Liveness should mean this process is stuck. Readiness is the traffic gate if you must shed load. Confirm the Killing event says liveness.

**Guard.** A database failover does not restart this Deployment.

**Do not.** Raise the replica count so more pods restart together.

## 634

**Question.** The webhook receiver in namespace batch: every replica restarts together. The liveness probe depends on a shared database. Why did a dependency failure become a thundering herd of restarts, and which probe should have failed instead?

**Cause.** The webhook receiver in `batch` restarts every replica together because the liveness probe depends on a shared database. The database blip fails liveness on all pods, and the kubelet kills them.

**Change.** Take the dependency out of liveness. Liveness should mean this process is stuck. Readiness is the traffic gate if you must shed load. Confirm the Killing event says liveness.

**Guard.** A database failover does not restart this Deployment.

**Do not.** Raise the replica count so more pods restart together.

## 635

**Question.** The webhook receiver in namespace identity: every replica restarts together. The liveness probe depends on a shared database. Why did a dependency failure become a thundering herd of restarts, and which probe should have failed instead?

**Cause.** The webhook receiver in `identity` restarts every replica together because the liveness probe depends on a shared database. The database blip fails liveness on all pods, and the kubelet kills them.

**Change.** Take the dependency out of liveness. Liveness should mean this process is stuck. Readiness is the traffic gate if you must shed load. Confirm the Killing event says liveness.

**Guard.** A database failover does not restart this Deployment.

**Do not.** Raise the replica count so more pods restart together.

## 636

**Question.** The report exporter in namespace prod: every replica restarts together. The liveness probe depends on a shared database. Why did a dependency failure become a thundering herd of restarts, and which probe should have failed instead?

**Cause.** The report exporter in `prod` restarts every replica together because the liveness probe depends on a shared database. The database blip fails liveness on all pods, and the kubelet kills them.

**Change.** Take the dependency out of liveness. Liveness should mean this process is stuck. Readiness is the traffic gate if you must shed load. Confirm the Killing event says liveness.

**Guard.** A database failover does not restart this Deployment.

**Do not.** Raise the replica count so more pods restart together.

## 637

**Question.** The report exporter in namespace payments: every replica restarts together. The liveness probe depends on a shared database. Why did a dependency failure become a thundering herd of restarts, and which probe should have failed instead?

**Cause.** The report exporter in `payments` restarts every replica together because the liveness probe depends on a shared database. The database blip fails liveness on all pods, and the kubelet kills them.

**Change.** Take the dependency out of liveness. Liveness should mean this process is stuck. Readiness is the traffic gate if you must shed load. Confirm the Killing event says liveness.

**Guard.** A database failover does not restart this Deployment.

**Do not.** Raise the replica count so more pods restart together.

## 638

**Question.** The report exporter in namespace edge: every replica restarts together. The liveness probe depends on a shared database. Why did a dependency failure become a thundering herd of restarts, and which probe should have failed instead?

**Cause.** The report exporter in `edge` restarts every replica together because the liveness probe depends on a shared database. The database blip fails liveness on all pods, and the kubelet kills them.

**Change.** Take the dependency out of liveness. Liveness should mean this process is stuck. Readiness is the traffic gate if you must shed load. Confirm the Killing event says liveness.

**Guard.** A database failover does not restart this Deployment.

**Do not.** Raise the replica count so more pods restart together.

## 639

**Question.** The report exporter in namespace batch: every replica restarts together. The liveness probe depends on a shared database. Why did a dependency failure become a thundering herd of restarts, and which probe should have failed instead?

**Cause.** The report exporter in `batch` restarts every replica together because the liveness probe depends on a shared database. The database blip fails liveness on all pods, and the kubelet kills them.

**Change.** Take the dependency out of liveness. Liveness should mean this process is stuck. Readiness is the traffic gate if you must shed load. Confirm the Killing event says liveness.

**Guard.** A database failover does not restart this Deployment.

**Do not.** Raise the replica count so more pods restart together.

## 640

**Question.** The report exporter in namespace identity: every replica restarts together. The liveness probe depends on a shared database. Why did a dependency failure become a thundering herd of restarts, and which probe should have failed instead?

**Cause.** The report exporter in `identity` restarts every replica together because the liveness probe depends on a shared database. The database blip fails liveness on all pods, and the kubelet kills them.

**Change.** Take the dependency out of liveness. Liveness should mean this process is stuck. Readiness is the traffic gate if you must shed load. Confirm the Killing event says liveness.

**Guard.** A database failover does not restart this Deployment.

**Do not.** Raise the replica count so more pods restart together.

## 641

**Question.** The auth gateway in namespace prod: every replica restarts together. The liveness probe depends on a shared database. Why did a dependency failure become a thundering herd of restarts, and which probe should have failed instead?

**Cause.** The auth gateway in `prod` restarts every replica together because the liveness probe depends on a shared database. The database blip fails liveness on all pods, and the kubelet kills them.

**Change.** Take the dependency out of liveness. Liveness should mean this process is stuck. Readiness is the traffic gate if you must shed load. Confirm the Killing event says liveness.

**Guard.** A database failover does not restart this Deployment.

**Do not.** Raise the replica count so more pods restart together.

## 642

**Question.** The auth gateway in namespace payments: every replica restarts together. The liveness probe depends on a shared database. Why did a dependency failure become a thundering herd of restarts, and which probe should have failed instead?

**Cause.** The auth gateway in `payments` restarts every replica together because the liveness probe depends on a shared database. The database blip fails liveness on all pods, and the kubelet kills them.

**Change.** Take the dependency out of liveness. Liveness should mean this process is stuck. Readiness is the traffic gate if you must shed load. Confirm the Killing event says liveness.

**Guard.** A database failover does not restart this Deployment.

**Do not.** Raise the replica count so more pods restart together.

## 643

**Question.** The auth gateway in namespace edge: every replica restarts together. The liveness probe depends on a shared database. Why did a dependency failure become a thundering herd of restarts, and which probe should have failed instead?

**Cause.** The auth gateway in `edge` restarts every replica together because the liveness probe depends on a shared database. The database blip fails liveness on all pods, and the kubelet kills them.

**Change.** Take the dependency out of liveness. Liveness should mean this process is stuck. Readiness is the traffic gate if you must shed load. Confirm the Killing event says liveness.

**Guard.** A database failover does not restart this Deployment.

**Do not.** Raise the replica count so more pods restart together.

## 644

**Question.** The auth gateway in namespace batch: every replica restarts together. The liveness probe depends on a shared database. Why did a dependency failure become a thundering herd of restarts, and which probe should have failed instead?

**Cause.** The auth gateway in `batch` restarts every replica together because the liveness probe depends on a shared database. The database blip fails liveness on all pods, and the kubelet kills them.

**Change.** Take the dependency out of liveness. Liveness should mean this process is stuck. Readiness is the traffic gate if you must shed load. Confirm the Killing event says liveness.

**Guard.** A database failover does not restart this Deployment.

**Do not.** Raise the replica count so more pods restart together.

## 645

**Question.** The auth gateway in namespace identity: every replica restarts together. The liveness probe depends on a shared database. Why did a dependency failure become a thundering herd of restarts, and which probe should have failed instead?

**Cause.** The auth gateway in `identity` restarts every replica together because the liveness probe depends on a shared database. The database blip fails liveness on all pods, and the kubelet kills them.

**Change.** Take the dependency out of liveness. Liveness should mean this process is stuck. Readiness is the traffic gate if you must shed load. Confirm the Killing event says liveness.

**Guard.** A database failover does not restart this Deployment.

**Do not.** Raise the replica count so more pods restart together.

## 646

**Question.** The image resizer in namespace prod: every replica restarts together. The liveness probe depends on a shared database. Why did a dependency failure become a thundering herd of restarts, and which probe should have failed instead?

**Cause.** The image resizer in `prod` restarts every replica together because the liveness probe depends on a shared database. The database blip fails liveness on all pods, and the kubelet kills them.

**Change.** Take the dependency out of liveness. Liveness should mean this process is stuck. Readiness is the traffic gate if you must shed load. Confirm the Killing event says liveness.

**Guard.** A database failover does not restart this Deployment.

**Do not.** Raise the replica count so more pods restart together.

## 647

**Question.** The image resizer in namespace payments: every replica restarts together. The liveness probe depends on a shared database. Why did a dependency failure become a thundering herd of restarts, and which probe should have failed instead?

**Cause.** The image resizer in `payments` restarts every replica together because the liveness probe depends on a shared database. The database blip fails liveness on all pods, and the kubelet kills them.

**Change.** Take the dependency out of liveness. Liveness should mean this process is stuck. Readiness is the traffic gate if you must shed load. Confirm the Killing event says liveness.

**Guard.** A database failover does not restart this Deployment.

**Do not.** Raise the replica count so more pods restart together.

## 648

**Question.** The image resizer in namespace edge: every replica restarts together. The liveness probe depends on a shared database. Why did a dependency failure become a thundering herd of restarts, and which probe should have failed instead?

**Cause.** The image resizer in `edge` restarts every replica together because the liveness probe depends on a shared database. The database blip fails liveness on all pods, and the kubelet kills them.

**Change.** Take the dependency out of liveness. Liveness should mean this process is stuck. Readiness is the traffic gate if you must shed load. Confirm the Killing event says liveness.

**Guard.** A database failover does not restart this Deployment.

**Do not.** Raise the replica count so more pods restart together.

## 649

**Question.** The image resizer in namespace batch: every replica restarts together. The liveness probe depends on a shared database. Why did a dependency failure become a thundering herd of restarts, and which probe should have failed instead?

**Cause.** The image resizer in `batch` restarts every replica together because the liveness probe depends on a shared database. The database blip fails liveness on all pods, and the kubelet kills them.

**Change.** Take the dependency out of liveness. Liveness should mean this process is stuck. Readiness is the traffic gate if you must shed load. Confirm the Killing event says liveness.

**Guard.** A database failover does not restart this Deployment.

**Do not.** Raise the replica count so more pods restart together.

## 650

**Question.** The image resizer in namespace identity: every replica restarts together. The liveness probe depends on a shared database. Why did a dependency failure become a thundering herd of restarts, and which probe should have failed instead?

**Cause.** The image resizer in `identity` restarts every replica together because the liveness probe depends on a shared database. The database blip fails liveness on all pods, and the kubelet kills them.

**Change.** Take the dependency out of liveness. Liveness should mean this process is stuck. Readiness is the traffic gate if you must shed load. Confirm the Killing event says liveness.

**Guard.** A database failover does not restart this Deployment.

**Do not.** Raise the replica count so more pods restart together.

## 651

**Question.** The billing consumer in namespace prod: every replica restarts together. The liveness probe depends on a shared database. Why did a dependency failure become a thundering herd of restarts, and which probe should have failed instead?

**Cause.** The billing consumer in `prod` restarts every replica together because the liveness probe depends on a shared database. The database blip fails liveness on all pods, and the kubelet kills them.

**Change.** Take the dependency out of liveness. Liveness should mean this process is stuck. Readiness is the traffic gate if you must shed load. Confirm the Killing event says liveness.

**Guard.** A database failover does not restart this Deployment.

**Do not.** Raise the replica count so more pods restart together.

## 652

**Question.** The billing consumer in namespace payments: every replica restarts together. The liveness probe depends on a shared database. Why did a dependency failure become a thundering herd of restarts, and which probe should have failed instead?

**Cause.** The billing consumer in `payments` restarts every replica together because the liveness probe depends on a shared database. The database blip fails liveness on all pods, and the kubelet kills them.

**Change.** Take the dependency out of liveness. Liveness should mean this process is stuck. Readiness is the traffic gate if you must shed load. Confirm the Killing event says liveness.

**Guard.** A database failover does not restart this Deployment.

**Do not.** Raise the replica count so more pods restart together.

## 653

**Question.** The billing consumer in namespace edge: every replica restarts together. The liveness probe depends on a shared database. Why did a dependency failure become a thundering herd of restarts, and which probe should have failed instead?

**Cause.** The billing consumer in `edge` restarts every replica together because the liveness probe depends on a shared database. The database blip fails liveness on all pods, and the kubelet kills them.

**Change.** Take the dependency out of liveness. Liveness should mean this process is stuck. Readiness is the traffic gate if you must shed load. Confirm the Killing event says liveness.

**Guard.** A database failover does not restart this Deployment.

**Do not.** Raise the replica count so more pods restart together.

## 654

**Question.** The billing consumer in namespace batch: every replica restarts together. The liveness probe depends on a shared database. Why did a dependency failure become a thundering herd of restarts, and which probe should have failed instead?

**Cause.** The billing consumer in `batch` restarts every replica together because the liveness probe depends on a shared database. The database blip fails liveness on all pods, and the kubelet kills them.

**Change.** Take the dependency out of liveness. Liveness should mean this process is stuck. Readiness is the traffic gate if you must shed load. Confirm the Killing event says liveness.

**Guard.** A database failover does not restart this Deployment.

**Do not.** Raise the replica count so more pods restart together.

## 655

**Question.** The billing consumer in namespace identity: every replica restarts together. The liveness probe depends on a shared database. Why did a dependency failure become a thundering herd of restarts, and which probe should have failed instead?

**Cause.** The billing consumer in `identity` restarts every replica together because the liveness probe depends on a shared database. The database blip fails liveness on all pods, and the kubelet kills them.

**Change.** Take the dependency out of liveness. Liveness should mean this process is stuck. Readiness is the traffic gate if you must shed load. Confirm the Killing event says liveness.

**Guard.** A database failover does not restart this Deployment.

**Do not.** Raise the replica count so more pods restart together.

## 656

**Question.** The notification sender in namespace prod: every replica restarts together. The liveness probe depends on a shared database. Why did a dependency failure become a thundering herd of restarts, and which probe should have failed instead?

**Cause.** The notification sender in `prod` restarts every replica together because the liveness probe depends on a shared database. The database blip fails liveness on all pods, and the kubelet kills them.

**Change.** Take the dependency out of liveness. Liveness should mean this process is stuck. Readiness is the traffic gate if you must shed load. Confirm the Killing event says liveness.

**Guard.** A database failover does not restart this Deployment.

**Do not.** Raise the replica count so more pods restart together.

## 657

**Question.** The notification sender in namespace payments: every replica restarts together. The liveness probe depends on a shared database. Why did a dependency failure become a thundering herd of restarts, and which probe should have failed instead?

**Cause.** The notification sender in `payments` restarts every replica together because the liveness probe depends on a shared database. The database blip fails liveness on all pods, and the kubelet kills them.

**Change.** Take the dependency out of liveness. Liveness should mean this process is stuck. Readiness is the traffic gate if you must shed load. Confirm the Killing event says liveness.

**Guard.** A database failover does not restart this Deployment.

**Do not.** Raise the replica count so more pods restart together.

## 658

**Question.** The notification sender in namespace edge: every replica restarts together. The liveness probe depends on a shared database. Why did a dependency failure become a thundering herd of restarts, and which probe should have failed instead?

**Cause.** The notification sender in `edge` restarts every replica together because the liveness probe depends on a shared database. The database blip fails liveness on all pods, and the kubelet kills them.

**Change.** Take the dependency out of liveness. Liveness should mean this process is stuck. Readiness is the traffic gate if you must shed load. Confirm the Killing event says liveness.

**Guard.** A database failover does not restart this Deployment.

**Do not.** Raise the replica count so more pods restart together.

## 659

**Question.** The notification sender in namespace batch: every replica restarts together. The liveness probe depends on a shared database. Why did a dependency failure become a thundering herd of restarts, and which probe should have failed instead?

**Cause.** The notification sender in `batch` restarts every replica together because the liveness probe depends on a shared database. The database blip fails liveness on all pods, and the kubelet kills them.

**Change.** Take the dependency out of liveness. Liveness should mean this process is stuck. Readiness is the traffic gate if you must shed load. Confirm the Killing event says liveness.

**Guard.** A database failover does not restart this Deployment.

**Do not.** Raise the replica count so more pods restart together.

## 660

**Question.** The notification sender in namespace identity: every replica restarts together. The liveness probe depends on a shared database. Why did a dependency failure become a thundering herd of restarts, and which probe should have failed instead?

**Cause.** The notification sender in `identity` restarts every replica together because the liveness probe depends on a shared database. The database blip fails liveness on all pods, and the kubelet kills them.

**Change.** Take the dependency out of liveness. Liveness should mean this process is stuck. Readiness is the traffic gate if you must shed load. Confirm the Killing event says liveness.

**Guard.** A database failover does not restart this Deployment.

**Do not.** Raise the replica count so more pods restart together.

## 661

**Question.** The graphql gateway in namespace prod: every replica restarts together. The liveness probe depends on a shared database. Why did a dependency failure become a thundering herd of restarts, and which probe should have failed instead?

**Cause.** The graphql gateway in `prod` restarts every replica together because the liveness probe depends on a shared database. The database blip fails liveness on all pods, and the kubelet kills them.

**Change.** Take the dependency out of liveness. Liveness should mean this process is stuck. Readiness is the traffic gate if you must shed load. Confirm the Killing event says liveness.

**Guard.** A database failover does not restart this Deployment.

**Do not.** Raise the replica count so more pods restart together.

## 662

**Question.** The graphql gateway in namespace payments: every replica restarts together. The liveness probe depends on a shared database. Why did a dependency failure become a thundering herd of restarts, and which probe should have failed instead?

**Cause.** The graphql gateway in `payments` restarts every replica together because the liveness probe depends on a shared database. The database blip fails liveness on all pods, and the kubelet kills them.

**Change.** Take the dependency out of liveness. Liveness should mean this process is stuck. Readiness is the traffic gate if you must shed load. Confirm the Killing event says liveness.

**Guard.** A database failover does not restart this Deployment.

**Do not.** Raise the replica count so more pods restart together.

## 663

**Question.** The graphql gateway in namespace edge: every replica restarts together. The liveness probe depends on a shared database. Why did a dependency failure become a thundering herd of restarts, and which probe should have failed instead?

**Cause.** The graphql gateway in `edge` restarts every replica together because the liveness probe depends on a shared database. The database blip fails liveness on all pods, and the kubelet kills them.

**Change.** Take the dependency out of liveness. Liveness should mean this process is stuck. Readiness is the traffic gate if you must shed load. Confirm the Killing event says liveness.

**Guard.** A database failover does not restart this Deployment.

**Do not.** Raise the replica count so more pods restart together.

## 664

**Question.** The graphql gateway in namespace batch: every replica restarts together. The liveness probe depends on a shared database. Why did a dependency failure become a thundering herd of restarts, and which probe should have failed instead?

**Cause.** The graphql gateway in `batch` restarts every replica together because the liveness probe depends on a shared database. The database blip fails liveness on all pods, and the kubelet kills them.

**Change.** Take the dependency out of liveness. Liveness should mean this process is stuck. Readiness is the traffic gate if you must shed load. Confirm the Killing event says liveness.

**Guard.** A database failover does not restart this Deployment.

**Do not.** Raise the replica count so more pods restart together.

## 665

**Question.** The graphql gateway in namespace identity: every replica restarts together. The liveness probe depends on a shared database. Why did a dependency failure become a thundering herd of restarts, and which probe should have failed instead?

**Cause.** The graphql gateway in `identity` restarts every replica together because the liveness probe depends on a shared database. The database blip fails liveness on all pods, and the kubelet kills them.

**Change.** Take the dependency out of liveness. Liveness should mean this process is stuck. Readiness is the traffic gate if you must shed load. Confirm the Killing event says liveness.

**Guard.** A database failover does not restart this Deployment.

**Do not.** Raise the replica count so more pods restart together.

## 666

**Question.** The feature-flag service in namespace prod: every replica restarts together. The liveness probe depends on a shared database. Why did a dependency failure become a thundering herd of restarts, and which probe should have failed instead?

**Cause.** The feature-flag service in `prod` restarts every replica together because the liveness probe depends on a shared database. The database blip fails liveness on all pods, and the kubelet kills them.

**Change.** Take the dependency out of liveness. Liveness should mean this process is stuck. Readiness is the traffic gate if you must shed load. Confirm the Killing event says liveness.

**Guard.** A database failover does not restart this Deployment.

**Do not.** Raise the replica count so more pods restart together.

## 667

**Question.** The feature-flag service in namespace payments: every replica restarts together. The liveness probe depends on a shared database. Why did a dependency failure become a thundering herd of restarts, and which probe should have failed instead?

**Cause.** The feature-flag service in `payments` restarts every replica together because the liveness probe depends on a shared database. The database blip fails liveness on all pods, and the kubelet kills them.

**Change.** Take the dependency out of liveness. Liveness should mean this process is stuck. Readiness is the traffic gate if you must shed load. Confirm the Killing event says liveness.

**Guard.** A database failover does not restart this Deployment.

**Do not.** Raise the replica count so more pods restart together.

## 668

**Question.** The feature-flag service in namespace edge: every replica restarts together. The liveness probe depends on a shared database. Why did a dependency failure become a thundering herd of restarts, and which probe should have failed instead?

**Cause.** The feature-flag service in `edge` restarts every replica together because the liveness probe depends on a shared database. The database blip fails liveness on all pods, and the kubelet kills them.

**Change.** Take the dependency out of liveness. Liveness should mean this process is stuck. Readiness is the traffic gate if you must shed load. Confirm the Killing event says liveness.

**Guard.** A database failover does not restart this Deployment.

**Do not.** Raise the replica count so more pods restart together.

## 669

**Question.** The feature-flag service in namespace batch: every replica restarts together. The liveness probe depends on a shared database. Why did a dependency failure become a thundering herd of restarts, and which probe should have failed instead?

**Cause.** The feature-flag service in `batch` restarts every replica together because the liveness probe depends on a shared database. The database blip fails liveness on all pods, and the kubelet kills them.

**Change.** Take the dependency out of liveness. Liveness should mean this process is stuck. Readiness is the traffic gate if you must shed load. Confirm the Killing event says liveness.

**Guard.** A database failover does not restart this Deployment.

**Do not.** Raise the replica count so more pods restart together.

## 670

**Question.** The feature-flag service in namespace identity: every replica restarts together. The liveness probe depends on a shared database. Why did a dependency failure become a thundering herd of restarts, and which probe should have failed instead?

**Cause.** The feature-flag service in `identity` restarts every replica together because the liveness probe depends on a shared database. The database blip fails liveness on all pods, and the kubelet kills them.

**Change.** Take the dependency out of liveness. Liveness should mean this process is stuck. Readiness is the traffic gate if you must shed load. Confirm the Killing event says liveness.

**Guard.** A database failover does not restart this Deployment.

**Do not.** Raise the replica count so more pods restart together.

## 671

**Question.** The audit logger in namespace prod: every replica restarts together. The liveness probe depends on a shared database. Why did a dependency failure become a thundering herd of restarts, and which probe should have failed instead?

**Cause.** The audit logger in `prod` restarts every replica together because the liveness probe depends on a shared database. The database blip fails liveness on all pods, and the kubelet kills them.

**Change.** Take the dependency out of liveness. Liveness should mean this process is stuck. Readiness is the traffic gate if you must shed load. Confirm the Killing event says liveness.

**Guard.** A database failover does not restart this Deployment.

**Do not.** Raise the replica count so more pods restart together.

## 672

**Question.** The audit logger in namespace payments: every replica restarts together. The liveness probe depends on a shared database. Why did a dependency failure become a thundering herd of restarts, and which probe should have failed instead?

**Cause.** The audit logger in `payments` restarts every replica together because the liveness probe depends on a shared database. The database blip fails liveness on all pods, and the kubelet kills them.

**Change.** Take the dependency out of liveness. Liveness should mean this process is stuck. Readiness is the traffic gate if you must shed load. Confirm the Killing event says liveness.

**Guard.** A database failover does not restart this Deployment.

**Do not.** Raise the replica count so more pods restart together.

## 673

**Question.** The audit logger in namespace edge: every replica restarts together. The liveness probe depends on a shared database. Why did a dependency failure become a thundering herd of restarts, and which probe should have failed instead?

**Cause.** The audit logger in `edge` restarts every replica together because the liveness probe depends on a shared database. The database blip fails liveness on all pods, and the kubelet kills them.

**Change.** Take the dependency out of liveness. Liveness should mean this process is stuck. Readiness is the traffic gate if you must shed load. Confirm the Killing event says liveness.

**Guard.** A database failover does not restart this Deployment.

**Do not.** Raise the replica count so more pods restart together.

## 674

**Question.** The audit logger in namespace batch: every replica restarts together. The liveness probe depends on a shared database. Why did a dependency failure become a thundering herd of restarts, and which probe should have failed instead?

**Cause.** The audit logger in `batch` restarts every replica together because the liveness probe depends on a shared database. The database blip fails liveness on all pods, and the kubelet kills them.

**Change.** Take the dependency out of liveness. Liveness should mean this process is stuck. Readiness is the traffic gate if you must shed load. Confirm the Killing event says liveness.

**Guard.** A database failover does not restart this Deployment.

**Do not.** Raise the replica count so more pods restart together.

## 675

**Question.** The audit logger in namespace identity: every replica restarts together. The liveness probe depends on a shared database. Why did a dependency failure become a thundering herd of restarts, and which probe should have failed instead?

**Cause.** The audit logger in `identity` restarts every replica together because the liveness probe depends on a shared database. The database blip fails liveness on all pods, and the kubelet kills them.

**Change.** Take the dependency out of liveness. Liveness should mean this process is stuck. Readiness is the traffic gate if you must shed load. Confirm the Killing event says liveness.

**Guard.** A database failover does not restart this Deployment.

**Do not.** Raise the replica count so more pods restart together.

## 676

**Question.** The pdf renderer in namespace prod: every replica restarts together. The liveness probe depends on a shared database. Why did a dependency failure become a thundering herd of restarts, and which probe should have failed instead?

**Cause.** The pdf renderer in `prod` restarts every replica together because the liveness probe depends on a shared database. The database blip fails liveness on all pods, and the kubelet kills them.

**Change.** Take the dependency out of liveness. Liveness should mean this process is stuck. Readiness is the traffic gate if you must shed load. Confirm the Killing event says liveness.

**Guard.** A database failover does not restart this Deployment.

**Do not.** Raise the replica count so more pods restart together.

## 677

**Question.** The pdf renderer in namespace payments: every replica restarts together. The liveness probe depends on a shared database. Why did a dependency failure become a thundering herd of restarts, and which probe should have failed instead?

**Cause.** The pdf renderer in `payments` restarts every replica together because the liveness probe depends on a shared database. The database blip fails liveness on all pods, and the kubelet kills them.

**Change.** Take the dependency out of liveness. Liveness should mean this process is stuck. Readiness is the traffic gate if you must shed load. Confirm the Killing event says liveness.

**Guard.** A database failover does not restart this Deployment.

**Do not.** Raise the replica count so more pods restart together.

## 678

**Question.** The pdf renderer in namespace edge: every replica restarts together. The liveness probe depends on a shared database. Why did a dependency failure become a thundering herd of restarts, and which probe should have failed instead?

**Cause.** The pdf renderer in `edge` restarts every replica together because the liveness probe depends on a shared database. The database blip fails liveness on all pods, and the kubelet kills them.

**Change.** Take the dependency out of liveness. Liveness should mean this process is stuck. Readiness is the traffic gate if you must shed load. Confirm the Killing event says liveness.

**Guard.** A database failover does not restart this Deployment.

**Do not.** Raise the replica count so more pods restart together.

## 679

**Question.** The pdf renderer in namespace batch: every replica restarts together. The liveness probe depends on a shared database. Why did a dependency failure become a thundering herd of restarts, and which probe should have failed instead?

**Cause.** The pdf renderer in `batch` restarts every replica together because the liveness probe depends on a shared database. The database blip fails liveness on all pods, and the kubelet kills them.

**Change.** Take the dependency out of liveness. Liveness should mean this process is stuck. Readiness is the traffic gate if you must shed load. Confirm the Killing event says liveness.

**Guard.** A database failover does not restart this Deployment.

**Do not.** Raise the replica count so more pods restart together.

## 680

**Question.** The pdf renderer in namespace identity: every replica restarts together. The liveness probe depends on a shared database. Why did a dependency failure become a thundering herd of restarts, and which probe should have failed instead?

**Cause.** The pdf renderer in `identity` restarts every replica together because the liveness probe depends on a shared database. The database blip fails liveness on all pods, and the kubelet kills them.

**Change.** Take the dependency out of liveness. Liveness should mean this process is stuck. Readiness is the traffic gate if you must shed load. Confirm the Killing event says liveness.

**Guard.** A database failover does not restart this Deployment.

**Do not.** Raise the replica count so more pods restart together.

## 681

**Question.** The catalog API in namespace prod: every replica restarts together. The liveness probe depends on a shared database. Why did a dependency failure become a thundering herd of restarts, and which probe should have failed instead?

**Cause.** The catalog API in `prod` restarts every replica together because the liveness probe depends on a shared database. The database blip fails liveness on all pods, and the kubelet kills them.

**Change.** Take the dependency out of liveness. Liveness should mean this process is stuck. Readiness is the traffic gate if you must shed load. Confirm the Killing event says liveness.

**Guard.** A database failover does not restart this Deployment.

**Do not.** Raise the replica count so more pods restart together.

## 682

**Question.** The catalog API in namespace payments: every replica restarts together. The liveness probe depends on a shared database. Why did a dependency failure become a thundering herd of restarts, and which probe should have failed instead?

**Cause.** The catalog API in `payments` restarts every replica together because the liveness probe depends on a shared database. The database blip fails liveness on all pods, and the kubelet kills them.

**Change.** Take the dependency out of liveness. Liveness should mean this process is stuck. Readiness is the traffic gate if you must shed load. Confirm the Killing event says liveness.

**Guard.** A database failover does not restart this Deployment.

**Do not.** Raise the replica count so more pods restart together.

## 683

**Question.** The catalog API in namespace edge: every replica restarts together. The liveness probe depends on a shared database. Why did a dependency failure become a thundering herd of restarts, and which probe should have failed instead?

**Cause.** The catalog API in `edge` restarts every replica together because the liveness probe depends on a shared database. The database blip fails liveness on all pods, and the kubelet kills them.

**Change.** Take the dependency out of liveness. Liveness should mean this process is stuck. Readiness is the traffic gate if you must shed load. Confirm the Killing event says liveness.

**Guard.** A database failover does not restart this Deployment.

**Do not.** Raise the replica count so more pods restart together.

## 684

**Question.** The catalog API in namespace batch: every replica restarts together. The liveness probe depends on a shared database. Why did a dependency failure become a thundering herd of restarts, and which probe should have failed instead?

**Cause.** The catalog API in `batch` restarts every replica together because the liveness probe depends on a shared database. The database blip fails liveness on all pods, and the kubelet kills them.

**Change.** Take the dependency out of liveness. Liveness should mean this process is stuck. Readiness is the traffic gate if you must shed load. Confirm the Killing event says liveness.

**Guard.** A database failover does not restart this Deployment.

**Do not.** Raise the replica count so more pods restart together.

## 685

**Question.** The catalog API in namespace identity: every replica restarts together. The liveness probe depends on a shared database. Why did a dependency failure become a thundering herd of restarts, and which probe should have failed instead?

**Cause.** The catalog API in `identity` restarts every replica together because the liveness probe depends on a shared database. The database blip fails liveness on all pods, and the kubelet kills them.

**Change.** Take the dependency out of liveness. Liveness should mean this process is stuck. Readiness is the traffic gate if you must shed load. Confirm the Killing event says liveness.

**Guard.** A database failover does not restart this Deployment.

**Do not.** Raise the replica count so more pods restart together.

## 686

**Question.** The checkout API in namespace prod: the rollout never becomes ready. The new image listens on 8080 and the probe still uses 80. Which event text shows the probe port, and why is the old ReplicaSet still the one taking traffic?

**Cause.** The checkout API in `prod` listens on 8080 and the probe still uses 80. New pods fail readiness. The old ReplicaSet stays in service, which is why some users are fine and the rollout never finishes.

**Change.** Change the probe port to 8080. kubectl describe shows the probe failure on the new pods. Do not delete the old ReplicaSet.

**Guard.** The probe port is tested against the image that is being rolled.

**Do not.** Delete the working old pods to force the new ones to take traffic.

## 687

**Question.** The checkout API in namespace payments: the rollout never becomes ready. The new image listens on 8080 and the probe still uses 80. Which event text shows the probe port, and why is the old ReplicaSet still the one taking traffic?

**Cause.** The checkout API in `payments` listens on 8080 and the probe still uses 80. New pods fail readiness. The old ReplicaSet stays in service, which is why some users are fine and the rollout never finishes.

**Change.** Change the probe port to 8080. kubectl describe shows the probe failure on the new pods. Do not delete the old ReplicaSet.

**Guard.** The probe port is tested against the image that is being rolled.

**Do not.** Delete the working old pods to force the new ones to take traffic.

## 688

**Question.** The checkout API in namespace edge: the rollout never becomes ready. The new image listens on 8080 and the probe still uses 80. Which event text shows the probe port, and why is the old ReplicaSet still the one taking traffic?

**Cause.** The checkout API in `edge` listens on 8080 and the probe still uses 80. New pods fail readiness. The old ReplicaSet stays in service, which is why some users are fine and the rollout never finishes.

**Change.** Change the probe port to 8080. kubectl describe shows the probe failure on the new pods. Do not delete the old ReplicaSet.

**Guard.** The probe port is tested against the image that is being rolled.

**Do not.** Delete the working old pods to force the new ones to take traffic.

## 689

**Question.** The checkout API in namespace batch: the rollout never becomes ready. The new image listens on 8080 and the probe still uses 80. Which event text shows the probe port, and why is the old ReplicaSet still the one taking traffic?

**Cause.** The checkout API in `batch` listens on 8080 and the probe still uses 80. New pods fail readiness. The old ReplicaSet stays in service, which is why some users are fine and the rollout never finishes.

**Change.** Change the probe port to 8080. kubectl describe shows the probe failure on the new pods. Do not delete the old ReplicaSet.

**Guard.** The probe port is tested against the image that is being rolled.

**Do not.** Delete the working old pods to force the new ones to take traffic.

## 690

**Question.** The checkout API in namespace identity: the rollout never becomes ready. The new image listens on 8080 and the probe still uses 80. Which event text shows the probe port, and why is the old ReplicaSet still the one taking traffic?

**Cause.** The checkout API in `identity` listens on 8080 and the probe still uses 80. New pods fail readiness. The old ReplicaSet stays in service, which is why some users are fine and the rollout never finishes.

**Change.** Change the probe port to 8080. kubectl describe shows the probe failure on the new pods. Do not delete the old ReplicaSet.

**Guard.** The probe port is tested against the image that is being rolled.

**Do not.** Delete the working old pods to force the new ones to take traffic.

## 691

**Question.** The invoice worker in namespace prod: the rollout never becomes ready. The new image listens on 8080 and the probe still uses 80. Which event text shows the probe port, and why is the old ReplicaSet still the one taking traffic?

**Cause.** The invoice worker in `prod` listens on 8080 and the probe still uses 80. New pods fail readiness. The old ReplicaSet stays in service, which is why some users are fine and the rollout never finishes.

**Change.** Change the probe port to 8080. kubectl describe shows the probe failure on the new pods. Do not delete the old ReplicaSet.

**Guard.** The probe port is tested against the image that is being rolled.

**Do not.** Delete the working old pods to force the new ones to take traffic.

## 692

**Question.** The invoice worker in namespace payments: the rollout never becomes ready. The new image listens on 8080 and the probe still uses 80. Which event text shows the probe port, and why is the old ReplicaSet still the one taking traffic?

**Cause.** The invoice worker in `payments` listens on 8080 and the probe still uses 80. New pods fail readiness. The old ReplicaSet stays in service, which is why some users are fine and the rollout never finishes.

**Change.** Change the probe port to 8080. kubectl describe shows the probe failure on the new pods. Do not delete the old ReplicaSet.

**Guard.** The probe port is tested against the image that is being rolled.

**Do not.** Delete the working old pods to force the new ones to take traffic.

## 693

**Question.** The invoice worker in namespace edge: the rollout never becomes ready. The new image listens on 8080 and the probe still uses 80. Which event text shows the probe port, and why is the old ReplicaSet still the one taking traffic?

**Cause.** The invoice worker in `edge` listens on 8080 and the probe still uses 80. New pods fail readiness. The old ReplicaSet stays in service, which is why some users are fine and the rollout never finishes.

**Change.** Change the probe port to 8080. kubectl describe shows the probe failure on the new pods. Do not delete the old ReplicaSet.

**Guard.** The probe port is tested against the image that is being rolled.

**Do not.** Delete the working old pods to force the new ones to take traffic.

## 694

**Question.** The invoice worker in namespace batch: the rollout never becomes ready. The new image listens on 8080 and the probe still uses 80. Which event text shows the probe port, and why is the old ReplicaSet still the one taking traffic?

**Cause.** The invoice worker in `batch` listens on 8080 and the probe still uses 80. New pods fail readiness. The old ReplicaSet stays in service, which is why some users are fine and the rollout never finishes.

**Change.** Change the probe port to 8080. kubectl describe shows the probe failure on the new pods. Do not delete the old ReplicaSet.

**Guard.** The probe port is tested against the image that is being rolled.

**Do not.** Delete the working old pods to force the new ones to take traffic.

## 695

**Question.** The invoice worker in namespace identity: the rollout never becomes ready. The new image listens on 8080 and the probe still uses 80. Which event text shows the probe port, and why is the old ReplicaSet still the one taking traffic?

**Cause.** The invoice worker in `identity` listens on 8080 and the probe still uses 80. New pods fail readiness. The old ReplicaSet stays in service, which is why some users are fine and the rollout never finishes.

**Change.** Change the probe port to 8080. kubectl describe shows the probe failure on the new pods. Do not delete the old ReplicaSet.

**Guard.** The probe port is tested against the image that is being rolled.

**Do not.** Delete the working old pods to force the new ones to take traffic.

## 696

**Question.** The session service in namespace prod: the rollout never becomes ready. The new image listens on 8080 and the probe still uses 80. Which event text shows the probe port, and why is the old ReplicaSet still the one taking traffic?

**Cause.** The session service in `prod` listens on 8080 and the probe still uses 80. New pods fail readiness. The old ReplicaSet stays in service, which is why some users are fine and the rollout never finishes.

**Change.** Change the probe port to 8080. kubectl describe shows the probe failure on the new pods. Do not delete the old ReplicaSet.

**Guard.** The probe port is tested against the image that is being rolled.

**Do not.** Delete the working old pods to force the new ones to take traffic.

## 697

**Question.** The session service in namespace payments: the rollout never becomes ready. The new image listens on 8080 and the probe still uses 80. Which event text shows the probe port, and why is the old ReplicaSet still the one taking traffic?

**Cause.** The session service in `payments` listens on 8080 and the probe still uses 80. New pods fail readiness. The old ReplicaSet stays in service, which is why some users are fine and the rollout never finishes.

**Change.** Change the probe port to 8080. kubectl describe shows the probe failure on the new pods. Do not delete the old ReplicaSet.

**Guard.** The probe port is tested against the image that is being rolled.

**Do not.** Delete the working old pods to force the new ones to take traffic.

## 698

**Question.** The session service in namespace edge: the rollout never becomes ready. The new image listens on 8080 and the probe still uses 80. Which event text shows the probe port, and why is the old ReplicaSet still the one taking traffic?

**Cause.** The session service in `edge` listens on 8080 and the probe still uses 80. New pods fail readiness. The old ReplicaSet stays in service, which is why some users are fine and the rollout never finishes.

**Change.** Change the probe port to 8080. kubectl describe shows the probe failure on the new pods. Do not delete the old ReplicaSet.

**Guard.** The probe port is tested against the image that is being rolled.

**Do not.** Delete the working old pods to force the new ones to take traffic.

## 699

**Question.** The session service in namespace batch: the rollout never becomes ready. The new image listens on 8080 and the probe still uses 80. Which event text shows the probe port, and why is the old ReplicaSet still the one taking traffic?

**Cause.** The session service in `batch` listens on 8080 and the probe still uses 80. New pods fail readiness. The old ReplicaSet stays in service, which is why some users are fine and the rollout never finishes.

**Change.** Change the probe port to 8080. kubectl describe shows the probe failure on the new pods. Do not delete the old ReplicaSet.

**Guard.** The probe port is tested against the image that is being rolled.

**Do not.** Delete the working old pods to force the new ones to take traffic.

## 700

**Question.** The session service in namespace identity: the rollout never becomes ready. The new image listens on 8080 and the probe still uses 80. Which event text shows the probe port, and why is the old ReplicaSet still the one taking traffic?

**Cause.** The session service in `identity` listens on 8080 and the probe still uses 80. New pods fail readiness. The old ReplicaSet stays in service, which is why some users are fine and the rollout never finishes.

**Change.** Change the probe port to 8080. kubectl describe shows the probe failure on the new pods. Do not delete the old ReplicaSet.

**Guard.** The probe port is tested against the image that is being rolled.

**Do not.** Delete the working old pods to force the new ones to take traffic.

## 701

**Question.** The search indexer in namespace prod: the rollout never becomes ready. The new image listens on 8080 and the probe still uses 80. Which event text shows the probe port, and why is the old ReplicaSet still the one taking traffic?

**Cause.** The search indexer in `prod` listens on 8080 and the probe still uses 80. New pods fail readiness. The old ReplicaSet stays in service, which is why some users are fine and the rollout never finishes.

**Change.** Change the probe port to 8080. kubectl describe shows the probe failure on the new pods. Do not delete the old ReplicaSet.

**Guard.** The probe port is tested against the image that is being rolled.

**Do not.** Delete the working old pods to force the new ones to take traffic.

## 702

**Question.** The search indexer in namespace payments: the rollout never becomes ready. The new image listens on 8080 and the probe still uses 80. Which event text shows the probe port, and why is the old ReplicaSet still the one taking traffic?

**Cause.** The search indexer in `payments` listens on 8080 and the probe still uses 80. New pods fail readiness. The old ReplicaSet stays in service, which is why some users are fine and the rollout never finishes.

**Change.** Change the probe port to 8080. kubectl describe shows the probe failure on the new pods. Do not delete the old ReplicaSet.

**Guard.** The probe port is tested against the image that is being rolled.

**Do not.** Delete the working old pods to force the new ones to take traffic.

## 703

**Question.** The search indexer in namespace edge: the rollout never becomes ready. The new image listens on 8080 and the probe still uses 80. Which event text shows the probe port, and why is the old ReplicaSet still the one taking traffic?

**Cause.** The search indexer in `edge` listens on 8080 and the probe still uses 80. New pods fail readiness. The old ReplicaSet stays in service, which is why some users are fine and the rollout never finishes.

**Change.** Change the probe port to 8080. kubectl describe shows the probe failure on the new pods. Do not delete the old ReplicaSet.

**Guard.** The probe port is tested against the image that is being rolled.

**Do not.** Delete the working old pods to force the new ones to take traffic.

## 704

**Question.** The search indexer in namespace batch: the rollout never becomes ready. The new image listens on 8080 and the probe still uses 80. Which event text shows the probe port, and why is the old ReplicaSet still the one taking traffic?

**Cause.** The search indexer in `batch` listens on 8080 and the probe still uses 80. New pods fail readiness. The old ReplicaSet stays in service, which is why some users are fine and the rollout never finishes.

**Change.** Change the probe port to 8080. kubectl describe shows the probe failure on the new pods. Do not delete the old ReplicaSet.

**Guard.** The probe port is tested against the image that is being rolled.

**Do not.** Delete the working old pods to force the new ones to take traffic.

## 705

**Question.** The search indexer in namespace identity: the rollout never becomes ready. The new image listens on 8080 and the probe still uses 80. Which event text shows the probe port, and why is the old ReplicaSet still the one taking traffic?

**Cause.** The search indexer in `identity` listens on 8080 and the probe still uses 80. New pods fail readiness. The old ReplicaSet stays in service, which is why some users are fine and the rollout never finishes.

**Change.** Change the probe port to 8080. kubectl describe shows the probe failure on the new pods. Do not delete the old ReplicaSet.

**Guard.** The probe port is tested against the image that is being rolled.

**Do not.** Delete the working old pods to force the new ones to take traffic.

## 706

**Question.** The webhook receiver in namespace prod: the rollout never becomes ready. The new image listens on 8080 and the probe still uses 80. Which event text shows the probe port, and why is the old ReplicaSet still the one taking traffic?

**Cause.** The webhook receiver in `prod` listens on 8080 and the probe still uses 80. New pods fail readiness. The old ReplicaSet stays in service, which is why some users are fine and the rollout never finishes.

**Change.** Change the probe port to 8080. kubectl describe shows the probe failure on the new pods. Do not delete the old ReplicaSet.

**Guard.** The probe port is tested against the image that is being rolled.

**Do not.** Delete the working old pods to force the new ones to take traffic.

## 707

**Question.** The webhook receiver in namespace payments: the rollout never becomes ready. The new image listens on 8080 and the probe still uses 80. Which event text shows the probe port, and why is the old ReplicaSet still the one taking traffic?

**Cause.** The webhook receiver in `payments` listens on 8080 and the probe still uses 80. New pods fail readiness. The old ReplicaSet stays in service, which is why some users are fine and the rollout never finishes.

**Change.** Change the probe port to 8080. kubectl describe shows the probe failure on the new pods. Do not delete the old ReplicaSet.

**Guard.** The probe port is tested against the image that is being rolled.

**Do not.** Delete the working old pods to force the new ones to take traffic.

## 708

**Question.** The webhook receiver in namespace edge: the rollout never becomes ready. The new image listens on 8080 and the probe still uses 80. Which event text shows the probe port, and why is the old ReplicaSet still the one taking traffic?

**Cause.** The webhook receiver in `edge` listens on 8080 and the probe still uses 80. New pods fail readiness. The old ReplicaSet stays in service, which is why some users are fine and the rollout never finishes.

**Change.** Change the probe port to 8080. kubectl describe shows the probe failure on the new pods. Do not delete the old ReplicaSet.

**Guard.** The probe port is tested against the image that is being rolled.

**Do not.** Delete the working old pods to force the new ones to take traffic.

## 709

**Question.** The webhook receiver in namespace batch: the rollout never becomes ready. The new image listens on 8080 and the probe still uses 80. Which event text shows the probe port, and why is the old ReplicaSet still the one taking traffic?

**Cause.** The webhook receiver in `batch` listens on 8080 and the probe still uses 80. New pods fail readiness. The old ReplicaSet stays in service, which is why some users are fine and the rollout never finishes.

**Change.** Change the probe port to 8080. kubectl describe shows the probe failure on the new pods. Do not delete the old ReplicaSet.

**Guard.** The probe port is tested against the image that is being rolled.

**Do not.** Delete the working old pods to force the new ones to take traffic.

## 710

**Question.** The webhook receiver in namespace identity: the rollout never becomes ready. The new image listens on 8080 and the probe still uses 80. Which event text shows the probe port, and why is the old ReplicaSet still the one taking traffic?

**Cause.** The webhook receiver in `identity` listens on 8080 and the probe still uses 80. New pods fail readiness. The old ReplicaSet stays in service, which is why some users are fine and the rollout never finishes.

**Change.** Change the probe port to 8080. kubectl describe shows the probe failure on the new pods. Do not delete the old ReplicaSet.

**Guard.** The probe port is tested against the image that is being rolled.

**Do not.** Delete the working old pods to force the new ones to take traffic.

## 711

**Question.** The report exporter in namespace prod: the rollout never becomes ready. The new image listens on 8080 and the probe still uses 80. Which event text shows the probe port, and why is the old ReplicaSet still the one taking traffic?

**Cause.** The report exporter in `prod` listens on 8080 and the probe still uses 80. New pods fail readiness. The old ReplicaSet stays in service, which is why some users are fine and the rollout never finishes.

**Change.** Change the probe port to 8080. kubectl describe shows the probe failure on the new pods. Do not delete the old ReplicaSet.

**Guard.** The probe port is tested against the image that is being rolled.

**Do not.** Delete the working old pods to force the new ones to take traffic.

## 712

**Question.** The report exporter in namespace payments: the rollout never becomes ready. The new image listens on 8080 and the probe still uses 80. Which event text shows the probe port, and why is the old ReplicaSet still the one taking traffic?

**Cause.** The report exporter in `payments` listens on 8080 and the probe still uses 80. New pods fail readiness. The old ReplicaSet stays in service, which is why some users are fine and the rollout never finishes.

**Change.** Change the probe port to 8080. kubectl describe shows the probe failure on the new pods. Do not delete the old ReplicaSet.

**Guard.** The probe port is tested against the image that is being rolled.

**Do not.** Delete the working old pods to force the new ones to take traffic.

## 713

**Question.** The report exporter in namespace edge: the rollout never becomes ready. The new image listens on 8080 and the probe still uses 80. Which event text shows the probe port, and why is the old ReplicaSet still the one taking traffic?

**Cause.** The report exporter in `edge` listens on 8080 and the probe still uses 80. New pods fail readiness. The old ReplicaSet stays in service, which is why some users are fine and the rollout never finishes.

**Change.** Change the probe port to 8080. kubectl describe shows the probe failure on the new pods. Do not delete the old ReplicaSet.

**Guard.** The probe port is tested against the image that is being rolled.

**Do not.** Delete the working old pods to force the new ones to take traffic.

## 714

**Question.** The report exporter in namespace batch: the rollout never becomes ready. The new image listens on 8080 and the probe still uses 80. Which event text shows the probe port, and why is the old ReplicaSet still the one taking traffic?

**Cause.** The report exporter in `batch` listens on 8080 and the probe still uses 80. New pods fail readiness. The old ReplicaSet stays in service, which is why some users are fine and the rollout never finishes.

**Change.** Change the probe port to 8080. kubectl describe shows the probe failure on the new pods. Do not delete the old ReplicaSet.

**Guard.** The probe port is tested against the image that is being rolled.

**Do not.** Delete the working old pods to force the new ones to take traffic.

## 715

**Question.** The report exporter in namespace identity: the rollout never becomes ready. The new image listens on 8080 and the probe still uses 80. Which event text shows the probe port, and why is the old ReplicaSet still the one taking traffic?

**Cause.** The report exporter in `identity` listens on 8080 and the probe still uses 80. New pods fail readiness. The old ReplicaSet stays in service, which is why some users are fine and the rollout never finishes.

**Change.** Change the probe port to 8080. kubectl describe shows the probe failure on the new pods. Do not delete the old ReplicaSet.

**Guard.** The probe port is tested against the image that is being rolled.

**Do not.** Delete the working old pods to force the new ones to take traffic.

## 716

**Question.** The auth gateway in namespace prod: the rollout never becomes ready. The new image listens on 8080 and the probe still uses 80. Which event text shows the probe port, and why is the old ReplicaSet still the one taking traffic?

**Cause.** The auth gateway in `prod` listens on 8080 and the probe still uses 80. New pods fail readiness. The old ReplicaSet stays in service, which is why some users are fine and the rollout never finishes.

**Change.** Change the probe port to 8080. kubectl describe shows the probe failure on the new pods. Do not delete the old ReplicaSet.

**Guard.** The probe port is tested against the image that is being rolled.

**Do not.** Delete the working old pods to force the new ones to take traffic.

## 717

**Question.** The auth gateway in namespace payments: the rollout never becomes ready. The new image listens on 8080 and the probe still uses 80. Which event text shows the probe port, and why is the old ReplicaSet still the one taking traffic?

**Cause.** The auth gateway in `payments` listens on 8080 and the probe still uses 80. New pods fail readiness. The old ReplicaSet stays in service, which is why some users are fine and the rollout never finishes.

**Change.** Change the probe port to 8080. kubectl describe shows the probe failure on the new pods. Do not delete the old ReplicaSet.

**Guard.** The probe port is tested against the image that is being rolled.

**Do not.** Delete the working old pods to force the new ones to take traffic.

## 718

**Question.** The auth gateway in namespace edge: the rollout never becomes ready. The new image listens on 8080 and the probe still uses 80. Which event text shows the probe port, and why is the old ReplicaSet still the one taking traffic?

**Cause.** The auth gateway in `edge` listens on 8080 and the probe still uses 80. New pods fail readiness. The old ReplicaSet stays in service, which is why some users are fine and the rollout never finishes.

**Change.** Change the probe port to 8080. kubectl describe shows the probe failure on the new pods. Do not delete the old ReplicaSet.

**Guard.** The probe port is tested against the image that is being rolled.

**Do not.** Delete the working old pods to force the new ones to take traffic.

## 719

**Question.** The auth gateway in namespace batch: the rollout never becomes ready. The new image listens on 8080 and the probe still uses 80. Which event text shows the probe port, and why is the old ReplicaSet still the one taking traffic?

**Cause.** The auth gateway in `batch` listens on 8080 and the probe still uses 80. New pods fail readiness. The old ReplicaSet stays in service, which is why some users are fine and the rollout never finishes.

**Change.** Change the probe port to 8080. kubectl describe shows the probe failure on the new pods. Do not delete the old ReplicaSet.

**Guard.** The probe port is tested against the image that is being rolled.

**Do not.** Delete the working old pods to force the new ones to take traffic.

## 720

**Question.** The auth gateway in namespace identity: the rollout never becomes ready. The new image listens on 8080 and the probe still uses 80. Which event text shows the probe port, and why is the old ReplicaSet still the one taking traffic?

**Cause.** The auth gateway in `identity` listens on 8080 and the probe still uses 80. New pods fail readiness. The old ReplicaSet stays in service, which is why some users are fine and the rollout never finishes.

**Change.** Change the probe port to 8080. kubectl describe shows the probe failure on the new pods. Do not delete the old ReplicaSet.

**Guard.** The probe port is tested against the image that is being rolled.

**Do not.** Delete the working old pods to force the new ones to take traffic.

## 721

**Question.** The image resizer in namespace prod: the rollout never becomes ready. The new image listens on 8080 and the probe still uses 80. Which event text shows the probe port, and why is the old ReplicaSet still the one taking traffic?

**Cause.** The image resizer in `prod` listens on 8080 and the probe still uses 80. New pods fail readiness. The old ReplicaSet stays in service, which is why some users are fine and the rollout never finishes.

**Change.** Change the probe port to 8080. kubectl describe shows the probe failure on the new pods. Do not delete the old ReplicaSet.

**Guard.** The probe port is tested against the image that is being rolled.

**Do not.** Delete the working old pods to force the new ones to take traffic.

## 722

**Question.** The image resizer in namespace payments: the rollout never becomes ready. The new image listens on 8080 and the probe still uses 80. Which event text shows the probe port, and why is the old ReplicaSet still the one taking traffic?

**Cause.** The image resizer in `payments` listens on 8080 and the probe still uses 80. New pods fail readiness. The old ReplicaSet stays in service, which is why some users are fine and the rollout never finishes.

**Change.** Change the probe port to 8080. kubectl describe shows the probe failure on the new pods. Do not delete the old ReplicaSet.

**Guard.** The probe port is tested against the image that is being rolled.

**Do not.** Delete the working old pods to force the new ones to take traffic.

## 723

**Question.** The image resizer in namespace edge: the rollout never becomes ready. The new image listens on 8080 and the probe still uses 80. Which event text shows the probe port, and why is the old ReplicaSet still the one taking traffic?

**Cause.** The image resizer in `edge` listens on 8080 and the probe still uses 80. New pods fail readiness. The old ReplicaSet stays in service, which is why some users are fine and the rollout never finishes.

**Change.** Change the probe port to 8080. kubectl describe shows the probe failure on the new pods. Do not delete the old ReplicaSet.

**Guard.** The probe port is tested against the image that is being rolled.

**Do not.** Delete the working old pods to force the new ones to take traffic.

## 724

**Question.** The image resizer in namespace batch: the rollout never becomes ready. The new image listens on 8080 and the probe still uses 80. Which event text shows the probe port, and why is the old ReplicaSet still the one taking traffic?

**Cause.** The image resizer in `batch` listens on 8080 and the probe still uses 80. New pods fail readiness. The old ReplicaSet stays in service, which is why some users are fine and the rollout never finishes.

**Change.** Change the probe port to 8080. kubectl describe shows the probe failure on the new pods. Do not delete the old ReplicaSet.

**Guard.** The probe port is tested against the image that is being rolled.

**Do not.** Delete the working old pods to force the new ones to take traffic.

## 725

**Question.** The image resizer in namespace identity: the rollout never becomes ready. The new image listens on 8080 and the probe still uses 80. Which event text shows the probe port, and why is the old ReplicaSet still the one taking traffic?

**Cause.** The image resizer in `identity` listens on 8080 and the probe still uses 80. New pods fail readiness. The old ReplicaSet stays in service, which is why some users are fine and the rollout never finishes.

**Change.** Change the probe port to 8080. kubectl describe shows the probe failure on the new pods. Do not delete the old ReplicaSet.

**Guard.** The probe port is tested against the image that is being rolled.

**Do not.** Delete the working old pods to force the new ones to take traffic.

## 726

**Question.** The billing consumer in namespace prod: the rollout never becomes ready. The new image listens on 8080 and the probe still uses 80. Which event text shows the probe port, and why is the old ReplicaSet still the one taking traffic?

**Cause.** The billing consumer in `prod` listens on 8080 and the probe still uses 80. New pods fail readiness. The old ReplicaSet stays in service, which is why some users are fine and the rollout never finishes.

**Change.** Change the probe port to 8080. kubectl describe shows the probe failure on the new pods. Do not delete the old ReplicaSet.

**Guard.** The probe port is tested against the image that is being rolled.

**Do not.** Delete the working old pods to force the new ones to take traffic.

## 727

**Question.** The billing consumer in namespace payments: the rollout never becomes ready. The new image listens on 8080 and the probe still uses 80. Which event text shows the probe port, and why is the old ReplicaSet still the one taking traffic?

**Cause.** The billing consumer in `payments` listens on 8080 and the probe still uses 80. New pods fail readiness. The old ReplicaSet stays in service, which is why some users are fine and the rollout never finishes.

**Change.** Change the probe port to 8080. kubectl describe shows the probe failure on the new pods. Do not delete the old ReplicaSet.

**Guard.** The probe port is tested against the image that is being rolled.

**Do not.** Delete the working old pods to force the new ones to take traffic.

## 728

**Question.** The billing consumer in namespace edge: the rollout never becomes ready. The new image listens on 8080 and the probe still uses 80. Which event text shows the probe port, and why is the old ReplicaSet still the one taking traffic?

**Cause.** The billing consumer in `edge` listens on 8080 and the probe still uses 80. New pods fail readiness. The old ReplicaSet stays in service, which is why some users are fine and the rollout never finishes.

**Change.** Change the probe port to 8080. kubectl describe shows the probe failure on the new pods. Do not delete the old ReplicaSet.

**Guard.** The probe port is tested against the image that is being rolled.

**Do not.** Delete the working old pods to force the new ones to take traffic.

## 729

**Question.** The billing consumer in namespace batch: the rollout never becomes ready. The new image listens on 8080 and the probe still uses 80. Which event text shows the probe port, and why is the old ReplicaSet still the one taking traffic?

**Cause.** The billing consumer in `batch` listens on 8080 and the probe still uses 80. New pods fail readiness. The old ReplicaSet stays in service, which is why some users are fine and the rollout never finishes.

**Change.** Change the probe port to 8080. kubectl describe shows the probe failure on the new pods. Do not delete the old ReplicaSet.

**Guard.** The probe port is tested against the image that is being rolled.

**Do not.** Delete the working old pods to force the new ones to take traffic.

## 730

**Question.** The billing consumer in namespace identity: the rollout never becomes ready. The new image listens on 8080 and the probe still uses 80. Which event text shows the probe port, and why is the old ReplicaSet still the one taking traffic?

**Cause.** The billing consumer in `identity` listens on 8080 and the probe still uses 80. New pods fail readiness. The old ReplicaSet stays in service, which is why some users are fine and the rollout never finishes.

**Change.** Change the probe port to 8080. kubectl describe shows the probe failure on the new pods. Do not delete the old ReplicaSet.

**Guard.** The probe port is tested against the image that is being rolled.

**Do not.** Delete the working old pods to force the new ones to take traffic.

## 731

**Question.** The notification sender in namespace prod: the rollout never becomes ready. The new image listens on 8080 and the probe still uses 80. Which event text shows the probe port, and why is the old ReplicaSet still the one taking traffic?

**Cause.** The notification sender in `prod` listens on 8080 and the probe still uses 80. New pods fail readiness. The old ReplicaSet stays in service, which is why some users are fine and the rollout never finishes.

**Change.** Change the probe port to 8080. kubectl describe shows the probe failure on the new pods. Do not delete the old ReplicaSet.

**Guard.** The probe port is tested against the image that is being rolled.

**Do not.** Delete the working old pods to force the new ones to take traffic.

## 732

**Question.** The notification sender in namespace payments: the rollout never becomes ready. The new image listens on 8080 and the probe still uses 80. Which event text shows the probe port, and why is the old ReplicaSet still the one taking traffic?

**Cause.** The notification sender in `payments` listens on 8080 and the probe still uses 80. New pods fail readiness. The old ReplicaSet stays in service, which is why some users are fine and the rollout never finishes.

**Change.** Change the probe port to 8080. kubectl describe shows the probe failure on the new pods. Do not delete the old ReplicaSet.

**Guard.** The probe port is tested against the image that is being rolled.

**Do not.** Delete the working old pods to force the new ones to take traffic.

## 733

**Question.** The notification sender in namespace edge: the rollout never becomes ready. The new image listens on 8080 and the probe still uses 80. Which event text shows the probe port, and why is the old ReplicaSet still the one taking traffic?

**Cause.** The notification sender in `edge` listens on 8080 and the probe still uses 80. New pods fail readiness. The old ReplicaSet stays in service, which is why some users are fine and the rollout never finishes.

**Change.** Change the probe port to 8080. kubectl describe shows the probe failure on the new pods. Do not delete the old ReplicaSet.

**Guard.** The probe port is tested against the image that is being rolled.

**Do not.** Delete the working old pods to force the new ones to take traffic.

## 734

**Question.** The notification sender in namespace batch: the rollout never becomes ready. The new image listens on 8080 and the probe still uses 80. Which event text shows the probe port, and why is the old ReplicaSet still the one taking traffic?

**Cause.** The notification sender in `batch` listens on 8080 and the probe still uses 80. New pods fail readiness. The old ReplicaSet stays in service, which is why some users are fine and the rollout never finishes.

**Change.** Change the probe port to 8080. kubectl describe shows the probe failure on the new pods. Do not delete the old ReplicaSet.

**Guard.** The probe port is tested against the image that is being rolled.

**Do not.** Delete the working old pods to force the new ones to take traffic.

## 735

**Question.** The notification sender in namespace identity: the rollout never becomes ready. The new image listens on 8080 and the probe still uses 80. Which event text shows the probe port, and why is the old ReplicaSet still the one taking traffic?

**Cause.** The notification sender in `identity` listens on 8080 and the probe still uses 80. New pods fail readiness. The old ReplicaSet stays in service, which is why some users are fine and the rollout never finishes.

**Change.** Change the probe port to 8080. kubectl describe shows the probe failure on the new pods. Do not delete the old ReplicaSet.

**Guard.** The probe port is tested against the image that is being rolled.

**Do not.** Delete the working old pods to force the new ones to take traffic.

## 736

**Question.** The graphql gateway in namespace prod: the rollout never becomes ready. The new image listens on 8080 and the probe still uses 80. Which event text shows the probe port, and why is the old ReplicaSet still the one taking traffic?

**Cause.** The graphql gateway in `prod` listens on 8080 and the probe still uses 80. New pods fail readiness. The old ReplicaSet stays in service, which is why some users are fine and the rollout never finishes.

**Change.** Change the probe port to 8080. kubectl describe shows the probe failure on the new pods. Do not delete the old ReplicaSet.

**Guard.** The probe port is tested against the image that is being rolled.

**Do not.** Delete the working old pods to force the new ones to take traffic.

## 737

**Question.** The graphql gateway in namespace payments: the rollout never becomes ready. The new image listens on 8080 and the probe still uses 80. Which event text shows the probe port, and why is the old ReplicaSet still the one taking traffic?

**Cause.** The graphql gateway in `payments` listens on 8080 and the probe still uses 80. New pods fail readiness. The old ReplicaSet stays in service, which is why some users are fine and the rollout never finishes.

**Change.** Change the probe port to 8080. kubectl describe shows the probe failure on the new pods. Do not delete the old ReplicaSet.

**Guard.** The probe port is tested against the image that is being rolled.

**Do not.** Delete the working old pods to force the new ones to take traffic.

## 738

**Question.** The graphql gateway in namespace edge: the rollout never becomes ready. The new image listens on 8080 and the probe still uses 80. Which event text shows the probe port, and why is the old ReplicaSet still the one taking traffic?

**Cause.** The graphql gateway in `edge` listens on 8080 and the probe still uses 80. New pods fail readiness. The old ReplicaSet stays in service, which is why some users are fine and the rollout never finishes.

**Change.** Change the probe port to 8080. kubectl describe shows the probe failure on the new pods. Do not delete the old ReplicaSet.

**Guard.** The probe port is tested against the image that is being rolled.

**Do not.** Delete the working old pods to force the new ones to take traffic.

## 739

**Question.** The graphql gateway in namespace batch: the rollout never becomes ready. The new image listens on 8080 and the probe still uses 80. Which event text shows the probe port, and why is the old ReplicaSet still the one taking traffic?

**Cause.** The graphql gateway in `batch` listens on 8080 and the probe still uses 80. New pods fail readiness. The old ReplicaSet stays in service, which is why some users are fine and the rollout never finishes.

**Change.** Change the probe port to 8080. kubectl describe shows the probe failure on the new pods. Do not delete the old ReplicaSet.

**Guard.** The probe port is tested against the image that is being rolled.

**Do not.** Delete the working old pods to force the new ones to take traffic.

## 740

**Question.** The graphql gateway in namespace identity: the rollout never becomes ready. The new image listens on 8080 and the probe still uses 80. Which event text shows the probe port, and why is the old ReplicaSet still the one taking traffic?

**Cause.** The graphql gateway in `identity` listens on 8080 and the probe still uses 80. New pods fail readiness. The old ReplicaSet stays in service, which is why some users are fine and the rollout never finishes.

**Change.** Change the probe port to 8080. kubectl describe shows the probe failure on the new pods. Do not delete the old ReplicaSet.

**Guard.** The probe port is tested against the image that is being rolled.

**Do not.** Delete the working old pods to force the new ones to take traffic.

## 741

**Question.** The feature-flag service in namespace prod: the rollout never becomes ready. The new image listens on 8080 and the probe still uses 80. Which event text shows the probe port, and why is the old ReplicaSet still the one taking traffic?

**Cause.** The feature-flag service in `prod` listens on 8080 and the probe still uses 80. New pods fail readiness. The old ReplicaSet stays in service, which is why some users are fine and the rollout never finishes.

**Change.** Change the probe port to 8080. kubectl describe shows the probe failure on the new pods. Do not delete the old ReplicaSet.

**Guard.** The probe port is tested against the image that is being rolled.

**Do not.** Delete the working old pods to force the new ones to take traffic.

## 742

**Question.** The feature-flag service in namespace payments: the rollout never becomes ready. The new image listens on 8080 and the probe still uses 80. Which event text shows the probe port, and why is the old ReplicaSet still the one taking traffic?

**Cause.** The feature-flag service in `payments` listens on 8080 and the probe still uses 80. New pods fail readiness. The old ReplicaSet stays in service, which is why some users are fine and the rollout never finishes.

**Change.** Change the probe port to 8080. kubectl describe shows the probe failure on the new pods. Do not delete the old ReplicaSet.

**Guard.** The probe port is tested against the image that is being rolled.

**Do not.** Delete the working old pods to force the new ones to take traffic.

## 743

**Question.** The feature-flag service in namespace edge: the rollout never becomes ready. The new image listens on 8080 and the probe still uses 80. Which event text shows the probe port, and why is the old ReplicaSet still the one taking traffic?

**Cause.** The feature-flag service in `edge` listens on 8080 and the probe still uses 80. New pods fail readiness. The old ReplicaSet stays in service, which is why some users are fine and the rollout never finishes.

**Change.** Change the probe port to 8080. kubectl describe shows the probe failure on the new pods. Do not delete the old ReplicaSet.

**Guard.** The probe port is tested against the image that is being rolled.

**Do not.** Delete the working old pods to force the new ones to take traffic.

## 744

**Question.** The feature-flag service in namespace batch: the rollout never becomes ready. The new image listens on 8080 and the probe still uses 80. Which event text shows the probe port, and why is the old ReplicaSet still the one taking traffic?

**Cause.** The feature-flag service in `batch` listens on 8080 and the probe still uses 80. New pods fail readiness. The old ReplicaSet stays in service, which is why some users are fine and the rollout never finishes.

**Change.** Change the probe port to 8080. kubectl describe shows the probe failure on the new pods. Do not delete the old ReplicaSet.

**Guard.** The probe port is tested against the image that is being rolled.

**Do not.** Delete the working old pods to force the new ones to take traffic.

## 745

**Question.** The feature-flag service in namespace identity: the rollout never becomes ready. The new image listens on 8080 and the probe still uses 80. Which event text shows the probe port, and why is the old ReplicaSet still the one taking traffic?

**Cause.** The feature-flag service in `identity` listens on 8080 and the probe still uses 80. New pods fail readiness. The old ReplicaSet stays in service, which is why some users are fine and the rollout never finishes.

**Change.** Change the probe port to 8080. kubectl describe shows the probe failure on the new pods. Do not delete the old ReplicaSet.

**Guard.** The probe port is tested against the image that is being rolled.

**Do not.** Delete the working old pods to force the new ones to take traffic.

## 746

**Question.** The audit logger in namespace prod: the rollout never becomes ready. The new image listens on 8080 and the probe still uses 80. Which event text shows the probe port, and why is the old ReplicaSet still the one taking traffic?

**Cause.** The audit logger in `prod` listens on 8080 and the probe still uses 80. New pods fail readiness. The old ReplicaSet stays in service, which is why some users are fine and the rollout never finishes.

**Change.** Change the probe port to 8080. kubectl describe shows the probe failure on the new pods. Do not delete the old ReplicaSet.

**Guard.** The probe port is tested against the image that is being rolled.

**Do not.** Delete the working old pods to force the new ones to take traffic.

## 747

**Question.** The audit logger in namespace payments: the rollout never becomes ready. The new image listens on 8080 and the probe still uses 80. Which event text shows the probe port, and why is the old ReplicaSet still the one taking traffic?

**Cause.** The audit logger in `payments` listens on 8080 and the probe still uses 80. New pods fail readiness. The old ReplicaSet stays in service, which is why some users are fine and the rollout never finishes.

**Change.** Change the probe port to 8080. kubectl describe shows the probe failure on the new pods. Do not delete the old ReplicaSet.

**Guard.** The probe port is tested against the image that is being rolled.

**Do not.** Delete the working old pods to force the new ones to take traffic.

## 748

**Question.** The audit logger in namespace edge: the rollout never becomes ready. The new image listens on 8080 and the probe still uses 80. Which event text shows the probe port, and why is the old ReplicaSet still the one taking traffic?

**Cause.** The audit logger in `edge` listens on 8080 and the probe still uses 80. New pods fail readiness. The old ReplicaSet stays in service, which is why some users are fine and the rollout never finishes.

**Change.** Change the probe port to 8080. kubectl describe shows the probe failure on the new pods. Do not delete the old ReplicaSet.

**Guard.** The probe port is tested against the image that is being rolled.

**Do not.** Delete the working old pods to force the new ones to take traffic.

## 749

**Question.** The audit logger in namespace batch: the rollout never becomes ready. The new image listens on 8080 and the probe still uses 80. Which event text shows the probe port, and why is the old ReplicaSet still the one taking traffic?

**Cause.** The audit logger in `batch` listens on 8080 and the probe still uses 80. New pods fail readiness. The old ReplicaSet stays in service, which is why some users are fine and the rollout never finishes.

**Change.** Change the probe port to 8080. kubectl describe shows the probe failure on the new pods. Do not delete the old ReplicaSet.

**Guard.** The probe port is tested against the image that is being rolled.

**Do not.** Delete the working old pods to force the new ones to take traffic.

## 750

**Question.** The audit logger in namespace identity: the rollout never becomes ready. The new image listens on 8080 and the probe still uses 80. Which event text shows the probe port, and why is the old ReplicaSet still the one taking traffic?

**Cause.** The audit logger in `identity` listens on 8080 and the probe still uses 80. New pods fail readiness. The old ReplicaSet stays in service, which is why some users are fine and the rollout never finishes.

**Change.** Change the probe port to 8080. kubectl describe shows the probe failure on the new pods. Do not delete the old ReplicaSet.

**Guard.** The probe port is tested against the image that is being rolled.

**Do not.** Delete the working old pods to force the new ones to take traffic.

## 751

**Question.** The pdf renderer in namespace prod: the rollout never becomes ready. The new image listens on 8080 and the probe still uses 80. Which event text shows the probe port, and why is the old ReplicaSet still the one taking traffic?

**Cause.** The pdf renderer in `prod` listens on 8080 and the probe still uses 80. New pods fail readiness. The old ReplicaSet stays in service, which is why some users are fine and the rollout never finishes.

**Change.** Change the probe port to 8080. kubectl describe shows the probe failure on the new pods. Do not delete the old ReplicaSet.

**Guard.** The probe port is tested against the image that is being rolled.

**Do not.** Delete the working old pods to force the new ones to take traffic.

## 752

**Question.** The pdf renderer in namespace payments: the rollout never becomes ready. The new image listens on 8080 and the probe still uses 80. Which event text shows the probe port, and why is the old ReplicaSet still the one taking traffic?

**Cause.** The pdf renderer in `payments` listens on 8080 and the probe still uses 80. New pods fail readiness. The old ReplicaSet stays in service, which is why some users are fine and the rollout never finishes.

**Change.** Change the probe port to 8080. kubectl describe shows the probe failure on the new pods. Do not delete the old ReplicaSet.

**Guard.** The probe port is tested against the image that is being rolled.

**Do not.** Delete the working old pods to force the new ones to take traffic.

## 753

**Question.** The pdf renderer in namespace edge: the rollout never becomes ready. The new image listens on 8080 and the probe still uses 80. Which event text shows the probe port, and why is the old ReplicaSet still the one taking traffic?

**Cause.** The pdf renderer in `edge` listens on 8080 and the probe still uses 80. New pods fail readiness. The old ReplicaSet stays in service, which is why some users are fine and the rollout never finishes.

**Change.** Change the probe port to 8080. kubectl describe shows the probe failure on the new pods. Do not delete the old ReplicaSet.

**Guard.** The probe port is tested against the image that is being rolled.

**Do not.** Delete the working old pods to force the new ones to take traffic.

## 754

**Question.** The pdf renderer in namespace batch: the rollout never becomes ready. The new image listens on 8080 and the probe still uses 80. Which event text shows the probe port, and why is the old ReplicaSet still the one taking traffic?

**Cause.** The pdf renderer in `batch` listens on 8080 and the probe still uses 80. New pods fail readiness. The old ReplicaSet stays in service, which is why some users are fine and the rollout never finishes.

**Change.** Change the probe port to 8080. kubectl describe shows the probe failure on the new pods. Do not delete the old ReplicaSet.

**Guard.** The probe port is tested against the image that is being rolled.

**Do not.** Delete the working old pods to force the new ones to take traffic.

## 755

**Question.** The pdf renderer in namespace identity: the rollout never becomes ready. The new image listens on 8080 and the probe still uses 80. Which event text shows the probe port, and why is the old ReplicaSet still the one taking traffic?

**Cause.** The pdf renderer in `identity` listens on 8080 and the probe still uses 80. New pods fail readiness. The old ReplicaSet stays in service, which is why some users are fine and the rollout never finishes.

**Change.** Change the probe port to 8080. kubectl describe shows the probe failure on the new pods. Do not delete the old ReplicaSet.

**Guard.** The probe port is tested against the image that is being rolled.

**Do not.** Delete the working old pods to force the new ones to take traffic.

## 756

**Question.** The catalog API in namespace prod: the rollout never becomes ready. The new image listens on 8080 and the probe still uses 80. Which event text shows the probe port, and why is the old ReplicaSet still the one taking traffic?

**Cause.** The catalog API in `prod` listens on 8080 and the probe still uses 80. New pods fail readiness. The old ReplicaSet stays in service, which is why some users are fine and the rollout never finishes.

**Change.** Change the probe port to 8080. kubectl describe shows the probe failure on the new pods. Do not delete the old ReplicaSet.

**Guard.** The probe port is tested against the image that is being rolled.

**Do not.** Delete the working old pods to force the new ones to take traffic.

## 757

**Question.** The catalog API in namespace payments: the rollout never becomes ready. The new image listens on 8080 and the probe still uses 80. Which event text shows the probe port, and why is the old ReplicaSet still the one taking traffic?

**Cause.** The catalog API in `payments` listens on 8080 and the probe still uses 80. New pods fail readiness. The old ReplicaSet stays in service, which is why some users are fine and the rollout never finishes.

**Change.** Change the probe port to 8080. kubectl describe shows the probe failure on the new pods. Do not delete the old ReplicaSet.

**Guard.** The probe port is tested against the image that is being rolled.

**Do not.** Delete the working old pods to force the new ones to take traffic.

## 758

**Question.** The catalog API in namespace edge: the rollout never becomes ready. The new image listens on 8080 and the probe still uses 80. Which event text shows the probe port, and why is the old ReplicaSet still the one taking traffic?

**Cause.** The catalog API in `edge` listens on 8080 and the probe still uses 80. New pods fail readiness. The old ReplicaSet stays in service, which is why some users are fine and the rollout never finishes.

**Change.** Change the probe port to 8080. kubectl describe shows the probe failure on the new pods. Do not delete the old ReplicaSet.

**Guard.** The probe port is tested against the image that is being rolled.

**Do not.** Delete the working old pods to force the new ones to take traffic.

## 759

**Question.** The catalog API in namespace batch: the rollout never becomes ready. The new image listens on 8080 and the probe still uses 80. Which event text shows the probe port, and why is the old ReplicaSet still the one taking traffic?

**Cause.** The catalog API in `batch` listens on 8080 and the probe still uses 80. New pods fail readiness. The old ReplicaSet stays in service, which is why some users are fine and the rollout never finishes.

**Change.** Change the probe port to 8080. kubectl describe shows the probe failure on the new pods. Do not delete the old ReplicaSet.

**Guard.** The probe port is tested against the image that is being rolled.

**Do not.** Delete the working old pods to force the new ones to take traffic.

## 760

**Question.** The catalog API in namespace identity: the rollout never becomes ready. The new image listens on 8080 and the probe still uses 80. Which event text shows the probe port, and why is the old ReplicaSet still the one taking traffic?

**Cause.** The catalog API in `identity` listens on 8080 and the probe still uses 80. New pods fail readiness. The old ReplicaSet stays in service, which is why some users are fine and the rollout never finishes.

**Change.** Change the probe port to 8080. kubectl describe shows the probe failure on the new pods. Do not delete the old ReplicaSet.

**Guard.** The probe port is tested against the image that is being rolled.

**Do not.** Delete the working old pods to force the new ones to take traffic.

## 761

**Question.** The checkout API in namespace prod: the Service returns connection refused. Endpoints are empty even though pods are Running. What Ready condition and which containerPort do you compare?

**Cause.** The checkout API in `prod` has a Service and running pods, and endpoints are empty or the target port is wrong. Running is not Ready, or the selector does not match, or the process is not listening on targetPort.

**Change.** Compare selector to labels, Ready to true, and targetPort to the listen port. Connection refused with empty endpoints is not a network policy yet.

**Guard.** Zero endpoints is an alert on this Service.

**Do not.** Recreate the Service before looking at the Ready condition.

## 762

**Question.** The checkout API in namespace payments: the Service returns connection refused. Endpoints are empty even though pods are Running. What Ready condition and which containerPort do you compare?

**Cause.** The checkout API in `payments` has a Service and running pods, and endpoints are empty or the target port is wrong. Running is not Ready, or the selector does not match, or the process is not listening on targetPort.

**Change.** Compare selector to labels, Ready to true, and targetPort to the listen port. Connection refused with empty endpoints is not a network policy yet.

**Guard.** Zero endpoints is an alert on this Service.

**Do not.** Recreate the Service before looking at the Ready condition.

## 763

**Question.** The checkout API in namespace edge: the Service returns connection refused. Endpoints are empty even though pods are Running. What Ready condition and which containerPort do you compare?

**Cause.** The checkout API in `edge` has a Service and running pods, and endpoints are empty or the target port is wrong. Running is not Ready, or the selector does not match, or the process is not listening on targetPort.

**Change.** Compare selector to labels, Ready to true, and targetPort to the listen port. Connection refused with empty endpoints is not a network policy yet.

**Guard.** Zero endpoints is an alert on this Service.

**Do not.** Recreate the Service before looking at the Ready condition.

## 764

**Question.** The checkout API in namespace batch: the Service returns connection refused. Endpoints are empty even though pods are Running. What Ready condition and which containerPort do you compare?

**Cause.** The checkout API in `batch` has a Service and running pods, and endpoints are empty or the target port is wrong. Running is not Ready, or the selector does not match, or the process is not listening on targetPort.

**Change.** Compare selector to labels, Ready to true, and targetPort to the listen port. Connection refused with empty endpoints is not a network policy yet.

**Guard.** Zero endpoints is an alert on this Service.

**Do not.** Recreate the Service before looking at the Ready condition.

## 765

**Question.** The checkout API in namespace identity: the Service returns connection refused. Endpoints are empty even though pods are Running. What Ready condition and which containerPort do you compare?

**Cause.** The checkout API in `identity` has a Service and running pods, and endpoints are empty or the target port is wrong. Running is not Ready, or the selector does not match, or the process is not listening on targetPort.

**Change.** Compare selector to labels, Ready to true, and targetPort to the listen port. Connection refused with empty endpoints is not a network policy yet.

**Guard.** Zero endpoints is an alert on this Service.

**Do not.** Recreate the Service before looking at the Ready condition.

## 766

**Question.** The invoice worker in namespace prod: the Service returns connection refused. Endpoints are empty even though pods are Running. What Ready condition and which containerPort do you compare?

**Cause.** The invoice worker in `prod` has a Service and running pods, and endpoints are empty or the target port is wrong. Running is not Ready, or the selector does not match, or the process is not listening on targetPort.

**Change.** Compare selector to labels, Ready to true, and targetPort to the listen port. Connection refused with empty endpoints is not a network policy yet.

**Guard.** Zero endpoints is an alert on this Service.

**Do not.** Recreate the Service before looking at the Ready condition.

## 767

**Question.** The invoice worker in namespace payments: the Service returns connection refused. Endpoints are empty even though pods are Running. What Ready condition and which containerPort do you compare?

**Cause.** The invoice worker in `payments` has a Service and running pods, and endpoints are empty or the target port is wrong. Running is not Ready, or the selector does not match, or the process is not listening on targetPort.

**Change.** Compare selector to labels, Ready to true, and targetPort to the listen port. Connection refused with empty endpoints is not a network policy yet.

**Guard.** Zero endpoints is an alert on this Service.

**Do not.** Recreate the Service before looking at the Ready condition.

## 768

**Question.** The invoice worker in namespace edge: the Service returns connection refused. Endpoints are empty even though pods are Running. What Ready condition and which containerPort do you compare?

**Cause.** The invoice worker in `edge` has a Service and running pods, and endpoints are empty or the target port is wrong. Running is not Ready, or the selector does not match, or the process is not listening on targetPort.

**Change.** Compare selector to labels, Ready to true, and targetPort to the listen port. Connection refused with empty endpoints is not a network policy yet.

**Guard.** Zero endpoints is an alert on this Service.

**Do not.** Recreate the Service before looking at the Ready condition.

## 769

**Question.** The invoice worker in namespace batch: the Service returns connection refused. Endpoints are empty even though pods are Running. What Ready condition and which containerPort do you compare?

**Cause.** The invoice worker in `batch` has a Service and running pods, and endpoints are empty or the target port is wrong. Running is not Ready, or the selector does not match, or the process is not listening on targetPort.

**Change.** Compare selector to labels, Ready to true, and targetPort to the listen port. Connection refused with empty endpoints is not a network policy yet.

**Guard.** Zero endpoints is an alert on this Service.

**Do not.** Recreate the Service before looking at the Ready condition.

## 770

**Question.** The invoice worker in namespace identity: the Service returns connection refused. Endpoints are empty even though pods are Running. What Ready condition and which containerPort do you compare?

**Cause.** The invoice worker in `identity` has a Service and running pods, and endpoints are empty or the target port is wrong. Running is not Ready, or the selector does not match, or the process is not listening on targetPort.

**Change.** Compare selector to labels, Ready to true, and targetPort to the listen port. Connection refused with empty endpoints is not a network policy yet.

**Guard.** Zero endpoints is an alert on this Service.

**Do not.** Recreate the Service before looking at the Ready condition.

## 771

**Question.** The session service in namespace prod: the Service returns connection refused. Endpoints are empty even though pods are Running. What Ready condition and which containerPort do you compare?

**Cause.** The session service in `prod` has a Service and running pods, and endpoints are empty or the target port is wrong. Running is not Ready, or the selector does not match, or the process is not listening on targetPort.

**Change.** Compare selector to labels, Ready to true, and targetPort to the listen port. Connection refused with empty endpoints is not a network policy yet.

**Guard.** Zero endpoints is an alert on this Service.

**Do not.** Recreate the Service before looking at the Ready condition.

## 772

**Question.** The session service in namespace payments: the Service returns connection refused. Endpoints are empty even though pods are Running. What Ready condition and which containerPort do you compare?

**Cause.** The session service in `payments` has a Service and running pods, and endpoints are empty or the target port is wrong. Running is not Ready, or the selector does not match, or the process is not listening on targetPort.

**Change.** Compare selector to labels, Ready to true, and targetPort to the listen port. Connection refused with empty endpoints is not a network policy yet.

**Guard.** Zero endpoints is an alert on this Service.

**Do not.** Recreate the Service before looking at the Ready condition.

## 773

**Question.** The session service in namespace edge: the Service returns connection refused. Endpoints are empty even though pods are Running. What Ready condition and which containerPort do you compare?

**Cause.** The session service in `edge` has a Service and running pods, and endpoints are empty or the target port is wrong. Running is not Ready, or the selector does not match, or the process is not listening on targetPort.

**Change.** Compare selector to labels, Ready to true, and targetPort to the listen port. Connection refused with empty endpoints is not a network policy yet.

**Guard.** Zero endpoints is an alert on this Service.

**Do not.** Recreate the Service before looking at the Ready condition.

## 774

**Question.** The session service in namespace batch: the Service returns connection refused. Endpoints are empty even though pods are Running. What Ready condition and which containerPort do you compare?

**Cause.** The session service in `batch` has a Service and running pods, and endpoints are empty or the target port is wrong. Running is not Ready, or the selector does not match, or the process is not listening on targetPort.

**Change.** Compare selector to labels, Ready to true, and targetPort to the listen port. Connection refused with empty endpoints is not a network policy yet.

**Guard.** Zero endpoints is an alert on this Service.

**Do not.** Recreate the Service before looking at the Ready condition.

## 775

**Question.** The session service in namespace identity: the Service returns connection refused. Endpoints are empty even though pods are Running. What Ready condition and which containerPort do you compare?

**Cause.** The session service in `identity` has a Service and running pods, and endpoints are empty or the target port is wrong. Running is not Ready, or the selector does not match, or the process is not listening on targetPort.

**Change.** Compare selector to labels, Ready to true, and targetPort to the listen port. Connection refused with empty endpoints is not a network policy yet.

**Guard.** Zero endpoints is an alert on this Service.

**Do not.** Recreate the Service before looking at the Ready condition.

## 776

**Question.** The search indexer in namespace prod: the Service returns connection refused. Endpoints are empty even though pods are Running. What Ready condition and which containerPort do you compare?

**Cause.** The search indexer in `prod` has a Service and running pods, and endpoints are empty or the target port is wrong. Running is not Ready, or the selector does not match, or the process is not listening on targetPort.

**Change.** Compare selector to labels, Ready to true, and targetPort to the listen port. Connection refused with empty endpoints is not a network policy yet.

**Guard.** Zero endpoints is an alert on this Service.

**Do not.** Recreate the Service before looking at the Ready condition.

## 777

**Question.** The search indexer in namespace payments: the Service returns connection refused. Endpoints are empty even though pods are Running. What Ready condition and which containerPort do you compare?

**Cause.** The search indexer in `payments` has a Service and running pods, and endpoints are empty or the target port is wrong. Running is not Ready, or the selector does not match, or the process is not listening on targetPort.

**Change.** Compare selector to labels, Ready to true, and targetPort to the listen port. Connection refused with empty endpoints is not a network policy yet.

**Guard.** Zero endpoints is an alert on this Service.

**Do not.** Recreate the Service before looking at the Ready condition.

## 778

**Question.** The search indexer in namespace edge: the Service returns connection refused. Endpoints are empty even though pods are Running. What Ready condition and which containerPort do you compare?

**Cause.** The search indexer in `edge` has a Service and running pods, and endpoints are empty or the target port is wrong. Running is not Ready, or the selector does not match, or the process is not listening on targetPort.

**Change.** Compare selector to labels, Ready to true, and targetPort to the listen port. Connection refused with empty endpoints is not a network policy yet.

**Guard.** Zero endpoints is an alert on this Service.

**Do not.** Recreate the Service before looking at the Ready condition.

## 779

**Question.** The search indexer in namespace batch: the Service returns connection refused. Endpoints are empty even though pods are Running. What Ready condition and which containerPort do you compare?

**Cause.** The search indexer in `batch` has a Service and running pods, and endpoints are empty or the target port is wrong. Running is not Ready, or the selector does not match, or the process is not listening on targetPort.

**Change.** Compare selector to labels, Ready to true, and targetPort to the listen port. Connection refused with empty endpoints is not a network policy yet.

**Guard.** Zero endpoints is an alert on this Service.

**Do not.** Recreate the Service before looking at the Ready condition.

## 780

**Question.** The search indexer in namespace identity: the Service returns connection refused. Endpoints are empty even though pods are Running. What Ready condition and which containerPort do you compare?

**Cause.** The search indexer in `identity` has a Service and running pods, and endpoints are empty or the target port is wrong. Running is not Ready, or the selector does not match, or the process is not listening on targetPort.

**Change.** Compare selector to labels, Ready to true, and targetPort to the listen port. Connection refused with empty endpoints is not a network policy yet.

**Guard.** Zero endpoints is an alert on this Service.

**Do not.** Recreate the Service before looking at the Ready condition.

## 781

**Question.** The webhook receiver in namespace prod: the Service returns connection refused. Endpoints are empty even though pods are Running. What Ready condition and which containerPort do you compare?

**Cause.** The webhook receiver in `prod` has a Service and running pods, and endpoints are empty or the target port is wrong. Running is not Ready, or the selector does not match, or the process is not listening on targetPort.

**Change.** Compare selector to labels, Ready to true, and targetPort to the listen port. Connection refused with empty endpoints is not a network policy yet.

**Guard.** Zero endpoints is an alert on this Service.

**Do not.** Recreate the Service before looking at the Ready condition.

## 782

**Question.** The webhook receiver in namespace payments: the Service returns connection refused. Endpoints are empty even though pods are Running. What Ready condition and which containerPort do you compare?

**Cause.** The webhook receiver in `payments` has a Service and running pods, and endpoints are empty or the target port is wrong. Running is not Ready, or the selector does not match, or the process is not listening on targetPort.

**Change.** Compare selector to labels, Ready to true, and targetPort to the listen port. Connection refused with empty endpoints is not a network policy yet.

**Guard.** Zero endpoints is an alert on this Service.

**Do not.** Recreate the Service before looking at the Ready condition.

## 783

**Question.** The webhook receiver in namespace edge: the Service returns connection refused. Endpoints are empty even though pods are Running. What Ready condition and which containerPort do you compare?

**Cause.** The webhook receiver in `edge` has a Service and running pods, and endpoints are empty or the target port is wrong. Running is not Ready, or the selector does not match, or the process is not listening on targetPort.

**Change.** Compare selector to labels, Ready to true, and targetPort to the listen port. Connection refused with empty endpoints is not a network policy yet.

**Guard.** Zero endpoints is an alert on this Service.

**Do not.** Recreate the Service before looking at the Ready condition.

## 784

**Question.** The webhook receiver in namespace batch: the Service returns connection refused. Endpoints are empty even though pods are Running. What Ready condition and which containerPort do you compare?

**Cause.** The webhook receiver in `batch` has a Service and running pods, and endpoints are empty or the target port is wrong. Running is not Ready, or the selector does not match, or the process is not listening on targetPort.

**Change.** Compare selector to labels, Ready to true, and targetPort to the listen port. Connection refused with empty endpoints is not a network policy yet.

**Guard.** Zero endpoints is an alert on this Service.

**Do not.** Recreate the Service before looking at the Ready condition.

## 785

**Question.** The webhook receiver in namespace identity: the Service returns connection refused. Endpoints are empty even though pods are Running. What Ready condition and which containerPort do you compare?

**Cause.** The webhook receiver in `identity` has a Service and running pods, and endpoints are empty or the target port is wrong. Running is not Ready, or the selector does not match, or the process is not listening on targetPort.

**Change.** Compare selector to labels, Ready to true, and targetPort to the listen port. Connection refused with empty endpoints is not a network policy yet.

**Guard.** Zero endpoints is an alert on this Service.

**Do not.** Recreate the Service before looking at the Ready condition.

## 786

**Question.** The report exporter in namespace prod: the Service returns connection refused. Endpoints are empty even though pods are Running. What Ready condition and which containerPort do you compare?

**Cause.** The report exporter in `prod` has a Service and running pods, and endpoints are empty or the target port is wrong. Running is not Ready, or the selector does not match, or the process is not listening on targetPort.

**Change.** Compare selector to labels, Ready to true, and targetPort to the listen port. Connection refused with empty endpoints is not a network policy yet.

**Guard.** Zero endpoints is an alert on this Service.

**Do not.** Recreate the Service before looking at the Ready condition.

## 787

**Question.** The report exporter in namespace payments: the Service returns connection refused. Endpoints are empty even though pods are Running. What Ready condition and which containerPort do you compare?

**Cause.** The report exporter in `payments` has a Service and running pods, and endpoints are empty or the target port is wrong. Running is not Ready, or the selector does not match, or the process is not listening on targetPort.

**Change.** Compare selector to labels, Ready to true, and targetPort to the listen port. Connection refused with empty endpoints is not a network policy yet.

**Guard.** Zero endpoints is an alert on this Service.

**Do not.** Recreate the Service before looking at the Ready condition.

## 788

**Question.** The report exporter in namespace edge: the Service returns connection refused. Endpoints are empty even though pods are Running. What Ready condition and which containerPort do you compare?

**Cause.** The report exporter in `edge` has a Service and running pods, and endpoints are empty or the target port is wrong. Running is not Ready, or the selector does not match, or the process is not listening on targetPort.

**Change.** Compare selector to labels, Ready to true, and targetPort to the listen port. Connection refused with empty endpoints is not a network policy yet.

**Guard.** Zero endpoints is an alert on this Service.

**Do not.** Recreate the Service before looking at the Ready condition.

## 789

**Question.** The report exporter in namespace batch: the Service returns connection refused. Endpoints are empty even though pods are Running. What Ready condition and which containerPort do you compare?

**Cause.** The report exporter in `batch` has a Service and running pods, and endpoints are empty or the target port is wrong. Running is not Ready, or the selector does not match, or the process is not listening on targetPort.

**Change.** Compare selector to labels, Ready to true, and targetPort to the listen port. Connection refused with empty endpoints is not a network policy yet.

**Guard.** Zero endpoints is an alert on this Service.

**Do not.** Recreate the Service before looking at the Ready condition.

## 790

**Question.** The report exporter in namespace identity: the Service returns connection refused. Endpoints are empty even though pods are Running. What Ready condition and which containerPort do you compare?

**Cause.** The report exporter in `identity` has a Service and running pods, and endpoints are empty or the target port is wrong. Running is not Ready, or the selector does not match, or the process is not listening on targetPort.

**Change.** Compare selector to labels, Ready to true, and targetPort to the listen port. Connection refused with empty endpoints is not a network policy yet.

**Guard.** Zero endpoints is an alert on this Service.

**Do not.** Recreate the Service before looking at the Ready condition.

## 791

**Question.** The auth gateway in namespace prod: the Service returns connection refused. Endpoints are empty even though pods are Running. What Ready condition and which containerPort do you compare?

**Cause.** The auth gateway in `prod` has a Service and running pods, and endpoints are empty or the target port is wrong. Running is not Ready, or the selector does not match, or the process is not listening on targetPort.

**Change.** Compare selector to labels, Ready to true, and targetPort to the listen port. Connection refused with empty endpoints is not a network policy yet.

**Guard.** Zero endpoints is an alert on this Service.

**Do not.** Recreate the Service before looking at the Ready condition.

## 792

**Question.** The auth gateway in namespace payments: the Service returns connection refused. Endpoints are empty even though pods are Running. What Ready condition and which containerPort do you compare?

**Cause.** The auth gateway in `payments` has a Service and running pods, and endpoints are empty or the target port is wrong. Running is not Ready, or the selector does not match, or the process is not listening on targetPort.

**Change.** Compare selector to labels, Ready to true, and targetPort to the listen port. Connection refused with empty endpoints is not a network policy yet.

**Guard.** Zero endpoints is an alert on this Service.

**Do not.** Recreate the Service before looking at the Ready condition.

## 793

**Question.** The auth gateway in namespace edge: the Service returns connection refused. Endpoints are empty even though pods are Running. What Ready condition and which containerPort do you compare?

**Cause.** The auth gateway in `edge` has a Service and running pods, and endpoints are empty or the target port is wrong. Running is not Ready, or the selector does not match, or the process is not listening on targetPort.

**Change.** Compare selector to labels, Ready to true, and targetPort to the listen port. Connection refused with empty endpoints is not a network policy yet.

**Guard.** Zero endpoints is an alert on this Service.

**Do not.** Recreate the Service before looking at the Ready condition.

## 794

**Question.** The auth gateway in namespace batch: the Service returns connection refused. Endpoints are empty even though pods are Running. What Ready condition and which containerPort do you compare?

**Cause.** The auth gateway in `batch` has a Service and running pods, and endpoints are empty or the target port is wrong. Running is not Ready, or the selector does not match, or the process is not listening on targetPort.

**Change.** Compare selector to labels, Ready to true, and targetPort to the listen port. Connection refused with empty endpoints is not a network policy yet.

**Guard.** Zero endpoints is an alert on this Service.

**Do not.** Recreate the Service before looking at the Ready condition.

## 795

**Question.** The auth gateway in namespace identity: the Service returns connection refused. Endpoints are empty even though pods are Running. What Ready condition and which containerPort do you compare?

**Cause.** The auth gateway in `identity` has a Service and running pods, and endpoints are empty or the target port is wrong. Running is not Ready, or the selector does not match, or the process is not listening on targetPort.

**Change.** Compare selector to labels, Ready to true, and targetPort to the listen port. Connection refused with empty endpoints is not a network policy yet.

**Guard.** Zero endpoints is an alert on this Service.

**Do not.** Recreate the Service before looking at the Ready condition.

## 796

**Question.** The image resizer in namespace prod: the Service returns connection refused. Endpoints are empty even though pods are Running. What Ready condition and which containerPort do you compare?

**Cause.** The image resizer in `prod` has a Service and running pods, and endpoints are empty or the target port is wrong. Running is not Ready, or the selector does not match, or the process is not listening on targetPort.

**Change.** Compare selector to labels, Ready to true, and targetPort to the listen port. Connection refused with empty endpoints is not a network policy yet.

**Guard.** Zero endpoints is an alert on this Service.

**Do not.** Recreate the Service before looking at the Ready condition.

## 797

**Question.** The image resizer in namespace payments: the Service returns connection refused. Endpoints are empty even though pods are Running. What Ready condition and which containerPort do you compare?

**Cause.** The image resizer in `payments` has a Service and running pods, and endpoints are empty or the target port is wrong. Running is not Ready, or the selector does not match, or the process is not listening on targetPort.

**Change.** Compare selector to labels, Ready to true, and targetPort to the listen port. Connection refused with empty endpoints is not a network policy yet.

**Guard.** Zero endpoints is an alert on this Service.

**Do not.** Recreate the Service before looking at the Ready condition.

## 798

**Question.** The image resizer in namespace edge: the Service returns connection refused. Endpoints are empty even though pods are Running. What Ready condition and which containerPort do you compare?

**Cause.** The image resizer in `edge` has a Service and running pods, and endpoints are empty or the target port is wrong. Running is not Ready, or the selector does not match, or the process is not listening on targetPort.

**Change.** Compare selector to labels, Ready to true, and targetPort to the listen port. Connection refused with empty endpoints is not a network policy yet.

**Guard.** Zero endpoints is an alert on this Service.

**Do not.** Recreate the Service before looking at the Ready condition.

## 799

**Question.** The image resizer in namespace batch: the Service returns connection refused. Endpoints are empty even though pods are Running. What Ready condition and which containerPort do you compare?

**Cause.** The image resizer in `batch` has a Service and running pods, and endpoints are empty or the target port is wrong. Running is not Ready, or the selector does not match, or the process is not listening on targetPort.

**Change.** Compare selector to labels, Ready to true, and targetPort to the listen port. Connection refused with empty endpoints is not a network policy yet.

**Guard.** Zero endpoints is an alert on this Service.

**Do not.** Recreate the Service before looking at the Ready condition.

## 800

**Question.** The image resizer in namespace identity: the Service returns connection refused. Endpoints are empty even though pods are Running. What Ready condition and which containerPort do you compare?

**Cause.** The image resizer in `identity` has a Service and running pods, and endpoints are empty or the target port is wrong. Running is not Ready, or the selector does not match, or the process is not listening on targetPort.

**Change.** Compare selector to labels, Ready to true, and targetPort to the listen port. Connection refused with empty endpoints is not a network policy yet.

**Guard.** Zero endpoints is an alert on this Service.

**Do not.** Recreate the Service before looking at the Ready condition.

## 801

**Question.** The billing consumer in namespace prod: the Service returns connection refused. Endpoints are empty even though pods are Running. What Ready condition and which containerPort do you compare?

**Cause.** The billing consumer in `prod` has a Service and running pods, and endpoints are empty or the target port is wrong. Running is not Ready, or the selector does not match, or the process is not listening on targetPort.

**Change.** Compare selector to labels, Ready to true, and targetPort to the listen port. Connection refused with empty endpoints is not a network policy yet.

**Guard.** Zero endpoints is an alert on this Service.

**Do not.** Recreate the Service before looking at the Ready condition.

## 802

**Question.** The billing consumer in namespace payments: the Service returns connection refused. Endpoints are empty even though pods are Running. What Ready condition and which containerPort do you compare?

**Cause.** The billing consumer in `payments` has a Service and running pods, and endpoints are empty or the target port is wrong. Running is not Ready, or the selector does not match, or the process is not listening on targetPort.

**Change.** Compare selector to labels, Ready to true, and targetPort to the listen port. Connection refused with empty endpoints is not a network policy yet.

**Guard.** Zero endpoints is an alert on this Service.

**Do not.** Recreate the Service before looking at the Ready condition.

## 803

**Question.** The billing consumer in namespace edge: the Service returns connection refused. Endpoints are empty even though pods are Running. What Ready condition and which containerPort do you compare?

**Cause.** The billing consumer in `edge` has a Service and running pods, and endpoints are empty or the target port is wrong. Running is not Ready, or the selector does not match, or the process is not listening on targetPort.

**Change.** Compare selector to labels, Ready to true, and targetPort to the listen port. Connection refused with empty endpoints is not a network policy yet.

**Guard.** Zero endpoints is an alert on this Service.

**Do not.** Recreate the Service before looking at the Ready condition.

## 804

**Question.** The billing consumer in namespace batch: the Service returns connection refused. Endpoints are empty even though pods are Running. What Ready condition and which containerPort do you compare?

**Cause.** The billing consumer in `batch` has a Service and running pods, and endpoints are empty or the target port is wrong. Running is not Ready, or the selector does not match, or the process is not listening on targetPort.

**Change.** Compare selector to labels, Ready to true, and targetPort to the listen port. Connection refused with empty endpoints is not a network policy yet.

**Guard.** Zero endpoints is an alert on this Service.

**Do not.** Recreate the Service before looking at the Ready condition.

## 805

**Question.** The billing consumer in namespace identity: the Service returns connection refused. Endpoints are empty even though pods are Running. What Ready condition and which containerPort do you compare?

**Cause.** The billing consumer in `identity` has a Service and running pods, and endpoints are empty or the target port is wrong. Running is not Ready, or the selector does not match, or the process is not listening on targetPort.

**Change.** Compare selector to labels, Ready to true, and targetPort to the listen port. Connection refused with empty endpoints is not a network policy yet.

**Guard.** Zero endpoints is an alert on this Service.

**Do not.** Recreate the Service before looking at the Ready condition.

## 806

**Question.** The notification sender in namespace prod: the Service returns connection refused. Endpoints are empty even though pods are Running. What Ready condition and which containerPort do you compare?

**Cause.** The notification sender in `prod` has a Service and running pods, and endpoints are empty or the target port is wrong. Running is not Ready, or the selector does not match, or the process is not listening on targetPort.

**Change.** Compare selector to labels, Ready to true, and targetPort to the listen port. Connection refused with empty endpoints is not a network policy yet.

**Guard.** Zero endpoints is an alert on this Service.

**Do not.** Recreate the Service before looking at the Ready condition.

## 807

**Question.** The notification sender in namespace payments: the Service returns connection refused. Endpoints are empty even though pods are Running. What Ready condition and which containerPort do you compare?

**Cause.** The notification sender in `payments` has a Service and running pods, and endpoints are empty or the target port is wrong. Running is not Ready, or the selector does not match, or the process is not listening on targetPort.

**Change.** Compare selector to labels, Ready to true, and targetPort to the listen port. Connection refused with empty endpoints is not a network policy yet.

**Guard.** Zero endpoints is an alert on this Service.

**Do not.** Recreate the Service before looking at the Ready condition.

## 808

**Question.** The notification sender in namespace edge: the Service returns connection refused. Endpoints are empty even though pods are Running. What Ready condition and which containerPort do you compare?

**Cause.** The notification sender in `edge` has a Service and running pods, and endpoints are empty or the target port is wrong. Running is not Ready, or the selector does not match, or the process is not listening on targetPort.

**Change.** Compare selector to labels, Ready to true, and targetPort to the listen port. Connection refused with empty endpoints is not a network policy yet.

**Guard.** Zero endpoints is an alert on this Service.

**Do not.** Recreate the Service before looking at the Ready condition.

## 809

**Question.** The notification sender in namespace batch: the Service returns connection refused. Endpoints are empty even though pods are Running. What Ready condition and which containerPort do you compare?

**Cause.** The notification sender in `batch` has a Service and running pods, and endpoints are empty or the target port is wrong. Running is not Ready, or the selector does not match, or the process is not listening on targetPort.

**Change.** Compare selector to labels, Ready to true, and targetPort to the listen port. Connection refused with empty endpoints is not a network policy yet.

**Guard.** Zero endpoints is an alert on this Service.

**Do not.** Recreate the Service before looking at the Ready condition.

## 810

**Question.** The notification sender in namespace identity: the Service returns connection refused. Endpoints are empty even though pods are Running. What Ready condition and which containerPort do you compare?

**Cause.** The notification sender in `identity` has a Service and running pods, and endpoints are empty or the target port is wrong. Running is not Ready, or the selector does not match, or the process is not listening on targetPort.

**Change.** Compare selector to labels, Ready to true, and targetPort to the listen port. Connection refused with empty endpoints is not a network policy yet.

**Guard.** Zero endpoints is an alert on this Service.

**Do not.** Recreate the Service before looking at the Ready condition.

## 811

**Question.** The graphql gateway in namespace prod: the Service returns connection refused. Endpoints are empty even though pods are Running. What Ready condition and which containerPort do you compare?

**Cause.** The graphql gateway in `prod` has a Service and running pods, and endpoints are empty or the target port is wrong. Running is not Ready, or the selector does not match, or the process is not listening on targetPort.

**Change.** Compare selector to labels, Ready to true, and targetPort to the listen port. Connection refused with empty endpoints is not a network policy yet.

**Guard.** Zero endpoints is an alert on this Service.

**Do not.** Recreate the Service before looking at the Ready condition.

## 812

**Question.** The graphql gateway in namespace payments: the Service returns connection refused. Endpoints are empty even though pods are Running. What Ready condition and which containerPort do you compare?

**Cause.** The graphql gateway in `payments` has a Service and running pods, and endpoints are empty or the target port is wrong. Running is not Ready, or the selector does not match, or the process is not listening on targetPort.

**Change.** Compare selector to labels, Ready to true, and targetPort to the listen port. Connection refused with empty endpoints is not a network policy yet.

**Guard.** Zero endpoints is an alert on this Service.

**Do not.** Recreate the Service before looking at the Ready condition.

## 813

**Question.** The graphql gateway in namespace edge: the Service returns connection refused. Endpoints are empty even though pods are Running. What Ready condition and which containerPort do you compare?

**Cause.** The graphql gateway in `edge` has a Service and running pods, and endpoints are empty or the target port is wrong. Running is not Ready, or the selector does not match, or the process is not listening on targetPort.

**Change.** Compare selector to labels, Ready to true, and targetPort to the listen port. Connection refused with empty endpoints is not a network policy yet.

**Guard.** Zero endpoints is an alert on this Service.

**Do not.** Recreate the Service before looking at the Ready condition.

## 814

**Question.** The graphql gateway in namespace batch: the Service returns connection refused. Endpoints are empty even though pods are Running. What Ready condition and which containerPort do you compare?

**Cause.** The graphql gateway in `batch` has a Service and running pods, and endpoints are empty or the target port is wrong. Running is not Ready, or the selector does not match, or the process is not listening on targetPort.

**Change.** Compare selector to labels, Ready to true, and targetPort to the listen port. Connection refused with empty endpoints is not a network policy yet.

**Guard.** Zero endpoints is an alert on this Service.

**Do not.** Recreate the Service before looking at the Ready condition.

## 815

**Question.** The graphql gateway in namespace identity: the Service returns connection refused. Endpoints are empty even though pods are Running. What Ready condition and which containerPort do you compare?

**Cause.** The graphql gateway in `identity` has a Service and running pods, and endpoints are empty or the target port is wrong. Running is not Ready, or the selector does not match, or the process is not listening on targetPort.

**Change.** Compare selector to labels, Ready to true, and targetPort to the listen port. Connection refused with empty endpoints is not a network policy yet.

**Guard.** Zero endpoints is an alert on this Service.

**Do not.** Recreate the Service before looking at the Ready condition.

## 816

**Question.** The feature-flag service in namespace prod: the Service returns connection refused. Endpoints are empty even though pods are Running. What Ready condition and which containerPort do you compare?

**Cause.** The feature-flag service in `prod` has a Service and running pods, and endpoints are empty or the target port is wrong. Running is not Ready, or the selector does not match, or the process is not listening on targetPort.

**Change.** Compare selector to labels, Ready to true, and targetPort to the listen port. Connection refused with empty endpoints is not a network policy yet.

**Guard.** Zero endpoints is an alert on this Service.

**Do not.** Recreate the Service before looking at the Ready condition.

## 817

**Question.** The feature-flag service in namespace payments: the Service returns connection refused. Endpoints are empty even though pods are Running. What Ready condition and which containerPort do you compare?

**Cause.** The feature-flag service in `payments` has a Service and running pods, and endpoints are empty or the target port is wrong. Running is not Ready, or the selector does not match, or the process is not listening on targetPort.

**Change.** Compare selector to labels, Ready to true, and targetPort to the listen port. Connection refused with empty endpoints is not a network policy yet.

**Guard.** Zero endpoints is an alert on this Service.

**Do not.** Recreate the Service before looking at the Ready condition.

## 818

**Question.** The feature-flag service in namespace edge: the Service returns connection refused. Endpoints are empty even though pods are Running. What Ready condition and which containerPort do you compare?

**Cause.** The feature-flag service in `edge` has a Service and running pods, and endpoints are empty or the target port is wrong. Running is not Ready, or the selector does not match, or the process is not listening on targetPort.

**Change.** Compare selector to labels, Ready to true, and targetPort to the listen port. Connection refused with empty endpoints is not a network policy yet.

**Guard.** Zero endpoints is an alert on this Service.

**Do not.** Recreate the Service before looking at the Ready condition.

## 819

**Question.** The feature-flag service in namespace batch: the Service returns connection refused. Endpoints are empty even though pods are Running. What Ready condition and which containerPort do you compare?

**Cause.** The feature-flag service in `batch` has a Service and running pods, and endpoints are empty or the target port is wrong. Running is not Ready, or the selector does not match, or the process is not listening on targetPort.

**Change.** Compare selector to labels, Ready to true, and targetPort to the listen port. Connection refused with empty endpoints is not a network policy yet.

**Guard.** Zero endpoints is an alert on this Service.

**Do not.** Recreate the Service before looking at the Ready condition.

## 820

**Question.** The feature-flag service in namespace identity: the Service returns connection refused. Endpoints are empty even though pods are Running. What Ready condition and which containerPort do you compare?

**Cause.** The feature-flag service in `identity` has a Service and running pods, and endpoints are empty or the target port is wrong. Running is not Ready, or the selector does not match, or the process is not listening on targetPort.

**Change.** Compare selector to labels, Ready to true, and targetPort to the listen port. Connection refused with empty endpoints is not a network policy yet.

**Guard.** Zero endpoints is an alert on this Service.

**Do not.** Recreate the Service before looking at the Ready condition.

## 821

**Question.** The audit logger in namespace prod: the Service returns connection refused. Endpoints are empty even though pods are Running. What Ready condition and which containerPort do you compare?

**Cause.** The audit logger in `prod` has a Service and running pods, and endpoints are empty or the target port is wrong. Running is not Ready, or the selector does not match, or the process is not listening on targetPort.

**Change.** Compare selector to labels, Ready to true, and targetPort to the listen port. Connection refused with empty endpoints is not a network policy yet.

**Guard.** Zero endpoints is an alert on this Service.

**Do not.** Recreate the Service before looking at the Ready condition.

## 822

**Question.** The audit logger in namespace payments: the Service returns connection refused. Endpoints are empty even though pods are Running. What Ready condition and which containerPort do you compare?

**Cause.** The audit logger in `payments` has a Service and running pods, and endpoints are empty or the target port is wrong. Running is not Ready, or the selector does not match, or the process is not listening on targetPort.

**Change.** Compare selector to labels, Ready to true, and targetPort to the listen port. Connection refused with empty endpoints is not a network policy yet.

**Guard.** Zero endpoints is an alert on this Service.

**Do not.** Recreate the Service before looking at the Ready condition.

## 823

**Question.** The audit logger in namespace edge: the Service returns connection refused. Endpoints are empty even though pods are Running. What Ready condition and which containerPort do you compare?

**Cause.** The audit logger in `edge` has a Service and running pods, and endpoints are empty or the target port is wrong. Running is not Ready, or the selector does not match, or the process is not listening on targetPort.

**Change.** Compare selector to labels, Ready to true, and targetPort to the listen port. Connection refused with empty endpoints is not a network policy yet.

**Guard.** Zero endpoints is an alert on this Service.

**Do not.** Recreate the Service before looking at the Ready condition.

## 824

**Question.** The audit logger in namespace batch: the Service returns connection refused. Endpoints are empty even though pods are Running. What Ready condition and which containerPort do you compare?

**Cause.** The audit logger in `batch` has a Service and running pods, and endpoints are empty or the target port is wrong. Running is not Ready, or the selector does not match, or the process is not listening on targetPort.

**Change.** Compare selector to labels, Ready to true, and targetPort to the listen port. Connection refused with empty endpoints is not a network policy yet.

**Guard.** Zero endpoints is an alert on this Service.

**Do not.** Recreate the Service before looking at the Ready condition.

## 825

**Question.** The audit logger in namespace identity: the Service returns connection refused. Endpoints are empty even though pods are Running. What Ready condition and which containerPort do you compare?

**Cause.** The audit logger in `identity` has a Service and running pods, and endpoints are empty or the target port is wrong. Running is not Ready, or the selector does not match, or the process is not listening on targetPort.

**Change.** Compare selector to labels, Ready to true, and targetPort to the listen port. Connection refused with empty endpoints is not a network policy yet.

**Guard.** Zero endpoints is an alert on this Service.

**Do not.** Recreate the Service before looking at the Ready condition.

## 826

**Question.** The pdf renderer in namespace prod: the Service returns connection refused. Endpoints are empty even though pods are Running. What Ready condition and which containerPort do you compare?

**Cause.** The pdf renderer in `prod` has a Service and running pods, and endpoints are empty or the target port is wrong. Running is not Ready, or the selector does not match, or the process is not listening on targetPort.

**Change.** Compare selector to labels, Ready to true, and targetPort to the listen port. Connection refused with empty endpoints is not a network policy yet.

**Guard.** Zero endpoints is an alert on this Service.

**Do not.** Recreate the Service before looking at the Ready condition.

## 827

**Question.** The pdf renderer in namespace payments: the Service returns connection refused. Endpoints are empty even though pods are Running. What Ready condition and which containerPort do you compare?

**Cause.** The pdf renderer in `payments` has a Service and running pods, and endpoints are empty or the target port is wrong. Running is not Ready, or the selector does not match, or the process is not listening on targetPort.

**Change.** Compare selector to labels, Ready to true, and targetPort to the listen port. Connection refused with empty endpoints is not a network policy yet.

**Guard.** Zero endpoints is an alert on this Service.

**Do not.** Recreate the Service before looking at the Ready condition.

## 828

**Question.** The pdf renderer in namespace edge: the Service returns connection refused. Endpoints are empty even though pods are Running. What Ready condition and which containerPort do you compare?

**Cause.** The pdf renderer in `edge` has a Service and running pods, and endpoints are empty or the target port is wrong. Running is not Ready, or the selector does not match, or the process is not listening on targetPort.

**Change.** Compare selector to labels, Ready to true, and targetPort to the listen port. Connection refused with empty endpoints is not a network policy yet.

**Guard.** Zero endpoints is an alert on this Service.

**Do not.** Recreate the Service before looking at the Ready condition.

## 829

**Question.** The pdf renderer in namespace batch: the Service returns connection refused. Endpoints are empty even though pods are Running. What Ready condition and which containerPort do you compare?

**Cause.** The pdf renderer in `batch` has a Service and running pods, and endpoints are empty or the target port is wrong. Running is not Ready, or the selector does not match, or the process is not listening on targetPort.

**Change.** Compare selector to labels, Ready to true, and targetPort to the listen port. Connection refused with empty endpoints is not a network policy yet.

**Guard.** Zero endpoints is an alert on this Service.

**Do not.** Recreate the Service before looking at the Ready condition.

## 830

**Question.** The pdf renderer in namespace identity: the Service returns connection refused. Endpoints are empty even though pods are Running. What Ready condition and which containerPort do you compare?

**Cause.** The pdf renderer in `identity` has a Service and running pods, and endpoints are empty or the target port is wrong. Running is not Ready, or the selector does not match, or the process is not listening on targetPort.

**Change.** Compare selector to labels, Ready to true, and targetPort to the listen port. Connection refused with empty endpoints is not a network policy yet.

**Guard.** Zero endpoints is an alert on this Service.

**Do not.** Recreate the Service before looking at the Ready condition.

## 831

**Question.** The catalog API in namespace prod: the Service returns connection refused. Endpoints are empty even though pods are Running. What Ready condition and which containerPort do you compare?

**Cause.** The catalog API in `prod` has a Service and running pods, and endpoints are empty or the target port is wrong. Running is not Ready, or the selector does not match, or the process is not listening on targetPort.

**Change.** Compare selector to labels, Ready to true, and targetPort to the listen port. Connection refused with empty endpoints is not a network policy yet.

**Guard.** Zero endpoints is an alert on this Service.

**Do not.** Recreate the Service before looking at the Ready condition.

## 832

**Question.** The catalog API in namespace payments: the Service returns connection refused. Endpoints are empty even though pods are Running. What Ready condition and which containerPort do you compare?

**Cause.** The catalog API in `payments` has a Service and running pods, and endpoints are empty or the target port is wrong. Running is not Ready, or the selector does not match, or the process is not listening on targetPort.

**Change.** Compare selector to labels, Ready to true, and targetPort to the listen port. Connection refused with empty endpoints is not a network policy yet.

**Guard.** Zero endpoints is an alert on this Service.

**Do not.** Recreate the Service before looking at the Ready condition.

## 833

**Question.** The catalog API in namespace edge: the Service returns connection refused. Endpoints are empty even though pods are Running. What Ready condition and which containerPort do you compare?

**Cause.** The catalog API in `edge` has a Service and running pods, and endpoints are empty or the target port is wrong. Running is not Ready, or the selector does not match, or the process is not listening on targetPort.

**Change.** Compare selector to labels, Ready to true, and targetPort to the listen port. Connection refused with empty endpoints is not a network policy yet.

**Guard.** Zero endpoints is an alert on this Service.

**Do not.** Recreate the Service before looking at the Ready condition.

## 834

**Question.** The catalog API in namespace batch: the Service returns connection refused. Endpoints are empty even though pods are Running. What Ready condition and which containerPort do you compare?

**Cause.** The catalog API in `batch` has a Service and running pods, and endpoints are empty or the target port is wrong. Running is not Ready, or the selector does not match, or the process is not listening on targetPort.

**Change.** Compare selector to labels, Ready to true, and targetPort to the listen port. Connection refused with empty endpoints is not a network policy yet.

**Guard.** Zero endpoints is an alert on this Service.

**Do not.** Recreate the Service before looking at the Ready condition.

## 835

**Question.** The catalog API in namespace identity: the Service returns connection refused. Endpoints are empty even though pods are Running. What Ready condition and which containerPort do you compare?

**Cause.** The catalog API in `identity` has a Service and running pods, and endpoints are empty or the target port is wrong. Running is not Ready, or the selector does not match, or the process is not listening on targetPort.

**Change.** Compare selector to labels, Ready to true, and targetPort to the listen port. Connection refused with empty endpoints is not a network policy yet.

**Guard.** Zero endpoints is an alert on this Service.

**Do not.** Recreate the Service before looking at the Ready condition.

## 836

**Question.** The checkout API in namespace prod: some clients get 503 and others do not. A rollout is half-finished and only the new pods fail readiness. Why is that the strategy working as designed, and when do you abort?

**Cause.** The checkout API in `prod` is mid-rollout. New pods fail readiness and old pods still serve. Clients that hit a new pod, or an ingress that picked an unready backend, get 503. Clients on the old pods do not.

**Change.** This is the strategy working until you decide the new version is bad. Fix readiness or roll back. Do not delete the old ReplicaSet to make the 503s 'consistent'.

**Guard.** A canary or a rollout is aborted when the new pods cannot go Ready.

**Do not.** Scale to zero and back.

## 837

**Question.** The checkout API in namespace payments: some clients get 503 and others do not. A rollout is half-finished and only the new pods fail readiness. Why is that the strategy working as designed, and when do you abort?

**Cause.** The checkout API in `payments` is mid-rollout. New pods fail readiness and old pods still serve. Clients that hit a new pod, or an ingress that picked an unready backend, get 503. Clients on the old pods do not.

**Change.** This is the strategy working until you decide the new version is bad. Fix readiness or roll back. Do not delete the old ReplicaSet to make the 503s 'consistent'.

**Guard.** A canary or a rollout is aborted when the new pods cannot go Ready.

**Do not.** Scale to zero and back.

## 838

**Question.** The checkout API in namespace edge: some clients get 503 and others do not. A rollout is half-finished and only the new pods fail readiness. Why is that the strategy working as designed, and when do you abort?

**Cause.** The checkout API in `edge` is mid-rollout. New pods fail readiness and old pods still serve. Clients that hit a new pod, or an ingress that picked an unready backend, get 503. Clients on the old pods do not.

**Change.** This is the strategy working until you decide the new version is bad. Fix readiness or roll back. Do not delete the old ReplicaSet to make the 503s 'consistent'.

**Guard.** A canary or a rollout is aborted when the new pods cannot go Ready.

**Do not.** Scale to zero and back.

## 839

**Question.** The checkout API in namespace batch: some clients get 503 and others do not. A rollout is half-finished and only the new pods fail readiness. Why is that the strategy working as designed, and when do you abort?

**Cause.** The checkout API in `batch` is mid-rollout. New pods fail readiness and old pods still serve. Clients that hit a new pod, or an ingress that picked an unready backend, get 503. Clients on the old pods do not.

**Change.** This is the strategy working until you decide the new version is bad. Fix readiness or roll back. Do not delete the old ReplicaSet to make the 503s 'consistent'.

**Guard.** A canary or a rollout is aborted when the new pods cannot go Ready.

**Do not.** Scale to zero and back.

## 840

**Question.** The checkout API in namespace identity: some clients get 503 and others do not. A rollout is half-finished and only the new pods fail readiness. Why is that the strategy working as designed, and when do you abort?

**Cause.** The checkout API in `identity` is mid-rollout. New pods fail readiness and old pods still serve. Clients that hit a new pod, or an ingress that picked an unready backend, get 503. Clients on the old pods do not.

**Change.** This is the strategy working until you decide the new version is bad. Fix readiness or roll back. Do not delete the old ReplicaSet to make the 503s 'consistent'.

**Guard.** A canary or a rollout is aborted when the new pods cannot go Ready.

**Do not.** Scale to zero and back.

## 841

**Question.** The invoice worker in namespace prod: some clients get 503 and others do not. A rollout is half-finished and only the new pods fail readiness. Why is that the strategy working as designed, and when do you abort?

**Cause.** The invoice worker in `prod` is mid-rollout. New pods fail readiness and old pods still serve. Clients that hit a new pod, or an ingress that picked an unready backend, get 503. Clients on the old pods do not.

**Change.** This is the strategy working until you decide the new version is bad. Fix readiness or roll back. Do not delete the old ReplicaSet to make the 503s 'consistent'.

**Guard.** A canary or a rollout is aborted when the new pods cannot go Ready.

**Do not.** Scale to zero and back.

## 842

**Question.** The invoice worker in namespace payments: some clients get 503 and others do not. A rollout is half-finished and only the new pods fail readiness. Why is that the strategy working as designed, and when do you abort?

**Cause.** The invoice worker in `payments` is mid-rollout. New pods fail readiness and old pods still serve. Clients that hit a new pod, or an ingress that picked an unready backend, get 503. Clients on the old pods do not.

**Change.** This is the strategy working until you decide the new version is bad. Fix readiness or roll back. Do not delete the old ReplicaSet to make the 503s 'consistent'.

**Guard.** A canary or a rollout is aborted when the new pods cannot go Ready.

**Do not.** Scale to zero and back.

## 843

**Question.** The invoice worker in namespace edge: some clients get 503 and others do not. A rollout is half-finished and only the new pods fail readiness. Why is that the strategy working as designed, and when do you abort?

**Cause.** The invoice worker in `edge` is mid-rollout. New pods fail readiness and old pods still serve. Clients that hit a new pod, or an ingress that picked an unready backend, get 503. Clients on the old pods do not.

**Change.** This is the strategy working until you decide the new version is bad. Fix readiness or roll back. Do not delete the old ReplicaSet to make the 503s 'consistent'.

**Guard.** A canary or a rollout is aborted when the new pods cannot go Ready.

**Do not.** Scale to zero and back.

## 844

**Question.** The invoice worker in namespace batch: some clients get 503 and others do not. A rollout is half-finished and only the new pods fail readiness. Why is that the strategy working as designed, and when do you abort?

**Cause.** The invoice worker in `batch` is mid-rollout. New pods fail readiness and old pods still serve. Clients that hit a new pod, or an ingress that picked an unready backend, get 503. Clients on the old pods do not.

**Change.** This is the strategy working until you decide the new version is bad. Fix readiness or roll back. Do not delete the old ReplicaSet to make the 503s 'consistent'.

**Guard.** A canary or a rollout is aborted when the new pods cannot go Ready.

**Do not.** Scale to zero and back.

## 845

**Question.** The invoice worker in namespace identity: some clients get 503 and others do not. A rollout is half-finished and only the new pods fail readiness. Why is that the strategy working as designed, and when do you abort?

**Cause.** The invoice worker in `identity` is mid-rollout. New pods fail readiness and old pods still serve. Clients that hit a new pod, or an ingress that picked an unready backend, get 503. Clients on the old pods do not.

**Change.** This is the strategy working until you decide the new version is bad. Fix readiness or roll back. Do not delete the old ReplicaSet to make the 503s 'consistent'.

**Guard.** A canary or a rollout is aborted when the new pods cannot go Ready.

**Do not.** Scale to zero and back.

## 846

**Question.** The session service in namespace prod: some clients get 503 and others do not. A rollout is half-finished and only the new pods fail readiness. Why is that the strategy working as designed, and when do you abort?

**Cause.** The session service in `prod` is mid-rollout. New pods fail readiness and old pods still serve. Clients that hit a new pod, or an ingress that picked an unready backend, get 503. Clients on the old pods do not.

**Change.** This is the strategy working until you decide the new version is bad. Fix readiness or roll back. Do not delete the old ReplicaSet to make the 503s 'consistent'.

**Guard.** A canary or a rollout is aborted when the new pods cannot go Ready.

**Do not.** Scale to zero and back.

## 847

**Question.** The session service in namespace payments: some clients get 503 and others do not. A rollout is half-finished and only the new pods fail readiness. Why is that the strategy working as designed, and when do you abort?

**Cause.** The session service in `payments` is mid-rollout. New pods fail readiness and old pods still serve. Clients that hit a new pod, or an ingress that picked an unready backend, get 503. Clients on the old pods do not.

**Change.** This is the strategy working until you decide the new version is bad. Fix readiness or roll back. Do not delete the old ReplicaSet to make the 503s 'consistent'.

**Guard.** A canary or a rollout is aborted when the new pods cannot go Ready.

**Do not.** Scale to zero and back.

## 848

**Question.** The session service in namespace edge: some clients get 503 and others do not. A rollout is half-finished and only the new pods fail readiness. Why is that the strategy working as designed, and when do you abort?

**Cause.** The session service in `edge` is mid-rollout. New pods fail readiness and old pods still serve. Clients that hit a new pod, or an ingress that picked an unready backend, get 503. Clients on the old pods do not.

**Change.** This is the strategy working until you decide the new version is bad. Fix readiness or roll back. Do not delete the old ReplicaSet to make the 503s 'consistent'.

**Guard.** A canary or a rollout is aborted when the new pods cannot go Ready.

**Do not.** Scale to zero and back.

## 849

**Question.** The session service in namespace batch: some clients get 503 and others do not. A rollout is half-finished and only the new pods fail readiness. Why is that the strategy working as designed, and when do you abort?

**Cause.** The session service in `batch` is mid-rollout. New pods fail readiness and old pods still serve. Clients that hit a new pod, or an ingress that picked an unready backend, get 503. Clients on the old pods do not.

**Change.** This is the strategy working until you decide the new version is bad. Fix readiness or roll back. Do not delete the old ReplicaSet to make the 503s 'consistent'.

**Guard.** A canary or a rollout is aborted when the new pods cannot go Ready.

**Do not.** Scale to zero and back.

## 850

**Question.** The session service in namespace identity: some clients get 503 and others do not. A rollout is half-finished and only the new pods fail readiness. Why is that the strategy working as designed, and when do you abort?

**Cause.** The session service in `identity` is mid-rollout. New pods fail readiness and old pods still serve. Clients that hit a new pod, or an ingress that picked an unready backend, get 503. Clients on the old pods do not.

**Change.** This is the strategy working until you decide the new version is bad. Fix readiness or roll back. Do not delete the old ReplicaSet to make the 503s 'consistent'.

**Guard.** A canary or a rollout is aborted when the new pods cannot go Ready.

**Do not.** Scale to zero and back.

## 851

**Question.** The search indexer in namespace prod: some clients get 503 and others do not. A rollout is half-finished and only the new pods fail readiness. Why is that the strategy working as designed, and when do you abort?

**Cause.** The search indexer in `prod` is mid-rollout. New pods fail readiness and old pods still serve. Clients that hit a new pod, or an ingress that picked an unready backend, get 503. Clients on the old pods do not.

**Change.** This is the strategy working until you decide the new version is bad. Fix readiness or roll back. Do not delete the old ReplicaSet to make the 503s 'consistent'.

**Guard.** A canary or a rollout is aborted when the new pods cannot go Ready.

**Do not.** Scale to zero and back.

## 852

**Question.** The search indexer in namespace payments: some clients get 503 and others do not. A rollout is half-finished and only the new pods fail readiness. Why is that the strategy working as designed, and when do you abort?

**Cause.** The search indexer in `payments` is mid-rollout. New pods fail readiness and old pods still serve. Clients that hit a new pod, or an ingress that picked an unready backend, get 503. Clients on the old pods do not.

**Change.** This is the strategy working until you decide the new version is bad. Fix readiness or roll back. Do not delete the old ReplicaSet to make the 503s 'consistent'.

**Guard.** A canary or a rollout is aborted when the new pods cannot go Ready.

**Do not.** Scale to zero and back.

## 853

**Question.** The search indexer in namespace edge: some clients get 503 and others do not. A rollout is half-finished and only the new pods fail readiness. Why is that the strategy working as designed, and when do you abort?

**Cause.** The search indexer in `edge` is mid-rollout. New pods fail readiness and old pods still serve. Clients that hit a new pod, or an ingress that picked an unready backend, get 503. Clients on the old pods do not.

**Change.** This is the strategy working until you decide the new version is bad. Fix readiness or roll back. Do not delete the old ReplicaSet to make the 503s 'consistent'.

**Guard.** A canary or a rollout is aborted when the new pods cannot go Ready.

**Do not.** Scale to zero and back.

## 854

**Question.** The search indexer in namespace batch: some clients get 503 and others do not. A rollout is half-finished and only the new pods fail readiness. Why is that the strategy working as designed, and when do you abort?

**Cause.** The search indexer in `batch` is mid-rollout. New pods fail readiness and old pods still serve. Clients that hit a new pod, or an ingress that picked an unready backend, get 503. Clients on the old pods do not.

**Change.** This is the strategy working until you decide the new version is bad. Fix readiness or roll back. Do not delete the old ReplicaSet to make the 503s 'consistent'.

**Guard.** A canary or a rollout is aborted when the new pods cannot go Ready.

**Do not.** Scale to zero and back.

## 855

**Question.** The search indexer in namespace identity: some clients get 503 and others do not. A rollout is half-finished and only the new pods fail readiness. Why is that the strategy working as designed, and when do you abort?

**Cause.** The search indexer in `identity` is mid-rollout. New pods fail readiness and old pods still serve. Clients that hit a new pod, or an ingress that picked an unready backend, get 503. Clients on the old pods do not.

**Change.** This is the strategy working until you decide the new version is bad. Fix readiness or roll back. Do not delete the old ReplicaSet to make the 503s 'consistent'.

**Guard.** A canary or a rollout is aborted when the new pods cannot go Ready.

**Do not.** Scale to zero and back.

## 856

**Question.** The webhook receiver in namespace prod: some clients get 503 and others do not. A rollout is half-finished and only the new pods fail readiness. Why is that the strategy working as designed, and when do you abort?

**Cause.** The webhook receiver in `prod` is mid-rollout. New pods fail readiness and old pods still serve. Clients that hit a new pod, or an ingress that picked an unready backend, get 503. Clients on the old pods do not.

**Change.** This is the strategy working until you decide the new version is bad. Fix readiness or roll back. Do not delete the old ReplicaSet to make the 503s 'consistent'.

**Guard.** A canary or a rollout is aborted when the new pods cannot go Ready.

**Do not.** Scale to zero and back.

## 857

**Question.** The webhook receiver in namespace payments: some clients get 503 and others do not. A rollout is half-finished and only the new pods fail readiness. Why is that the strategy working as designed, and when do you abort?

**Cause.** The webhook receiver in `payments` is mid-rollout. New pods fail readiness and old pods still serve. Clients that hit a new pod, or an ingress that picked an unready backend, get 503. Clients on the old pods do not.

**Change.** This is the strategy working until you decide the new version is bad. Fix readiness or roll back. Do not delete the old ReplicaSet to make the 503s 'consistent'.

**Guard.** A canary or a rollout is aborted when the new pods cannot go Ready.

**Do not.** Scale to zero and back.

## 858

**Question.** The webhook receiver in namespace edge: some clients get 503 and others do not. A rollout is half-finished and only the new pods fail readiness. Why is that the strategy working as designed, and when do you abort?

**Cause.** The webhook receiver in `edge` is mid-rollout. New pods fail readiness and old pods still serve. Clients that hit a new pod, or an ingress that picked an unready backend, get 503. Clients on the old pods do not.

**Change.** This is the strategy working until you decide the new version is bad. Fix readiness or roll back. Do not delete the old ReplicaSet to make the 503s 'consistent'.

**Guard.** A canary or a rollout is aborted when the new pods cannot go Ready.

**Do not.** Scale to zero and back.

## 859

**Question.** The webhook receiver in namespace batch: some clients get 503 and others do not. A rollout is half-finished and only the new pods fail readiness. Why is that the strategy working as designed, and when do you abort?

**Cause.** The webhook receiver in `batch` is mid-rollout. New pods fail readiness and old pods still serve. Clients that hit a new pod, or an ingress that picked an unready backend, get 503. Clients on the old pods do not.

**Change.** This is the strategy working until you decide the new version is bad. Fix readiness or roll back. Do not delete the old ReplicaSet to make the 503s 'consistent'.

**Guard.** A canary or a rollout is aborted when the new pods cannot go Ready.

**Do not.** Scale to zero and back.

## 860

**Question.** The webhook receiver in namespace identity: some clients get 503 and others do not. A rollout is half-finished and only the new pods fail readiness. Why is that the strategy working as designed, and when do you abort?

**Cause.** The webhook receiver in `identity` is mid-rollout. New pods fail readiness and old pods still serve. Clients that hit a new pod, or an ingress that picked an unready backend, get 503. Clients on the old pods do not.

**Change.** This is the strategy working until you decide the new version is bad. Fix readiness or roll back. Do not delete the old ReplicaSet to make the 503s 'consistent'.

**Guard.** A canary or a rollout is aborted when the new pods cannot go Ready.

**Do not.** Scale to zero and back.

## 861

**Question.** The report exporter in namespace prod: some clients get 503 and others do not. A rollout is half-finished and only the new pods fail readiness. Why is that the strategy working as designed, and when do you abort?

**Cause.** The report exporter in `prod` is mid-rollout. New pods fail readiness and old pods still serve. Clients that hit a new pod, or an ingress that picked an unready backend, get 503. Clients on the old pods do not.

**Change.** This is the strategy working until you decide the new version is bad. Fix readiness or roll back. Do not delete the old ReplicaSet to make the 503s 'consistent'.

**Guard.** A canary or a rollout is aborted when the new pods cannot go Ready.

**Do not.** Scale to zero and back.

## 862

**Question.** The report exporter in namespace payments: some clients get 503 and others do not. A rollout is half-finished and only the new pods fail readiness. Why is that the strategy working as designed, and when do you abort?

**Cause.** The report exporter in `payments` is mid-rollout. New pods fail readiness and old pods still serve. Clients that hit a new pod, or an ingress that picked an unready backend, get 503. Clients on the old pods do not.

**Change.** This is the strategy working until you decide the new version is bad. Fix readiness or roll back. Do not delete the old ReplicaSet to make the 503s 'consistent'.

**Guard.** A canary or a rollout is aborted when the new pods cannot go Ready.

**Do not.** Scale to zero and back.

## 863

**Question.** The report exporter in namespace edge: some clients get 503 and others do not. A rollout is half-finished and only the new pods fail readiness. Why is that the strategy working as designed, and when do you abort?

**Cause.** The report exporter in `edge` is mid-rollout. New pods fail readiness and old pods still serve. Clients that hit a new pod, or an ingress that picked an unready backend, get 503. Clients on the old pods do not.

**Change.** This is the strategy working until you decide the new version is bad. Fix readiness or roll back. Do not delete the old ReplicaSet to make the 503s 'consistent'.

**Guard.** A canary or a rollout is aborted when the new pods cannot go Ready.

**Do not.** Scale to zero and back.

## 864

**Question.** The report exporter in namespace batch: some clients get 503 and others do not. A rollout is half-finished and only the new pods fail readiness. Why is that the strategy working as designed, and when do you abort?

**Cause.** The report exporter in `batch` is mid-rollout. New pods fail readiness and old pods still serve. Clients that hit a new pod, or an ingress that picked an unready backend, get 503. Clients on the old pods do not.

**Change.** This is the strategy working until you decide the new version is bad. Fix readiness or roll back. Do not delete the old ReplicaSet to make the 503s 'consistent'.

**Guard.** A canary or a rollout is aborted when the new pods cannot go Ready.

**Do not.** Scale to zero and back.

## 865

**Question.** The report exporter in namespace identity: some clients get 503 and others do not. A rollout is half-finished and only the new pods fail readiness. Why is that the strategy working as designed, and when do you abort?

**Cause.** The report exporter in `identity` is mid-rollout. New pods fail readiness and old pods still serve. Clients that hit a new pod, or an ingress that picked an unready backend, get 503. Clients on the old pods do not.

**Change.** This is the strategy working until you decide the new version is bad. Fix readiness or roll back. Do not delete the old ReplicaSet to make the 503s 'consistent'.

**Guard.** A canary or a rollout is aborted when the new pods cannot go Ready.

**Do not.** Scale to zero and back.

## 866

**Question.** The auth gateway in namespace prod: some clients get 503 and others do not. A rollout is half-finished and only the new pods fail readiness. Why is that the strategy working as designed, and when do you abort?

**Cause.** The auth gateway in `prod` is mid-rollout. New pods fail readiness and old pods still serve. Clients that hit a new pod, or an ingress that picked an unready backend, get 503. Clients on the old pods do not.

**Change.** This is the strategy working until you decide the new version is bad. Fix readiness or roll back. Do not delete the old ReplicaSet to make the 503s 'consistent'.

**Guard.** A canary or a rollout is aborted when the new pods cannot go Ready.

**Do not.** Scale to zero and back.

## 867

**Question.** The auth gateway in namespace payments: some clients get 503 and others do not. A rollout is half-finished and only the new pods fail readiness. Why is that the strategy working as designed, and when do you abort?

**Cause.** The auth gateway in `payments` is mid-rollout. New pods fail readiness and old pods still serve. Clients that hit a new pod, or an ingress that picked an unready backend, get 503. Clients on the old pods do not.

**Change.** This is the strategy working until you decide the new version is bad. Fix readiness or roll back. Do not delete the old ReplicaSet to make the 503s 'consistent'.

**Guard.** A canary or a rollout is aborted when the new pods cannot go Ready.

**Do not.** Scale to zero and back.

## 868

**Question.** The auth gateway in namespace edge: some clients get 503 and others do not. A rollout is half-finished and only the new pods fail readiness. Why is that the strategy working as designed, and when do you abort?

**Cause.** The auth gateway in `edge` is mid-rollout. New pods fail readiness and old pods still serve. Clients that hit a new pod, or an ingress that picked an unready backend, get 503. Clients on the old pods do not.

**Change.** This is the strategy working until you decide the new version is bad. Fix readiness or roll back. Do not delete the old ReplicaSet to make the 503s 'consistent'.

**Guard.** A canary or a rollout is aborted when the new pods cannot go Ready.

**Do not.** Scale to zero and back.

## 869

**Question.** The auth gateway in namespace batch: some clients get 503 and others do not. A rollout is half-finished and only the new pods fail readiness. Why is that the strategy working as designed, and when do you abort?

**Cause.** The auth gateway in `batch` is mid-rollout. New pods fail readiness and old pods still serve. Clients that hit a new pod, or an ingress that picked an unready backend, get 503. Clients on the old pods do not.

**Change.** This is the strategy working until you decide the new version is bad. Fix readiness or roll back. Do not delete the old ReplicaSet to make the 503s 'consistent'.

**Guard.** A canary or a rollout is aborted when the new pods cannot go Ready.

**Do not.** Scale to zero and back.

## 870

**Question.** The auth gateway in namespace identity: some clients get 503 and others do not. A rollout is half-finished and only the new pods fail readiness. Why is that the strategy working as designed, and when do you abort?

**Cause.** The auth gateway in `identity` is mid-rollout. New pods fail readiness and old pods still serve. Clients that hit a new pod, or an ingress that picked an unready backend, get 503. Clients on the old pods do not.

**Change.** This is the strategy working until you decide the new version is bad. Fix readiness or roll back. Do not delete the old ReplicaSet to make the 503s 'consistent'.

**Guard.** A canary or a rollout is aborted when the new pods cannot go Ready.

**Do not.** Scale to zero and back.

## 871

**Question.** The image resizer in namespace prod: some clients get 503 and others do not. A rollout is half-finished and only the new pods fail readiness. Why is that the strategy working as designed, and when do you abort?

**Cause.** The image resizer in `prod` is mid-rollout. New pods fail readiness and old pods still serve. Clients that hit a new pod, or an ingress that picked an unready backend, get 503. Clients on the old pods do not.

**Change.** This is the strategy working until you decide the new version is bad. Fix readiness or roll back. Do not delete the old ReplicaSet to make the 503s 'consistent'.

**Guard.** A canary or a rollout is aborted when the new pods cannot go Ready.

**Do not.** Scale to zero and back.

## 872

**Question.** The image resizer in namespace payments: some clients get 503 and others do not. A rollout is half-finished and only the new pods fail readiness. Why is that the strategy working as designed, and when do you abort?

**Cause.** The image resizer in `payments` is mid-rollout. New pods fail readiness and old pods still serve. Clients that hit a new pod, or an ingress that picked an unready backend, get 503. Clients on the old pods do not.

**Change.** This is the strategy working until you decide the new version is bad. Fix readiness or roll back. Do not delete the old ReplicaSet to make the 503s 'consistent'.

**Guard.** A canary or a rollout is aborted when the new pods cannot go Ready.

**Do not.** Scale to zero and back.

## 873

**Question.** The image resizer in namespace edge: some clients get 503 and others do not. A rollout is half-finished and only the new pods fail readiness. Why is that the strategy working as designed, and when do you abort?

**Cause.** The image resizer in `edge` is mid-rollout. New pods fail readiness and old pods still serve. Clients that hit a new pod, or an ingress that picked an unready backend, get 503. Clients on the old pods do not.

**Change.** This is the strategy working until you decide the new version is bad. Fix readiness or roll back. Do not delete the old ReplicaSet to make the 503s 'consistent'.

**Guard.** A canary or a rollout is aborted when the new pods cannot go Ready.

**Do not.** Scale to zero and back.

## 874

**Question.** The image resizer in namespace batch: some clients get 503 and others do not. A rollout is half-finished and only the new pods fail readiness. Why is that the strategy working as designed, and when do you abort?

**Cause.** The image resizer in `batch` is mid-rollout. New pods fail readiness and old pods still serve. Clients that hit a new pod, or an ingress that picked an unready backend, get 503. Clients on the old pods do not.

**Change.** This is the strategy working until you decide the new version is bad. Fix readiness or roll back. Do not delete the old ReplicaSet to make the 503s 'consistent'.

**Guard.** A canary or a rollout is aborted when the new pods cannot go Ready.

**Do not.** Scale to zero and back.

## 875

**Question.** The image resizer in namespace identity: some clients get 503 and others do not. A rollout is half-finished and only the new pods fail readiness. Why is that the strategy working as designed, and when do you abort?

**Cause.** The image resizer in `identity` is mid-rollout. New pods fail readiness and old pods still serve. Clients that hit a new pod, or an ingress that picked an unready backend, get 503. Clients on the old pods do not.

**Change.** This is the strategy working until you decide the new version is bad. Fix readiness or roll back. Do not delete the old ReplicaSet to make the 503s 'consistent'.

**Guard.** A canary or a rollout is aborted when the new pods cannot go Ready.

**Do not.** Scale to zero and back.

## 876

**Question.** The billing consumer in namespace prod: some clients get 503 and others do not. A rollout is half-finished and only the new pods fail readiness. Why is that the strategy working as designed, and when do you abort?

**Cause.** The billing consumer in `prod` is mid-rollout. New pods fail readiness and old pods still serve. Clients that hit a new pod, or an ingress that picked an unready backend, get 503. Clients on the old pods do not.

**Change.** This is the strategy working until you decide the new version is bad. Fix readiness or roll back. Do not delete the old ReplicaSet to make the 503s 'consistent'.

**Guard.** A canary or a rollout is aborted when the new pods cannot go Ready.

**Do not.** Scale to zero and back.

## 877

**Question.** The billing consumer in namespace payments: some clients get 503 and others do not. A rollout is half-finished and only the new pods fail readiness. Why is that the strategy working as designed, and when do you abort?

**Cause.** The billing consumer in `payments` is mid-rollout. New pods fail readiness and old pods still serve. Clients that hit a new pod, or an ingress that picked an unready backend, get 503. Clients on the old pods do not.

**Change.** This is the strategy working until you decide the new version is bad. Fix readiness or roll back. Do not delete the old ReplicaSet to make the 503s 'consistent'.

**Guard.** A canary or a rollout is aborted when the new pods cannot go Ready.

**Do not.** Scale to zero and back.

## 878

**Question.** The billing consumer in namespace edge: some clients get 503 and others do not. A rollout is half-finished and only the new pods fail readiness. Why is that the strategy working as designed, and when do you abort?

**Cause.** The billing consumer in `edge` is mid-rollout. New pods fail readiness and old pods still serve. Clients that hit a new pod, or an ingress that picked an unready backend, get 503. Clients on the old pods do not.

**Change.** This is the strategy working until you decide the new version is bad. Fix readiness or roll back. Do not delete the old ReplicaSet to make the 503s 'consistent'.

**Guard.** A canary or a rollout is aborted when the new pods cannot go Ready.

**Do not.** Scale to zero and back.

## 879

**Question.** The billing consumer in namespace batch: some clients get 503 and others do not. A rollout is half-finished and only the new pods fail readiness. Why is that the strategy working as designed, and when do you abort?

**Cause.** The billing consumer in `batch` is mid-rollout. New pods fail readiness and old pods still serve. Clients that hit a new pod, or an ingress that picked an unready backend, get 503. Clients on the old pods do not.

**Change.** This is the strategy working until you decide the new version is bad. Fix readiness or roll back. Do not delete the old ReplicaSet to make the 503s 'consistent'.

**Guard.** A canary or a rollout is aborted when the new pods cannot go Ready.

**Do not.** Scale to zero and back.

## 880

**Question.** The billing consumer in namespace identity: some clients get 503 and others do not. A rollout is half-finished and only the new pods fail readiness. Why is that the strategy working as designed, and when do you abort?

**Cause.** The billing consumer in `identity` is mid-rollout. New pods fail readiness and old pods still serve. Clients that hit a new pod, or an ingress that picked an unready backend, get 503. Clients on the old pods do not.

**Change.** This is the strategy working until you decide the new version is bad. Fix readiness or roll back. Do not delete the old ReplicaSet to make the 503s 'consistent'.

**Guard.** A canary or a rollout is aborted when the new pods cannot go Ready.

**Do not.** Scale to zero and back.

## 881

**Question.** The notification sender in namespace prod: some clients get 503 and others do not. A rollout is half-finished and only the new pods fail readiness. Why is that the strategy working as designed, and when do you abort?

**Cause.** The notification sender in `prod` is mid-rollout. New pods fail readiness and old pods still serve. Clients that hit a new pod, or an ingress that picked an unready backend, get 503. Clients on the old pods do not.

**Change.** This is the strategy working until you decide the new version is bad. Fix readiness or roll back. Do not delete the old ReplicaSet to make the 503s 'consistent'.

**Guard.** A canary or a rollout is aborted when the new pods cannot go Ready.

**Do not.** Scale to zero and back.

## 882

**Question.** The notification sender in namespace payments: some clients get 503 and others do not. A rollout is half-finished and only the new pods fail readiness. Why is that the strategy working as designed, and when do you abort?

**Cause.** The notification sender in `payments` is mid-rollout. New pods fail readiness and old pods still serve. Clients that hit a new pod, or an ingress that picked an unready backend, get 503. Clients on the old pods do not.

**Change.** This is the strategy working until you decide the new version is bad. Fix readiness or roll back. Do not delete the old ReplicaSet to make the 503s 'consistent'.

**Guard.** A canary or a rollout is aborted when the new pods cannot go Ready.

**Do not.** Scale to zero and back.

## 883

**Question.** The notification sender in namespace edge: some clients get 503 and others do not. A rollout is half-finished and only the new pods fail readiness. Why is that the strategy working as designed, and when do you abort?

**Cause.** The notification sender in `edge` is mid-rollout. New pods fail readiness and old pods still serve. Clients that hit a new pod, or an ingress that picked an unready backend, get 503. Clients on the old pods do not.

**Change.** This is the strategy working until you decide the new version is bad. Fix readiness or roll back. Do not delete the old ReplicaSet to make the 503s 'consistent'.

**Guard.** A canary or a rollout is aborted when the new pods cannot go Ready.

**Do not.** Scale to zero and back.

## 884

**Question.** The notification sender in namespace batch: some clients get 503 and others do not. A rollout is half-finished and only the new pods fail readiness. Why is that the strategy working as designed, and when do you abort?

**Cause.** The notification sender in `batch` is mid-rollout. New pods fail readiness and old pods still serve. Clients that hit a new pod, or an ingress that picked an unready backend, get 503. Clients on the old pods do not.

**Change.** This is the strategy working until you decide the new version is bad. Fix readiness or roll back. Do not delete the old ReplicaSet to make the 503s 'consistent'.

**Guard.** A canary or a rollout is aborted when the new pods cannot go Ready.

**Do not.** Scale to zero and back.

## 885

**Question.** The notification sender in namespace identity: some clients get 503 and others do not. A rollout is half-finished and only the new pods fail readiness. Why is that the strategy working as designed, and when do you abort?

**Cause.** The notification sender in `identity` is mid-rollout. New pods fail readiness and old pods still serve. Clients that hit a new pod, or an ingress that picked an unready backend, get 503. Clients on the old pods do not.

**Change.** This is the strategy working until you decide the new version is bad. Fix readiness or roll back. Do not delete the old ReplicaSet to make the 503s 'consistent'.

**Guard.** A canary or a rollout is aborted when the new pods cannot go Ready.

**Do not.** Scale to zero and back.

## 886

**Question.** The graphql gateway in namespace prod: some clients get 503 and others do not. A rollout is half-finished and only the new pods fail readiness. Why is that the strategy working as designed, and when do you abort?

**Cause.** The graphql gateway in `prod` is mid-rollout. New pods fail readiness and old pods still serve. Clients that hit a new pod, or an ingress that picked an unready backend, get 503. Clients on the old pods do not.

**Change.** This is the strategy working until you decide the new version is bad. Fix readiness or roll back. Do not delete the old ReplicaSet to make the 503s 'consistent'.

**Guard.** A canary or a rollout is aborted when the new pods cannot go Ready.

**Do not.** Scale to zero and back.

## 887

**Question.** The graphql gateway in namespace payments: some clients get 503 and others do not. A rollout is half-finished and only the new pods fail readiness. Why is that the strategy working as designed, and when do you abort?

**Cause.** The graphql gateway in `payments` is mid-rollout. New pods fail readiness and old pods still serve. Clients that hit a new pod, or an ingress that picked an unready backend, get 503. Clients on the old pods do not.

**Change.** This is the strategy working until you decide the new version is bad. Fix readiness or roll back. Do not delete the old ReplicaSet to make the 503s 'consistent'.

**Guard.** A canary or a rollout is aborted when the new pods cannot go Ready.

**Do not.** Scale to zero and back.

## 888

**Question.** The graphql gateway in namespace edge: some clients get 503 and others do not. A rollout is half-finished and only the new pods fail readiness. Why is that the strategy working as designed, and when do you abort?

**Cause.** The graphql gateway in `edge` is mid-rollout. New pods fail readiness and old pods still serve. Clients that hit a new pod, or an ingress that picked an unready backend, get 503. Clients on the old pods do not.

**Change.** This is the strategy working until you decide the new version is bad. Fix readiness or roll back. Do not delete the old ReplicaSet to make the 503s 'consistent'.

**Guard.** A canary or a rollout is aborted when the new pods cannot go Ready.

**Do not.** Scale to zero and back.

## 889

**Question.** The graphql gateway in namespace batch: some clients get 503 and others do not. A rollout is half-finished and only the new pods fail readiness. Why is that the strategy working as designed, and when do you abort?

**Cause.** The graphql gateway in `batch` is mid-rollout. New pods fail readiness and old pods still serve. Clients that hit a new pod, or an ingress that picked an unready backend, get 503. Clients on the old pods do not.

**Change.** This is the strategy working until you decide the new version is bad. Fix readiness or roll back. Do not delete the old ReplicaSet to make the 503s 'consistent'.

**Guard.** A canary or a rollout is aborted when the new pods cannot go Ready.

**Do not.** Scale to zero and back.

## 890

**Question.** The graphql gateway in namespace identity: some clients get 503 and others do not. A rollout is half-finished and only the new pods fail readiness. Why is that the strategy working as designed, and when do you abort?

**Cause.** The graphql gateway in `identity` is mid-rollout. New pods fail readiness and old pods still serve. Clients that hit a new pod, or an ingress that picked an unready backend, get 503. Clients on the old pods do not.

**Change.** This is the strategy working until you decide the new version is bad. Fix readiness or roll back. Do not delete the old ReplicaSet to make the 503s 'consistent'.

**Guard.** A canary or a rollout is aborted when the new pods cannot go Ready.

**Do not.** Scale to zero and back.

## 891

**Question.** The feature-flag service in namespace prod: some clients get 503 and others do not. A rollout is half-finished and only the new pods fail readiness. Why is that the strategy working as designed, and when do you abort?

**Cause.** The feature-flag service in `prod` is mid-rollout. New pods fail readiness and old pods still serve. Clients that hit a new pod, or an ingress that picked an unready backend, get 503. Clients on the old pods do not.

**Change.** This is the strategy working until you decide the new version is bad. Fix readiness or roll back. Do not delete the old ReplicaSet to make the 503s 'consistent'.

**Guard.** A canary or a rollout is aborted when the new pods cannot go Ready.

**Do not.** Scale to zero and back.

## 892

**Question.** The feature-flag service in namespace payments: some clients get 503 and others do not. A rollout is half-finished and only the new pods fail readiness. Why is that the strategy working as designed, and when do you abort?

**Cause.** The feature-flag service in `payments` is mid-rollout. New pods fail readiness and old pods still serve. Clients that hit a new pod, or an ingress that picked an unready backend, get 503. Clients on the old pods do not.

**Change.** This is the strategy working until you decide the new version is bad. Fix readiness or roll back. Do not delete the old ReplicaSet to make the 503s 'consistent'.

**Guard.** A canary or a rollout is aborted when the new pods cannot go Ready.

**Do not.** Scale to zero and back.

## 893

**Question.** The feature-flag service in namespace edge: some clients get 503 and others do not. A rollout is half-finished and only the new pods fail readiness. Why is that the strategy working as designed, and when do you abort?

**Cause.** The feature-flag service in `edge` is mid-rollout. New pods fail readiness and old pods still serve. Clients that hit a new pod, or an ingress that picked an unready backend, get 503. Clients on the old pods do not.

**Change.** This is the strategy working until you decide the new version is bad. Fix readiness or roll back. Do not delete the old ReplicaSet to make the 503s 'consistent'.

**Guard.** A canary or a rollout is aborted when the new pods cannot go Ready.

**Do not.** Scale to zero and back.

## 894

**Question.** The feature-flag service in namespace batch: some clients get 503 and others do not. A rollout is half-finished and only the new pods fail readiness. Why is that the strategy working as designed, and when do you abort?

**Cause.** The feature-flag service in `batch` is mid-rollout. New pods fail readiness and old pods still serve. Clients that hit a new pod, or an ingress that picked an unready backend, get 503. Clients on the old pods do not.

**Change.** This is the strategy working until you decide the new version is bad. Fix readiness or roll back. Do not delete the old ReplicaSet to make the 503s 'consistent'.

**Guard.** A canary or a rollout is aborted when the new pods cannot go Ready.

**Do not.** Scale to zero and back.

## 895

**Question.** The feature-flag service in namespace identity: some clients get 503 and others do not. A rollout is half-finished and only the new pods fail readiness. Why is that the strategy working as designed, and when do you abort?

**Cause.** The feature-flag service in `identity` is mid-rollout. New pods fail readiness and old pods still serve. Clients that hit a new pod, or an ingress that picked an unready backend, get 503. Clients on the old pods do not.

**Change.** This is the strategy working until you decide the new version is bad. Fix readiness or roll back. Do not delete the old ReplicaSet to make the 503s 'consistent'.

**Guard.** A canary or a rollout is aborted when the new pods cannot go Ready.

**Do not.** Scale to zero and back.

## 896

**Question.** The audit logger in namespace prod: some clients get 503 and others do not. A rollout is half-finished and only the new pods fail readiness. Why is that the strategy working as designed, and when do you abort?

**Cause.** The audit logger in `prod` is mid-rollout. New pods fail readiness and old pods still serve. Clients that hit a new pod, or an ingress that picked an unready backend, get 503. Clients on the old pods do not.

**Change.** This is the strategy working until you decide the new version is bad. Fix readiness or roll back. Do not delete the old ReplicaSet to make the 503s 'consistent'.

**Guard.** A canary or a rollout is aborted when the new pods cannot go Ready.

**Do not.** Scale to zero and back.

## 897

**Question.** The audit logger in namespace payments: some clients get 503 and others do not. A rollout is half-finished and only the new pods fail readiness. Why is that the strategy working as designed, and when do you abort?

**Cause.** The audit logger in `payments` is mid-rollout. New pods fail readiness and old pods still serve. Clients that hit a new pod, or an ingress that picked an unready backend, get 503. Clients on the old pods do not.

**Change.** This is the strategy working until you decide the new version is bad. Fix readiness or roll back. Do not delete the old ReplicaSet to make the 503s 'consistent'.

**Guard.** A canary or a rollout is aborted when the new pods cannot go Ready.

**Do not.** Scale to zero and back.

## 898

**Question.** The audit logger in namespace edge: some clients get 503 and others do not. A rollout is half-finished and only the new pods fail readiness. Why is that the strategy working as designed, and when do you abort?

**Cause.** The audit logger in `edge` is mid-rollout. New pods fail readiness and old pods still serve. Clients that hit a new pod, or an ingress that picked an unready backend, get 503. Clients on the old pods do not.

**Change.** This is the strategy working until you decide the new version is bad. Fix readiness or roll back. Do not delete the old ReplicaSet to make the 503s 'consistent'.

**Guard.** A canary or a rollout is aborted when the new pods cannot go Ready.

**Do not.** Scale to zero and back.

## 899

**Question.** The audit logger in namespace batch: some clients get 503 and others do not. A rollout is half-finished and only the new pods fail readiness. Why is that the strategy working as designed, and when do you abort?

**Cause.** The audit logger in `batch` is mid-rollout. New pods fail readiness and old pods still serve. Clients that hit a new pod, or an ingress that picked an unready backend, get 503. Clients on the old pods do not.

**Change.** This is the strategy working until you decide the new version is bad. Fix readiness or roll back. Do not delete the old ReplicaSet to make the 503s 'consistent'.

**Guard.** A canary or a rollout is aborted when the new pods cannot go Ready.

**Do not.** Scale to zero and back.

## 900

**Question.** The audit logger in namespace identity: some clients get 503 and others do not. A rollout is half-finished and only the new pods fail readiness. Why is that the strategy working as designed, and when do you abort?

**Cause.** The audit logger in `identity` is mid-rollout. New pods fail readiness and old pods still serve. Clients that hit a new pod, or an ingress that picked an unready backend, get 503. Clients on the old pods do not.

**Change.** This is the strategy working until you decide the new version is bad. Fix readiness or roll back. Do not delete the old ReplicaSet to make the 503s 'consistent'.

**Guard.** A canary or a rollout is aborted when the new pods cannot go Ready.

**Do not.** Scale to zero and back.

## 901

**Question.** The pdf renderer in namespace prod: some clients get 503 and others do not. A rollout is half-finished and only the new pods fail readiness. Why is that the strategy working as designed, and when do you abort?

**Cause.** The pdf renderer in `prod` is mid-rollout. New pods fail readiness and old pods still serve. Clients that hit a new pod, or an ingress that picked an unready backend, get 503. Clients on the old pods do not.

**Change.** This is the strategy working until you decide the new version is bad. Fix readiness or roll back. Do not delete the old ReplicaSet to make the 503s 'consistent'.

**Guard.** A canary or a rollout is aborted when the new pods cannot go Ready.

**Do not.** Scale to zero and back.

## 902

**Question.** The pdf renderer in namespace payments: some clients get 503 and others do not. A rollout is half-finished and only the new pods fail readiness. Why is that the strategy working as designed, and when do you abort?

**Cause.** The pdf renderer in `payments` is mid-rollout. New pods fail readiness and old pods still serve. Clients that hit a new pod, or an ingress that picked an unready backend, get 503. Clients on the old pods do not.

**Change.** This is the strategy working until you decide the new version is bad. Fix readiness or roll back. Do not delete the old ReplicaSet to make the 503s 'consistent'.

**Guard.** A canary or a rollout is aborted when the new pods cannot go Ready.

**Do not.** Scale to zero and back.

## 903

**Question.** The pdf renderer in namespace edge: some clients get 503 and others do not. A rollout is half-finished and only the new pods fail readiness. Why is that the strategy working as designed, and when do you abort?

**Cause.** The pdf renderer in `edge` is mid-rollout. New pods fail readiness and old pods still serve. Clients that hit a new pod, or an ingress that picked an unready backend, get 503. Clients on the old pods do not.

**Change.** This is the strategy working until you decide the new version is bad. Fix readiness or roll back. Do not delete the old ReplicaSet to make the 503s 'consistent'.

**Guard.** A canary or a rollout is aborted when the new pods cannot go Ready.

**Do not.** Scale to zero and back.

## 904

**Question.** The pdf renderer in namespace batch: some clients get 503 and others do not. A rollout is half-finished and only the new pods fail readiness. Why is that the strategy working as designed, and when do you abort?

**Cause.** The pdf renderer in `batch` is mid-rollout. New pods fail readiness and old pods still serve. Clients that hit a new pod, or an ingress that picked an unready backend, get 503. Clients on the old pods do not.

**Change.** This is the strategy working until you decide the new version is bad. Fix readiness or roll back. Do not delete the old ReplicaSet to make the 503s 'consistent'.

**Guard.** A canary or a rollout is aborted when the new pods cannot go Ready.

**Do not.** Scale to zero and back.

## 905

**Question.** The pdf renderer in namespace identity: some clients get 503 and others do not. A rollout is half-finished and only the new pods fail readiness. Why is that the strategy working as designed, and when do you abort?

**Cause.** The pdf renderer in `identity` is mid-rollout. New pods fail readiness and old pods still serve. Clients that hit a new pod, or an ingress that picked an unready backend, get 503. Clients on the old pods do not.

**Change.** This is the strategy working until you decide the new version is bad. Fix readiness or roll back. Do not delete the old ReplicaSet to make the 503s 'consistent'.

**Guard.** A canary or a rollout is aborted when the new pods cannot go Ready.

**Do not.** Scale to zero and back.

## 906

**Question.** The catalog API in namespace prod: some clients get 503 and others do not. A rollout is half-finished and only the new pods fail readiness. Why is that the strategy working as designed, and when do you abort?

**Cause.** The catalog API in `prod` is mid-rollout. New pods fail readiness and old pods still serve. Clients that hit a new pod, or an ingress that picked an unready backend, get 503. Clients on the old pods do not.

**Change.** This is the strategy working until you decide the new version is bad. Fix readiness or roll back. Do not delete the old ReplicaSet to make the 503s 'consistent'.

**Guard.** A canary or a rollout is aborted when the new pods cannot go Ready.

**Do not.** Scale to zero and back.

## 907

**Question.** The catalog API in namespace payments: some clients get 503 and others do not. A rollout is half-finished and only the new pods fail readiness. Why is that the strategy working as designed, and when do you abort?

**Cause.** The catalog API in `payments` is mid-rollout. New pods fail readiness and old pods still serve. Clients that hit a new pod, or an ingress that picked an unready backend, get 503. Clients on the old pods do not.

**Change.** This is the strategy working until you decide the new version is bad. Fix readiness or roll back. Do not delete the old ReplicaSet to make the 503s 'consistent'.

**Guard.** A canary or a rollout is aborted when the new pods cannot go Ready.

**Do not.** Scale to zero and back.

## 908

**Question.** The catalog API in namespace edge: some clients get 503 and others do not. A rollout is half-finished and only the new pods fail readiness. Why is that the strategy working as designed, and when do you abort?

**Cause.** The catalog API in `edge` is mid-rollout. New pods fail readiness and old pods still serve. Clients that hit a new pod, or an ingress that picked an unready backend, get 503. Clients on the old pods do not.

**Change.** This is the strategy working until you decide the new version is bad. Fix readiness or roll back. Do not delete the old ReplicaSet to make the 503s 'consistent'.

**Guard.** A canary or a rollout is aborted when the new pods cannot go Ready.

**Do not.** Scale to zero and back.

## 909

**Question.** The catalog API in namespace batch: some clients get 503 and others do not. A rollout is half-finished and only the new pods fail readiness. Why is that the strategy working as designed, and when do you abort?

**Cause.** The catalog API in `batch` is mid-rollout. New pods fail readiness and old pods still serve. Clients that hit a new pod, or an ingress that picked an unready backend, get 503. Clients on the old pods do not.

**Change.** This is the strategy working until you decide the new version is bad. Fix readiness or roll back. Do not delete the old ReplicaSet to make the 503s 'consistent'.

**Guard.** A canary or a rollout is aborted when the new pods cannot go Ready.

**Do not.** Scale to zero and back.

## 910

**Question.** The catalog API in namespace identity: some clients get 503 and others do not. A rollout is half-finished and only the new pods fail readiness. Why is that the strategy working as designed, and when do you abort?

**Cause.** The catalog API in `identity` is mid-rollout. New pods fail readiness and old pods still serve. Clients that hit a new pod, or an ingress that picked an unready backend, get 503. Clients on the old pods do not.

**Change.** This is the strategy working until you decide the new version is bad. Fix readiness or roll back. Do not delete the old ReplicaSet to make the 503s 'consistent'.

**Guard.** A canary or a rollout is aborted when the new pods cannot go Ready.

**Do not.** Scale to zero and back.

## 911

**Question.** The checkout API in namespace prod: a replica is stuck ContainerCreating. The PVC is RWO and already attached in another zone. What has to move, the pod or the disk, and which scheduler event says so?

**Cause.** The checkout API in `prod` is stuck ContainerCreating because its RWO volume is already attached in another zone. The scheduler or the attach controller will not mount that disk here.

**Change.** Run the pod in the zone the disk is in, or move the data to a volume in the zone you need. Deleting the pod reschedules the same claim.

**Guard.** Volume zone and pod zone are the same constraint.

**Do not.** Force a second mount of a ReadWriteOnce disk.

## 912

**Question.** The checkout API in namespace payments: a replica is stuck ContainerCreating. The PVC is RWO and already attached in another zone. What has to move, the pod or the disk, and which scheduler event says so?

**Cause.** The checkout API in `payments` is stuck ContainerCreating because its RWO volume is already attached in another zone. The scheduler or the attach controller will not mount that disk here.

**Change.** Run the pod in the zone the disk is in, or move the data to a volume in the zone you need. Deleting the pod reschedules the same claim.

**Guard.** Volume zone and pod zone are the same constraint.

**Do not.** Force a second mount of a ReadWriteOnce disk.

## 913

**Question.** The checkout API in namespace edge: a replica is stuck ContainerCreating. The PVC is RWO and already attached in another zone. What has to move, the pod or the disk, and which scheduler event says so?

**Cause.** The checkout API in `edge` is stuck ContainerCreating because its RWO volume is already attached in another zone. The scheduler or the attach controller will not mount that disk here.

**Change.** Run the pod in the zone the disk is in, or move the data to a volume in the zone you need. Deleting the pod reschedules the same claim.

**Guard.** Volume zone and pod zone are the same constraint.

**Do not.** Force a second mount of a ReadWriteOnce disk.

## 914

**Question.** The checkout API in namespace batch: a replica is stuck ContainerCreating. The PVC is RWO and already attached in another zone. What has to move, the pod or the disk, and which scheduler event says so?

**Cause.** The checkout API in `batch` is stuck ContainerCreating because its RWO volume is already attached in another zone. The scheduler or the attach controller will not mount that disk here.

**Change.** Run the pod in the zone the disk is in, or move the data to a volume in the zone you need. Deleting the pod reschedules the same claim.

**Guard.** Volume zone and pod zone are the same constraint.

**Do not.** Force a second mount of a ReadWriteOnce disk.

## 915

**Question.** The checkout API in namespace identity: a replica is stuck ContainerCreating. The PVC is RWO and already attached in another zone. What has to move, the pod or the disk, and which scheduler event says so?

**Cause.** The checkout API in `identity` is stuck ContainerCreating because its RWO volume is already attached in another zone. The scheduler or the attach controller will not mount that disk here.

**Change.** Run the pod in the zone the disk is in, or move the data to a volume in the zone you need. Deleting the pod reschedules the same claim.

**Guard.** Volume zone and pod zone are the same constraint.

**Do not.** Force a second mount of a ReadWriteOnce disk.

## 916

**Question.** The invoice worker in namespace prod: a replica is stuck ContainerCreating. The PVC is RWO and already attached in another zone. What has to move, the pod or the disk, and which scheduler event says so?

**Cause.** The invoice worker in `prod` is stuck ContainerCreating because its RWO volume is already attached in another zone. The scheduler or the attach controller will not mount that disk here.

**Change.** Run the pod in the zone the disk is in, or move the data to a volume in the zone you need. Deleting the pod reschedules the same claim.

**Guard.** Volume zone and pod zone are the same constraint.

**Do not.** Force a second mount of a ReadWriteOnce disk.

## 917

**Question.** The invoice worker in namespace payments: a replica is stuck ContainerCreating. The PVC is RWO and already attached in another zone. What has to move, the pod or the disk, and which scheduler event says so?

**Cause.** The invoice worker in `payments` is stuck ContainerCreating because its RWO volume is already attached in another zone. The scheduler or the attach controller will not mount that disk here.

**Change.** Run the pod in the zone the disk is in, or move the data to a volume in the zone you need. Deleting the pod reschedules the same claim.

**Guard.** Volume zone and pod zone are the same constraint.

**Do not.** Force a second mount of a ReadWriteOnce disk.

## 918

**Question.** The invoice worker in namespace edge: a replica is stuck ContainerCreating. The PVC is RWO and already attached in another zone. What has to move, the pod or the disk, and which scheduler event says so?

**Cause.** The invoice worker in `edge` is stuck ContainerCreating because its RWO volume is already attached in another zone. The scheduler or the attach controller will not mount that disk here.

**Change.** Run the pod in the zone the disk is in, or move the data to a volume in the zone you need. Deleting the pod reschedules the same claim.

**Guard.** Volume zone and pod zone are the same constraint.

**Do not.** Force a second mount of a ReadWriteOnce disk.

## 919

**Question.** The invoice worker in namespace batch: a replica is stuck ContainerCreating. The PVC is RWO and already attached in another zone. What has to move, the pod or the disk, and which scheduler event says so?

**Cause.** The invoice worker in `batch` is stuck ContainerCreating because its RWO volume is already attached in another zone. The scheduler or the attach controller will not mount that disk here.

**Change.** Run the pod in the zone the disk is in, or move the data to a volume in the zone you need. Deleting the pod reschedules the same claim.

**Guard.** Volume zone and pod zone are the same constraint.

**Do not.** Force a second mount of a ReadWriteOnce disk.

## 920

**Question.** The invoice worker in namespace identity: a replica is stuck ContainerCreating. The PVC is RWO and already attached in another zone. What has to move, the pod or the disk, and which scheduler event says so?

**Cause.** The invoice worker in `identity` is stuck ContainerCreating because its RWO volume is already attached in another zone. The scheduler or the attach controller will not mount that disk here.

**Change.** Run the pod in the zone the disk is in, or move the data to a volume in the zone you need. Deleting the pod reschedules the same claim.

**Guard.** Volume zone and pod zone are the same constraint.

**Do not.** Force a second mount of a ReadWriteOnce disk.

## 921

**Question.** The session service in namespace prod: a replica is stuck ContainerCreating. The PVC is RWO and already attached in another zone. What has to move, the pod or the disk, and which scheduler event says so?

**Cause.** The session service in `prod` is stuck ContainerCreating because its RWO volume is already attached in another zone. The scheduler or the attach controller will not mount that disk here.

**Change.** Run the pod in the zone the disk is in, or move the data to a volume in the zone you need. Deleting the pod reschedules the same claim.

**Guard.** Volume zone and pod zone are the same constraint.

**Do not.** Force a second mount of a ReadWriteOnce disk.

## 922

**Question.** The session service in namespace payments: a replica is stuck ContainerCreating. The PVC is RWO and already attached in another zone. What has to move, the pod or the disk, and which scheduler event says so?

**Cause.** The session service in `payments` is stuck ContainerCreating because its RWO volume is already attached in another zone. The scheduler or the attach controller will not mount that disk here.

**Change.** Run the pod in the zone the disk is in, or move the data to a volume in the zone you need. Deleting the pod reschedules the same claim.

**Guard.** Volume zone and pod zone are the same constraint.

**Do not.** Force a second mount of a ReadWriteOnce disk.

## 923

**Question.** The session service in namespace edge: a replica is stuck ContainerCreating. The PVC is RWO and already attached in another zone. What has to move, the pod or the disk, and which scheduler event says so?

**Cause.** The session service in `edge` is stuck ContainerCreating because its RWO volume is already attached in another zone. The scheduler or the attach controller will not mount that disk here.

**Change.** Run the pod in the zone the disk is in, or move the data to a volume in the zone you need. Deleting the pod reschedules the same claim.

**Guard.** Volume zone and pod zone are the same constraint.

**Do not.** Force a second mount of a ReadWriteOnce disk.

## 924

**Question.** The session service in namespace batch: a replica is stuck ContainerCreating. The PVC is RWO and already attached in another zone. What has to move, the pod or the disk, and which scheduler event says so?

**Cause.** The session service in `batch` is stuck ContainerCreating because its RWO volume is already attached in another zone. The scheduler or the attach controller will not mount that disk here.

**Change.** Run the pod in the zone the disk is in, or move the data to a volume in the zone you need. Deleting the pod reschedules the same claim.

**Guard.** Volume zone and pod zone are the same constraint.

**Do not.** Force a second mount of a ReadWriteOnce disk.

## 925

**Question.** The session service in namespace identity: a replica is stuck ContainerCreating. The PVC is RWO and already attached in another zone. What has to move, the pod or the disk, and which scheduler event says so?

**Cause.** The session service in `identity` is stuck ContainerCreating because its RWO volume is already attached in another zone. The scheduler or the attach controller will not mount that disk here.

**Change.** Run the pod in the zone the disk is in, or move the data to a volume in the zone you need. Deleting the pod reschedules the same claim.

**Guard.** Volume zone and pod zone are the same constraint.

**Do not.** Force a second mount of a ReadWriteOnce disk.

## 926

**Question.** The search indexer in namespace prod: a replica is stuck ContainerCreating. The PVC is RWO and already attached in another zone. What has to move, the pod or the disk, and which scheduler event says so?

**Cause.** The search indexer in `prod` is stuck ContainerCreating because its RWO volume is already attached in another zone. The scheduler or the attach controller will not mount that disk here.

**Change.** Run the pod in the zone the disk is in, or move the data to a volume in the zone you need. Deleting the pod reschedules the same claim.

**Guard.** Volume zone and pod zone are the same constraint.

**Do not.** Force a second mount of a ReadWriteOnce disk.

## 927

**Question.** The search indexer in namespace payments: a replica is stuck ContainerCreating. The PVC is RWO and already attached in another zone. What has to move, the pod or the disk, and which scheduler event says so?

**Cause.** The search indexer in `payments` is stuck ContainerCreating because its RWO volume is already attached in another zone. The scheduler or the attach controller will not mount that disk here.

**Change.** Run the pod in the zone the disk is in, or move the data to a volume in the zone you need. Deleting the pod reschedules the same claim.

**Guard.** Volume zone and pod zone are the same constraint.

**Do not.** Force a second mount of a ReadWriteOnce disk.

## 928

**Question.** The search indexer in namespace edge: a replica is stuck ContainerCreating. The PVC is RWO and already attached in another zone. What has to move, the pod or the disk, and which scheduler event says so?

**Cause.** The search indexer in `edge` is stuck ContainerCreating because its RWO volume is already attached in another zone. The scheduler or the attach controller will not mount that disk here.

**Change.** Run the pod in the zone the disk is in, or move the data to a volume in the zone you need. Deleting the pod reschedules the same claim.

**Guard.** Volume zone and pod zone are the same constraint.

**Do not.** Force a second mount of a ReadWriteOnce disk.

## 929

**Question.** The search indexer in namespace batch: a replica is stuck ContainerCreating. The PVC is RWO and already attached in another zone. What has to move, the pod or the disk, and which scheduler event says so?

**Cause.** The search indexer in `batch` is stuck ContainerCreating because its RWO volume is already attached in another zone. The scheduler or the attach controller will not mount that disk here.

**Change.** Run the pod in the zone the disk is in, or move the data to a volume in the zone you need. Deleting the pod reschedules the same claim.

**Guard.** Volume zone and pod zone are the same constraint.

**Do not.** Force a second mount of a ReadWriteOnce disk.

## 930

**Question.** The search indexer in namespace identity: a replica is stuck ContainerCreating. The PVC is RWO and already attached in another zone. What has to move, the pod or the disk, and which scheduler event says so?

**Cause.** The search indexer in `identity` is stuck ContainerCreating because its RWO volume is already attached in another zone. The scheduler or the attach controller will not mount that disk here.

**Change.** Run the pod in the zone the disk is in, or move the data to a volume in the zone you need. Deleting the pod reschedules the same claim.

**Guard.** Volume zone and pod zone are the same constraint.

**Do not.** Force a second mount of a ReadWriteOnce disk.

## 931

**Question.** The webhook receiver in namespace prod: a replica is stuck ContainerCreating. The PVC is RWO and already attached in another zone. What has to move, the pod or the disk, and which scheduler event says so?

**Cause.** The webhook receiver in `prod` is stuck ContainerCreating because its RWO volume is already attached in another zone. The scheduler or the attach controller will not mount that disk here.

**Change.** Run the pod in the zone the disk is in, or move the data to a volume in the zone you need. Deleting the pod reschedules the same claim.

**Guard.** Volume zone and pod zone are the same constraint.

**Do not.** Force a second mount of a ReadWriteOnce disk.

## 932

**Question.** The webhook receiver in namespace payments: a replica is stuck ContainerCreating. The PVC is RWO and already attached in another zone. What has to move, the pod or the disk, and which scheduler event says so?

**Cause.** The webhook receiver in `payments` is stuck ContainerCreating because its RWO volume is already attached in another zone. The scheduler or the attach controller will not mount that disk here.

**Change.** Run the pod in the zone the disk is in, or move the data to a volume in the zone you need. Deleting the pod reschedules the same claim.

**Guard.** Volume zone and pod zone are the same constraint.

**Do not.** Force a second mount of a ReadWriteOnce disk.

## 933

**Question.** The webhook receiver in namespace edge: a replica is stuck ContainerCreating. The PVC is RWO and already attached in another zone. What has to move, the pod or the disk, and which scheduler event says so?

**Cause.** The webhook receiver in `edge` is stuck ContainerCreating because its RWO volume is already attached in another zone. The scheduler or the attach controller will not mount that disk here.

**Change.** Run the pod in the zone the disk is in, or move the data to a volume in the zone you need. Deleting the pod reschedules the same claim.

**Guard.** Volume zone and pod zone are the same constraint.

**Do not.** Force a second mount of a ReadWriteOnce disk.

## 934

**Question.** The webhook receiver in namespace batch: a replica is stuck ContainerCreating. The PVC is RWO and already attached in another zone. What has to move, the pod or the disk, and which scheduler event says so?

**Cause.** The webhook receiver in `batch` is stuck ContainerCreating because its RWO volume is already attached in another zone. The scheduler or the attach controller will not mount that disk here.

**Change.** Run the pod in the zone the disk is in, or move the data to a volume in the zone you need. Deleting the pod reschedules the same claim.

**Guard.** Volume zone and pod zone are the same constraint.

**Do not.** Force a second mount of a ReadWriteOnce disk.

## 935

**Question.** The webhook receiver in namespace identity: a replica is stuck ContainerCreating. The PVC is RWO and already attached in another zone. What has to move, the pod or the disk, and which scheduler event says so?

**Cause.** The webhook receiver in `identity` is stuck ContainerCreating because its RWO volume is already attached in another zone. The scheduler or the attach controller will not mount that disk here.

**Change.** Run the pod in the zone the disk is in, or move the data to a volume in the zone you need. Deleting the pod reschedules the same claim.

**Guard.** Volume zone and pod zone are the same constraint.

**Do not.** Force a second mount of a ReadWriteOnce disk.

## 936

**Question.** The report exporter in namespace prod: a replica is stuck ContainerCreating. The PVC is RWO and already attached in another zone. What has to move, the pod or the disk, and which scheduler event says so?

**Cause.** The report exporter in `prod` is stuck ContainerCreating because its RWO volume is already attached in another zone. The scheduler or the attach controller will not mount that disk here.

**Change.** Run the pod in the zone the disk is in, or move the data to a volume in the zone you need. Deleting the pod reschedules the same claim.

**Guard.** Volume zone and pod zone are the same constraint.

**Do not.** Force a second mount of a ReadWriteOnce disk.

## 937

**Question.** The report exporter in namespace payments: a replica is stuck ContainerCreating. The PVC is RWO and already attached in another zone. What has to move, the pod or the disk, and which scheduler event says so?

**Cause.** The report exporter in `payments` is stuck ContainerCreating because its RWO volume is already attached in another zone. The scheduler or the attach controller will not mount that disk here.

**Change.** Run the pod in the zone the disk is in, or move the data to a volume in the zone you need. Deleting the pod reschedules the same claim.

**Guard.** Volume zone and pod zone are the same constraint.

**Do not.** Force a second mount of a ReadWriteOnce disk.

## 938

**Question.** The report exporter in namespace edge: a replica is stuck ContainerCreating. The PVC is RWO and already attached in another zone. What has to move, the pod or the disk, and which scheduler event says so?

**Cause.** The report exporter in `edge` is stuck ContainerCreating because its RWO volume is already attached in another zone. The scheduler or the attach controller will not mount that disk here.

**Change.** Run the pod in the zone the disk is in, or move the data to a volume in the zone you need. Deleting the pod reschedules the same claim.

**Guard.** Volume zone and pod zone are the same constraint.

**Do not.** Force a second mount of a ReadWriteOnce disk.

## 939

**Question.** The report exporter in namespace batch: a replica is stuck ContainerCreating. The PVC is RWO and already attached in another zone. What has to move, the pod or the disk, and which scheduler event says so?

**Cause.** The report exporter in `batch` is stuck ContainerCreating because its RWO volume is already attached in another zone. The scheduler or the attach controller will not mount that disk here.

**Change.** Run the pod in the zone the disk is in, or move the data to a volume in the zone you need. Deleting the pod reschedules the same claim.

**Guard.** Volume zone and pod zone are the same constraint.

**Do not.** Force a second mount of a ReadWriteOnce disk.

## 940

**Question.** The report exporter in namespace identity: a replica is stuck ContainerCreating. The PVC is RWO and already attached in another zone. What has to move, the pod or the disk, and which scheduler event says so?

**Cause.** The report exporter in `identity` is stuck ContainerCreating because its RWO volume is already attached in another zone. The scheduler or the attach controller will not mount that disk here.

**Change.** Run the pod in the zone the disk is in, or move the data to a volume in the zone you need. Deleting the pod reschedules the same claim.

**Guard.** Volume zone and pod zone are the same constraint.

**Do not.** Force a second mount of a ReadWriteOnce disk.

## 941

**Question.** The auth gateway in namespace prod: a replica is stuck ContainerCreating. The PVC is RWO and already attached in another zone. What has to move, the pod or the disk, and which scheduler event says so?

**Cause.** The auth gateway in `prod` is stuck ContainerCreating because its RWO volume is already attached in another zone. The scheduler or the attach controller will not mount that disk here.

**Change.** Run the pod in the zone the disk is in, or move the data to a volume in the zone you need. Deleting the pod reschedules the same claim.

**Guard.** Volume zone and pod zone are the same constraint.

**Do not.** Force a second mount of a ReadWriteOnce disk.

## 942

**Question.** The auth gateway in namespace payments: a replica is stuck ContainerCreating. The PVC is RWO and already attached in another zone. What has to move, the pod or the disk, and which scheduler event says so?

**Cause.** The auth gateway in `payments` is stuck ContainerCreating because its RWO volume is already attached in another zone. The scheduler or the attach controller will not mount that disk here.

**Change.** Run the pod in the zone the disk is in, or move the data to a volume in the zone you need. Deleting the pod reschedules the same claim.

**Guard.** Volume zone and pod zone are the same constraint.

**Do not.** Force a second mount of a ReadWriteOnce disk.

## 943

**Question.** The auth gateway in namespace edge: a replica is stuck ContainerCreating. The PVC is RWO and already attached in another zone. What has to move, the pod or the disk, and which scheduler event says so?

**Cause.** The auth gateway in `edge` is stuck ContainerCreating because its RWO volume is already attached in another zone. The scheduler or the attach controller will not mount that disk here.

**Change.** Run the pod in the zone the disk is in, or move the data to a volume in the zone you need. Deleting the pod reschedules the same claim.

**Guard.** Volume zone and pod zone are the same constraint.

**Do not.** Force a second mount of a ReadWriteOnce disk.

## 944

**Question.** The auth gateway in namespace batch: a replica is stuck ContainerCreating. The PVC is RWO and already attached in another zone. What has to move, the pod or the disk, and which scheduler event says so?

**Cause.** The auth gateway in `batch` is stuck ContainerCreating because its RWO volume is already attached in another zone. The scheduler or the attach controller will not mount that disk here.

**Change.** Run the pod in the zone the disk is in, or move the data to a volume in the zone you need. Deleting the pod reschedules the same claim.

**Guard.** Volume zone and pod zone are the same constraint.

**Do not.** Force a second mount of a ReadWriteOnce disk.

## 945

**Question.** The auth gateway in namespace identity: a replica is stuck ContainerCreating. The PVC is RWO and already attached in another zone. What has to move, the pod or the disk, and which scheduler event says so?

**Cause.** The auth gateway in `identity` is stuck ContainerCreating because its RWO volume is already attached in another zone. The scheduler or the attach controller will not mount that disk here.

**Change.** Run the pod in the zone the disk is in, or move the data to a volume in the zone you need. Deleting the pod reschedules the same claim.

**Guard.** Volume zone and pod zone are the same constraint.

**Do not.** Force a second mount of a ReadWriteOnce disk.

## 946

**Question.** The image resizer in namespace prod: a replica is stuck ContainerCreating. The PVC is RWO and already attached in another zone. What has to move, the pod or the disk, and which scheduler event says so?

**Cause.** The image resizer in `prod` is stuck ContainerCreating because its RWO volume is already attached in another zone. The scheduler or the attach controller will not mount that disk here.

**Change.** Run the pod in the zone the disk is in, or move the data to a volume in the zone you need. Deleting the pod reschedules the same claim.

**Guard.** Volume zone and pod zone are the same constraint.

**Do not.** Force a second mount of a ReadWriteOnce disk.

## 947

**Question.** The image resizer in namespace payments: a replica is stuck ContainerCreating. The PVC is RWO and already attached in another zone. What has to move, the pod or the disk, and which scheduler event says so?

**Cause.** The image resizer in `payments` is stuck ContainerCreating because its RWO volume is already attached in another zone. The scheduler or the attach controller will not mount that disk here.

**Change.** Run the pod in the zone the disk is in, or move the data to a volume in the zone you need. Deleting the pod reschedules the same claim.

**Guard.** Volume zone and pod zone are the same constraint.

**Do not.** Force a second mount of a ReadWriteOnce disk.

## 948

**Question.** The image resizer in namespace edge: a replica is stuck ContainerCreating. The PVC is RWO and already attached in another zone. What has to move, the pod or the disk, and which scheduler event says so?

**Cause.** The image resizer in `edge` is stuck ContainerCreating because its RWO volume is already attached in another zone. The scheduler or the attach controller will not mount that disk here.

**Change.** Run the pod in the zone the disk is in, or move the data to a volume in the zone you need. Deleting the pod reschedules the same claim.

**Guard.** Volume zone and pod zone are the same constraint.

**Do not.** Force a second mount of a ReadWriteOnce disk.

## 949

**Question.** The image resizer in namespace batch: a replica is stuck ContainerCreating. The PVC is RWO and already attached in another zone. What has to move, the pod or the disk, and which scheduler event says so?

**Cause.** The image resizer in `batch` is stuck ContainerCreating because its RWO volume is already attached in another zone. The scheduler or the attach controller will not mount that disk here.

**Change.** Run the pod in the zone the disk is in, or move the data to a volume in the zone you need. Deleting the pod reschedules the same claim.

**Guard.** Volume zone and pod zone are the same constraint.

**Do not.** Force a second mount of a ReadWriteOnce disk.

## 950

**Question.** The image resizer in namespace identity: a replica is stuck ContainerCreating. The PVC is RWO and already attached in another zone. What has to move, the pod or the disk, and which scheduler event says so?

**Cause.** The image resizer in `identity` is stuck ContainerCreating because its RWO volume is already attached in another zone. The scheduler or the attach controller will not mount that disk here.

**Change.** Run the pod in the zone the disk is in, or move the data to a volume in the zone you need. Deleting the pod reschedules the same claim.

**Guard.** Volume zone and pod zone are the same constraint.

**Do not.** Force a second mount of a ReadWriteOnce disk.

## 951

**Question.** The billing consumer in namespace prod: a replica is stuck ContainerCreating. The PVC is RWO and already attached in another zone. What has to move, the pod or the disk, and which scheduler event says so?

**Cause.** The billing consumer in `prod` is stuck ContainerCreating because its RWO volume is already attached in another zone. The scheduler or the attach controller will not mount that disk here.

**Change.** Run the pod in the zone the disk is in, or move the data to a volume in the zone you need. Deleting the pod reschedules the same claim.

**Guard.** Volume zone and pod zone are the same constraint.

**Do not.** Force a second mount of a ReadWriteOnce disk.

## 952

**Question.** The billing consumer in namespace payments: a replica is stuck ContainerCreating. The PVC is RWO and already attached in another zone. What has to move, the pod or the disk, and which scheduler event says so?

**Cause.** The billing consumer in `payments` is stuck ContainerCreating because its RWO volume is already attached in another zone. The scheduler or the attach controller will not mount that disk here.

**Change.** Run the pod in the zone the disk is in, or move the data to a volume in the zone you need. Deleting the pod reschedules the same claim.

**Guard.** Volume zone and pod zone are the same constraint.

**Do not.** Force a second mount of a ReadWriteOnce disk.

## 953

**Question.** The billing consumer in namespace edge: a replica is stuck ContainerCreating. The PVC is RWO and already attached in another zone. What has to move, the pod or the disk, and which scheduler event says so?

**Cause.** The billing consumer in `edge` is stuck ContainerCreating because its RWO volume is already attached in another zone. The scheduler or the attach controller will not mount that disk here.

**Change.** Run the pod in the zone the disk is in, or move the data to a volume in the zone you need. Deleting the pod reschedules the same claim.

**Guard.** Volume zone and pod zone are the same constraint.

**Do not.** Force a second mount of a ReadWriteOnce disk.

## 954

**Question.** The billing consumer in namespace batch: a replica is stuck ContainerCreating. The PVC is RWO and already attached in another zone. What has to move, the pod or the disk, and which scheduler event says so?

**Cause.** The billing consumer in `batch` is stuck ContainerCreating because its RWO volume is already attached in another zone. The scheduler or the attach controller will not mount that disk here.

**Change.** Run the pod in the zone the disk is in, or move the data to a volume in the zone you need. Deleting the pod reschedules the same claim.

**Guard.** Volume zone and pod zone are the same constraint.

**Do not.** Force a second mount of a ReadWriteOnce disk.

## 955

**Question.** The billing consumer in namespace identity: a replica is stuck ContainerCreating. The PVC is RWO and already attached in another zone. What has to move, the pod or the disk, and which scheduler event says so?

**Cause.** The billing consumer in `identity` is stuck ContainerCreating because its RWO volume is already attached in another zone. The scheduler or the attach controller will not mount that disk here.

**Change.** Run the pod in the zone the disk is in, or move the data to a volume in the zone you need. Deleting the pod reschedules the same claim.

**Guard.** Volume zone and pod zone are the same constraint.

**Do not.** Force a second mount of a ReadWriteOnce disk.

## 956

**Question.** The notification sender in namespace prod: a replica is stuck ContainerCreating. The PVC is RWO and already attached in another zone. What has to move, the pod or the disk, and which scheduler event says so?

**Cause.** The notification sender in `prod` is stuck ContainerCreating because its RWO volume is already attached in another zone. The scheduler or the attach controller will not mount that disk here.

**Change.** Run the pod in the zone the disk is in, or move the data to a volume in the zone you need. Deleting the pod reschedules the same claim.

**Guard.** Volume zone and pod zone are the same constraint.

**Do not.** Force a second mount of a ReadWriteOnce disk.

## 957

**Question.** The notification sender in namespace payments: a replica is stuck ContainerCreating. The PVC is RWO and already attached in another zone. What has to move, the pod or the disk, and which scheduler event says so?

**Cause.** The notification sender in `payments` is stuck ContainerCreating because its RWO volume is already attached in another zone. The scheduler or the attach controller will not mount that disk here.

**Change.** Run the pod in the zone the disk is in, or move the data to a volume in the zone you need. Deleting the pod reschedules the same claim.

**Guard.** Volume zone and pod zone are the same constraint.

**Do not.** Force a second mount of a ReadWriteOnce disk.

## 958

**Question.** The notification sender in namespace edge: a replica is stuck ContainerCreating. The PVC is RWO and already attached in another zone. What has to move, the pod or the disk, and which scheduler event says so?

**Cause.** The notification sender in `edge` is stuck ContainerCreating because its RWO volume is already attached in another zone. The scheduler or the attach controller will not mount that disk here.

**Change.** Run the pod in the zone the disk is in, or move the data to a volume in the zone you need. Deleting the pod reschedules the same claim.

**Guard.** Volume zone and pod zone are the same constraint.

**Do not.** Force a second mount of a ReadWriteOnce disk.

## 959

**Question.** The notification sender in namespace batch: a replica is stuck ContainerCreating. The PVC is RWO and already attached in another zone. What has to move, the pod or the disk, and which scheduler event says so?

**Cause.** The notification sender in `batch` is stuck ContainerCreating because its RWO volume is already attached in another zone. The scheduler or the attach controller will not mount that disk here.

**Change.** Run the pod in the zone the disk is in, or move the data to a volume in the zone you need. Deleting the pod reschedules the same claim.

**Guard.** Volume zone and pod zone are the same constraint.

**Do not.** Force a second mount of a ReadWriteOnce disk.

## 960

**Question.** The notification sender in namespace identity: a replica is stuck ContainerCreating. The PVC is RWO and already attached in another zone. What has to move, the pod or the disk, and which scheduler event says so?

**Cause.** The notification sender in `identity` is stuck ContainerCreating because its RWO volume is already attached in another zone. The scheduler or the attach controller will not mount that disk here.

**Change.** Run the pod in the zone the disk is in, or move the data to a volume in the zone you need. Deleting the pod reschedules the same claim.

**Guard.** Volume zone and pod zone are the same constraint.

**Do not.** Force a second mount of a ReadWriteOnce disk.

## 961

**Question.** The graphql gateway in namespace prod: a replica is stuck ContainerCreating. The PVC is RWO and already attached in another zone. What has to move, the pod or the disk, and which scheduler event says so?

**Cause.** The graphql gateway in `prod` is stuck ContainerCreating because its RWO volume is already attached in another zone. The scheduler or the attach controller will not mount that disk here.

**Change.** Run the pod in the zone the disk is in, or move the data to a volume in the zone you need. Deleting the pod reschedules the same claim.

**Guard.** Volume zone and pod zone are the same constraint.

**Do not.** Force a second mount of a ReadWriteOnce disk.

## 962

**Question.** The graphql gateway in namespace payments: a replica is stuck ContainerCreating. The PVC is RWO and already attached in another zone. What has to move, the pod or the disk, and which scheduler event says so?

**Cause.** The graphql gateway in `payments` is stuck ContainerCreating because its RWO volume is already attached in another zone. The scheduler or the attach controller will not mount that disk here.

**Change.** Run the pod in the zone the disk is in, or move the data to a volume in the zone you need. Deleting the pod reschedules the same claim.

**Guard.** Volume zone and pod zone are the same constraint.

**Do not.** Force a second mount of a ReadWriteOnce disk.

## 963

**Question.** The graphql gateway in namespace edge: a replica is stuck ContainerCreating. The PVC is RWO and already attached in another zone. What has to move, the pod or the disk, and which scheduler event says so?

**Cause.** The graphql gateway in `edge` is stuck ContainerCreating because its RWO volume is already attached in another zone. The scheduler or the attach controller will not mount that disk here.

**Change.** Run the pod in the zone the disk is in, or move the data to a volume in the zone you need. Deleting the pod reschedules the same claim.

**Guard.** Volume zone and pod zone are the same constraint.

**Do not.** Force a second mount of a ReadWriteOnce disk.

## 964

**Question.** The graphql gateway in namespace batch: a replica is stuck ContainerCreating. The PVC is RWO and already attached in another zone. What has to move, the pod or the disk, and which scheduler event says so?

**Cause.** The graphql gateway in `batch` is stuck ContainerCreating because its RWO volume is already attached in another zone. The scheduler or the attach controller will not mount that disk here.

**Change.** Run the pod in the zone the disk is in, or move the data to a volume in the zone you need. Deleting the pod reschedules the same claim.

**Guard.** Volume zone and pod zone are the same constraint.

**Do not.** Force a second mount of a ReadWriteOnce disk.

## 965

**Question.** The graphql gateway in namespace identity: a replica is stuck ContainerCreating. The PVC is RWO and already attached in another zone. What has to move, the pod or the disk, and which scheduler event says so?

**Cause.** The graphql gateway in `identity` is stuck ContainerCreating because its RWO volume is already attached in another zone. The scheduler or the attach controller will not mount that disk here.

**Change.** Run the pod in the zone the disk is in, or move the data to a volume in the zone you need. Deleting the pod reschedules the same claim.

**Guard.** Volume zone and pod zone are the same constraint.

**Do not.** Force a second mount of a ReadWriteOnce disk.

## 966

**Question.** The feature-flag service in namespace prod: a replica is stuck ContainerCreating. The PVC is RWO and already attached in another zone. What has to move, the pod or the disk, and which scheduler event says so?

**Cause.** The feature-flag service in `prod` is stuck ContainerCreating because its RWO volume is already attached in another zone. The scheduler or the attach controller will not mount that disk here.

**Change.** Run the pod in the zone the disk is in, or move the data to a volume in the zone you need. Deleting the pod reschedules the same claim.

**Guard.** Volume zone and pod zone are the same constraint.

**Do not.** Force a second mount of a ReadWriteOnce disk.

## 967

**Question.** The feature-flag service in namespace payments: a replica is stuck ContainerCreating. The PVC is RWO and already attached in another zone. What has to move, the pod or the disk, and which scheduler event says so?

**Cause.** The feature-flag service in `payments` is stuck ContainerCreating because its RWO volume is already attached in another zone. The scheduler or the attach controller will not mount that disk here.

**Change.** Run the pod in the zone the disk is in, or move the data to a volume in the zone you need. Deleting the pod reschedules the same claim.

**Guard.** Volume zone and pod zone are the same constraint.

**Do not.** Force a second mount of a ReadWriteOnce disk.

## 968

**Question.** The feature-flag service in namespace edge: a replica is stuck ContainerCreating. The PVC is RWO and already attached in another zone. What has to move, the pod or the disk, and which scheduler event says so?

**Cause.** The feature-flag service in `edge` is stuck ContainerCreating because its RWO volume is already attached in another zone. The scheduler or the attach controller will not mount that disk here.

**Change.** Run the pod in the zone the disk is in, or move the data to a volume in the zone you need. Deleting the pod reschedules the same claim.

**Guard.** Volume zone and pod zone are the same constraint.

**Do not.** Force a second mount of a ReadWriteOnce disk.

## 969

**Question.** The feature-flag service in namespace batch: a replica is stuck ContainerCreating. The PVC is RWO and already attached in another zone. What has to move, the pod or the disk, and which scheduler event says so?

**Cause.** The feature-flag service in `batch` is stuck ContainerCreating because its RWO volume is already attached in another zone. The scheduler or the attach controller will not mount that disk here.

**Change.** Run the pod in the zone the disk is in, or move the data to a volume in the zone you need. Deleting the pod reschedules the same claim.

**Guard.** Volume zone and pod zone are the same constraint.

**Do not.** Force a second mount of a ReadWriteOnce disk.

## 970

**Question.** The feature-flag service in namespace identity: a replica is stuck ContainerCreating. The PVC is RWO and already attached in another zone. What has to move, the pod or the disk, and which scheduler event says so?

**Cause.** The feature-flag service in `identity` is stuck ContainerCreating because its RWO volume is already attached in another zone. The scheduler or the attach controller will not mount that disk here.

**Change.** Run the pod in the zone the disk is in, or move the data to a volume in the zone you need. Deleting the pod reschedules the same claim.

**Guard.** Volume zone and pod zone are the same constraint.

**Do not.** Force a second mount of a ReadWriteOnce disk.

## 971

**Question.** The audit logger in namespace prod: a replica is stuck ContainerCreating. The PVC is RWO and already attached in another zone. What has to move, the pod or the disk, and which scheduler event says so?

**Cause.** The audit logger in `prod` is stuck ContainerCreating because its RWO volume is already attached in another zone. The scheduler or the attach controller will not mount that disk here.

**Change.** Run the pod in the zone the disk is in, or move the data to a volume in the zone you need. Deleting the pod reschedules the same claim.

**Guard.** Volume zone and pod zone are the same constraint.

**Do not.** Force a second mount of a ReadWriteOnce disk.

## 972

**Question.** The audit logger in namespace payments: a replica is stuck ContainerCreating. The PVC is RWO and already attached in another zone. What has to move, the pod or the disk, and which scheduler event says so?

**Cause.** The audit logger in `payments` is stuck ContainerCreating because its RWO volume is already attached in another zone. The scheduler or the attach controller will not mount that disk here.

**Change.** Run the pod in the zone the disk is in, or move the data to a volume in the zone you need. Deleting the pod reschedules the same claim.

**Guard.** Volume zone and pod zone are the same constraint.

**Do not.** Force a second mount of a ReadWriteOnce disk.

## 973

**Question.** The audit logger in namespace edge: a replica is stuck ContainerCreating. The PVC is RWO and already attached in another zone. What has to move, the pod or the disk, and which scheduler event says so?

**Cause.** The audit logger in `edge` is stuck ContainerCreating because its RWO volume is already attached in another zone. The scheduler or the attach controller will not mount that disk here.

**Change.** Run the pod in the zone the disk is in, or move the data to a volume in the zone you need. Deleting the pod reschedules the same claim.

**Guard.** Volume zone and pod zone are the same constraint.

**Do not.** Force a second mount of a ReadWriteOnce disk.

## 974

**Question.** The audit logger in namespace batch: a replica is stuck ContainerCreating. The PVC is RWO and already attached in another zone. What has to move, the pod or the disk, and which scheduler event says so?

**Cause.** The audit logger in `batch` is stuck ContainerCreating because its RWO volume is already attached in another zone. The scheduler or the attach controller will not mount that disk here.

**Change.** Run the pod in the zone the disk is in, or move the data to a volume in the zone you need. Deleting the pod reschedules the same claim.

**Guard.** Volume zone and pod zone are the same constraint.

**Do not.** Force a second mount of a ReadWriteOnce disk.

## 975

**Question.** The audit logger in namespace identity: a replica is stuck ContainerCreating. The PVC is RWO and already attached in another zone. What has to move, the pod or the disk, and which scheduler event says so?

**Cause.** The audit logger in `identity` is stuck ContainerCreating because its RWO volume is already attached in another zone. The scheduler or the attach controller will not mount that disk here.

**Change.** Run the pod in the zone the disk is in, or move the data to a volume in the zone you need. Deleting the pod reschedules the same claim.

**Guard.** Volume zone and pod zone are the same constraint.

**Do not.** Force a second mount of a ReadWriteOnce disk.

## 976

**Question.** The pdf renderer in namespace prod: a replica is stuck ContainerCreating. The PVC is RWO and already attached in another zone. What has to move, the pod or the disk, and which scheduler event says so?

**Cause.** The pdf renderer in `prod` is stuck ContainerCreating because its RWO volume is already attached in another zone. The scheduler or the attach controller will not mount that disk here.

**Change.** Run the pod in the zone the disk is in, or move the data to a volume in the zone you need. Deleting the pod reschedules the same claim.

**Guard.** Volume zone and pod zone are the same constraint.

**Do not.** Force a second mount of a ReadWriteOnce disk.

## 977

**Question.** The pdf renderer in namespace payments: a replica is stuck ContainerCreating. The PVC is RWO and already attached in another zone. What has to move, the pod or the disk, and which scheduler event says so?

**Cause.** The pdf renderer in `payments` is stuck ContainerCreating because its RWO volume is already attached in another zone. The scheduler or the attach controller will not mount that disk here.

**Change.** Run the pod in the zone the disk is in, or move the data to a volume in the zone you need. Deleting the pod reschedules the same claim.

**Guard.** Volume zone and pod zone are the same constraint.

**Do not.** Force a second mount of a ReadWriteOnce disk.

## 978

**Question.** The pdf renderer in namespace edge: a replica is stuck ContainerCreating. The PVC is RWO and already attached in another zone. What has to move, the pod or the disk, and which scheduler event says so?

**Cause.** The pdf renderer in `edge` is stuck ContainerCreating because its RWO volume is already attached in another zone. The scheduler or the attach controller will not mount that disk here.

**Change.** Run the pod in the zone the disk is in, or move the data to a volume in the zone you need. Deleting the pod reschedules the same claim.

**Guard.** Volume zone and pod zone are the same constraint.

**Do not.** Force a second mount of a ReadWriteOnce disk.

## 979

**Question.** The pdf renderer in namespace batch: a replica is stuck ContainerCreating. The PVC is RWO and already attached in another zone. What has to move, the pod or the disk, and which scheduler event says so?

**Cause.** The pdf renderer in `batch` is stuck ContainerCreating because its RWO volume is already attached in another zone. The scheduler or the attach controller will not mount that disk here.

**Change.** Run the pod in the zone the disk is in, or move the data to a volume in the zone you need. Deleting the pod reschedules the same claim.

**Guard.** Volume zone and pod zone are the same constraint.

**Do not.** Force a second mount of a ReadWriteOnce disk.

## 980

**Question.** The pdf renderer in namespace identity: a replica is stuck ContainerCreating. The PVC is RWO and already attached in another zone. What has to move, the pod or the disk, and which scheduler event says so?

**Cause.** The pdf renderer in `identity` is stuck ContainerCreating because its RWO volume is already attached in another zone. The scheduler or the attach controller will not mount that disk here.

**Change.** Run the pod in the zone the disk is in, or move the data to a volume in the zone you need. Deleting the pod reschedules the same claim.

**Guard.** Volume zone and pod zone are the same constraint.

**Do not.** Force a second mount of a ReadWriteOnce disk.

## 981

**Question.** The catalog API in namespace prod: a replica is stuck ContainerCreating. The PVC is RWO and already attached in another zone. What has to move, the pod or the disk, and which scheduler event says so?

**Cause.** The catalog API in `prod` is stuck ContainerCreating because its RWO volume is already attached in another zone. The scheduler or the attach controller will not mount that disk here.

**Change.** Run the pod in the zone the disk is in, or move the data to a volume in the zone you need. Deleting the pod reschedules the same claim.

**Guard.** Volume zone and pod zone are the same constraint.

**Do not.** Force a second mount of a ReadWriteOnce disk.

## 982

**Question.** The catalog API in namespace payments: a replica is stuck ContainerCreating. The PVC is RWO and already attached in another zone. What has to move, the pod or the disk, and which scheduler event says so?

**Cause.** The catalog API in `payments` is stuck ContainerCreating because its RWO volume is already attached in another zone. The scheduler or the attach controller will not mount that disk here.

**Change.** Run the pod in the zone the disk is in, or move the data to a volume in the zone you need. Deleting the pod reschedules the same claim.

**Guard.** Volume zone and pod zone are the same constraint.

**Do not.** Force a second mount of a ReadWriteOnce disk.

## 983

**Question.** The catalog API in namespace edge: a replica is stuck ContainerCreating. The PVC is RWO and already attached in another zone. What has to move, the pod or the disk, and which scheduler event says so?

**Cause.** The catalog API in `edge` is stuck ContainerCreating because its RWO volume is already attached in another zone. The scheduler or the attach controller will not mount that disk here.

**Change.** Run the pod in the zone the disk is in, or move the data to a volume in the zone you need. Deleting the pod reschedules the same claim.

**Guard.** Volume zone and pod zone are the same constraint.

**Do not.** Force a second mount of a ReadWriteOnce disk.

## 984

**Question.** The catalog API in namespace batch: a replica is stuck ContainerCreating. The PVC is RWO and already attached in another zone. What has to move, the pod or the disk, and which scheduler event says so?

**Cause.** The catalog API in `batch` is stuck ContainerCreating because its RWO volume is already attached in another zone. The scheduler or the attach controller will not mount that disk here.

**Change.** Run the pod in the zone the disk is in, or move the data to a volume in the zone you need. Deleting the pod reschedules the same claim.

**Guard.** Volume zone and pod zone are the same constraint.

**Do not.** Force a second mount of a ReadWriteOnce disk.

## 985

**Question.** The catalog API in namespace identity: a replica is stuck ContainerCreating. The PVC is RWO and already attached in another zone. What has to move, the pod or the disk, and which scheduler event says so?

**Cause.** The catalog API in `identity` is stuck ContainerCreating because its RWO volume is already attached in another zone. The scheduler or the attach controller will not mount that disk here.

**Change.** Run the pod in the zone the disk is in, or move the data to a volume in the zone you need. Deleting the pod reschedules the same claim.

**Guard.** Volume zone and pod zone are the same constraint.

**Do not.** Force a second mount of a ReadWriteOnce disk.

## 986

**Question.** The checkout API in namespace prod: the workload cannot read its Secret after a namespace move. The manifest was applied in the new namespace and the Secret was not. Why did the reference not follow the Deployment?

**Cause.** The checkout API in `prod` was moved to a new namespace. The Deployment was applied there. The Secret was not. References do not cross namespaces, so the new pods cannot start.

**Change.** Copy or recreate the Secret in the namespace that holds the pod, with the same name and keys. Do not point at the old namespace.

**Guard.** A namespace move has a checklist of Secrets and ConfigMaps.

**Do not.** Edit the Deployment to name the other namespace in the Secret reference. The API does not work that way.

## 987

**Question.** The checkout API in namespace payments: the workload cannot read its Secret after a namespace move. The manifest was applied in the new namespace and the Secret was not. Why did the reference not follow the Deployment?

**Cause.** The checkout API in `payments` was moved to a new namespace. The Deployment was applied there. The Secret was not. References do not cross namespaces, so the new pods cannot start.

**Change.** Copy or recreate the Secret in the namespace that holds the pod, with the same name and keys. Do not point at the old namespace.

**Guard.** A namespace move has a checklist of Secrets and ConfigMaps.

**Do not.** Edit the Deployment to name the other namespace in the Secret reference. The API does not work that way.

## 988

**Question.** The checkout API in namespace edge: the workload cannot read its Secret after a namespace move. The manifest was applied in the new namespace and the Secret was not. Why did the reference not follow the Deployment?

**Cause.** The checkout API in `edge` was moved to a new namespace. The Deployment was applied there. The Secret was not. References do not cross namespaces, so the new pods cannot start.

**Change.** Copy or recreate the Secret in the namespace that holds the pod, with the same name and keys. Do not point at the old namespace.

**Guard.** A namespace move has a checklist of Secrets and ConfigMaps.

**Do not.** Edit the Deployment to name the other namespace in the Secret reference. The API does not work that way.

## 989

**Question.** The checkout API in namespace batch: the workload cannot read its Secret after a namespace move. The manifest was applied in the new namespace and the Secret was not. Why did the reference not follow the Deployment?

**Cause.** The checkout API in `batch` was moved to a new namespace. The Deployment was applied there. The Secret was not. References do not cross namespaces, so the new pods cannot start.

**Change.** Copy or recreate the Secret in the namespace that holds the pod, with the same name and keys. Do not point at the old namespace.

**Guard.** A namespace move has a checklist of Secrets and ConfigMaps.

**Do not.** Edit the Deployment to name the other namespace in the Secret reference. The API does not work that way.

## 990

**Question.** The checkout API in namespace identity: the workload cannot read its Secret after a namespace move. The manifest was applied in the new namespace and the Secret was not. Why did the reference not follow the Deployment?

**Cause.** The checkout API in `identity` was moved to a new namespace. The Deployment was applied there. The Secret was not. References do not cross namespaces, so the new pods cannot start.

**Change.** Copy or recreate the Secret in the namespace that holds the pod, with the same name and keys. Do not point at the old namespace.

**Guard.** A namespace move has a checklist of Secrets and ConfigMaps.

**Do not.** Edit the Deployment to name the other namespace in the Secret reference. The API does not work that way.

## 991

**Question.** The invoice worker in namespace prod: the workload cannot read its Secret after a namespace move. The manifest was applied in the new namespace and the Secret was not. Why did the reference not follow the Deployment?

**Cause.** The invoice worker in `prod` was moved to a new namespace. The Deployment was applied there. The Secret was not. References do not cross namespaces, so the new pods cannot start.

**Change.** Copy or recreate the Secret in the namespace that holds the pod, with the same name and keys. Do not point at the old namespace.

**Guard.** A namespace move has a checklist of Secrets and ConfigMaps.

**Do not.** Edit the Deployment to name the other namespace in the Secret reference. The API does not work that way.

## 992

**Question.** The invoice worker in namespace payments: the workload cannot read its Secret after a namespace move. The manifest was applied in the new namespace and the Secret was not. Why did the reference not follow the Deployment?

**Cause.** The invoice worker in `payments` was moved to a new namespace. The Deployment was applied there. The Secret was not. References do not cross namespaces, so the new pods cannot start.

**Change.** Copy or recreate the Secret in the namespace that holds the pod, with the same name and keys. Do not point at the old namespace.

**Guard.** A namespace move has a checklist of Secrets and ConfigMaps.

**Do not.** Edit the Deployment to name the other namespace in the Secret reference. The API does not work that way.

## 993

**Question.** The invoice worker in namespace edge: the workload cannot read its Secret after a namespace move. The manifest was applied in the new namespace and the Secret was not. Why did the reference not follow the Deployment?

**Cause.** The invoice worker in `edge` was moved to a new namespace. The Deployment was applied there. The Secret was not. References do not cross namespaces, so the new pods cannot start.

**Change.** Copy or recreate the Secret in the namespace that holds the pod, with the same name and keys. Do not point at the old namespace.

**Guard.** A namespace move has a checklist of Secrets and ConfigMaps.

**Do not.** Edit the Deployment to name the other namespace in the Secret reference. The API does not work that way.

## 994

**Question.** The invoice worker in namespace batch: the workload cannot read its Secret after a namespace move. The manifest was applied in the new namespace and the Secret was not. Why did the reference not follow the Deployment?

**Cause.** The invoice worker in `batch` was moved to a new namespace. The Deployment was applied there. The Secret was not. References do not cross namespaces, so the new pods cannot start.

**Change.** Copy or recreate the Secret in the namespace that holds the pod, with the same name and keys. Do not point at the old namespace.

**Guard.** A namespace move has a checklist of Secrets and ConfigMaps.

**Do not.** Edit the Deployment to name the other namespace in the Secret reference. The API does not work that way.

## 995

**Question.** The invoice worker in namespace identity: the workload cannot read its Secret after a namespace move. The manifest was applied in the new namespace and the Secret was not. Why did the reference not follow the Deployment?

**Cause.** The invoice worker in `identity` was moved to a new namespace. The Deployment was applied there. The Secret was not. References do not cross namespaces, so the new pods cannot start.

**Change.** Copy or recreate the Secret in the namespace that holds the pod, with the same name and keys. Do not point at the old namespace.

**Guard.** A namespace move has a checklist of Secrets and ConfigMaps.

**Do not.** Edit the Deployment to name the other namespace in the Secret reference. The API does not work that way.

## 996

**Question.** The session service in namespace prod: the workload cannot read its Secret after a namespace move. The manifest was applied in the new namespace and the Secret was not. Why did the reference not follow the Deployment?

**Cause.** The session service in `prod` was moved to a new namespace. The Deployment was applied there. The Secret was not. References do not cross namespaces, so the new pods cannot start.

**Change.** Copy or recreate the Secret in the namespace that holds the pod, with the same name and keys. Do not point at the old namespace.

**Guard.** A namespace move has a checklist of Secrets and ConfigMaps.

**Do not.** Edit the Deployment to name the other namespace in the Secret reference. The API does not work that way.

## 997

**Question.** The session service in namespace payments: the workload cannot read its Secret after a namespace move. The manifest was applied in the new namespace and the Secret was not. Why did the reference not follow the Deployment?

**Cause.** The session service in `payments` was moved to a new namespace. The Deployment was applied there. The Secret was not. References do not cross namespaces, so the new pods cannot start.

**Change.** Copy or recreate the Secret in the namespace that holds the pod, with the same name and keys. Do not point at the old namespace.

**Guard.** A namespace move has a checklist of Secrets and ConfigMaps.

**Do not.** Edit the Deployment to name the other namespace in the Secret reference. The API does not work that way.

## 998

**Question.** The session service in namespace edge: the workload cannot read its Secret after a namespace move. The manifest was applied in the new namespace and the Secret was not. Why did the reference not follow the Deployment?

**Cause.** The session service in `edge` was moved to a new namespace. The Deployment was applied there. The Secret was not. References do not cross namespaces, so the new pods cannot start.

**Change.** Copy or recreate the Secret in the namespace that holds the pod, with the same name and keys. Do not point at the old namespace.

**Guard.** A namespace move has a checklist of Secrets and ConfigMaps.

**Do not.** Edit the Deployment to name the other namespace in the Secret reference. The API does not work that way.

## 999

**Question.** The session service in namespace batch: the workload cannot read its Secret after a namespace move. The manifest was applied in the new namespace and the Secret was not. Why did the reference not follow the Deployment?

**Cause.** The session service in `batch` was moved to a new namespace. The Deployment was applied there. The Secret was not. References do not cross namespaces, so the new pods cannot start.

**Change.** Copy or recreate the Secret in the namespace that holds the pod, with the same name and keys. Do not point at the old namespace.

**Guard.** A namespace move has a checklist of Secrets and ConfigMaps.

**Do not.** Edit the Deployment to name the other namespace in the Secret reference. The API does not work that way.

## 1000

**Question.** The session service in namespace identity: the workload cannot read its Secret after a namespace move. The manifest was applied in the new namespace and the Secret was not. Why did the reference not follow the Deployment?

**Cause.** The session service in `identity` was moved to a new namespace. The Deployment was applied there. The Secret was not. References do not cross namespaces, so the new pods cannot start.

**Change.** Copy or recreate the Secret in the namespace that holds the pod, with the same name and keys. Do not point at the old namespace.

**Guard.** A namespace move has a checklist of Secrets and ConfigMaps.

**Do not.** Edit the Deployment to name the other namespace in the Secret reference. The API does not work that way.

## 1001

**Question.** The search indexer in namespace prod: the workload cannot read its Secret after a namespace move. The manifest was applied in the new namespace and the Secret was not. Why did the reference not follow the Deployment?

**Cause.** The search indexer in `prod` was moved to a new namespace. The Deployment was applied there. The Secret was not. References do not cross namespaces, so the new pods cannot start.

**Change.** Copy or recreate the Secret in the namespace that holds the pod, with the same name and keys. Do not point at the old namespace.

**Guard.** A namespace move has a checklist of Secrets and ConfigMaps.

**Do not.** Edit the Deployment to name the other namespace in the Secret reference. The API does not work that way.

## 1002

**Question.** The search indexer in namespace payments: the workload cannot read its Secret after a namespace move. The manifest was applied in the new namespace and the Secret was not. Why did the reference not follow the Deployment?

**Cause.** The search indexer in `payments` was moved to a new namespace. The Deployment was applied there. The Secret was not. References do not cross namespaces, so the new pods cannot start.

**Change.** Copy or recreate the Secret in the namespace that holds the pod, with the same name and keys. Do not point at the old namespace.

**Guard.** A namespace move has a checklist of Secrets and ConfigMaps.

**Do not.** Edit the Deployment to name the other namespace in the Secret reference. The API does not work that way.

## 1003

**Question.** The search indexer in namespace edge: the workload cannot read its Secret after a namespace move. The manifest was applied in the new namespace and the Secret was not. Why did the reference not follow the Deployment?

**Cause.** The search indexer in `edge` was moved to a new namespace. The Deployment was applied there. The Secret was not. References do not cross namespaces, so the new pods cannot start.

**Change.** Copy or recreate the Secret in the namespace that holds the pod, with the same name and keys. Do not point at the old namespace.

**Guard.** A namespace move has a checklist of Secrets and ConfigMaps.

**Do not.** Edit the Deployment to name the other namespace in the Secret reference. The API does not work that way.

## 1004

**Question.** The search indexer in namespace batch: the workload cannot read its Secret after a namespace move. The manifest was applied in the new namespace and the Secret was not. Why did the reference not follow the Deployment?

**Cause.** The search indexer in `batch` was moved to a new namespace. The Deployment was applied there. The Secret was not. References do not cross namespaces, so the new pods cannot start.

**Change.** Copy or recreate the Secret in the namespace that holds the pod, with the same name and keys. Do not point at the old namespace.

**Guard.** A namespace move has a checklist of Secrets and ConfigMaps.

**Do not.** Edit the Deployment to name the other namespace in the Secret reference. The API does not work that way.

## 1005

**Question.** The search indexer in namespace identity: the workload cannot read its Secret after a namespace move. The manifest was applied in the new namespace and the Secret was not. Why did the reference not follow the Deployment?

**Cause.** The search indexer in `identity` was moved to a new namespace. The Deployment was applied there. The Secret was not. References do not cross namespaces, so the new pods cannot start.

**Change.** Copy or recreate the Secret in the namespace that holds the pod, with the same name and keys. Do not point at the old namespace.

**Guard.** A namespace move has a checklist of Secrets and ConfigMaps.

**Do not.** Edit the Deployment to name the other namespace in the Secret reference. The API does not work that way.

## 1006

**Question.** The webhook receiver in namespace prod: the workload cannot read its Secret after a namespace move. The manifest was applied in the new namespace and the Secret was not. Why did the reference not follow the Deployment?

**Cause.** The webhook receiver in `prod` was moved to a new namespace. The Deployment was applied there. The Secret was not. References do not cross namespaces, so the new pods cannot start.

**Change.** Copy or recreate the Secret in the namespace that holds the pod, with the same name and keys. Do not point at the old namespace.

**Guard.** A namespace move has a checklist of Secrets and ConfigMaps.

**Do not.** Edit the Deployment to name the other namespace in the Secret reference. The API does not work that way.

## 1007

**Question.** The webhook receiver in namespace payments: the workload cannot read its Secret after a namespace move. The manifest was applied in the new namespace and the Secret was not. Why did the reference not follow the Deployment?

**Cause.** The webhook receiver in `payments` was moved to a new namespace. The Deployment was applied there. The Secret was not. References do not cross namespaces, so the new pods cannot start.

**Change.** Copy or recreate the Secret in the namespace that holds the pod, with the same name and keys. Do not point at the old namespace.

**Guard.** A namespace move has a checklist of Secrets and ConfigMaps.

**Do not.** Edit the Deployment to name the other namespace in the Secret reference. The API does not work that way.

## 1008

**Question.** The webhook receiver in namespace edge: the workload cannot read its Secret after a namespace move. The manifest was applied in the new namespace and the Secret was not. Why did the reference not follow the Deployment?

**Cause.** The webhook receiver in `edge` was moved to a new namespace. The Deployment was applied there. The Secret was not. References do not cross namespaces, so the new pods cannot start.

**Change.** Copy or recreate the Secret in the namespace that holds the pod, with the same name and keys. Do not point at the old namespace.

**Guard.** A namespace move has a checklist of Secrets and ConfigMaps.

**Do not.** Edit the Deployment to name the other namespace in the Secret reference. The API does not work that way.

## 1009

**Question.** The webhook receiver in namespace batch: the workload cannot read its Secret after a namespace move. The manifest was applied in the new namespace and the Secret was not. Why did the reference not follow the Deployment?

**Cause.** The webhook receiver in `batch` was moved to a new namespace. The Deployment was applied there. The Secret was not. References do not cross namespaces, so the new pods cannot start.

**Change.** Copy or recreate the Secret in the namespace that holds the pod, with the same name and keys. Do not point at the old namespace.

**Guard.** A namespace move has a checklist of Secrets and ConfigMaps.

**Do not.** Edit the Deployment to name the other namespace in the Secret reference. The API does not work that way.

## 1010

**Question.** The webhook receiver in namespace identity: the workload cannot read its Secret after a namespace move. The manifest was applied in the new namespace and the Secret was not. Why did the reference not follow the Deployment?

**Cause.** The webhook receiver in `identity` was moved to a new namespace. The Deployment was applied there. The Secret was not. References do not cross namespaces, so the new pods cannot start.

**Change.** Copy or recreate the Secret in the namespace that holds the pod, with the same name and keys. Do not point at the old namespace.

**Guard.** A namespace move has a checklist of Secrets and ConfigMaps.

**Do not.** Edit the Deployment to name the other namespace in the Secret reference. The API does not work that way.

## 1011

**Question.** The report exporter in namespace prod: the workload cannot read its Secret after a namespace move. The manifest was applied in the new namespace and the Secret was not. Why did the reference not follow the Deployment?

**Cause.** The report exporter in `prod` was moved to a new namespace. The Deployment was applied there. The Secret was not. References do not cross namespaces, so the new pods cannot start.

**Change.** Copy or recreate the Secret in the namespace that holds the pod, with the same name and keys. Do not point at the old namespace.

**Guard.** A namespace move has a checklist of Secrets and ConfigMaps.

**Do not.** Edit the Deployment to name the other namespace in the Secret reference. The API does not work that way.

## 1012

**Question.** The report exporter in namespace payments: the workload cannot read its Secret after a namespace move. The manifest was applied in the new namespace and the Secret was not. Why did the reference not follow the Deployment?

**Cause.** The report exporter in `payments` was moved to a new namespace. The Deployment was applied there. The Secret was not. References do not cross namespaces, so the new pods cannot start.

**Change.** Copy or recreate the Secret in the namespace that holds the pod, with the same name and keys. Do not point at the old namespace.

**Guard.** A namespace move has a checklist of Secrets and ConfigMaps.

**Do not.** Edit the Deployment to name the other namespace in the Secret reference. The API does not work that way.

## 1013

**Question.** The report exporter in namespace edge: the workload cannot read its Secret after a namespace move. The manifest was applied in the new namespace and the Secret was not. Why did the reference not follow the Deployment?

**Cause.** The report exporter in `edge` was moved to a new namespace. The Deployment was applied there. The Secret was not. References do not cross namespaces, so the new pods cannot start.

**Change.** Copy or recreate the Secret in the namespace that holds the pod, with the same name and keys. Do not point at the old namespace.

**Guard.** A namespace move has a checklist of Secrets and ConfigMaps.

**Do not.** Edit the Deployment to name the other namespace in the Secret reference. The API does not work that way.

## 1014

**Question.** The report exporter in namespace batch: the workload cannot read its Secret after a namespace move. The manifest was applied in the new namespace and the Secret was not. Why did the reference not follow the Deployment?

**Cause.** The report exporter in `batch` was moved to a new namespace. The Deployment was applied there. The Secret was not. References do not cross namespaces, so the new pods cannot start.

**Change.** Copy or recreate the Secret in the namespace that holds the pod, with the same name and keys. Do not point at the old namespace.

**Guard.** A namespace move has a checklist of Secrets and ConfigMaps.

**Do not.** Edit the Deployment to name the other namespace in the Secret reference. The API does not work that way.

## 1015

**Question.** The report exporter in namespace identity: the workload cannot read its Secret after a namespace move. The manifest was applied in the new namespace and the Secret was not. Why did the reference not follow the Deployment?

**Cause.** The report exporter in `identity` was moved to a new namespace. The Deployment was applied there. The Secret was not. References do not cross namespaces, so the new pods cannot start.

**Change.** Copy or recreate the Secret in the namespace that holds the pod, with the same name and keys. Do not point at the old namespace.

**Guard.** A namespace move has a checklist of Secrets and ConfigMaps.

**Do not.** Edit the Deployment to name the other namespace in the Secret reference. The API does not work that way.

## 1016

**Question.** The auth gateway in namespace prod: the workload cannot read its Secret after a namespace move. The manifest was applied in the new namespace and the Secret was not. Why did the reference not follow the Deployment?

**Cause.** The auth gateway in `prod` was moved to a new namespace. The Deployment was applied there. The Secret was not. References do not cross namespaces, so the new pods cannot start.

**Change.** Copy or recreate the Secret in the namespace that holds the pod, with the same name and keys. Do not point at the old namespace.

**Guard.** A namespace move has a checklist of Secrets and ConfigMaps.

**Do not.** Edit the Deployment to name the other namespace in the Secret reference. The API does not work that way.

## 1017

**Question.** The auth gateway in namespace payments: the workload cannot read its Secret after a namespace move. The manifest was applied in the new namespace and the Secret was not. Why did the reference not follow the Deployment?

**Cause.** The auth gateway in `payments` was moved to a new namespace. The Deployment was applied there. The Secret was not. References do not cross namespaces, so the new pods cannot start.

**Change.** Copy or recreate the Secret in the namespace that holds the pod, with the same name and keys. Do not point at the old namespace.

**Guard.** A namespace move has a checklist of Secrets and ConfigMaps.

**Do not.** Edit the Deployment to name the other namespace in the Secret reference. The API does not work that way.

## 1018

**Question.** The auth gateway in namespace edge: the workload cannot read its Secret after a namespace move. The manifest was applied in the new namespace and the Secret was not. Why did the reference not follow the Deployment?

**Cause.** The auth gateway in `edge` was moved to a new namespace. The Deployment was applied there. The Secret was not. References do not cross namespaces, so the new pods cannot start.

**Change.** Copy or recreate the Secret in the namespace that holds the pod, with the same name and keys. Do not point at the old namespace.

**Guard.** A namespace move has a checklist of Secrets and ConfigMaps.

**Do not.** Edit the Deployment to name the other namespace in the Secret reference. The API does not work that way.

## 1019

**Question.** The auth gateway in namespace batch: the workload cannot read its Secret after a namespace move. The manifest was applied in the new namespace and the Secret was not. Why did the reference not follow the Deployment?

**Cause.** The auth gateway in `batch` was moved to a new namespace. The Deployment was applied there. The Secret was not. References do not cross namespaces, so the new pods cannot start.

**Change.** Copy or recreate the Secret in the namespace that holds the pod, with the same name and keys. Do not point at the old namespace.

**Guard.** A namespace move has a checklist of Secrets and ConfigMaps.

**Do not.** Edit the Deployment to name the other namespace in the Secret reference. The API does not work that way.

## 1020

**Question.** The auth gateway in namespace identity: the workload cannot read its Secret after a namespace move. The manifest was applied in the new namespace and the Secret was not. Why did the reference not follow the Deployment?

**Cause.** The auth gateway in `identity` was moved to a new namespace. The Deployment was applied there. The Secret was not. References do not cross namespaces, so the new pods cannot start.

**Change.** Copy or recreate the Secret in the namespace that holds the pod, with the same name and keys. Do not point at the old namespace.

**Guard.** A namespace move has a checklist of Secrets and ConfigMaps.

**Do not.** Edit the Deployment to name the other namespace in the Secret reference. The API does not work that way.

## 1021

**Question.** The image resizer in namespace prod: the workload cannot read its Secret after a namespace move. The manifest was applied in the new namespace and the Secret was not. Why did the reference not follow the Deployment?

**Cause.** The image resizer in `prod` was moved to a new namespace. The Deployment was applied there. The Secret was not. References do not cross namespaces, so the new pods cannot start.

**Change.** Copy or recreate the Secret in the namespace that holds the pod, with the same name and keys. Do not point at the old namespace.

**Guard.** A namespace move has a checklist of Secrets and ConfigMaps.

**Do not.** Edit the Deployment to name the other namespace in the Secret reference. The API does not work that way.

## 1022

**Question.** The image resizer in namespace payments: the workload cannot read its Secret after a namespace move. The manifest was applied in the new namespace and the Secret was not. Why did the reference not follow the Deployment?

**Cause.** The image resizer in `payments` was moved to a new namespace. The Deployment was applied there. The Secret was not. References do not cross namespaces, so the new pods cannot start.

**Change.** Copy or recreate the Secret in the namespace that holds the pod, with the same name and keys. Do not point at the old namespace.

**Guard.** A namespace move has a checklist of Secrets and ConfigMaps.

**Do not.** Edit the Deployment to name the other namespace in the Secret reference. The API does not work that way.

## 1023

**Question.** The image resizer in namespace edge: the workload cannot read its Secret after a namespace move. The manifest was applied in the new namespace and the Secret was not. Why did the reference not follow the Deployment?

**Cause.** The image resizer in `edge` was moved to a new namespace. The Deployment was applied there. The Secret was not. References do not cross namespaces, so the new pods cannot start.

**Change.** Copy or recreate the Secret in the namespace that holds the pod, with the same name and keys. Do not point at the old namespace.

**Guard.** A namespace move has a checklist of Secrets and ConfigMaps.

**Do not.** Edit the Deployment to name the other namespace in the Secret reference. The API does not work that way.

## 1024

**Question.** The image resizer in namespace batch: the workload cannot read its Secret after a namespace move. The manifest was applied in the new namespace and the Secret was not. Why did the reference not follow the Deployment?

**Cause.** The image resizer in `batch` was moved to a new namespace. The Deployment was applied there. The Secret was not. References do not cross namespaces, so the new pods cannot start.

**Change.** Copy or recreate the Secret in the namespace that holds the pod, with the same name and keys. Do not point at the old namespace.

**Guard.** A namespace move has a checklist of Secrets and ConfigMaps.

**Do not.** Edit the Deployment to name the other namespace in the Secret reference. The API does not work that way.

## 1025

**Question.** The image resizer in namespace identity: the workload cannot read its Secret after a namespace move. The manifest was applied in the new namespace and the Secret was not. Why did the reference not follow the Deployment?

**Cause.** The image resizer in `identity` was moved to a new namespace. The Deployment was applied there. The Secret was not. References do not cross namespaces, so the new pods cannot start.

**Change.** Copy or recreate the Secret in the namespace that holds the pod, with the same name and keys. Do not point at the old namespace.

**Guard.** A namespace move has a checklist of Secrets and ConfigMaps.

**Do not.** Edit the Deployment to name the other namespace in the Secret reference. The API does not work that way.

## 1026

**Question.** The billing consumer in namespace prod: the workload cannot read its Secret after a namespace move. The manifest was applied in the new namespace and the Secret was not. Why did the reference not follow the Deployment?

**Cause.** The billing consumer in `prod` was moved to a new namespace. The Deployment was applied there. The Secret was not. References do not cross namespaces, so the new pods cannot start.

**Change.** Copy or recreate the Secret in the namespace that holds the pod, with the same name and keys. Do not point at the old namespace.

**Guard.** A namespace move has a checklist of Secrets and ConfigMaps.

**Do not.** Edit the Deployment to name the other namespace in the Secret reference. The API does not work that way.

## 1027

**Question.** The billing consumer in namespace payments: the workload cannot read its Secret after a namespace move. The manifest was applied in the new namespace and the Secret was not. Why did the reference not follow the Deployment?

**Cause.** The billing consumer in `payments` was moved to a new namespace. The Deployment was applied there. The Secret was not. References do not cross namespaces, so the new pods cannot start.

**Change.** Copy or recreate the Secret in the namespace that holds the pod, with the same name and keys. Do not point at the old namespace.

**Guard.** A namespace move has a checklist of Secrets and ConfigMaps.

**Do not.** Edit the Deployment to name the other namespace in the Secret reference. The API does not work that way.

## 1028

**Question.** The billing consumer in namespace edge: the workload cannot read its Secret after a namespace move. The manifest was applied in the new namespace and the Secret was not. Why did the reference not follow the Deployment?

**Cause.** The billing consumer in `edge` was moved to a new namespace. The Deployment was applied there. The Secret was not. References do not cross namespaces, so the new pods cannot start.

**Change.** Copy or recreate the Secret in the namespace that holds the pod, with the same name and keys. Do not point at the old namespace.

**Guard.** A namespace move has a checklist of Secrets and ConfigMaps.

**Do not.** Edit the Deployment to name the other namespace in the Secret reference. The API does not work that way.

## 1029

**Question.** The billing consumer in namespace batch: the workload cannot read its Secret after a namespace move. The manifest was applied in the new namespace and the Secret was not. Why did the reference not follow the Deployment?

**Cause.** The billing consumer in `batch` was moved to a new namespace. The Deployment was applied there. The Secret was not. References do not cross namespaces, so the new pods cannot start.

**Change.** Copy or recreate the Secret in the namespace that holds the pod, with the same name and keys. Do not point at the old namespace.

**Guard.** A namespace move has a checklist of Secrets and ConfigMaps.

**Do not.** Edit the Deployment to name the other namespace in the Secret reference. The API does not work that way.

## 1030

**Question.** The billing consumer in namespace identity: the workload cannot read its Secret after a namespace move. The manifest was applied in the new namespace and the Secret was not. Why did the reference not follow the Deployment?

**Cause.** The billing consumer in `identity` was moved to a new namespace. The Deployment was applied there. The Secret was not. References do not cross namespaces, so the new pods cannot start.

**Change.** Copy or recreate the Secret in the namespace that holds the pod, with the same name and keys. Do not point at the old namespace.

**Guard.** A namespace move has a checklist of Secrets and ConfigMaps.

**Do not.** Edit the Deployment to name the other namespace in the Secret reference. The API does not work that way.

## 1031

**Question.** The notification sender in namespace prod: the workload cannot read its Secret after a namespace move. The manifest was applied in the new namespace and the Secret was not. Why did the reference not follow the Deployment?

**Cause.** The notification sender in `prod` was moved to a new namespace. The Deployment was applied there. The Secret was not. References do not cross namespaces, so the new pods cannot start.

**Change.** Copy or recreate the Secret in the namespace that holds the pod, with the same name and keys. Do not point at the old namespace.

**Guard.** A namespace move has a checklist of Secrets and ConfigMaps.

**Do not.** Edit the Deployment to name the other namespace in the Secret reference. The API does not work that way.

## 1032

**Question.** The notification sender in namespace payments: the workload cannot read its Secret after a namespace move. The manifest was applied in the new namespace and the Secret was not. Why did the reference not follow the Deployment?

**Cause.** The notification sender in `payments` was moved to a new namespace. The Deployment was applied there. The Secret was not. References do not cross namespaces, so the new pods cannot start.

**Change.** Copy or recreate the Secret in the namespace that holds the pod, with the same name and keys. Do not point at the old namespace.

**Guard.** A namespace move has a checklist of Secrets and ConfigMaps.

**Do not.** Edit the Deployment to name the other namespace in the Secret reference. The API does not work that way.

## 1033

**Question.** The notification sender in namespace edge: the workload cannot read its Secret after a namespace move. The manifest was applied in the new namespace and the Secret was not. Why did the reference not follow the Deployment?

**Cause.** The notification sender in `edge` was moved to a new namespace. The Deployment was applied there. The Secret was not. References do not cross namespaces, so the new pods cannot start.

**Change.** Copy or recreate the Secret in the namespace that holds the pod, with the same name and keys. Do not point at the old namespace.

**Guard.** A namespace move has a checklist of Secrets and ConfigMaps.

**Do not.** Edit the Deployment to name the other namespace in the Secret reference. The API does not work that way.

## 1034

**Question.** The notification sender in namespace batch: the workload cannot read its Secret after a namespace move. The manifest was applied in the new namespace and the Secret was not. Why did the reference not follow the Deployment?

**Cause.** The notification sender in `batch` was moved to a new namespace. The Deployment was applied there. The Secret was not. References do not cross namespaces, so the new pods cannot start.

**Change.** Copy or recreate the Secret in the namespace that holds the pod, with the same name and keys. Do not point at the old namespace.

**Guard.** A namespace move has a checklist of Secrets and ConfigMaps.

**Do not.** Edit the Deployment to name the other namespace in the Secret reference. The API does not work that way.

## 1035

**Question.** The notification sender in namespace identity: the workload cannot read its Secret after a namespace move. The manifest was applied in the new namespace and the Secret was not. Why did the reference not follow the Deployment?

**Cause.** The notification sender in `identity` was moved to a new namespace. The Deployment was applied there. The Secret was not. References do not cross namespaces, so the new pods cannot start.

**Change.** Copy or recreate the Secret in the namespace that holds the pod, with the same name and keys. Do not point at the old namespace.

**Guard.** A namespace move has a checklist of Secrets and ConfigMaps.

**Do not.** Edit the Deployment to name the other namespace in the Secret reference. The API does not work that way.

## 1036

**Question.** The graphql gateway in namespace prod: the workload cannot read its Secret after a namespace move. The manifest was applied in the new namespace and the Secret was not. Why did the reference not follow the Deployment?

**Cause.** The graphql gateway in `prod` was moved to a new namespace. The Deployment was applied there. The Secret was not. References do not cross namespaces, so the new pods cannot start.

**Change.** Copy or recreate the Secret in the namespace that holds the pod, with the same name and keys. Do not point at the old namespace.

**Guard.** A namespace move has a checklist of Secrets and ConfigMaps.

**Do not.** Edit the Deployment to name the other namespace in the Secret reference. The API does not work that way.

## 1037

**Question.** The graphql gateway in namespace payments: the workload cannot read its Secret after a namespace move. The manifest was applied in the new namespace and the Secret was not. Why did the reference not follow the Deployment?

**Cause.** The graphql gateway in `payments` was moved to a new namespace. The Deployment was applied there. The Secret was not. References do not cross namespaces, so the new pods cannot start.

**Change.** Copy or recreate the Secret in the namespace that holds the pod, with the same name and keys. Do not point at the old namespace.

**Guard.** A namespace move has a checklist of Secrets and ConfigMaps.

**Do not.** Edit the Deployment to name the other namespace in the Secret reference. The API does not work that way.

## 1038

**Question.** The graphql gateway in namespace edge: the workload cannot read its Secret after a namespace move. The manifest was applied in the new namespace and the Secret was not. Why did the reference not follow the Deployment?

**Cause.** The graphql gateway in `edge` was moved to a new namespace. The Deployment was applied there. The Secret was not. References do not cross namespaces, so the new pods cannot start.

**Change.** Copy or recreate the Secret in the namespace that holds the pod, with the same name and keys. Do not point at the old namespace.

**Guard.** A namespace move has a checklist of Secrets and ConfigMaps.

**Do not.** Edit the Deployment to name the other namespace in the Secret reference. The API does not work that way.

## 1039

**Question.** The graphql gateway in namespace batch: the workload cannot read its Secret after a namespace move. The manifest was applied in the new namespace and the Secret was not. Why did the reference not follow the Deployment?

**Cause.** The graphql gateway in `batch` was moved to a new namespace. The Deployment was applied there. The Secret was not. References do not cross namespaces, so the new pods cannot start.

**Change.** Copy or recreate the Secret in the namespace that holds the pod, with the same name and keys. Do not point at the old namespace.

**Guard.** A namespace move has a checklist of Secrets and ConfigMaps.

**Do not.** Edit the Deployment to name the other namespace in the Secret reference. The API does not work that way.

## 1040

**Question.** The graphql gateway in namespace identity: the workload cannot read its Secret after a namespace move. The manifest was applied in the new namespace and the Secret was not. Why did the reference not follow the Deployment?

**Cause.** The graphql gateway in `identity` was moved to a new namespace. The Deployment was applied there. The Secret was not. References do not cross namespaces, so the new pods cannot start.

**Change.** Copy or recreate the Secret in the namespace that holds the pod, with the same name and keys. Do not point at the old namespace.

**Guard.** A namespace move has a checklist of Secrets and ConfigMaps.

**Do not.** Edit the Deployment to name the other namespace in the Secret reference. The API does not work that way.

## 1041

**Question.** The feature-flag service in namespace prod: the workload cannot read its Secret after a namespace move. The manifest was applied in the new namespace and the Secret was not. Why did the reference not follow the Deployment?

**Cause.** The feature-flag service in `prod` was moved to a new namespace. The Deployment was applied there. The Secret was not. References do not cross namespaces, so the new pods cannot start.

**Change.** Copy or recreate the Secret in the namespace that holds the pod, with the same name and keys. Do not point at the old namespace.

**Guard.** A namespace move has a checklist of Secrets and ConfigMaps.

**Do not.** Edit the Deployment to name the other namespace in the Secret reference. The API does not work that way.

## 1042

**Question.** The feature-flag service in namespace payments: the workload cannot read its Secret after a namespace move. The manifest was applied in the new namespace and the Secret was not. Why did the reference not follow the Deployment?

**Cause.** The feature-flag service in `payments` was moved to a new namespace. The Deployment was applied there. The Secret was not. References do not cross namespaces, so the new pods cannot start.

**Change.** Copy or recreate the Secret in the namespace that holds the pod, with the same name and keys. Do not point at the old namespace.

**Guard.** A namespace move has a checklist of Secrets and ConfigMaps.

**Do not.** Edit the Deployment to name the other namespace in the Secret reference. The API does not work that way.

## 1043

**Question.** The feature-flag service in namespace edge: the workload cannot read its Secret after a namespace move. The manifest was applied in the new namespace and the Secret was not. Why did the reference not follow the Deployment?

**Cause.** The feature-flag service in `edge` was moved to a new namespace. The Deployment was applied there. The Secret was not. References do not cross namespaces, so the new pods cannot start.

**Change.** Copy or recreate the Secret in the namespace that holds the pod, with the same name and keys. Do not point at the old namespace.

**Guard.** A namespace move has a checklist of Secrets and ConfigMaps.

**Do not.** Edit the Deployment to name the other namespace in the Secret reference. The API does not work that way.

## 1044

**Question.** The feature-flag service in namespace batch: the workload cannot read its Secret after a namespace move. The manifest was applied in the new namespace and the Secret was not. Why did the reference not follow the Deployment?

**Cause.** The feature-flag service in `batch` was moved to a new namespace. The Deployment was applied there. The Secret was not. References do not cross namespaces, so the new pods cannot start.

**Change.** Copy or recreate the Secret in the namespace that holds the pod, with the same name and keys. Do not point at the old namespace.

**Guard.** A namespace move has a checklist of Secrets and ConfigMaps.

**Do not.** Edit the Deployment to name the other namespace in the Secret reference. The API does not work that way.

## 1045

**Question.** The feature-flag service in namespace identity: the workload cannot read its Secret after a namespace move. The manifest was applied in the new namespace and the Secret was not. Why did the reference not follow the Deployment?

**Cause.** The feature-flag service in `identity` was moved to a new namespace. The Deployment was applied there. The Secret was not. References do not cross namespaces, so the new pods cannot start.

**Change.** Copy or recreate the Secret in the namespace that holds the pod, with the same name and keys. Do not point at the old namespace.

**Guard.** A namespace move has a checklist of Secrets and ConfigMaps.

**Do not.** Edit the Deployment to name the other namespace in the Secret reference. The API does not work that way.

## 1046

**Question.** The audit logger in namespace prod: the workload cannot read its Secret after a namespace move. The manifest was applied in the new namespace and the Secret was not. Why did the reference not follow the Deployment?

**Cause.** The audit logger in `prod` was moved to a new namespace. The Deployment was applied there. The Secret was not. References do not cross namespaces, so the new pods cannot start.

**Change.** Copy or recreate the Secret in the namespace that holds the pod, with the same name and keys. Do not point at the old namespace.

**Guard.** A namespace move has a checklist of Secrets and ConfigMaps.

**Do not.** Edit the Deployment to name the other namespace in the Secret reference. The API does not work that way.

## 1047

**Question.** The audit logger in namespace payments: the workload cannot read its Secret after a namespace move. The manifest was applied in the new namespace and the Secret was not. Why did the reference not follow the Deployment?

**Cause.** The audit logger in `payments` was moved to a new namespace. The Deployment was applied there. The Secret was not. References do not cross namespaces, so the new pods cannot start.

**Change.** Copy or recreate the Secret in the namespace that holds the pod, with the same name and keys. Do not point at the old namespace.

**Guard.** A namespace move has a checklist of Secrets and ConfigMaps.

**Do not.** Edit the Deployment to name the other namespace in the Secret reference. The API does not work that way.

## 1048

**Question.** The audit logger in namespace edge: the workload cannot read its Secret after a namespace move. The manifest was applied in the new namespace and the Secret was not. Why did the reference not follow the Deployment?

**Cause.** The audit logger in `edge` was moved to a new namespace. The Deployment was applied there. The Secret was not. References do not cross namespaces, so the new pods cannot start.

**Change.** Copy or recreate the Secret in the namespace that holds the pod, with the same name and keys. Do not point at the old namespace.

**Guard.** A namespace move has a checklist of Secrets and ConfigMaps.

**Do not.** Edit the Deployment to name the other namespace in the Secret reference. The API does not work that way.

## 1049

**Question.** The audit logger in namespace batch: the workload cannot read its Secret after a namespace move. The manifest was applied in the new namespace and the Secret was not. Why did the reference not follow the Deployment?

**Cause.** The audit logger in `batch` was moved to a new namespace. The Deployment was applied there. The Secret was not. References do not cross namespaces, so the new pods cannot start.

**Change.** Copy or recreate the Secret in the namespace that holds the pod, with the same name and keys. Do not point at the old namespace.

**Guard.** A namespace move has a checklist of Secrets and ConfigMaps.

**Do not.** Edit the Deployment to name the other namespace in the Secret reference. The API does not work that way.

## 1050

**Question.** The audit logger in namespace identity: the workload cannot read its Secret after a namespace move. The manifest was applied in the new namespace and the Secret was not. Why did the reference not follow the Deployment?

**Cause.** The audit logger in `identity` was moved to a new namespace. The Deployment was applied there. The Secret was not. References do not cross namespaces, so the new pods cannot start.

**Change.** Copy or recreate the Secret in the namespace that holds the pod, with the same name and keys. Do not point at the old namespace.

**Guard.** A namespace move has a checklist of Secrets and ConfigMaps.

**Do not.** Edit the Deployment to name the other namespace in the Secret reference. The API does not work that way.

## 1051

**Question.** The pdf renderer in namespace prod: the workload cannot read its Secret after a namespace move. The manifest was applied in the new namespace and the Secret was not. Why did the reference not follow the Deployment?

**Cause.** The pdf renderer in `prod` was moved to a new namespace. The Deployment was applied there. The Secret was not. References do not cross namespaces, so the new pods cannot start.

**Change.** Copy or recreate the Secret in the namespace that holds the pod, with the same name and keys. Do not point at the old namespace.

**Guard.** A namespace move has a checklist of Secrets and ConfigMaps.

**Do not.** Edit the Deployment to name the other namespace in the Secret reference. The API does not work that way.

## 1052

**Question.** The pdf renderer in namespace payments: the workload cannot read its Secret after a namespace move. The manifest was applied in the new namespace and the Secret was not. Why did the reference not follow the Deployment?

**Cause.** The pdf renderer in `payments` was moved to a new namespace. The Deployment was applied there. The Secret was not. References do not cross namespaces, so the new pods cannot start.

**Change.** Copy or recreate the Secret in the namespace that holds the pod, with the same name and keys. Do not point at the old namespace.

**Guard.** A namespace move has a checklist of Secrets and ConfigMaps.

**Do not.** Edit the Deployment to name the other namespace in the Secret reference. The API does not work that way.

## 1053

**Question.** The pdf renderer in namespace edge: the workload cannot read its Secret after a namespace move. The manifest was applied in the new namespace and the Secret was not. Why did the reference not follow the Deployment?

**Cause.** The pdf renderer in `edge` was moved to a new namespace. The Deployment was applied there. The Secret was not. References do not cross namespaces, so the new pods cannot start.

**Change.** Copy or recreate the Secret in the namespace that holds the pod, with the same name and keys. Do not point at the old namespace.

**Guard.** A namespace move has a checklist of Secrets and ConfigMaps.

**Do not.** Edit the Deployment to name the other namespace in the Secret reference. The API does not work that way.

## 1054

**Question.** The pdf renderer in namespace batch: the workload cannot read its Secret after a namespace move. The manifest was applied in the new namespace and the Secret was not. Why did the reference not follow the Deployment?

**Cause.** The pdf renderer in `batch` was moved to a new namespace. The Deployment was applied there. The Secret was not. References do not cross namespaces, so the new pods cannot start.

**Change.** Copy or recreate the Secret in the namespace that holds the pod, with the same name and keys. Do not point at the old namespace.

**Guard.** A namespace move has a checklist of Secrets and ConfigMaps.

**Do not.** Edit the Deployment to name the other namespace in the Secret reference. The API does not work that way.

## 1055

**Question.** The pdf renderer in namespace identity: the workload cannot read its Secret after a namespace move. The manifest was applied in the new namespace and the Secret was not. Why did the reference not follow the Deployment?

**Cause.** The pdf renderer in `identity` was moved to a new namespace. The Deployment was applied there. The Secret was not. References do not cross namespaces, so the new pods cannot start.

**Change.** Copy or recreate the Secret in the namespace that holds the pod, with the same name and keys. Do not point at the old namespace.

**Guard.** A namespace move has a checklist of Secrets and ConfigMaps.

**Do not.** Edit the Deployment to name the other namespace in the Secret reference. The API does not work that way.

## 1056

**Question.** The catalog API in namespace prod: the workload cannot read its Secret after a namespace move. The manifest was applied in the new namespace and the Secret was not. Why did the reference not follow the Deployment?

**Cause.** The catalog API in `prod` was moved to a new namespace. The Deployment was applied there. The Secret was not. References do not cross namespaces, so the new pods cannot start.

**Change.** Copy or recreate the Secret in the namespace that holds the pod, with the same name and keys. Do not point at the old namespace.

**Guard.** A namespace move has a checklist of Secrets and ConfigMaps.

**Do not.** Edit the Deployment to name the other namespace in the Secret reference. The API does not work that way.

## 1057

**Question.** The catalog API in namespace payments: the workload cannot read its Secret after a namespace move. The manifest was applied in the new namespace and the Secret was not. Why did the reference not follow the Deployment?

**Cause.** The catalog API in `payments` was moved to a new namespace. The Deployment was applied there. The Secret was not. References do not cross namespaces, so the new pods cannot start.

**Change.** Copy or recreate the Secret in the namespace that holds the pod, with the same name and keys. Do not point at the old namespace.

**Guard.** A namespace move has a checklist of Secrets and ConfigMaps.

**Do not.** Edit the Deployment to name the other namespace in the Secret reference. The API does not work that way.

## 1058

**Question.** The catalog API in namespace edge: the workload cannot read its Secret after a namespace move. The manifest was applied in the new namespace and the Secret was not. Why did the reference not follow the Deployment?

**Cause.** The catalog API in `edge` was moved to a new namespace. The Deployment was applied there. The Secret was not. References do not cross namespaces, so the new pods cannot start.

**Change.** Copy or recreate the Secret in the namespace that holds the pod, with the same name and keys. Do not point at the old namespace.

**Guard.** A namespace move has a checklist of Secrets and ConfigMaps.

**Do not.** Edit the Deployment to name the other namespace in the Secret reference. The API does not work that way.

## 1059

**Question.** The catalog API in namespace batch: the workload cannot read its Secret after a namespace move. The manifest was applied in the new namespace and the Secret was not. Why did the reference not follow the Deployment?

**Cause.** The catalog API in `batch` was moved to a new namespace. The Deployment was applied there. The Secret was not. References do not cross namespaces, so the new pods cannot start.

**Change.** Copy or recreate the Secret in the namespace that holds the pod, with the same name and keys. Do not point at the old namespace.

**Guard.** A namespace move has a checklist of Secrets and ConfigMaps.

**Do not.** Edit the Deployment to name the other namespace in the Secret reference. The API does not work that way.

## 1060

**Question.** The catalog API in namespace identity: the workload cannot read its Secret after a namespace move. The manifest was applied in the new namespace and the Secret was not. Why did the reference not follow the Deployment?

**Cause.** The catalog API in `identity` was moved to a new namespace. The Deployment was applied there. The Secret was not. References do not cross namespaces, so the new pods cannot start.

**Change.** Copy or recreate the Secret in the namespace that holds the pod, with the same name and keys. Do not point at the old namespace.

**Guard.** A namespace move has a checklist of Secrets and ConfigMaps.

**Do not.** Edit the Deployment to name the other namespace in the Secret reference. The API does not work that way.

## 1061

**Question.** The checkout API in namespace prod: pods are admitted in dev and rejected in prod. prod is Pod Security restricted and the image runs as root. What field has to change in the pod template, and why is loosening prod the wrong fix?

**Cause.** The checkout API in `prod` is admitted in dev and rejected in prod because prod enforces restricted Pod Security and the image runs as root.

**Change.** Change the pod to run as non-root, drop capabilities, and set seccomp. Do not loosen prod. Dev is not the standard.

**Guard.** The prod policy is what CI applies to this manifest.

**Do not.** Label prod privileged so it matches dev.

## 1062

**Question.** The checkout API in namespace payments: pods are admitted in dev and rejected in prod. prod is Pod Security restricted and the image runs as root. What field has to change in the pod template, and why is loosening prod the wrong fix?

**Cause.** The checkout API in `payments` is admitted in dev and rejected in prod because prod enforces restricted Pod Security and the image runs as root.

**Change.** Change the pod to run as non-root, drop capabilities, and set seccomp. Do not loosen prod. Dev is not the standard.

**Guard.** The prod policy is what CI applies to this manifest.

**Do not.** Label prod privileged so it matches dev.

## 1063

**Question.** The checkout API in namespace edge: pods are admitted in dev and rejected in prod. prod is Pod Security restricted and the image runs as root. What field has to change in the pod template, and why is loosening prod the wrong fix?

**Cause.** The checkout API in `edge` is admitted in dev and rejected in prod because prod enforces restricted Pod Security and the image runs as root.

**Change.** Change the pod to run as non-root, drop capabilities, and set seccomp. Do not loosen prod. Dev is not the standard.

**Guard.** The prod policy is what CI applies to this manifest.

**Do not.** Label prod privileged so it matches dev.

## 1064

**Question.** The checkout API in namespace batch: pods are admitted in dev and rejected in prod. prod is Pod Security restricted and the image runs as root. What field has to change in the pod template, and why is loosening prod the wrong fix?

**Cause.** The checkout API in `batch` is admitted in dev and rejected in prod because prod enforces restricted Pod Security and the image runs as root.

**Change.** Change the pod to run as non-root, drop capabilities, and set seccomp. Do not loosen prod. Dev is not the standard.

**Guard.** The prod policy is what CI applies to this manifest.

**Do not.** Label prod privileged so it matches dev.

## 1065

**Question.** The checkout API in namespace identity: pods are admitted in dev and rejected in prod. prod is Pod Security restricted and the image runs as root. What field has to change in the pod template, and why is loosening prod the wrong fix?

**Cause.** The checkout API in `identity` is admitted in dev and rejected in prod because prod enforces restricted Pod Security and the image runs as root.

**Change.** Change the pod to run as non-root, drop capabilities, and set seccomp. Do not loosen prod. Dev is not the standard.

**Guard.** The prod policy is what CI applies to this manifest.

**Do not.** Label prod privileged so it matches dev.

## 1066

**Question.** The invoice worker in namespace prod: pods are admitted in dev and rejected in prod. prod is Pod Security restricted and the image runs as root. What field has to change in the pod template, and why is loosening prod the wrong fix?

**Cause.** The invoice worker in `prod` is admitted in dev and rejected in prod because prod enforces restricted Pod Security and the image runs as root.

**Change.** Change the pod to run as non-root, drop capabilities, and set seccomp. Do not loosen prod. Dev is not the standard.

**Guard.** The prod policy is what CI applies to this manifest.

**Do not.** Label prod privileged so it matches dev.

## 1067

**Question.** The invoice worker in namespace payments: pods are admitted in dev and rejected in prod. prod is Pod Security restricted and the image runs as root. What field has to change in the pod template, and why is loosening prod the wrong fix?

**Cause.** The invoice worker in `payments` is admitted in dev and rejected in prod because prod enforces restricted Pod Security and the image runs as root.

**Change.** Change the pod to run as non-root, drop capabilities, and set seccomp. Do not loosen prod. Dev is not the standard.

**Guard.** The prod policy is what CI applies to this manifest.

**Do not.** Label prod privileged so it matches dev.

## 1068

**Question.** The invoice worker in namespace edge: pods are admitted in dev and rejected in prod. prod is Pod Security restricted and the image runs as root. What field has to change in the pod template, and why is loosening prod the wrong fix?

**Cause.** The invoice worker in `edge` is admitted in dev and rejected in prod because prod enforces restricted Pod Security and the image runs as root.

**Change.** Change the pod to run as non-root, drop capabilities, and set seccomp. Do not loosen prod. Dev is not the standard.

**Guard.** The prod policy is what CI applies to this manifest.

**Do not.** Label prod privileged so it matches dev.

## 1069

**Question.** The invoice worker in namespace batch: pods are admitted in dev and rejected in prod. prod is Pod Security restricted and the image runs as root. What field has to change in the pod template, and why is loosening prod the wrong fix?

**Cause.** The invoice worker in `batch` is admitted in dev and rejected in prod because prod enforces restricted Pod Security and the image runs as root.

**Change.** Change the pod to run as non-root, drop capabilities, and set seccomp. Do not loosen prod. Dev is not the standard.

**Guard.** The prod policy is what CI applies to this manifest.

**Do not.** Label prod privileged so it matches dev.

## 1070

**Question.** The invoice worker in namespace identity: pods are admitted in dev and rejected in prod. prod is Pod Security restricted and the image runs as root. What field has to change in the pod template, and why is loosening prod the wrong fix?

**Cause.** The invoice worker in `identity` is admitted in dev and rejected in prod because prod enforces restricted Pod Security and the image runs as root.

**Change.** Change the pod to run as non-root, drop capabilities, and set seccomp. Do not loosen prod. Dev is not the standard.

**Guard.** The prod policy is what CI applies to this manifest.

**Do not.** Label prod privileged so it matches dev.

## 1071

**Question.** The session service in namespace prod: pods are admitted in dev and rejected in prod. prod is Pod Security restricted and the image runs as root. What field has to change in the pod template, and why is loosening prod the wrong fix?

**Cause.** The session service in `prod` is admitted in dev and rejected in prod because prod enforces restricted Pod Security and the image runs as root.

**Change.** Change the pod to run as non-root, drop capabilities, and set seccomp. Do not loosen prod. Dev is not the standard.

**Guard.** The prod policy is what CI applies to this manifest.

**Do not.** Label prod privileged so it matches dev.

## 1072

**Question.** The session service in namespace payments: pods are admitted in dev and rejected in prod. prod is Pod Security restricted and the image runs as root. What field has to change in the pod template, and why is loosening prod the wrong fix?

**Cause.** The session service in `payments` is admitted in dev and rejected in prod because prod enforces restricted Pod Security and the image runs as root.

**Change.** Change the pod to run as non-root, drop capabilities, and set seccomp. Do not loosen prod. Dev is not the standard.

**Guard.** The prod policy is what CI applies to this manifest.

**Do not.** Label prod privileged so it matches dev.

## 1073

**Question.** The session service in namespace edge: pods are admitted in dev and rejected in prod. prod is Pod Security restricted and the image runs as root. What field has to change in the pod template, and why is loosening prod the wrong fix?

**Cause.** The session service in `edge` is admitted in dev and rejected in prod because prod enforces restricted Pod Security and the image runs as root.

**Change.** Change the pod to run as non-root, drop capabilities, and set seccomp. Do not loosen prod. Dev is not the standard.

**Guard.** The prod policy is what CI applies to this manifest.

**Do not.** Label prod privileged so it matches dev.

## 1074

**Question.** The session service in namespace batch: pods are admitted in dev and rejected in prod. prod is Pod Security restricted and the image runs as root. What field has to change in the pod template, and why is loosening prod the wrong fix?

**Cause.** The session service in `batch` is admitted in dev and rejected in prod because prod enforces restricted Pod Security and the image runs as root.

**Change.** Change the pod to run as non-root, drop capabilities, and set seccomp. Do not loosen prod. Dev is not the standard.

**Guard.** The prod policy is what CI applies to this manifest.

**Do not.** Label prod privileged so it matches dev.

## 1075

**Question.** The session service in namespace identity: pods are admitted in dev and rejected in prod. prod is Pod Security restricted and the image runs as root. What field has to change in the pod template, and why is loosening prod the wrong fix?

**Cause.** The session service in `identity` is admitted in dev and rejected in prod because prod enforces restricted Pod Security and the image runs as root.

**Change.** Change the pod to run as non-root, drop capabilities, and set seccomp. Do not loosen prod. Dev is not the standard.

**Guard.** The prod policy is what CI applies to this manifest.

**Do not.** Label prod privileged so it matches dev.

## 1076

**Question.** The search indexer in namespace prod: pods are admitted in dev and rejected in prod. prod is Pod Security restricted and the image runs as root. What field has to change in the pod template, and why is loosening prod the wrong fix?

**Cause.** The search indexer in `prod` is admitted in dev and rejected in prod because prod enforces restricted Pod Security and the image runs as root.

**Change.** Change the pod to run as non-root, drop capabilities, and set seccomp. Do not loosen prod. Dev is not the standard.

**Guard.** The prod policy is what CI applies to this manifest.

**Do not.** Label prod privileged so it matches dev.

## 1077

**Question.** The search indexer in namespace payments: pods are admitted in dev and rejected in prod. prod is Pod Security restricted and the image runs as root. What field has to change in the pod template, and why is loosening prod the wrong fix?

**Cause.** The search indexer in `payments` is admitted in dev and rejected in prod because prod enforces restricted Pod Security and the image runs as root.

**Change.** Change the pod to run as non-root, drop capabilities, and set seccomp. Do not loosen prod. Dev is not the standard.

**Guard.** The prod policy is what CI applies to this manifest.

**Do not.** Label prod privileged so it matches dev.

## 1078

**Question.** The search indexer in namespace edge: pods are admitted in dev and rejected in prod. prod is Pod Security restricted and the image runs as root. What field has to change in the pod template, and why is loosening prod the wrong fix?

**Cause.** The search indexer in `edge` is admitted in dev and rejected in prod because prod enforces restricted Pod Security and the image runs as root.

**Change.** Change the pod to run as non-root, drop capabilities, and set seccomp. Do not loosen prod. Dev is not the standard.

**Guard.** The prod policy is what CI applies to this manifest.

**Do not.** Label prod privileged so it matches dev.

## 1079

**Question.** The search indexer in namespace batch: pods are admitted in dev and rejected in prod. prod is Pod Security restricted and the image runs as root. What field has to change in the pod template, and why is loosening prod the wrong fix?

**Cause.** The search indexer in `batch` is admitted in dev and rejected in prod because prod enforces restricted Pod Security and the image runs as root.

**Change.** Change the pod to run as non-root, drop capabilities, and set seccomp. Do not loosen prod. Dev is not the standard.

**Guard.** The prod policy is what CI applies to this manifest.

**Do not.** Label prod privileged so it matches dev.

## 1080

**Question.** The search indexer in namespace identity: pods are admitted in dev and rejected in prod. prod is Pod Security restricted and the image runs as root. What field has to change in the pod template, and why is loosening prod the wrong fix?

**Cause.** The search indexer in `identity` is admitted in dev and rejected in prod because prod enforces restricted Pod Security and the image runs as root.

**Change.** Change the pod to run as non-root, drop capabilities, and set seccomp. Do not loosen prod. Dev is not the standard.

**Guard.** The prod policy is what CI applies to this manifest.

**Do not.** Label prod privileged so it matches dev.

## 1081

**Question.** The webhook receiver in namespace prod: pods are admitted in dev and rejected in prod. prod is Pod Security restricted and the image runs as root. What field has to change in the pod template, and why is loosening prod the wrong fix?

**Cause.** The webhook receiver in `prod` is admitted in dev and rejected in prod because prod enforces restricted Pod Security and the image runs as root.

**Change.** Change the pod to run as non-root, drop capabilities, and set seccomp. Do not loosen prod. Dev is not the standard.

**Guard.** The prod policy is what CI applies to this manifest.

**Do not.** Label prod privileged so it matches dev.

## 1082

**Question.** The webhook receiver in namespace payments: pods are admitted in dev and rejected in prod. prod is Pod Security restricted and the image runs as root. What field has to change in the pod template, and why is loosening prod the wrong fix?

**Cause.** The webhook receiver in `payments` is admitted in dev and rejected in prod because prod enforces restricted Pod Security and the image runs as root.

**Change.** Change the pod to run as non-root, drop capabilities, and set seccomp. Do not loosen prod. Dev is not the standard.

**Guard.** The prod policy is what CI applies to this manifest.

**Do not.** Label prod privileged so it matches dev.

## 1083

**Question.** The webhook receiver in namespace edge: pods are admitted in dev and rejected in prod. prod is Pod Security restricted and the image runs as root. What field has to change in the pod template, and why is loosening prod the wrong fix?

**Cause.** The webhook receiver in `edge` is admitted in dev and rejected in prod because prod enforces restricted Pod Security and the image runs as root.

**Change.** Change the pod to run as non-root, drop capabilities, and set seccomp. Do not loosen prod. Dev is not the standard.

**Guard.** The prod policy is what CI applies to this manifest.

**Do not.** Label prod privileged so it matches dev.

## 1084

**Question.** The webhook receiver in namespace batch: pods are admitted in dev and rejected in prod. prod is Pod Security restricted and the image runs as root. What field has to change in the pod template, and why is loosening prod the wrong fix?

**Cause.** The webhook receiver in `batch` is admitted in dev and rejected in prod because prod enforces restricted Pod Security and the image runs as root.

**Change.** Change the pod to run as non-root, drop capabilities, and set seccomp. Do not loosen prod. Dev is not the standard.

**Guard.** The prod policy is what CI applies to this manifest.

**Do not.** Label prod privileged so it matches dev.

## 1085

**Question.** The webhook receiver in namespace identity: pods are admitted in dev and rejected in prod. prod is Pod Security restricted and the image runs as root. What field has to change in the pod template, and why is loosening prod the wrong fix?

**Cause.** The webhook receiver in `identity` is admitted in dev and rejected in prod because prod enforces restricted Pod Security and the image runs as root.

**Change.** Change the pod to run as non-root, drop capabilities, and set seccomp. Do not loosen prod. Dev is not the standard.

**Guard.** The prod policy is what CI applies to this manifest.

**Do not.** Label prod privileged so it matches dev.

## 1086

**Question.** The report exporter in namespace prod: pods are admitted in dev and rejected in prod. prod is Pod Security restricted and the image runs as root. What field has to change in the pod template, and why is loosening prod the wrong fix?

**Cause.** The report exporter in `prod` is admitted in dev and rejected in prod because prod enforces restricted Pod Security and the image runs as root.

**Change.** Change the pod to run as non-root, drop capabilities, and set seccomp. Do not loosen prod. Dev is not the standard.

**Guard.** The prod policy is what CI applies to this manifest.

**Do not.** Label prod privileged so it matches dev.

## 1087

**Question.** The report exporter in namespace payments: pods are admitted in dev and rejected in prod. prod is Pod Security restricted and the image runs as root. What field has to change in the pod template, and why is loosening prod the wrong fix?

**Cause.** The report exporter in `payments` is admitted in dev and rejected in prod because prod enforces restricted Pod Security and the image runs as root.

**Change.** Change the pod to run as non-root, drop capabilities, and set seccomp. Do not loosen prod. Dev is not the standard.

**Guard.** The prod policy is what CI applies to this manifest.

**Do not.** Label prod privileged so it matches dev.

## 1088

**Question.** The report exporter in namespace edge: pods are admitted in dev and rejected in prod. prod is Pod Security restricted and the image runs as root. What field has to change in the pod template, and why is loosening prod the wrong fix?

**Cause.** The report exporter in `edge` is admitted in dev and rejected in prod because prod enforces restricted Pod Security and the image runs as root.

**Change.** Change the pod to run as non-root, drop capabilities, and set seccomp. Do not loosen prod. Dev is not the standard.

**Guard.** The prod policy is what CI applies to this manifest.

**Do not.** Label prod privileged so it matches dev.

## 1089

**Question.** The report exporter in namespace batch: pods are admitted in dev and rejected in prod. prod is Pod Security restricted and the image runs as root. What field has to change in the pod template, and why is loosening prod the wrong fix?

**Cause.** The report exporter in `batch` is admitted in dev and rejected in prod because prod enforces restricted Pod Security and the image runs as root.

**Change.** Change the pod to run as non-root, drop capabilities, and set seccomp. Do not loosen prod. Dev is not the standard.

**Guard.** The prod policy is what CI applies to this manifest.

**Do not.** Label prod privileged so it matches dev.

## 1090

**Question.** The report exporter in namespace identity: pods are admitted in dev and rejected in prod. prod is Pod Security restricted and the image runs as root. What field has to change in the pod template, and why is loosening prod the wrong fix?

**Cause.** The report exporter in `identity` is admitted in dev and rejected in prod because prod enforces restricted Pod Security and the image runs as root.

**Change.** Change the pod to run as non-root, drop capabilities, and set seccomp. Do not loosen prod. Dev is not the standard.

**Guard.** The prod policy is what CI applies to this manifest.

**Do not.** Label prod privileged so it matches dev.

## 1091

**Question.** The auth gateway in namespace prod: pods are admitted in dev and rejected in prod. prod is Pod Security restricted and the image runs as root. What field has to change in the pod template, and why is loosening prod the wrong fix?

**Cause.** The auth gateway in `prod` is admitted in dev and rejected in prod because prod enforces restricted Pod Security and the image runs as root.

**Change.** Change the pod to run as non-root, drop capabilities, and set seccomp. Do not loosen prod. Dev is not the standard.

**Guard.** The prod policy is what CI applies to this manifest.

**Do not.** Label prod privileged so it matches dev.

## 1092

**Question.** The auth gateway in namespace payments: pods are admitted in dev and rejected in prod. prod is Pod Security restricted and the image runs as root. What field has to change in the pod template, and why is loosening prod the wrong fix?

**Cause.** The auth gateway in `payments` is admitted in dev and rejected in prod because prod enforces restricted Pod Security and the image runs as root.

**Change.** Change the pod to run as non-root, drop capabilities, and set seccomp. Do not loosen prod. Dev is not the standard.

**Guard.** The prod policy is what CI applies to this manifest.

**Do not.** Label prod privileged so it matches dev.

## 1093

**Question.** The auth gateway in namespace edge: pods are admitted in dev and rejected in prod. prod is Pod Security restricted and the image runs as root. What field has to change in the pod template, and why is loosening prod the wrong fix?

**Cause.** The auth gateway in `edge` is admitted in dev and rejected in prod because prod enforces restricted Pod Security and the image runs as root.

**Change.** Change the pod to run as non-root, drop capabilities, and set seccomp. Do not loosen prod. Dev is not the standard.

**Guard.** The prod policy is what CI applies to this manifest.

**Do not.** Label prod privileged so it matches dev.

## 1094

**Question.** The auth gateway in namespace batch: pods are admitted in dev and rejected in prod. prod is Pod Security restricted and the image runs as root. What field has to change in the pod template, and why is loosening prod the wrong fix?

**Cause.** The auth gateway in `batch` is admitted in dev and rejected in prod because prod enforces restricted Pod Security and the image runs as root.

**Change.** Change the pod to run as non-root, drop capabilities, and set seccomp. Do not loosen prod. Dev is not the standard.

**Guard.** The prod policy is what CI applies to this manifest.

**Do not.** Label prod privileged so it matches dev.

## 1095

**Question.** The auth gateway in namespace identity: pods are admitted in dev and rejected in prod. prod is Pod Security restricted and the image runs as root. What field has to change in the pod template, and why is loosening prod the wrong fix?

**Cause.** The auth gateway in `identity` is admitted in dev and rejected in prod because prod enforces restricted Pod Security and the image runs as root.

**Change.** Change the pod to run as non-root, drop capabilities, and set seccomp. Do not loosen prod. Dev is not the standard.

**Guard.** The prod policy is what CI applies to this manifest.

**Do not.** Label prod privileged so it matches dev.

## 1096

**Question.** The image resizer in namespace prod: pods are admitted in dev and rejected in prod. prod is Pod Security restricted and the image runs as root. What field has to change in the pod template, and why is loosening prod the wrong fix?

**Cause.** The image resizer in `prod` is admitted in dev and rejected in prod because prod enforces restricted Pod Security and the image runs as root.

**Change.** Change the pod to run as non-root, drop capabilities, and set seccomp. Do not loosen prod. Dev is not the standard.

**Guard.** The prod policy is what CI applies to this manifest.

**Do not.** Label prod privileged so it matches dev.

## 1097

**Question.** The image resizer in namespace payments: pods are admitted in dev and rejected in prod. prod is Pod Security restricted and the image runs as root. What field has to change in the pod template, and why is loosening prod the wrong fix?

**Cause.** The image resizer in `payments` is admitted in dev and rejected in prod because prod enforces restricted Pod Security and the image runs as root.

**Change.** Change the pod to run as non-root, drop capabilities, and set seccomp. Do not loosen prod. Dev is not the standard.

**Guard.** The prod policy is what CI applies to this manifest.

**Do not.** Label prod privileged so it matches dev.

## 1098

**Question.** The image resizer in namespace edge: pods are admitted in dev and rejected in prod. prod is Pod Security restricted and the image runs as root. What field has to change in the pod template, and why is loosening prod the wrong fix?

**Cause.** The image resizer in `edge` is admitted in dev and rejected in prod because prod enforces restricted Pod Security and the image runs as root.

**Change.** Change the pod to run as non-root, drop capabilities, and set seccomp. Do not loosen prod. Dev is not the standard.

**Guard.** The prod policy is what CI applies to this manifest.

**Do not.** Label prod privileged so it matches dev.

## 1099

**Question.** The image resizer in namespace batch: pods are admitted in dev and rejected in prod. prod is Pod Security restricted and the image runs as root. What field has to change in the pod template, and why is loosening prod the wrong fix?

**Cause.** The image resizer in `batch` is admitted in dev and rejected in prod because prod enforces restricted Pod Security and the image runs as root.

**Change.** Change the pod to run as non-root, drop capabilities, and set seccomp. Do not loosen prod. Dev is not the standard.

**Guard.** The prod policy is what CI applies to this manifest.

**Do not.** Label prod privileged so it matches dev.

## 1100

**Question.** The image resizer in namespace identity: pods are admitted in dev and rejected in prod. prod is Pod Security restricted and the image runs as root. What field has to change in the pod template, and why is loosening prod the wrong fix?

**Cause.** The image resizer in `identity` is admitted in dev and rejected in prod because prod enforces restricted Pod Security and the image runs as root.

**Change.** Change the pod to run as non-root, drop capabilities, and set seccomp. Do not loosen prod. Dev is not the standard.

**Guard.** The prod policy is what CI applies to this manifest.

**Do not.** Label prod privileged so it matches dev.

## 1101

**Question.** The billing consumer in namespace prod: pods are admitted in dev and rejected in prod. prod is Pod Security restricted and the image runs as root. What field has to change in the pod template, and why is loosening prod the wrong fix?

**Cause.** The billing consumer in `prod` is admitted in dev and rejected in prod because prod enforces restricted Pod Security and the image runs as root.

**Change.** Change the pod to run as non-root, drop capabilities, and set seccomp. Do not loosen prod. Dev is not the standard.

**Guard.** The prod policy is what CI applies to this manifest.

**Do not.** Label prod privileged so it matches dev.

## 1102

**Question.** The billing consumer in namespace payments: pods are admitted in dev and rejected in prod. prod is Pod Security restricted and the image runs as root. What field has to change in the pod template, and why is loosening prod the wrong fix?

**Cause.** The billing consumer in `payments` is admitted in dev and rejected in prod because prod enforces restricted Pod Security and the image runs as root.

**Change.** Change the pod to run as non-root, drop capabilities, and set seccomp. Do not loosen prod. Dev is not the standard.

**Guard.** The prod policy is what CI applies to this manifest.

**Do not.** Label prod privileged so it matches dev.

## 1103

**Question.** The billing consumer in namespace edge: pods are admitted in dev and rejected in prod. prod is Pod Security restricted and the image runs as root. What field has to change in the pod template, and why is loosening prod the wrong fix?

**Cause.** The billing consumer in `edge` is admitted in dev and rejected in prod because prod enforces restricted Pod Security and the image runs as root.

**Change.** Change the pod to run as non-root, drop capabilities, and set seccomp. Do not loosen prod. Dev is not the standard.

**Guard.** The prod policy is what CI applies to this manifest.

**Do not.** Label prod privileged so it matches dev.

## 1104

**Question.** The billing consumer in namespace batch: pods are admitted in dev and rejected in prod. prod is Pod Security restricted and the image runs as root. What field has to change in the pod template, and why is loosening prod the wrong fix?

**Cause.** The billing consumer in `batch` is admitted in dev and rejected in prod because prod enforces restricted Pod Security and the image runs as root.

**Change.** Change the pod to run as non-root, drop capabilities, and set seccomp. Do not loosen prod. Dev is not the standard.

**Guard.** The prod policy is what CI applies to this manifest.

**Do not.** Label prod privileged so it matches dev.

## 1105

**Question.** The billing consumer in namespace identity: pods are admitted in dev and rejected in prod. prod is Pod Security restricted and the image runs as root. What field has to change in the pod template, and why is loosening prod the wrong fix?

**Cause.** The billing consumer in `identity` is admitted in dev and rejected in prod because prod enforces restricted Pod Security and the image runs as root.

**Change.** Change the pod to run as non-root, drop capabilities, and set seccomp. Do not loosen prod. Dev is not the standard.

**Guard.** The prod policy is what CI applies to this manifest.

**Do not.** Label prod privileged so it matches dev.

## 1106

**Question.** The notification sender in namespace prod: pods are admitted in dev and rejected in prod. prod is Pod Security restricted and the image runs as root. What field has to change in the pod template, and why is loosening prod the wrong fix?

**Cause.** The notification sender in `prod` is admitted in dev and rejected in prod because prod enforces restricted Pod Security and the image runs as root.

**Change.** Change the pod to run as non-root, drop capabilities, and set seccomp. Do not loosen prod. Dev is not the standard.

**Guard.** The prod policy is what CI applies to this manifest.

**Do not.** Label prod privileged so it matches dev.

## 1107

**Question.** The notification sender in namespace payments: pods are admitted in dev and rejected in prod. prod is Pod Security restricted and the image runs as root. What field has to change in the pod template, and why is loosening prod the wrong fix?

**Cause.** The notification sender in `payments` is admitted in dev and rejected in prod because prod enforces restricted Pod Security and the image runs as root.

**Change.** Change the pod to run as non-root, drop capabilities, and set seccomp. Do not loosen prod. Dev is not the standard.

**Guard.** The prod policy is what CI applies to this manifest.

**Do not.** Label prod privileged so it matches dev.

## 1108

**Question.** The notification sender in namespace edge: pods are admitted in dev and rejected in prod. prod is Pod Security restricted and the image runs as root. What field has to change in the pod template, and why is loosening prod the wrong fix?

**Cause.** The notification sender in `edge` is admitted in dev and rejected in prod because prod enforces restricted Pod Security and the image runs as root.

**Change.** Change the pod to run as non-root, drop capabilities, and set seccomp. Do not loosen prod. Dev is not the standard.

**Guard.** The prod policy is what CI applies to this manifest.

**Do not.** Label prod privileged so it matches dev.

## 1109

**Question.** The notification sender in namespace batch: pods are admitted in dev and rejected in prod. prod is Pod Security restricted and the image runs as root. What field has to change in the pod template, and why is loosening prod the wrong fix?

**Cause.** The notification sender in `batch` is admitted in dev and rejected in prod because prod enforces restricted Pod Security and the image runs as root.

**Change.** Change the pod to run as non-root, drop capabilities, and set seccomp. Do not loosen prod. Dev is not the standard.

**Guard.** The prod policy is what CI applies to this manifest.

**Do not.** Label prod privileged so it matches dev.

## 1110

**Question.** The notification sender in namespace identity: pods are admitted in dev and rejected in prod. prod is Pod Security restricted and the image runs as root. What field has to change in the pod template, and why is loosening prod the wrong fix?

**Cause.** The notification sender in `identity` is admitted in dev and rejected in prod because prod enforces restricted Pod Security and the image runs as root.

**Change.** Change the pod to run as non-root, drop capabilities, and set seccomp. Do not loosen prod. Dev is not the standard.

**Guard.** The prod policy is what CI applies to this manifest.

**Do not.** Label prod privileged so it matches dev.

## 1111

**Question.** The graphql gateway in namespace prod: pods are admitted in dev and rejected in prod. prod is Pod Security restricted and the image runs as root. What field has to change in the pod template, and why is loosening prod the wrong fix?

**Cause.** The graphql gateway in `prod` is admitted in dev and rejected in prod because prod enforces restricted Pod Security and the image runs as root.

**Change.** Change the pod to run as non-root, drop capabilities, and set seccomp. Do not loosen prod. Dev is not the standard.

**Guard.** The prod policy is what CI applies to this manifest.

**Do not.** Label prod privileged so it matches dev.

## 1112

**Question.** The graphql gateway in namespace payments: pods are admitted in dev and rejected in prod. prod is Pod Security restricted and the image runs as root. What field has to change in the pod template, and why is loosening prod the wrong fix?

**Cause.** The graphql gateway in `payments` is admitted in dev and rejected in prod because prod enforces restricted Pod Security and the image runs as root.

**Change.** Change the pod to run as non-root, drop capabilities, and set seccomp. Do not loosen prod. Dev is not the standard.

**Guard.** The prod policy is what CI applies to this manifest.

**Do not.** Label prod privileged so it matches dev.

## 1113

**Question.** The graphql gateway in namespace edge: pods are admitted in dev and rejected in prod. prod is Pod Security restricted and the image runs as root. What field has to change in the pod template, and why is loosening prod the wrong fix?

**Cause.** The graphql gateway in `edge` is admitted in dev and rejected in prod because prod enforces restricted Pod Security and the image runs as root.

**Change.** Change the pod to run as non-root, drop capabilities, and set seccomp. Do not loosen prod. Dev is not the standard.

**Guard.** The prod policy is what CI applies to this manifest.

**Do not.** Label prod privileged so it matches dev.

## 1114

**Question.** The graphql gateway in namespace batch: pods are admitted in dev and rejected in prod. prod is Pod Security restricted and the image runs as root. What field has to change in the pod template, and why is loosening prod the wrong fix?

**Cause.** The graphql gateway in `batch` is admitted in dev and rejected in prod because prod enforces restricted Pod Security and the image runs as root.

**Change.** Change the pod to run as non-root, drop capabilities, and set seccomp. Do not loosen prod. Dev is not the standard.

**Guard.** The prod policy is what CI applies to this manifest.

**Do not.** Label prod privileged so it matches dev.

## 1115

**Question.** The graphql gateway in namespace identity: pods are admitted in dev and rejected in prod. prod is Pod Security restricted and the image runs as root. What field has to change in the pod template, and why is loosening prod the wrong fix?

**Cause.** The graphql gateway in `identity` is admitted in dev and rejected in prod because prod enforces restricted Pod Security and the image runs as root.

**Change.** Change the pod to run as non-root, drop capabilities, and set seccomp. Do not loosen prod. Dev is not the standard.

**Guard.** The prod policy is what CI applies to this manifest.

**Do not.** Label prod privileged so it matches dev.

## 1116

**Question.** The feature-flag service in namespace prod: pods are admitted in dev and rejected in prod. prod is Pod Security restricted and the image runs as root. What field has to change in the pod template, and why is loosening prod the wrong fix?

**Cause.** The feature-flag service in `prod` is admitted in dev and rejected in prod because prod enforces restricted Pod Security and the image runs as root.

**Change.** Change the pod to run as non-root, drop capabilities, and set seccomp. Do not loosen prod. Dev is not the standard.

**Guard.** The prod policy is what CI applies to this manifest.

**Do not.** Label prod privileged so it matches dev.

## 1117

**Question.** The feature-flag service in namespace payments: pods are admitted in dev and rejected in prod. prod is Pod Security restricted and the image runs as root. What field has to change in the pod template, and why is loosening prod the wrong fix?

**Cause.** The feature-flag service in `payments` is admitted in dev and rejected in prod because prod enforces restricted Pod Security and the image runs as root.

**Change.** Change the pod to run as non-root, drop capabilities, and set seccomp. Do not loosen prod. Dev is not the standard.

**Guard.** The prod policy is what CI applies to this manifest.

**Do not.** Label prod privileged so it matches dev.

## 1118

**Question.** The feature-flag service in namespace edge: pods are admitted in dev and rejected in prod. prod is Pod Security restricted and the image runs as root. What field has to change in the pod template, and why is loosening prod the wrong fix?

**Cause.** The feature-flag service in `edge` is admitted in dev and rejected in prod because prod enforces restricted Pod Security and the image runs as root.

**Change.** Change the pod to run as non-root, drop capabilities, and set seccomp. Do not loosen prod. Dev is not the standard.

**Guard.** The prod policy is what CI applies to this manifest.

**Do not.** Label prod privileged so it matches dev.

## 1119

**Question.** The feature-flag service in namespace batch: pods are admitted in dev and rejected in prod. prod is Pod Security restricted and the image runs as root. What field has to change in the pod template, and why is loosening prod the wrong fix?

**Cause.** The feature-flag service in `batch` is admitted in dev and rejected in prod because prod enforces restricted Pod Security and the image runs as root.

**Change.** Change the pod to run as non-root, drop capabilities, and set seccomp. Do not loosen prod. Dev is not the standard.

**Guard.** The prod policy is what CI applies to this manifest.

**Do not.** Label prod privileged so it matches dev.

## 1120

**Question.** The feature-flag service in namespace identity: pods are admitted in dev and rejected in prod. prod is Pod Security restricted and the image runs as root. What field has to change in the pod template, and why is loosening prod the wrong fix?

**Cause.** The feature-flag service in `identity` is admitted in dev and rejected in prod because prod enforces restricted Pod Security and the image runs as root.

**Change.** Change the pod to run as non-root, drop capabilities, and set seccomp. Do not loosen prod. Dev is not the standard.

**Guard.** The prod policy is what CI applies to this manifest.

**Do not.** Label prod privileged so it matches dev.

## 1121

**Question.** The audit logger in namespace prod: pods are admitted in dev and rejected in prod. prod is Pod Security restricted and the image runs as root. What field has to change in the pod template, and why is loosening prod the wrong fix?

**Cause.** The audit logger in `prod` is admitted in dev and rejected in prod because prod enforces restricted Pod Security and the image runs as root.

**Change.** Change the pod to run as non-root, drop capabilities, and set seccomp. Do not loosen prod. Dev is not the standard.

**Guard.** The prod policy is what CI applies to this manifest.

**Do not.** Label prod privileged so it matches dev.

## 1122

**Question.** The audit logger in namespace payments: pods are admitted in dev and rejected in prod. prod is Pod Security restricted and the image runs as root. What field has to change in the pod template, and why is loosening prod the wrong fix?

**Cause.** The audit logger in `payments` is admitted in dev and rejected in prod because prod enforces restricted Pod Security and the image runs as root.

**Change.** Change the pod to run as non-root, drop capabilities, and set seccomp. Do not loosen prod. Dev is not the standard.

**Guard.** The prod policy is what CI applies to this manifest.

**Do not.** Label prod privileged so it matches dev.

## 1123

**Question.** The audit logger in namespace edge: pods are admitted in dev and rejected in prod. prod is Pod Security restricted and the image runs as root. What field has to change in the pod template, and why is loosening prod the wrong fix?

**Cause.** The audit logger in `edge` is admitted in dev and rejected in prod because prod enforces restricted Pod Security and the image runs as root.

**Change.** Change the pod to run as non-root, drop capabilities, and set seccomp. Do not loosen prod. Dev is not the standard.

**Guard.** The prod policy is what CI applies to this manifest.

**Do not.** Label prod privileged so it matches dev.

## 1124

**Question.** The audit logger in namespace batch: pods are admitted in dev and rejected in prod. prod is Pod Security restricted and the image runs as root. What field has to change in the pod template, and why is loosening prod the wrong fix?

**Cause.** The audit logger in `batch` is admitted in dev and rejected in prod because prod enforces restricted Pod Security and the image runs as root.

**Change.** Change the pod to run as non-root, drop capabilities, and set seccomp. Do not loosen prod. Dev is not the standard.

**Guard.** The prod policy is what CI applies to this manifest.

**Do not.** Label prod privileged so it matches dev.

## 1125

**Question.** The audit logger in namespace identity: pods are admitted in dev and rejected in prod. prod is Pod Security restricted and the image runs as root. What field has to change in the pod template, and why is loosening prod the wrong fix?

**Cause.** The audit logger in `identity` is admitted in dev and rejected in prod because prod enforces restricted Pod Security and the image runs as root.

**Change.** Change the pod to run as non-root, drop capabilities, and set seccomp. Do not loosen prod. Dev is not the standard.

**Guard.** The prod policy is what CI applies to this manifest.

**Do not.** Label prod privileged so it matches dev.

## 1126

**Question.** The pdf renderer in namespace prod: pods are admitted in dev and rejected in prod. prod is Pod Security restricted and the image runs as root. What field has to change in the pod template, and why is loosening prod the wrong fix?

**Cause.** The pdf renderer in `prod` is admitted in dev and rejected in prod because prod enforces restricted Pod Security and the image runs as root.

**Change.** Change the pod to run as non-root, drop capabilities, and set seccomp. Do not loosen prod. Dev is not the standard.

**Guard.** The prod policy is what CI applies to this manifest.

**Do not.** Label prod privileged so it matches dev.

## 1127

**Question.** The pdf renderer in namespace payments: pods are admitted in dev and rejected in prod. prod is Pod Security restricted and the image runs as root. What field has to change in the pod template, and why is loosening prod the wrong fix?

**Cause.** The pdf renderer in `payments` is admitted in dev and rejected in prod because prod enforces restricted Pod Security and the image runs as root.

**Change.** Change the pod to run as non-root, drop capabilities, and set seccomp. Do not loosen prod. Dev is not the standard.

**Guard.** The prod policy is what CI applies to this manifest.

**Do not.** Label prod privileged so it matches dev.

## 1128

**Question.** The pdf renderer in namespace edge: pods are admitted in dev and rejected in prod. prod is Pod Security restricted and the image runs as root. What field has to change in the pod template, and why is loosening prod the wrong fix?

**Cause.** The pdf renderer in `edge` is admitted in dev and rejected in prod because prod enforces restricted Pod Security and the image runs as root.

**Change.** Change the pod to run as non-root, drop capabilities, and set seccomp. Do not loosen prod. Dev is not the standard.

**Guard.** The prod policy is what CI applies to this manifest.

**Do not.** Label prod privileged so it matches dev.

## 1129

**Question.** The pdf renderer in namespace batch: pods are admitted in dev and rejected in prod. prod is Pod Security restricted and the image runs as root. What field has to change in the pod template, and why is loosening prod the wrong fix?

**Cause.** The pdf renderer in `batch` is admitted in dev and rejected in prod because prod enforces restricted Pod Security and the image runs as root.

**Change.** Change the pod to run as non-root, drop capabilities, and set seccomp. Do not loosen prod. Dev is not the standard.

**Guard.** The prod policy is what CI applies to this manifest.

**Do not.** Label prod privileged so it matches dev.

## 1130

**Question.** The pdf renderer in namespace identity: pods are admitted in dev and rejected in prod. prod is Pod Security restricted and the image runs as root. What field has to change in the pod template, and why is loosening prod the wrong fix?

**Cause.** The pdf renderer in `identity` is admitted in dev and rejected in prod because prod enforces restricted Pod Security and the image runs as root.

**Change.** Change the pod to run as non-root, drop capabilities, and set seccomp. Do not loosen prod. Dev is not the standard.

**Guard.** The prod policy is what CI applies to this manifest.

**Do not.** Label prod privileged so it matches dev.

## 1131

**Question.** The catalog API in namespace prod: pods are admitted in dev and rejected in prod. prod is Pod Security restricted and the image runs as root. What field has to change in the pod template, and why is loosening prod the wrong fix?

**Cause.** The catalog API in `prod` is admitted in dev and rejected in prod because prod enforces restricted Pod Security and the image runs as root.

**Change.** Change the pod to run as non-root, drop capabilities, and set seccomp. Do not loosen prod. Dev is not the standard.

**Guard.** The prod policy is what CI applies to this manifest.

**Do not.** Label prod privileged so it matches dev.

## 1132

**Question.** The catalog API in namespace payments: pods are admitted in dev and rejected in prod. prod is Pod Security restricted and the image runs as root. What field has to change in the pod template, and why is loosening prod the wrong fix?

**Cause.** The catalog API in `payments` is admitted in dev and rejected in prod because prod enforces restricted Pod Security and the image runs as root.

**Change.** Change the pod to run as non-root, drop capabilities, and set seccomp. Do not loosen prod. Dev is not the standard.

**Guard.** The prod policy is what CI applies to this manifest.

**Do not.** Label prod privileged so it matches dev.

## 1133

**Question.** The catalog API in namespace edge: pods are admitted in dev and rejected in prod. prod is Pod Security restricted and the image runs as root. What field has to change in the pod template, and why is loosening prod the wrong fix?

**Cause.** The catalog API in `edge` is admitted in dev and rejected in prod because prod enforces restricted Pod Security and the image runs as root.

**Change.** Change the pod to run as non-root, drop capabilities, and set seccomp. Do not loosen prod. Dev is not the standard.

**Guard.** The prod policy is what CI applies to this manifest.

**Do not.** Label prod privileged so it matches dev.

## 1134

**Question.** The catalog API in namespace batch: pods are admitted in dev and rejected in prod. prod is Pod Security restricted and the image runs as root. What field has to change in the pod template, and why is loosening prod the wrong fix?

**Cause.** The catalog API in `batch` is admitted in dev and rejected in prod because prod enforces restricted Pod Security and the image runs as root.

**Change.** Change the pod to run as non-root, drop capabilities, and set seccomp. Do not loosen prod. Dev is not the standard.

**Guard.** The prod policy is what CI applies to this manifest.

**Do not.** Label prod privileged so it matches dev.

## 1135

**Question.** The catalog API in namespace identity: pods are admitted in dev and rejected in prod. prod is Pod Security restricted and the image runs as root. What field has to change in the pod template, and why is loosening prod the wrong fix?

**Cause.** The catalog API in `identity` is admitted in dev and rejected in prod because prod enforces restricted Pod Security and the image runs as root.

**Change.** Change the pod to run as non-root, drop capabilities, and set seccomp. Do not loosen prod. Dev is not the standard.

**Guard.** The prod policy is what CI applies to this manifest.

**Do not.** Label prod privileged so it matches dev.

## 1136

**Question.** The checkout API in namespace prod: unrelated pods are evicted. One container writes logs to emptyDir without a sizeLimit and the node hits DiskPressure. Whose quota protects the node, and which pods does the kubelet prefer to evict?

**Cause.** The checkout API in `prod` writes logs to an emptyDir with no sizeLimit. The node hits DiskPressure and the kubelet evicts other pods. Those other pods are the symptom, not the writer.

**Change.** Put a sizeLimit on that emptyDir, and log to stdout with rotation. Eviction order prefers pods over their requests and BestEffort pods, which is why the victims look unrelated.

**Guard.** This service cannot fill a node disk with an emptyDir.

**Do not.** Raise eviction thresholds and leave the emptyDir uncapped.

## 1137

**Question.** The checkout API in namespace payments: unrelated pods are evicted. One container writes logs to emptyDir without a sizeLimit and the node hits DiskPressure. Whose quota protects the node, and which pods does the kubelet prefer to evict?

**Cause.** The checkout API in `payments` writes logs to an emptyDir with no sizeLimit. The node hits DiskPressure and the kubelet evicts other pods. Those other pods are the symptom, not the writer.

**Change.** Put a sizeLimit on that emptyDir, and log to stdout with rotation. Eviction order prefers pods over their requests and BestEffort pods, which is why the victims look unrelated.

**Guard.** This service cannot fill a node disk with an emptyDir.

**Do not.** Raise eviction thresholds and leave the emptyDir uncapped.

## 1138

**Question.** The checkout API in namespace edge: unrelated pods are evicted. One container writes logs to emptyDir without a sizeLimit and the node hits DiskPressure. Whose quota protects the node, and which pods does the kubelet prefer to evict?

**Cause.** The checkout API in `edge` writes logs to an emptyDir with no sizeLimit. The node hits DiskPressure and the kubelet evicts other pods. Those other pods are the symptom, not the writer.

**Change.** Put a sizeLimit on that emptyDir, and log to stdout with rotation. Eviction order prefers pods over their requests and BestEffort pods, which is why the victims look unrelated.

**Guard.** This service cannot fill a node disk with an emptyDir.

**Do not.** Raise eviction thresholds and leave the emptyDir uncapped.

## 1139

**Question.** The checkout API in namespace batch: unrelated pods are evicted. One container writes logs to emptyDir without a sizeLimit and the node hits DiskPressure. Whose quota protects the node, and which pods does the kubelet prefer to evict?

**Cause.** The checkout API in `batch` writes logs to an emptyDir with no sizeLimit. The node hits DiskPressure and the kubelet evicts other pods. Those other pods are the symptom, not the writer.

**Change.** Put a sizeLimit on that emptyDir, and log to stdout with rotation. Eviction order prefers pods over their requests and BestEffort pods, which is why the victims look unrelated.

**Guard.** This service cannot fill a node disk with an emptyDir.

**Do not.** Raise eviction thresholds and leave the emptyDir uncapped.

## 1140

**Question.** The checkout API in namespace identity: unrelated pods are evicted. One container writes logs to emptyDir without a sizeLimit and the node hits DiskPressure. Whose quota protects the node, and which pods does the kubelet prefer to evict?

**Cause.** The checkout API in `identity` writes logs to an emptyDir with no sizeLimit. The node hits DiskPressure and the kubelet evicts other pods. Those other pods are the symptom, not the writer.

**Change.** Put a sizeLimit on that emptyDir, and log to stdout with rotation. Eviction order prefers pods over their requests and BestEffort pods, which is why the victims look unrelated.

**Guard.** This service cannot fill a node disk with an emptyDir.

**Do not.** Raise eviction thresholds and leave the emptyDir uncapped.

## 1141

**Question.** The invoice worker in namespace prod: unrelated pods are evicted. One container writes logs to emptyDir without a sizeLimit and the node hits DiskPressure. Whose quota protects the node, and which pods does the kubelet prefer to evict?

**Cause.** The invoice worker in `prod` writes logs to an emptyDir with no sizeLimit. The node hits DiskPressure and the kubelet evicts other pods. Those other pods are the symptom, not the writer.

**Change.** Put a sizeLimit on that emptyDir, and log to stdout with rotation. Eviction order prefers pods over their requests and BestEffort pods, which is why the victims look unrelated.

**Guard.** This service cannot fill a node disk with an emptyDir.

**Do not.** Raise eviction thresholds and leave the emptyDir uncapped.

## 1142

**Question.** The invoice worker in namespace payments: unrelated pods are evicted. One container writes logs to emptyDir without a sizeLimit and the node hits DiskPressure. Whose quota protects the node, and which pods does the kubelet prefer to evict?

**Cause.** The invoice worker in `payments` writes logs to an emptyDir with no sizeLimit. The node hits DiskPressure and the kubelet evicts other pods. Those other pods are the symptom, not the writer.

**Change.** Put a sizeLimit on that emptyDir, and log to stdout with rotation. Eviction order prefers pods over their requests and BestEffort pods, which is why the victims look unrelated.

**Guard.** This service cannot fill a node disk with an emptyDir.

**Do not.** Raise eviction thresholds and leave the emptyDir uncapped.

## 1143

**Question.** The invoice worker in namespace edge: unrelated pods are evicted. One container writes logs to emptyDir without a sizeLimit and the node hits DiskPressure. Whose quota protects the node, and which pods does the kubelet prefer to evict?

**Cause.** The invoice worker in `edge` writes logs to an emptyDir with no sizeLimit. The node hits DiskPressure and the kubelet evicts other pods. Those other pods are the symptom, not the writer.

**Change.** Put a sizeLimit on that emptyDir, and log to stdout with rotation. Eviction order prefers pods over their requests and BestEffort pods, which is why the victims look unrelated.

**Guard.** This service cannot fill a node disk with an emptyDir.

**Do not.** Raise eviction thresholds and leave the emptyDir uncapped.

## 1144

**Question.** The invoice worker in namespace batch: unrelated pods are evicted. One container writes logs to emptyDir without a sizeLimit and the node hits DiskPressure. Whose quota protects the node, and which pods does the kubelet prefer to evict?

**Cause.** The invoice worker in `batch` writes logs to an emptyDir with no sizeLimit. The node hits DiskPressure and the kubelet evicts other pods. Those other pods are the symptom, not the writer.

**Change.** Put a sizeLimit on that emptyDir, and log to stdout with rotation. Eviction order prefers pods over their requests and BestEffort pods, which is why the victims look unrelated.

**Guard.** This service cannot fill a node disk with an emptyDir.

**Do not.** Raise eviction thresholds and leave the emptyDir uncapped.

## 1145

**Question.** The invoice worker in namespace identity: unrelated pods are evicted. One container writes logs to emptyDir without a sizeLimit and the node hits DiskPressure. Whose quota protects the node, and which pods does the kubelet prefer to evict?

**Cause.** The invoice worker in `identity` writes logs to an emptyDir with no sizeLimit. The node hits DiskPressure and the kubelet evicts other pods. Those other pods are the symptom, not the writer.

**Change.** Put a sizeLimit on that emptyDir, and log to stdout with rotation. Eviction order prefers pods over their requests and BestEffort pods, which is why the victims look unrelated.

**Guard.** This service cannot fill a node disk with an emptyDir.

**Do not.** Raise eviction thresholds and leave the emptyDir uncapped.

## 1146

**Question.** The session service in namespace prod: unrelated pods are evicted. One container writes logs to emptyDir without a sizeLimit and the node hits DiskPressure. Whose quota protects the node, and which pods does the kubelet prefer to evict?

**Cause.** The session service in `prod` writes logs to an emptyDir with no sizeLimit. The node hits DiskPressure and the kubelet evicts other pods. Those other pods are the symptom, not the writer.

**Change.** Put a sizeLimit on that emptyDir, and log to stdout with rotation. Eviction order prefers pods over their requests and BestEffort pods, which is why the victims look unrelated.

**Guard.** This service cannot fill a node disk with an emptyDir.

**Do not.** Raise eviction thresholds and leave the emptyDir uncapped.

## 1147

**Question.** The session service in namespace payments: unrelated pods are evicted. One container writes logs to emptyDir without a sizeLimit and the node hits DiskPressure. Whose quota protects the node, and which pods does the kubelet prefer to evict?

**Cause.** The session service in `payments` writes logs to an emptyDir with no sizeLimit. The node hits DiskPressure and the kubelet evicts other pods. Those other pods are the symptom, not the writer.

**Change.** Put a sizeLimit on that emptyDir, and log to stdout with rotation. Eviction order prefers pods over their requests and BestEffort pods, which is why the victims look unrelated.

**Guard.** This service cannot fill a node disk with an emptyDir.

**Do not.** Raise eviction thresholds and leave the emptyDir uncapped.

## 1148

**Question.** The session service in namespace edge: unrelated pods are evicted. One container writes logs to emptyDir without a sizeLimit and the node hits DiskPressure. Whose quota protects the node, and which pods does the kubelet prefer to evict?

**Cause.** The session service in `edge` writes logs to an emptyDir with no sizeLimit. The node hits DiskPressure and the kubelet evicts other pods. Those other pods are the symptom, not the writer.

**Change.** Put a sizeLimit on that emptyDir, and log to stdout with rotation. Eviction order prefers pods over their requests and BestEffort pods, which is why the victims look unrelated.

**Guard.** This service cannot fill a node disk with an emptyDir.

**Do not.** Raise eviction thresholds and leave the emptyDir uncapped.

## 1149

**Question.** The session service in namespace batch: unrelated pods are evicted. One container writes logs to emptyDir without a sizeLimit and the node hits DiskPressure. Whose quota protects the node, and which pods does the kubelet prefer to evict?

**Cause.** The session service in `batch` writes logs to an emptyDir with no sizeLimit. The node hits DiskPressure and the kubelet evicts other pods. Those other pods are the symptom, not the writer.

**Change.** Put a sizeLimit on that emptyDir, and log to stdout with rotation. Eviction order prefers pods over their requests and BestEffort pods, which is why the victims look unrelated.

**Guard.** This service cannot fill a node disk with an emptyDir.

**Do not.** Raise eviction thresholds and leave the emptyDir uncapped.

## 1150

**Question.** The session service in namespace identity: unrelated pods are evicted. One container writes logs to emptyDir without a sizeLimit and the node hits DiskPressure. Whose quota protects the node, and which pods does the kubelet prefer to evict?

**Cause.** The session service in `identity` writes logs to an emptyDir with no sizeLimit. The node hits DiskPressure and the kubelet evicts other pods. Those other pods are the symptom, not the writer.

**Change.** Put a sizeLimit on that emptyDir, and log to stdout with rotation. Eviction order prefers pods over their requests and BestEffort pods, which is why the victims look unrelated.

**Guard.** This service cannot fill a node disk with an emptyDir.

**Do not.** Raise eviction thresholds and leave the emptyDir uncapped.

## 1151

**Question.** The search indexer in namespace prod: unrelated pods are evicted. One container writes logs to emptyDir without a sizeLimit and the node hits DiskPressure. Whose quota protects the node, and which pods does the kubelet prefer to evict?

**Cause.** The search indexer in `prod` writes logs to an emptyDir with no sizeLimit. The node hits DiskPressure and the kubelet evicts other pods. Those other pods are the symptom, not the writer.

**Change.** Put a sizeLimit on that emptyDir, and log to stdout with rotation. Eviction order prefers pods over their requests and BestEffort pods, which is why the victims look unrelated.

**Guard.** This service cannot fill a node disk with an emptyDir.

**Do not.** Raise eviction thresholds and leave the emptyDir uncapped.

## 1152

**Question.** The search indexer in namespace payments: unrelated pods are evicted. One container writes logs to emptyDir without a sizeLimit and the node hits DiskPressure. Whose quota protects the node, and which pods does the kubelet prefer to evict?

**Cause.** The search indexer in `payments` writes logs to an emptyDir with no sizeLimit. The node hits DiskPressure and the kubelet evicts other pods. Those other pods are the symptom, not the writer.

**Change.** Put a sizeLimit on that emptyDir, and log to stdout with rotation. Eviction order prefers pods over their requests and BestEffort pods, which is why the victims look unrelated.

**Guard.** This service cannot fill a node disk with an emptyDir.

**Do not.** Raise eviction thresholds and leave the emptyDir uncapped.

## 1153

**Question.** The search indexer in namespace edge: unrelated pods are evicted. One container writes logs to emptyDir without a sizeLimit and the node hits DiskPressure. Whose quota protects the node, and which pods does the kubelet prefer to evict?

**Cause.** The search indexer in `edge` writes logs to an emptyDir with no sizeLimit. The node hits DiskPressure and the kubelet evicts other pods. Those other pods are the symptom, not the writer.

**Change.** Put a sizeLimit on that emptyDir, and log to stdout with rotation. Eviction order prefers pods over their requests and BestEffort pods, which is why the victims look unrelated.

**Guard.** This service cannot fill a node disk with an emptyDir.

**Do not.** Raise eviction thresholds and leave the emptyDir uncapped.

## 1154

**Question.** The search indexer in namespace batch: unrelated pods are evicted. One container writes logs to emptyDir without a sizeLimit and the node hits DiskPressure. Whose quota protects the node, and which pods does the kubelet prefer to evict?

**Cause.** The search indexer in `batch` writes logs to an emptyDir with no sizeLimit. The node hits DiskPressure and the kubelet evicts other pods. Those other pods are the symptom, not the writer.

**Change.** Put a sizeLimit on that emptyDir, and log to stdout with rotation. Eviction order prefers pods over their requests and BestEffort pods, which is why the victims look unrelated.

**Guard.** This service cannot fill a node disk with an emptyDir.

**Do not.** Raise eviction thresholds and leave the emptyDir uncapped.

## 1155

**Question.** The search indexer in namespace identity: unrelated pods are evicted. One container writes logs to emptyDir without a sizeLimit and the node hits DiskPressure. Whose quota protects the node, and which pods does the kubelet prefer to evict?

**Cause.** The search indexer in `identity` writes logs to an emptyDir with no sizeLimit. The node hits DiskPressure and the kubelet evicts other pods. Those other pods are the symptom, not the writer.

**Change.** Put a sizeLimit on that emptyDir, and log to stdout with rotation. Eviction order prefers pods over their requests and BestEffort pods, which is why the victims look unrelated.

**Guard.** This service cannot fill a node disk with an emptyDir.

**Do not.** Raise eviction thresholds and leave the emptyDir uncapped.

## 1156

**Question.** The webhook receiver in namespace prod: unrelated pods are evicted. One container writes logs to emptyDir without a sizeLimit and the node hits DiskPressure. Whose quota protects the node, and which pods does the kubelet prefer to evict?

**Cause.** The webhook receiver in `prod` writes logs to an emptyDir with no sizeLimit. The node hits DiskPressure and the kubelet evicts other pods. Those other pods are the symptom, not the writer.

**Change.** Put a sizeLimit on that emptyDir, and log to stdout with rotation. Eviction order prefers pods over their requests and BestEffort pods, which is why the victims look unrelated.

**Guard.** This service cannot fill a node disk with an emptyDir.

**Do not.** Raise eviction thresholds and leave the emptyDir uncapped.

## 1157

**Question.** The webhook receiver in namespace payments: unrelated pods are evicted. One container writes logs to emptyDir without a sizeLimit and the node hits DiskPressure. Whose quota protects the node, and which pods does the kubelet prefer to evict?

**Cause.** The webhook receiver in `payments` writes logs to an emptyDir with no sizeLimit. The node hits DiskPressure and the kubelet evicts other pods. Those other pods are the symptom, not the writer.

**Change.** Put a sizeLimit on that emptyDir, and log to stdout with rotation. Eviction order prefers pods over their requests and BestEffort pods, which is why the victims look unrelated.

**Guard.** This service cannot fill a node disk with an emptyDir.

**Do not.** Raise eviction thresholds and leave the emptyDir uncapped.

## 1158

**Question.** The webhook receiver in namespace edge: unrelated pods are evicted. One container writes logs to emptyDir without a sizeLimit and the node hits DiskPressure. Whose quota protects the node, and which pods does the kubelet prefer to evict?

**Cause.** The webhook receiver in `edge` writes logs to an emptyDir with no sizeLimit. The node hits DiskPressure and the kubelet evicts other pods. Those other pods are the symptom, not the writer.

**Change.** Put a sizeLimit on that emptyDir, and log to stdout with rotation. Eviction order prefers pods over their requests and BestEffort pods, which is why the victims look unrelated.

**Guard.** This service cannot fill a node disk with an emptyDir.

**Do not.** Raise eviction thresholds and leave the emptyDir uncapped.

## 1159

**Question.** The webhook receiver in namespace batch: unrelated pods are evicted. One container writes logs to emptyDir without a sizeLimit and the node hits DiskPressure. Whose quota protects the node, and which pods does the kubelet prefer to evict?

**Cause.** The webhook receiver in `batch` writes logs to an emptyDir with no sizeLimit. The node hits DiskPressure and the kubelet evicts other pods. Those other pods are the symptom, not the writer.

**Change.** Put a sizeLimit on that emptyDir, and log to stdout with rotation. Eviction order prefers pods over their requests and BestEffort pods, which is why the victims look unrelated.

**Guard.** This service cannot fill a node disk with an emptyDir.

**Do not.** Raise eviction thresholds and leave the emptyDir uncapped.

## 1160

**Question.** The webhook receiver in namespace identity: unrelated pods are evicted. One container writes logs to emptyDir without a sizeLimit and the node hits DiskPressure. Whose quota protects the node, and which pods does the kubelet prefer to evict?

**Cause.** The webhook receiver in `identity` writes logs to an emptyDir with no sizeLimit. The node hits DiskPressure and the kubelet evicts other pods. Those other pods are the symptom, not the writer.

**Change.** Put a sizeLimit on that emptyDir, and log to stdout with rotation. Eviction order prefers pods over their requests and BestEffort pods, which is why the victims look unrelated.

**Guard.** This service cannot fill a node disk with an emptyDir.

**Do not.** Raise eviction thresholds and leave the emptyDir uncapped.

## 1161

**Question.** The report exporter in namespace prod: unrelated pods are evicted. One container writes logs to emptyDir without a sizeLimit and the node hits DiskPressure. Whose quota protects the node, and which pods does the kubelet prefer to evict?

**Cause.** The report exporter in `prod` writes logs to an emptyDir with no sizeLimit. The node hits DiskPressure and the kubelet evicts other pods. Those other pods are the symptom, not the writer.

**Change.** Put a sizeLimit on that emptyDir, and log to stdout with rotation. Eviction order prefers pods over their requests and BestEffort pods, which is why the victims look unrelated.

**Guard.** This service cannot fill a node disk with an emptyDir.

**Do not.** Raise eviction thresholds and leave the emptyDir uncapped.

## 1162

**Question.** The report exporter in namespace payments: unrelated pods are evicted. One container writes logs to emptyDir without a sizeLimit and the node hits DiskPressure. Whose quota protects the node, and which pods does the kubelet prefer to evict?

**Cause.** The report exporter in `payments` writes logs to an emptyDir with no sizeLimit. The node hits DiskPressure and the kubelet evicts other pods. Those other pods are the symptom, not the writer.

**Change.** Put a sizeLimit on that emptyDir, and log to stdout with rotation. Eviction order prefers pods over their requests and BestEffort pods, which is why the victims look unrelated.

**Guard.** This service cannot fill a node disk with an emptyDir.

**Do not.** Raise eviction thresholds and leave the emptyDir uncapped.

## 1163

**Question.** The report exporter in namespace edge: unrelated pods are evicted. One container writes logs to emptyDir without a sizeLimit and the node hits DiskPressure. Whose quota protects the node, and which pods does the kubelet prefer to evict?

**Cause.** The report exporter in `edge` writes logs to an emptyDir with no sizeLimit. The node hits DiskPressure and the kubelet evicts other pods. Those other pods are the symptom, not the writer.

**Change.** Put a sizeLimit on that emptyDir, and log to stdout with rotation. Eviction order prefers pods over their requests and BestEffort pods, which is why the victims look unrelated.

**Guard.** This service cannot fill a node disk with an emptyDir.

**Do not.** Raise eviction thresholds and leave the emptyDir uncapped.

## 1164

**Question.** The report exporter in namespace batch: unrelated pods are evicted. One container writes logs to emptyDir without a sizeLimit and the node hits DiskPressure. Whose quota protects the node, and which pods does the kubelet prefer to evict?

**Cause.** The report exporter in `batch` writes logs to an emptyDir with no sizeLimit. The node hits DiskPressure and the kubelet evicts other pods. Those other pods are the symptom, not the writer.

**Change.** Put a sizeLimit on that emptyDir, and log to stdout with rotation. Eviction order prefers pods over their requests and BestEffort pods, which is why the victims look unrelated.

**Guard.** This service cannot fill a node disk with an emptyDir.

**Do not.** Raise eviction thresholds and leave the emptyDir uncapped.

## 1165

**Question.** The report exporter in namespace identity: unrelated pods are evicted. One container writes logs to emptyDir without a sizeLimit and the node hits DiskPressure. Whose quota protects the node, and which pods does the kubelet prefer to evict?

**Cause.** The report exporter in `identity` writes logs to an emptyDir with no sizeLimit. The node hits DiskPressure and the kubelet evicts other pods. Those other pods are the symptom, not the writer.

**Change.** Put a sizeLimit on that emptyDir, and log to stdout with rotation. Eviction order prefers pods over their requests and BestEffort pods, which is why the victims look unrelated.

**Guard.** This service cannot fill a node disk with an emptyDir.

**Do not.** Raise eviction thresholds and leave the emptyDir uncapped.

## 1166

**Question.** The auth gateway in namespace prod: unrelated pods are evicted. One container writes logs to emptyDir without a sizeLimit and the node hits DiskPressure. Whose quota protects the node, and which pods does the kubelet prefer to evict?

**Cause.** The auth gateway in `prod` writes logs to an emptyDir with no sizeLimit. The node hits DiskPressure and the kubelet evicts other pods. Those other pods are the symptom, not the writer.

**Change.** Put a sizeLimit on that emptyDir, and log to stdout with rotation. Eviction order prefers pods over their requests and BestEffort pods, which is why the victims look unrelated.

**Guard.** This service cannot fill a node disk with an emptyDir.

**Do not.** Raise eviction thresholds and leave the emptyDir uncapped.

## 1167

**Question.** The auth gateway in namespace payments: unrelated pods are evicted. One container writes logs to emptyDir without a sizeLimit and the node hits DiskPressure. Whose quota protects the node, and which pods does the kubelet prefer to evict?

**Cause.** The auth gateway in `payments` writes logs to an emptyDir with no sizeLimit. The node hits DiskPressure and the kubelet evicts other pods. Those other pods are the symptom, not the writer.

**Change.** Put a sizeLimit on that emptyDir, and log to stdout with rotation. Eviction order prefers pods over their requests and BestEffort pods, which is why the victims look unrelated.

**Guard.** This service cannot fill a node disk with an emptyDir.

**Do not.** Raise eviction thresholds and leave the emptyDir uncapped.

## 1168

**Question.** The auth gateway in namespace edge: unrelated pods are evicted. One container writes logs to emptyDir without a sizeLimit and the node hits DiskPressure. Whose quota protects the node, and which pods does the kubelet prefer to evict?

**Cause.** The auth gateway in `edge` writes logs to an emptyDir with no sizeLimit. The node hits DiskPressure and the kubelet evicts other pods. Those other pods are the symptom, not the writer.

**Change.** Put a sizeLimit on that emptyDir, and log to stdout with rotation. Eviction order prefers pods over their requests and BestEffort pods, which is why the victims look unrelated.

**Guard.** This service cannot fill a node disk with an emptyDir.

**Do not.** Raise eviction thresholds and leave the emptyDir uncapped.

## 1169

**Question.** The auth gateway in namespace batch: unrelated pods are evicted. One container writes logs to emptyDir without a sizeLimit and the node hits DiskPressure. Whose quota protects the node, and which pods does the kubelet prefer to evict?

**Cause.** The auth gateway in `batch` writes logs to an emptyDir with no sizeLimit. The node hits DiskPressure and the kubelet evicts other pods. Those other pods are the symptom, not the writer.

**Change.** Put a sizeLimit on that emptyDir, and log to stdout with rotation. Eviction order prefers pods over their requests and BestEffort pods, which is why the victims look unrelated.

**Guard.** This service cannot fill a node disk with an emptyDir.

**Do not.** Raise eviction thresholds and leave the emptyDir uncapped.

## 1170

**Question.** The auth gateway in namespace identity: unrelated pods are evicted. One container writes logs to emptyDir without a sizeLimit and the node hits DiskPressure. Whose quota protects the node, and which pods does the kubelet prefer to evict?

**Cause.** The auth gateway in `identity` writes logs to an emptyDir with no sizeLimit. The node hits DiskPressure and the kubelet evicts other pods. Those other pods are the symptom, not the writer.

**Change.** Put a sizeLimit on that emptyDir, and log to stdout with rotation. Eviction order prefers pods over their requests and BestEffort pods, which is why the victims look unrelated.

**Guard.** This service cannot fill a node disk with an emptyDir.

**Do not.** Raise eviction thresholds and leave the emptyDir uncapped.

## 1171

**Question.** The image resizer in namespace prod: unrelated pods are evicted. One container writes logs to emptyDir without a sizeLimit and the node hits DiskPressure. Whose quota protects the node, and which pods does the kubelet prefer to evict?

**Cause.** The image resizer in `prod` writes logs to an emptyDir with no sizeLimit. The node hits DiskPressure and the kubelet evicts other pods. Those other pods are the symptom, not the writer.

**Change.** Put a sizeLimit on that emptyDir, and log to stdout with rotation. Eviction order prefers pods over their requests and BestEffort pods, which is why the victims look unrelated.

**Guard.** This service cannot fill a node disk with an emptyDir.

**Do not.** Raise eviction thresholds and leave the emptyDir uncapped.

## 1172

**Question.** The image resizer in namespace payments: unrelated pods are evicted. One container writes logs to emptyDir without a sizeLimit and the node hits DiskPressure. Whose quota protects the node, and which pods does the kubelet prefer to evict?

**Cause.** The image resizer in `payments` writes logs to an emptyDir with no sizeLimit. The node hits DiskPressure and the kubelet evicts other pods. Those other pods are the symptom, not the writer.

**Change.** Put a sizeLimit on that emptyDir, and log to stdout with rotation. Eviction order prefers pods over their requests and BestEffort pods, which is why the victims look unrelated.

**Guard.** This service cannot fill a node disk with an emptyDir.

**Do not.** Raise eviction thresholds and leave the emptyDir uncapped.

## 1173

**Question.** The image resizer in namespace edge: unrelated pods are evicted. One container writes logs to emptyDir without a sizeLimit and the node hits DiskPressure. Whose quota protects the node, and which pods does the kubelet prefer to evict?

**Cause.** The image resizer in `edge` writes logs to an emptyDir with no sizeLimit. The node hits DiskPressure and the kubelet evicts other pods. Those other pods are the symptom, not the writer.

**Change.** Put a sizeLimit on that emptyDir, and log to stdout with rotation. Eviction order prefers pods over their requests and BestEffort pods, which is why the victims look unrelated.

**Guard.** This service cannot fill a node disk with an emptyDir.

**Do not.** Raise eviction thresholds and leave the emptyDir uncapped.

## 1174

**Question.** The image resizer in namespace batch: unrelated pods are evicted. One container writes logs to emptyDir without a sizeLimit and the node hits DiskPressure. Whose quota protects the node, and which pods does the kubelet prefer to evict?

**Cause.** The image resizer in `batch` writes logs to an emptyDir with no sizeLimit. The node hits DiskPressure and the kubelet evicts other pods. Those other pods are the symptom, not the writer.

**Change.** Put a sizeLimit on that emptyDir, and log to stdout with rotation. Eviction order prefers pods over their requests and BestEffort pods, which is why the victims look unrelated.

**Guard.** This service cannot fill a node disk with an emptyDir.

**Do not.** Raise eviction thresholds and leave the emptyDir uncapped.

## 1175

**Question.** The image resizer in namespace identity: unrelated pods are evicted. One container writes logs to emptyDir without a sizeLimit and the node hits DiskPressure. Whose quota protects the node, and which pods does the kubelet prefer to evict?

**Cause.** The image resizer in `identity` writes logs to an emptyDir with no sizeLimit. The node hits DiskPressure and the kubelet evicts other pods. Those other pods are the symptom, not the writer.

**Change.** Put a sizeLimit on that emptyDir, and log to stdout with rotation. Eviction order prefers pods over their requests and BestEffort pods, which is why the victims look unrelated.

**Guard.** This service cannot fill a node disk with an emptyDir.

**Do not.** Raise eviction thresholds and leave the emptyDir uncapped.

## 1176

**Question.** The billing consumer in namespace prod: unrelated pods are evicted. One container writes logs to emptyDir without a sizeLimit and the node hits DiskPressure. Whose quota protects the node, and which pods does the kubelet prefer to evict?

**Cause.** The billing consumer in `prod` writes logs to an emptyDir with no sizeLimit. The node hits DiskPressure and the kubelet evicts other pods. Those other pods are the symptom, not the writer.

**Change.** Put a sizeLimit on that emptyDir, and log to stdout with rotation. Eviction order prefers pods over their requests and BestEffort pods, which is why the victims look unrelated.

**Guard.** This service cannot fill a node disk with an emptyDir.

**Do not.** Raise eviction thresholds and leave the emptyDir uncapped.

## 1177

**Question.** The billing consumer in namespace payments: unrelated pods are evicted. One container writes logs to emptyDir without a sizeLimit and the node hits DiskPressure. Whose quota protects the node, and which pods does the kubelet prefer to evict?

**Cause.** The billing consumer in `payments` writes logs to an emptyDir with no sizeLimit. The node hits DiskPressure and the kubelet evicts other pods. Those other pods are the symptom, not the writer.

**Change.** Put a sizeLimit on that emptyDir, and log to stdout with rotation. Eviction order prefers pods over their requests and BestEffort pods, which is why the victims look unrelated.

**Guard.** This service cannot fill a node disk with an emptyDir.

**Do not.** Raise eviction thresholds and leave the emptyDir uncapped.

## 1178

**Question.** The billing consumer in namespace edge: unrelated pods are evicted. One container writes logs to emptyDir without a sizeLimit and the node hits DiskPressure. Whose quota protects the node, and which pods does the kubelet prefer to evict?

**Cause.** The billing consumer in `edge` writes logs to an emptyDir with no sizeLimit. The node hits DiskPressure and the kubelet evicts other pods. Those other pods are the symptom, not the writer.

**Change.** Put a sizeLimit on that emptyDir, and log to stdout with rotation. Eviction order prefers pods over their requests and BestEffort pods, which is why the victims look unrelated.

**Guard.** This service cannot fill a node disk with an emptyDir.

**Do not.** Raise eviction thresholds and leave the emptyDir uncapped.

## 1179

**Question.** The billing consumer in namespace batch: unrelated pods are evicted. One container writes logs to emptyDir without a sizeLimit and the node hits DiskPressure. Whose quota protects the node, and which pods does the kubelet prefer to evict?

**Cause.** The billing consumer in `batch` writes logs to an emptyDir with no sizeLimit. The node hits DiskPressure and the kubelet evicts other pods. Those other pods are the symptom, not the writer.

**Change.** Put a sizeLimit on that emptyDir, and log to stdout with rotation. Eviction order prefers pods over their requests and BestEffort pods, which is why the victims look unrelated.

**Guard.** This service cannot fill a node disk with an emptyDir.

**Do not.** Raise eviction thresholds and leave the emptyDir uncapped.

## 1180

**Question.** The billing consumer in namespace identity: unrelated pods are evicted. One container writes logs to emptyDir without a sizeLimit and the node hits DiskPressure. Whose quota protects the node, and which pods does the kubelet prefer to evict?

**Cause.** The billing consumer in `identity` writes logs to an emptyDir with no sizeLimit. The node hits DiskPressure and the kubelet evicts other pods. Those other pods are the symptom, not the writer.

**Change.** Put a sizeLimit on that emptyDir, and log to stdout with rotation. Eviction order prefers pods over their requests and BestEffort pods, which is why the victims look unrelated.

**Guard.** This service cannot fill a node disk with an emptyDir.

**Do not.** Raise eviction thresholds and leave the emptyDir uncapped.

## 1181

**Question.** The notification sender in namespace prod: unrelated pods are evicted. One container writes logs to emptyDir without a sizeLimit and the node hits DiskPressure. Whose quota protects the node, and which pods does the kubelet prefer to evict?

**Cause.** The notification sender in `prod` writes logs to an emptyDir with no sizeLimit. The node hits DiskPressure and the kubelet evicts other pods. Those other pods are the symptom, not the writer.

**Change.** Put a sizeLimit on that emptyDir, and log to stdout with rotation. Eviction order prefers pods over their requests and BestEffort pods, which is why the victims look unrelated.

**Guard.** This service cannot fill a node disk with an emptyDir.

**Do not.** Raise eviction thresholds and leave the emptyDir uncapped.

## 1182

**Question.** The notification sender in namespace payments: unrelated pods are evicted. One container writes logs to emptyDir without a sizeLimit and the node hits DiskPressure. Whose quota protects the node, and which pods does the kubelet prefer to evict?

**Cause.** The notification sender in `payments` writes logs to an emptyDir with no sizeLimit. The node hits DiskPressure and the kubelet evicts other pods. Those other pods are the symptom, not the writer.

**Change.** Put a sizeLimit on that emptyDir, and log to stdout with rotation. Eviction order prefers pods over their requests and BestEffort pods, which is why the victims look unrelated.

**Guard.** This service cannot fill a node disk with an emptyDir.

**Do not.** Raise eviction thresholds and leave the emptyDir uncapped.

## 1183

**Question.** The notification sender in namespace edge: unrelated pods are evicted. One container writes logs to emptyDir without a sizeLimit and the node hits DiskPressure. Whose quota protects the node, and which pods does the kubelet prefer to evict?

**Cause.** The notification sender in `edge` writes logs to an emptyDir with no sizeLimit. The node hits DiskPressure and the kubelet evicts other pods. Those other pods are the symptom, not the writer.

**Change.** Put a sizeLimit on that emptyDir, and log to stdout with rotation. Eviction order prefers pods over their requests and BestEffort pods, which is why the victims look unrelated.

**Guard.** This service cannot fill a node disk with an emptyDir.

**Do not.** Raise eviction thresholds and leave the emptyDir uncapped.

## 1184

**Question.** The notification sender in namespace batch: unrelated pods are evicted. One container writes logs to emptyDir without a sizeLimit and the node hits DiskPressure. Whose quota protects the node, and which pods does the kubelet prefer to evict?

**Cause.** The notification sender in `batch` writes logs to an emptyDir with no sizeLimit. The node hits DiskPressure and the kubelet evicts other pods. Those other pods are the symptom, not the writer.

**Change.** Put a sizeLimit on that emptyDir, and log to stdout with rotation. Eviction order prefers pods over their requests and BestEffort pods, which is why the victims look unrelated.

**Guard.** This service cannot fill a node disk with an emptyDir.

**Do not.** Raise eviction thresholds and leave the emptyDir uncapped.

## 1185

**Question.** The notification sender in namespace identity: unrelated pods are evicted. One container writes logs to emptyDir without a sizeLimit and the node hits DiskPressure. Whose quota protects the node, and which pods does the kubelet prefer to evict?

**Cause.** The notification sender in `identity` writes logs to an emptyDir with no sizeLimit. The node hits DiskPressure and the kubelet evicts other pods. Those other pods are the symptom, not the writer.

**Change.** Put a sizeLimit on that emptyDir, and log to stdout with rotation. Eviction order prefers pods over their requests and BestEffort pods, which is why the victims look unrelated.

**Guard.** This service cannot fill a node disk with an emptyDir.

**Do not.** Raise eviction thresholds and leave the emptyDir uncapped.

## 1186

**Question.** The graphql gateway in namespace prod: unrelated pods are evicted. One container writes logs to emptyDir without a sizeLimit and the node hits DiskPressure. Whose quota protects the node, and which pods does the kubelet prefer to evict?

**Cause.** The graphql gateway in `prod` writes logs to an emptyDir with no sizeLimit. The node hits DiskPressure and the kubelet evicts other pods. Those other pods are the symptom, not the writer.

**Change.** Put a sizeLimit on that emptyDir, and log to stdout with rotation. Eviction order prefers pods over their requests and BestEffort pods, which is why the victims look unrelated.

**Guard.** This service cannot fill a node disk with an emptyDir.

**Do not.** Raise eviction thresholds and leave the emptyDir uncapped.

## 1187

**Question.** The graphql gateway in namespace payments: unrelated pods are evicted. One container writes logs to emptyDir without a sizeLimit and the node hits DiskPressure. Whose quota protects the node, and which pods does the kubelet prefer to evict?

**Cause.** The graphql gateway in `payments` writes logs to an emptyDir with no sizeLimit. The node hits DiskPressure and the kubelet evicts other pods. Those other pods are the symptom, not the writer.

**Change.** Put a sizeLimit on that emptyDir, and log to stdout with rotation. Eviction order prefers pods over their requests and BestEffort pods, which is why the victims look unrelated.

**Guard.** This service cannot fill a node disk with an emptyDir.

**Do not.** Raise eviction thresholds and leave the emptyDir uncapped.

## 1188

**Question.** The graphql gateway in namespace edge: unrelated pods are evicted. One container writes logs to emptyDir without a sizeLimit and the node hits DiskPressure. Whose quota protects the node, and which pods does the kubelet prefer to evict?

**Cause.** The graphql gateway in `edge` writes logs to an emptyDir with no sizeLimit. The node hits DiskPressure and the kubelet evicts other pods. Those other pods are the symptom, not the writer.

**Change.** Put a sizeLimit on that emptyDir, and log to stdout with rotation. Eviction order prefers pods over their requests and BestEffort pods, which is why the victims look unrelated.

**Guard.** This service cannot fill a node disk with an emptyDir.

**Do not.** Raise eviction thresholds and leave the emptyDir uncapped.

## 1189

**Question.** The graphql gateway in namespace batch: unrelated pods are evicted. One container writes logs to emptyDir without a sizeLimit and the node hits DiskPressure. Whose quota protects the node, and which pods does the kubelet prefer to evict?

**Cause.** The graphql gateway in `batch` writes logs to an emptyDir with no sizeLimit. The node hits DiskPressure and the kubelet evicts other pods. Those other pods are the symptom, not the writer.

**Change.** Put a sizeLimit on that emptyDir, and log to stdout with rotation. Eviction order prefers pods over their requests and BestEffort pods, which is why the victims look unrelated.

**Guard.** This service cannot fill a node disk with an emptyDir.

**Do not.** Raise eviction thresholds and leave the emptyDir uncapped.

## 1190

**Question.** The graphql gateway in namespace identity: unrelated pods are evicted. One container writes logs to emptyDir without a sizeLimit and the node hits DiskPressure. Whose quota protects the node, and which pods does the kubelet prefer to evict?

**Cause.** The graphql gateway in `identity` writes logs to an emptyDir with no sizeLimit. The node hits DiskPressure and the kubelet evicts other pods. Those other pods are the symptom, not the writer.

**Change.** Put a sizeLimit on that emptyDir, and log to stdout with rotation. Eviction order prefers pods over their requests and BestEffort pods, which is why the victims look unrelated.

**Guard.** This service cannot fill a node disk with an emptyDir.

**Do not.** Raise eviction thresholds and leave the emptyDir uncapped.

## 1191

**Question.** The feature-flag service in namespace prod: unrelated pods are evicted. One container writes logs to emptyDir without a sizeLimit and the node hits DiskPressure. Whose quota protects the node, and which pods does the kubelet prefer to evict?

**Cause.** The feature-flag service in `prod` writes logs to an emptyDir with no sizeLimit. The node hits DiskPressure and the kubelet evicts other pods. Those other pods are the symptom, not the writer.

**Change.** Put a sizeLimit on that emptyDir, and log to stdout with rotation. Eviction order prefers pods over their requests and BestEffort pods, which is why the victims look unrelated.

**Guard.** This service cannot fill a node disk with an emptyDir.

**Do not.** Raise eviction thresholds and leave the emptyDir uncapped.

## 1192

**Question.** The feature-flag service in namespace payments: unrelated pods are evicted. One container writes logs to emptyDir without a sizeLimit and the node hits DiskPressure. Whose quota protects the node, and which pods does the kubelet prefer to evict?

**Cause.** The feature-flag service in `payments` writes logs to an emptyDir with no sizeLimit. The node hits DiskPressure and the kubelet evicts other pods. Those other pods are the symptom, not the writer.

**Change.** Put a sizeLimit on that emptyDir, and log to stdout with rotation. Eviction order prefers pods over their requests and BestEffort pods, which is why the victims look unrelated.

**Guard.** This service cannot fill a node disk with an emptyDir.

**Do not.** Raise eviction thresholds and leave the emptyDir uncapped.

## 1193

**Question.** The feature-flag service in namespace edge: unrelated pods are evicted. One container writes logs to emptyDir without a sizeLimit and the node hits DiskPressure. Whose quota protects the node, and which pods does the kubelet prefer to evict?

**Cause.** The feature-flag service in `edge` writes logs to an emptyDir with no sizeLimit. The node hits DiskPressure and the kubelet evicts other pods. Those other pods are the symptom, not the writer.

**Change.** Put a sizeLimit on that emptyDir, and log to stdout with rotation. Eviction order prefers pods over their requests and BestEffort pods, which is why the victims look unrelated.

**Guard.** This service cannot fill a node disk with an emptyDir.

**Do not.** Raise eviction thresholds and leave the emptyDir uncapped.

## 1194

**Question.** The feature-flag service in namespace batch: unrelated pods are evicted. One container writes logs to emptyDir without a sizeLimit and the node hits DiskPressure. Whose quota protects the node, and which pods does the kubelet prefer to evict?

**Cause.** The feature-flag service in `batch` writes logs to an emptyDir with no sizeLimit. The node hits DiskPressure and the kubelet evicts other pods. Those other pods are the symptom, not the writer.

**Change.** Put a sizeLimit on that emptyDir, and log to stdout with rotation. Eviction order prefers pods over their requests and BestEffort pods, which is why the victims look unrelated.

**Guard.** This service cannot fill a node disk with an emptyDir.

**Do not.** Raise eviction thresholds and leave the emptyDir uncapped.

## 1195

**Question.** The feature-flag service in namespace identity: unrelated pods are evicted. One container writes logs to emptyDir without a sizeLimit and the node hits DiskPressure. Whose quota protects the node, and which pods does the kubelet prefer to evict?

**Cause.** The feature-flag service in `identity` writes logs to an emptyDir with no sizeLimit. The node hits DiskPressure and the kubelet evicts other pods. Those other pods are the symptom, not the writer.

**Change.** Put a sizeLimit on that emptyDir, and log to stdout with rotation. Eviction order prefers pods over their requests and BestEffort pods, which is why the victims look unrelated.

**Guard.** This service cannot fill a node disk with an emptyDir.

**Do not.** Raise eviction thresholds and leave the emptyDir uncapped.

## 1196

**Question.** The audit logger in namespace prod: unrelated pods are evicted. One container writes logs to emptyDir without a sizeLimit and the node hits DiskPressure. Whose quota protects the node, and which pods does the kubelet prefer to evict?

**Cause.** The audit logger in `prod` writes logs to an emptyDir with no sizeLimit. The node hits DiskPressure and the kubelet evicts other pods. Those other pods are the symptom, not the writer.

**Change.** Put a sizeLimit on that emptyDir, and log to stdout with rotation. Eviction order prefers pods over their requests and BestEffort pods, which is why the victims look unrelated.

**Guard.** This service cannot fill a node disk with an emptyDir.

**Do not.** Raise eviction thresholds and leave the emptyDir uncapped.

## 1197

**Question.** The audit logger in namespace payments: unrelated pods are evicted. One container writes logs to emptyDir without a sizeLimit and the node hits DiskPressure. Whose quota protects the node, and which pods does the kubelet prefer to evict?

**Cause.** The audit logger in `payments` writes logs to an emptyDir with no sizeLimit. The node hits DiskPressure and the kubelet evicts other pods. Those other pods are the symptom, not the writer.

**Change.** Put a sizeLimit on that emptyDir, and log to stdout with rotation. Eviction order prefers pods over their requests and BestEffort pods, which is why the victims look unrelated.

**Guard.** This service cannot fill a node disk with an emptyDir.

**Do not.** Raise eviction thresholds and leave the emptyDir uncapped.

## 1198

**Question.** The audit logger in namespace edge: unrelated pods are evicted. One container writes logs to emptyDir without a sizeLimit and the node hits DiskPressure. Whose quota protects the node, and which pods does the kubelet prefer to evict?

**Cause.** The audit logger in `edge` writes logs to an emptyDir with no sizeLimit. The node hits DiskPressure and the kubelet evicts other pods. Those other pods are the symptom, not the writer.

**Change.** Put a sizeLimit on that emptyDir, and log to stdout with rotation. Eviction order prefers pods over their requests and BestEffort pods, which is why the victims look unrelated.

**Guard.** This service cannot fill a node disk with an emptyDir.

**Do not.** Raise eviction thresholds and leave the emptyDir uncapped.

## 1199

**Question.** The audit logger in namespace batch: unrelated pods are evicted. One container writes logs to emptyDir without a sizeLimit and the node hits DiskPressure. Whose quota protects the node, and which pods does the kubelet prefer to evict?

**Cause.** The audit logger in `batch` writes logs to an emptyDir with no sizeLimit. The node hits DiskPressure and the kubelet evicts other pods. Those other pods are the symptom, not the writer.

**Change.** Put a sizeLimit on that emptyDir, and log to stdout with rotation. Eviction order prefers pods over their requests and BestEffort pods, which is why the victims look unrelated.

**Guard.** This service cannot fill a node disk with an emptyDir.

**Do not.** Raise eviction thresholds and leave the emptyDir uncapped.

## 1200

**Question.** The audit logger in namespace identity: unrelated pods are evicted. One container writes logs to emptyDir without a sizeLimit and the node hits DiskPressure. Whose quota protects the node, and which pods does the kubelet prefer to evict?

**Cause.** The audit logger in `identity` writes logs to an emptyDir with no sizeLimit. The node hits DiskPressure and the kubelet evicts other pods. Those other pods are the symptom, not the writer.

**Change.** Put a sizeLimit on that emptyDir, and log to stdout with rotation. Eviction order prefers pods over their requests and BestEffort pods, which is why the victims look unrelated.

**Guard.** This service cannot fill a node disk with an emptyDir.

**Do not.** Raise eviction thresholds and leave the emptyDir uncapped.

## 1201

**Question.** The pdf renderer in namespace prod: unrelated pods are evicted. One container writes logs to emptyDir without a sizeLimit and the node hits DiskPressure. Whose quota protects the node, and which pods does the kubelet prefer to evict?

**Cause.** The pdf renderer in `prod` writes logs to an emptyDir with no sizeLimit. The node hits DiskPressure and the kubelet evicts other pods. Those other pods are the symptom, not the writer.

**Change.** Put a sizeLimit on that emptyDir, and log to stdout with rotation. Eviction order prefers pods over their requests and BestEffort pods, which is why the victims look unrelated.

**Guard.** This service cannot fill a node disk with an emptyDir.

**Do not.** Raise eviction thresholds and leave the emptyDir uncapped.

## 1202

**Question.** The pdf renderer in namespace payments: unrelated pods are evicted. One container writes logs to emptyDir without a sizeLimit and the node hits DiskPressure. Whose quota protects the node, and which pods does the kubelet prefer to evict?

**Cause.** The pdf renderer in `payments` writes logs to an emptyDir with no sizeLimit. The node hits DiskPressure and the kubelet evicts other pods. Those other pods are the symptom, not the writer.

**Change.** Put a sizeLimit on that emptyDir, and log to stdout with rotation. Eviction order prefers pods over their requests and BestEffort pods, which is why the victims look unrelated.

**Guard.** This service cannot fill a node disk with an emptyDir.

**Do not.** Raise eviction thresholds and leave the emptyDir uncapped.

## 1203

**Question.** The pdf renderer in namespace edge: unrelated pods are evicted. One container writes logs to emptyDir without a sizeLimit and the node hits DiskPressure. Whose quota protects the node, and which pods does the kubelet prefer to evict?

**Cause.** The pdf renderer in `edge` writes logs to an emptyDir with no sizeLimit. The node hits DiskPressure and the kubelet evicts other pods. Those other pods are the symptom, not the writer.

**Change.** Put a sizeLimit on that emptyDir, and log to stdout with rotation. Eviction order prefers pods over their requests and BestEffort pods, which is why the victims look unrelated.

**Guard.** This service cannot fill a node disk with an emptyDir.

**Do not.** Raise eviction thresholds and leave the emptyDir uncapped.

## 1204

**Question.** The pdf renderer in namespace batch: unrelated pods are evicted. One container writes logs to emptyDir without a sizeLimit and the node hits DiskPressure. Whose quota protects the node, and which pods does the kubelet prefer to evict?

**Cause.** The pdf renderer in `batch` writes logs to an emptyDir with no sizeLimit. The node hits DiskPressure and the kubelet evicts other pods. Those other pods are the symptom, not the writer.

**Change.** Put a sizeLimit on that emptyDir, and log to stdout with rotation. Eviction order prefers pods over their requests and BestEffort pods, which is why the victims look unrelated.

**Guard.** This service cannot fill a node disk with an emptyDir.

**Do not.** Raise eviction thresholds and leave the emptyDir uncapped.

## 1205

**Question.** The pdf renderer in namespace identity: unrelated pods are evicted. One container writes logs to emptyDir without a sizeLimit and the node hits DiskPressure. Whose quota protects the node, and which pods does the kubelet prefer to evict?

**Cause.** The pdf renderer in `identity` writes logs to an emptyDir with no sizeLimit. The node hits DiskPressure and the kubelet evicts other pods. Those other pods are the symptom, not the writer.

**Change.** Put a sizeLimit on that emptyDir, and log to stdout with rotation. Eviction order prefers pods over their requests and BestEffort pods, which is why the victims look unrelated.

**Guard.** This service cannot fill a node disk with an emptyDir.

**Do not.** Raise eviction thresholds and leave the emptyDir uncapped.

## 1206

**Question.** The catalog API in namespace prod: unrelated pods are evicted. One container writes logs to emptyDir without a sizeLimit and the node hits DiskPressure. Whose quota protects the node, and which pods does the kubelet prefer to evict?

**Cause.** The catalog API in `prod` writes logs to an emptyDir with no sizeLimit. The node hits DiskPressure and the kubelet evicts other pods. Those other pods are the symptom, not the writer.

**Change.** Put a sizeLimit on that emptyDir, and log to stdout with rotation. Eviction order prefers pods over their requests and BestEffort pods, which is why the victims look unrelated.

**Guard.** This service cannot fill a node disk with an emptyDir.

**Do not.** Raise eviction thresholds and leave the emptyDir uncapped.

## 1207

**Question.** The catalog API in namespace payments: unrelated pods are evicted. One container writes logs to emptyDir without a sizeLimit and the node hits DiskPressure. Whose quota protects the node, and which pods does the kubelet prefer to evict?

**Cause.** The catalog API in `payments` writes logs to an emptyDir with no sizeLimit. The node hits DiskPressure and the kubelet evicts other pods. Those other pods are the symptom, not the writer.

**Change.** Put a sizeLimit on that emptyDir, and log to stdout with rotation. Eviction order prefers pods over their requests and BestEffort pods, which is why the victims look unrelated.

**Guard.** This service cannot fill a node disk with an emptyDir.

**Do not.** Raise eviction thresholds and leave the emptyDir uncapped.

## 1208

**Question.** The catalog API in namespace edge: unrelated pods are evicted. One container writes logs to emptyDir without a sizeLimit and the node hits DiskPressure. Whose quota protects the node, and which pods does the kubelet prefer to evict?

**Cause.** The catalog API in `edge` writes logs to an emptyDir with no sizeLimit. The node hits DiskPressure and the kubelet evicts other pods. Those other pods are the symptom, not the writer.

**Change.** Put a sizeLimit on that emptyDir, and log to stdout with rotation. Eviction order prefers pods over their requests and BestEffort pods, which is why the victims look unrelated.

**Guard.** This service cannot fill a node disk with an emptyDir.

**Do not.** Raise eviction thresholds and leave the emptyDir uncapped.

## 1209

**Question.** The catalog API in namespace batch: unrelated pods are evicted. One container writes logs to emptyDir without a sizeLimit and the node hits DiskPressure. Whose quota protects the node, and which pods does the kubelet prefer to evict?

**Cause.** The catalog API in `batch` writes logs to an emptyDir with no sizeLimit. The node hits DiskPressure and the kubelet evicts other pods. Those other pods are the symptom, not the writer.

**Change.** Put a sizeLimit on that emptyDir, and log to stdout with rotation. Eviction order prefers pods over their requests and BestEffort pods, which is why the victims look unrelated.

**Guard.** This service cannot fill a node disk with an emptyDir.

**Do not.** Raise eviction thresholds and leave the emptyDir uncapped.

## 1210

**Question.** The catalog API in namespace identity: unrelated pods are evicted. One container writes logs to emptyDir without a sizeLimit and the node hits DiskPressure. Whose quota protects the node, and which pods does the kubelet prefer to evict?

**Cause.** The catalog API in `identity` writes logs to an emptyDir with no sizeLimit. The node hits DiskPressure and the kubelet evicts other pods. Those other pods are the symptom, not the writer.

**Change.** Put a sizeLimit on that emptyDir, and log to stdout with rotation. Eviction order prefers pods over their requests and BestEffort pods, which is why the victims look unrelated.

**Guard.** This service cannot fill a node disk with an emptyDir.

**Do not.** Raise eviction thresholds and leave the emptyDir uncapped.

## 1211

**Question.** The checkout API in namespace prod: a rollback does not restore the previous behavior. The bug was in a ConfigMap edited in place, and the Deployment revision only changed the image. What has to be in the pod template for undo to bring the old config back?

**Cause.** The checkout API in `prod` was rolled back and the behavior did not return. The bug was a ConfigMap edited in place. The Deployment revision only changed the image, so undo restored the image and left the edited ConfigMap.

**Change.** Put the config in the pod template: a new ConfigMap name or a hash annotation. Then a revision contains the config. Edit-in-place will keep failing rollback.

**Guard.** A rollback test includes the config, not only the image tag.

**Do not.** Undo a second time. The ConfigMap is still the edited one.

## 1212

**Question.** The checkout API in namespace payments: a rollback does not restore the previous behavior. The bug was in a ConfigMap edited in place, and the Deployment revision only changed the image. What has to be in the pod template for undo to bring the old config back?

**Cause.** The checkout API in `payments` was rolled back and the behavior did not return. The bug was a ConfigMap edited in place. The Deployment revision only changed the image, so undo restored the image and left the edited ConfigMap.

**Change.** Put the config in the pod template: a new ConfigMap name or a hash annotation. Then a revision contains the config. Edit-in-place will keep failing rollback.

**Guard.** A rollback test includes the config, not only the image tag.

**Do not.** Undo a second time. The ConfigMap is still the edited one.

## 1213

**Question.** The checkout API in namespace edge: a rollback does not restore the previous behavior. The bug was in a ConfigMap edited in place, and the Deployment revision only changed the image. What has to be in the pod template for undo to bring the old config back?

**Cause.** The checkout API in `edge` was rolled back and the behavior did not return. The bug was a ConfigMap edited in place. The Deployment revision only changed the image, so undo restored the image and left the edited ConfigMap.

**Change.** Put the config in the pod template: a new ConfigMap name or a hash annotation. Then a revision contains the config. Edit-in-place will keep failing rollback.

**Guard.** A rollback test includes the config, not only the image tag.

**Do not.** Undo a second time. The ConfigMap is still the edited one.

## 1214

**Question.** The checkout API in namespace batch: a rollback does not restore the previous behavior. The bug was in a ConfigMap edited in place, and the Deployment revision only changed the image. What has to be in the pod template for undo to bring the old config back?

**Cause.** The checkout API in `batch` was rolled back and the behavior did not return. The bug was a ConfigMap edited in place. The Deployment revision only changed the image, so undo restored the image and left the edited ConfigMap.

**Change.** Put the config in the pod template: a new ConfigMap name or a hash annotation. Then a revision contains the config. Edit-in-place will keep failing rollback.

**Guard.** A rollback test includes the config, not only the image tag.

**Do not.** Undo a second time. The ConfigMap is still the edited one.

## 1215

**Question.** The checkout API in namespace identity: a rollback does not restore the previous behavior. The bug was in a ConfigMap edited in place, and the Deployment revision only changed the image. What has to be in the pod template for undo to bring the old config back?

**Cause.** The checkout API in `identity` was rolled back and the behavior did not return. The bug was a ConfigMap edited in place. The Deployment revision only changed the image, so undo restored the image and left the edited ConfigMap.

**Change.** Put the config in the pod template: a new ConfigMap name or a hash annotation. Then a revision contains the config. Edit-in-place will keep failing rollback.

**Guard.** A rollback test includes the config, not only the image tag.

**Do not.** Undo a second time. The ConfigMap is still the edited one.

## 1216

**Question.** The invoice worker in namespace prod: a rollback does not restore the previous behavior. The bug was in a ConfigMap edited in place, and the Deployment revision only changed the image. What has to be in the pod template for undo to bring the old config back?

**Cause.** The invoice worker in `prod` was rolled back and the behavior did not return. The bug was a ConfigMap edited in place. The Deployment revision only changed the image, so undo restored the image and left the edited ConfigMap.

**Change.** Put the config in the pod template: a new ConfigMap name or a hash annotation. Then a revision contains the config. Edit-in-place will keep failing rollback.

**Guard.** A rollback test includes the config, not only the image tag.

**Do not.** Undo a second time. The ConfigMap is still the edited one.

## 1217

**Question.** The invoice worker in namespace payments: a rollback does not restore the previous behavior. The bug was in a ConfigMap edited in place, and the Deployment revision only changed the image. What has to be in the pod template for undo to bring the old config back?

**Cause.** The invoice worker in `payments` was rolled back and the behavior did not return. The bug was a ConfigMap edited in place. The Deployment revision only changed the image, so undo restored the image and left the edited ConfigMap.

**Change.** Put the config in the pod template: a new ConfigMap name or a hash annotation. Then a revision contains the config. Edit-in-place will keep failing rollback.

**Guard.** A rollback test includes the config, not only the image tag.

**Do not.** Undo a second time. The ConfigMap is still the edited one.

## 1218

**Question.** The invoice worker in namespace edge: a rollback does not restore the previous behavior. The bug was in a ConfigMap edited in place, and the Deployment revision only changed the image. What has to be in the pod template for undo to bring the old config back?

**Cause.** The invoice worker in `edge` was rolled back and the behavior did not return. The bug was a ConfigMap edited in place. The Deployment revision only changed the image, so undo restored the image and left the edited ConfigMap.

**Change.** Put the config in the pod template: a new ConfigMap name or a hash annotation. Then a revision contains the config. Edit-in-place will keep failing rollback.

**Guard.** A rollback test includes the config, not only the image tag.

**Do not.** Undo a second time. The ConfigMap is still the edited one.

## 1219

**Question.** The invoice worker in namespace batch: a rollback does not restore the previous behavior. The bug was in a ConfigMap edited in place, and the Deployment revision only changed the image. What has to be in the pod template for undo to bring the old config back?

**Cause.** The invoice worker in `batch` was rolled back and the behavior did not return. The bug was a ConfigMap edited in place. The Deployment revision only changed the image, so undo restored the image and left the edited ConfigMap.

**Change.** Put the config in the pod template: a new ConfigMap name or a hash annotation. Then a revision contains the config. Edit-in-place will keep failing rollback.

**Guard.** A rollback test includes the config, not only the image tag.

**Do not.** Undo a second time. The ConfigMap is still the edited one.

## 1220

**Question.** The invoice worker in namespace identity: a rollback does not restore the previous behavior. The bug was in a ConfigMap edited in place, and the Deployment revision only changed the image. What has to be in the pod template for undo to bring the old config back?

**Cause.** The invoice worker in `identity` was rolled back and the behavior did not return. The bug was a ConfigMap edited in place. The Deployment revision only changed the image, so undo restored the image and left the edited ConfigMap.

**Change.** Put the config in the pod template: a new ConfigMap name or a hash annotation. Then a revision contains the config. Edit-in-place will keep failing rollback.

**Guard.** A rollback test includes the config, not only the image tag.

**Do not.** Undo a second time. The ConfigMap is still the edited one.

## 1221

**Question.** The session service in namespace prod: a rollback does not restore the previous behavior. The bug was in a ConfigMap edited in place, and the Deployment revision only changed the image. What has to be in the pod template for undo to bring the old config back?

**Cause.** The session service in `prod` was rolled back and the behavior did not return. The bug was a ConfigMap edited in place. The Deployment revision only changed the image, so undo restored the image and left the edited ConfigMap.

**Change.** Put the config in the pod template: a new ConfigMap name or a hash annotation. Then a revision contains the config. Edit-in-place will keep failing rollback.

**Guard.** A rollback test includes the config, not only the image tag.

**Do not.** Undo a second time. The ConfigMap is still the edited one.

## 1222

**Question.** The session service in namespace payments: a rollback does not restore the previous behavior. The bug was in a ConfigMap edited in place, and the Deployment revision only changed the image. What has to be in the pod template for undo to bring the old config back?

**Cause.** The session service in `payments` was rolled back and the behavior did not return. The bug was a ConfigMap edited in place. The Deployment revision only changed the image, so undo restored the image and left the edited ConfigMap.

**Change.** Put the config in the pod template: a new ConfigMap name or a hash annotation. Then a revision contains the config. Edit-in-place will keep failing rollback.

**Guard.** A rollback test includes the config, not only the image tag.

**Do not.** Undo a second time. The ConfigMap is still the edited one.

## 1223

**Question.** The session service in namespace edge: a rollback does not restore the previous behavior. The bug was in a ConfigMap edited in place, and the Deployment revision only changed the image. What has to be in the pod template for undo to bring the old config back?

**Cause.** The session service in `edge` was rolled back and the behavior did not return. The bug was a ConfigMap edited in place. The Deployment revision only changed the image, so undo restored the image and left the edited ConfigMap.

**Change.** Put the config in the pod template: a new ConfigMap name or a hash annotation. Then a revision contains the config. Edit-in-place will keep failing rollback.

**Guard.** A rollback test includes the config, not only the image tag.

**Do not.** Undo a second time. The ConfigMap is still the edited one.

## 1224

**Question.** The session service in namespace batch: a rollback does not restore the previous behavior. The bug was in a ConfigMap edited in place, and the Deployment revision only changed the image. What has to be in the pod template for undo to bring the old config back?

**Cause.** The session service in `batch` was rolled back and the behavior did not return. The bug was a ConfigMap edited in place. The Deployment revision only changed the image, so undo restored the image and left the edited ConfigMap.

**Change.** Put the config in the pod template: a new ConfigMap name or a hash annotation. Then a revision contains the config. Edit-in-place will keep failing rollback.

**Guard.** A rollback test includes the config, not only the image tag.

**Do not.** Undo a second time. The ConfigMap is still the edited one.

## 1225

**Question.** The session service in namespace identity: a rollback does not restore the previous behavior. The bug was in a ConfigMap edited in place, and the Deployment revision only changed the image. What has to be in the pod template for undo to bring the old config back?

**Cause.** The session service in `identity` was rolled back and the behavior did not return. The bug was a ConfigMap edited in place. The Deployment revision only changed the image, so undo restored the image and left the edited ConfigMap.

**Change.** Put the config in the pod template: a new ConfigMap name or a hash annotation. Then a revision contains the config. Edit-in-place will keep failing rollback.

**Guard.** A rollback test includes the config, not only the image tag.

**Do not.** Undo a second time. The ConfigMap is still the edited one.

## 1226

**Question.** The search indexer in namespace prod: a rollback does not restore the previous behavior. The bug was in a ConfigMap edited in place, and the Deployment revision only changed the image. What has to be in the pod template for undo to bring the old config back?

**Cause.** The search indexer in `prod` was rolled back and the behavior did not return. The bug was a ConfigMap edited in place. The Deployment revision only changed the image, so undo restored the image and left the edited ConfigMap.

**Change.** Put the config in the pod template: a new ConfigMap name or a hash annotation. Then a revision contains the config. Edit-in-place will keep failing rollback.

**Guard.** A rollback test includes the config, not only the image tag.

**Do not.** Undo a second time. The ConfigMap is still the edited one.

## 1227

**Question.** The search indexer in namespace payments: a rollback does not restore the previous behavior. The bug was in a ConfigMap edited in place, and the Deployment revision only changed the image. What has to be in the pod template for undo to bring the old config back?

**Cause.** The search indexer in `payments` was rolled back and the behavior did not return. The bug was a ConfigMap edited in place. The Deployment revision only changed the image, so undo restored the image and left the edited ConfigMap.

**Change.** Put the config in the pod template: a new ConfigMap name or a hash annotation. Then a revision contains the config. Edit-in-place will keep failing rollback.

**Guard.** A rollback test includes the config, not only the image tag.

**Do not.** Undo a second time. The ConfigMap is still the edited one.

## 1228

**Question.** The search indexer in namespace edge: a rollback does not restore the previous behavior. The bug was in a ConfigMap edited in place, and the Deployment revision only changed the image. What has to be in the pod template for undo to bring the old config back?

**Cause.** The search indexer in `edge` was rolled back and the behavior did not return. The bug was a ConfigMap edited in place. The Deployment revision only changed the image, so undo restored the image and left the edited ConfigMap.

**Change.** Put the config in the pod template: a new ConfigMap name or a hash annotation. Then a revision contains the config. Edit-in-place will keep failing rollback.

**Guard.** A rollback test includes the config, not only the image tag.

**Do not.** Undo a second time. The ConfigMap is still the edited one.

## 1229

**Question.** The search indexer in namespace batch: a rollback does not restore the previous behavior. The bug was in a ConfigMap edited in place, and the Deployment revision only changed the image. What has to be in the pod template for undo to bring the old config back?

**Cause.** The search indexer in `batch` was rolled back and the behavior did not return. The bug was a ConfigMap edited in place. The Deployment revision only changed the image, so undo restored the image and left the edited ConfigMap.

**Change.** Put the config in the pod template: a new ConfigMap name or a hash annotation. Then a revision contains the config. Edit-in-place will keep failing rollback.

**Guard.** A rollback test includes the config, not only the image tag.

**Do not.** Undo a second time. The ConfigMap is still the edited one.

## 1230

**Question.** The search indexer in namespace identity: a rollback does not restore the previous behavior. The bug was in a ConfigMap edited in place, and the Deployment revision only changed the image. What has to be in the pod template for undo to bring the old config back?

**Cause.** The search indexer in `identity` was rolled back and the behavior did not return. The bug was a ConfigMap edited in place. The Deployment revision only changed the image, so undo restored the image and left the edited ConfigMap.

**Change.** Put the config in the pod template: a new ConfigMap name or a hash annotation. Then a revision contains the config. Edit-in-place will keep failing rollback.

**Guard.** A rollback test includes the config, not only the image tag.

**Do not.** Undo a second time. The ConfigMap is still the edited one.

## 1231

**Question.** The webhook receiver in namespace prod: a rollback does not restore the previous behavior. The bug was in a ConfigMap edited in place, and the Deployment revision only changed the image. What has to be in the pod template for undo to bring the old config back?

**Cause.** The webhook receiver in `prod` was rolled back and the behavior did not return. The bug was a ConfigMap edited in place. The Deployment revision only changed the image, so undo restored the image and left the edited ConfigMap.

**Change.** Put the config in the pod template: a new ConfigMap name or a hash annotation. Then a revision contains the config. Edit-in-place will keep failing rollback.

**Guard.** A rollback test includes the config, not only the image tag.

**Do not.** Undo a second time. The ConfigMap is still the edited one.

## 1232

**Question.** The webhook receiver in namespace payments: a rollback does not restore the previous behavior. The bug was in a ConfigMap edited in place, and the Deployment revision only changed the image. What has to be in the pod template for undo to bring the old config back?

**Cause.** The webhook receiver in `payments` was rolled back and the behavior did not return. The bug was a ConfigMap edited in place. The Deployment revision only changed the image, so undo restored the image and left the edited ConfigMap.

**Change.** Put the config in the pod template: a new ConfigMap name or a hash annotation. Then a revision contains the config. Edit-in-place will keep failing rollback.

**Guard.** A rollback test includes the config, not only the image tag.

**Do not.** Undo a second time. The ConfigMap is still the edited one.

## 1233

**Question.** The webhook receiver in namespace edge: a rollback does not restore the previous behavior. The bug was in a ConfigMap edited in place, and the Deployment revision only changed the image. What has to be in the pod template for undo to bring the old config back?

**Cause.** The webhook receiver in `edge` was rolled back and the behavior did not return. The bug was a ConfigMap edited in place. The Deployment revision only changed the image, so undo restored the image and left the edited ConfigMap.

**Change.** Put the config in the pod template: a new ConfigMap name or a hash annotation. Then a revision contains the config. Edit-in-place will keep failing rollback.

**Guard.** A rollback test includes the config, not only the image tag.

**Do not.** Undo a second time. The ConfigMap is still the edited one.

## 1234

**Question.** The webhook receiver in namespace batch: a rollback does not restore the previous behavior. The bug was in a ConfigMap edited in place, and the Deployment revision only changed the image. What has to be in the pod template for undo to bring the old config back?

**Cause.** The webhook receiver in `batch` was rolled back and the behavior did not return. The bug was a ConfigMap edited in place. The Deployment revision only changed the image, so undo restored the image and left the edited ConfigMap.

**Change.** Put the config in the pod template: a new ConfigMap name or a hash annotation. Then a revision contains the config. Edit-in-place will keep failing rollback.

**Guard.** A rollback test includes the config, not only the image tag.

**Do not.** Undo a second time. The ConfigMap is still the edited one.

## 1235

**Question.** The webhook receiver in namespace identity: a rollback does not restore the previous behavior. The bug was in a ConfigMap edited in place, and the Deployment revision only changed the image. What has to be in the pod template for undo to bring the old config back?

**Cause.** The webhook receiver in `identity` was rolled back and the behavior did not return. The bug was a ConfigMap edited in place. The Deployment revision only changed the image, so undo restored the image and left the edited ConfigMap.

**Change.** Put the config in the pod template: a new ConfigMap name or a hash annotation. Then a revision contains the config. Edit-in-place will keep failing rollback.

**Guard.** A rollback test includes the config, not only the image tag.

**Do not.** Undo a second time. The ConfigMap is still the edited one.

## 1236

**Question.** The report exporter in namespace prod: a rollback does not restore the previous behavior. The bug was in a ConfigMap edited in place, and the Deployment revision only changed the image. What has to be in the pod template for undo to bring the old config back?

**Cause.** The report exporter in `prod` was rolled back and the behavior did not return. The bug was a ConfigMap edited in place. The Deployment revision only changed the image, so undo restored the image and left the edited ConfigMap.

**Change.** Put the config in the pod template: a new ConfigMap name or a hash annotation. Then a revision contains the config. Edit-in-place will keep failing rollback.

**Guard.** A rollback test includes the config, not only the image tag.

**Do not.** Undo a second time. The ConfigMap is still the edited one.

## 1237

**Question.** The report exporter in namespace payments: a rollback does not restore the previous behavior. The bug was in a ConfigMap edited in place, and the Deployment revision only changed the image. What has to be in the pod template for undo to bring the old config back?

**Cause.** The report exporter in `payments` was rolled back and the behavior did not return. The bug was a ConfigMap edited in place. The Deployment revision only changed the image, so undo restored the image and left the edited ConfigMap.

**Change.** Put the config in the pod template: a new ConfigMap name or a hash annotation. Then a revision contains the config. Edit-in-place will keep failing rollback.

**Guard.** A rollback test includes the config, not only the image tag.

**Do not.** Undo a second time. The ConfigMap is still the edited one.

## 1238

**Question.** The report exporter in namespace edge: a rollback does not restore the previous behavior. The bug was in a ConfigMap edited in place, and the Deployment revision only changed the image. What has to be in the pod template for undo to bring the old config back?

**Cause.** The report exporter in `edge` was rolled back and the behavior did not return. The bug was a ConfigMap edited in place. The Deployment revision only changed the image, so undo restored the image and left the edited ConfigMap.

**Change.** Put the config in the pod template: a new ConfigMap name or a hash annotation. Then a revision contains the config. Edit-in-place will keep failing rollback.

**Guard.** A rollback test includes the config, not only the image tag.

**Do not.** Undo a second time. The ConfigMap is still the edited one.

## 1239

**Question.** The report exporter in namespace batch: a rollback does not restore the previous behavior. The bug was in a ConfigMap edited in place, and the Deployment revision only changed the image. What has to be in the pod template for undo to bring the old config back?

**Cause.** The report exporter in `batch` was rolled back and the behavior did not return. The bug was a ConfigMap edited in place. The Deployment revision only changed the image, so undo restored the image and left the edited ConfigMap.

**Change.** Put the config in the pod template: a new ConfigMap name or a hash annotation. Then a revision contains the config. Edit-in-place will keep failing rollback.

**Guard.** A rollback test includes the config, not only the image tag.

**Do not.** Undo a second time. The ConfigMap is still the edited one.

## 1240

**Question.** The report exporter in namespace identity: a rollback does not restore the previous behavior. The bug was in a ConfigMap edited in place, and the Deployment revision only changed the image. What has to be in the pod template for undo to bring the old config back?

**Cause.** The report exporter in `identity` was rolled back and the behavior did not return. The bug was a ConfigMap edited in place. The Deployment revision only changed the image, so undo restored the image and left the edited ConfigMap.

**Change.** Put the config in the pod template: a new ConfigMap name or a hash annotation. Then a revision contains the config. Edit-in-place will keep failing rollback.

**Guard.** A rollback test includes the config, not only the image tag.

**Do not.** Undo a second time. The ConfigMap is still the edited one.

## 1241

**Question.** The auth gateway in namespace prod: a rollback does not restore the previous behavior. The bug was in a ConfigMap edited in place, and the Deployment revision only changed the image. What has to be in the pod template for undo to bring the old config back?

**Cause.** The auth gateway in `prod` was rolled back and the behavior did not return. The bug was a ConfigMap edited in place. The Deployment revision only changed the image, so undo restored the image and left the edited ConfigMap.

**Change.** Put the config in the pod template: a new ConfigMap name or a hash annotation. Then a revision contains the config. Edit-in-place will keep failing rollback.

**Guard.** A rollback test includes the config, not only the image tag.

**Do not.** Undo a second time. The ConfigMap is still the edited one.

## 1242

**Question.** The auth gateway in namespace payments: a rollback does not restore the previous behavior. The bug was in a ConfigMap edited in place, and the Deployment revision only changed the image. What has to be in the pod template for undo to bring the old config back?

**Cause.** The auth gateway in `payments` was rolled back and the behavior did not return. The bug was a ConfigMap edited in place. The Deployment revision only changed the image, so undo restored the image and left the edited ConfigMap.

**Change.** Put the config in the pod template: a new ConfigMap name or a hash annotation. Then a revision contains the config. Edit-in-place will keep failing rollback.

**Guard.** A rollback test includes the config, not only the image tag.

**Do not.** Undo a second time. The ConfigMap is still the edited one.

## 1243

**Question.** The auth gateway in namespace edge: a rollback does not restore the previous behavior. The bug was in a ConfigMap edited in place, and the Deployment revision only changed the image. What has to be in the pod template for undo to bring the old config back?

**Cause.** The auth gateway in `edge` was rolled back and the behavior did not return. The bug was a ConfigMap edited in place. The Deployment revision only changed the image, so undo restored the image and left the edited ConfigMap.

**Change.** Put the config in the pod template: a new ConfigMap name or a hash annotation. Then a revision contains the config. Edit-in-place will keep failing rollback.

**Guard.** A rollback test includes the config, not only the image tag.

**Do not.** Undo a second time. The ConfigMap is still the edited one.

## 1244

**Question.** The auth gateway in namespace batch: a rollback does not restore the previous behavior. The bug was in a ConfigMap edited in place, and the Deployment revision only changed the image. What has to be in the pod template for undo to bring the old config back?

**Cause.** The auth gateway in `batch` was rolled back and the behavior did not return. The bug was a ConfigMap edited in place. The Deployment revision only changed the image, so undo restored the image and left the edited ConfigMap.

**Change.** Put the config in the pod template: a new ConfigMap name or a hash annotation. Then a revision contains the config. Edit-in-place will keep failing rollback.

**Guard.** A rollback test includes the config, not only the image tag.

**Do not.** Undo a second time. The ConfigMap is still the edited one.

## 1245

**Question.** The auth gateway in namespace identity: a rollback does not restore the previous behavior. The bug was in a ConfigMap edited in place, and the Deployment revision only changed the image. What has to be in the pod template for undo to bring the old config back?

**Cause.** The auth gateway in `identity` was rolled back and the behavior did not return. The bug was a ConfigMap edited in place. The Deployment revision only changed the image, so undo restored the image and left the edited ConfigMap.

**Change.** Put the config in the pod template: a new ConfigMap name or a hash annotation. Then a revision contains the config. Edit-in-place will keep failing rollback.

**Guard.** A rollback test includes the config, not only the image tag.

**Do not.** Undo a second time. The ConfigMap is still the edited one.

## 1246

**Question.** The image resizer in namespace prod: a rollback does not restore the previous behavior. The bug was in a ConfigMap edited in place, and the Deployment revision only changed the image. What has to be in the pod template for undo to bring the old config back?

**Cause.** The image resizer in `prod` was rolled back and the behavior did not return. The bug was a ConfigMap edited in place. The Deployment revision only changed the image, so undo restored the image and left the edited ConfigMap.

**Change.** Put the config in the pod template: a new ConfigMap name or a hash annotation. Then a revision contains the config. Edit-in-place will keep failing rollback.

**Guard.** A rollback test includes the config, not only the image tag.

**Do not.** Undo a second time. The ConfigMap is still the edited one.

## 1247

**Question.** The image resizer in namespace payments: a rollback does not restore the previous behavior. The bug was in a ConfigMap edited in place, and the Deployment revision only changed the image. What has to be in the pod template for undo to bring the old config back?

**Cause.** The image resizer in `payments` was rolled back and the behavior did not return. The bug was a ConfigMap edited in place. The Deployment revision only changed the image, so undo restored the image and left the edited ConfigMap.

**Change.** Put the config in the pod template: a new ConfigMap name or a hash annotation. Then a revision contains the config. Edit-in-place will keep failing rollback.

**Guard.** A rollback test includes the config, not only the image tag.

**Do not.** Undo a second time. The ConfigMap is still the edited one.

## 1248

**Question.** The image resizer in namespace edge: a rollback does not restore the previous behavior. The bug was in a ConfigMap edited in place, and the Deployment revision only changed the image. What has to be in the pod template for undo to bring the old config back?

**Cause.** The image resizer in `edge` was rolled back and the behavior did not return. The bug was a ConfigMap edited in place. The Deployment revision only changed the image, so undo restored the image and left the edited ConfigMap.

**Change.** Put the config in the pod template: a new ConfigMap name or a hash annotation. Then a revision contains the config. Edit-in-place will keep failing rollback.

**Guard.** A rollback test includes the config, not only the image tag.

**Do not.** Undo a second time. The ConfigMap is still the edited one.

## 1249

**Question.** The image resizer in namespace batch: a rollback does not restore the previous behavior. The bug was in a ConfigMap edited in place, and the Deployment revision only changed the image. What has to be in the pod template for undo to bring the old config back?

**Cause.** The image resizer in `batch` was rolled back and the behavior did not return. The bug was a ConfigMap edited in place. The Deployment revision only changed the image, so undo restored the image and left the edited ConfigMap.

**Change.** Put the config in the pod template: a new ConfigMap name or a hash annotation. Then a revision contains the config. Edit-in-place will keep failing rollback.

**Guard.** A rollback test includes the config, not only the image tag.

**Do not.** Undo a second time. The ConfigMap is still the edited one.

## 1250

**Question.** The image resizer in namespace identity: a rollback does not restore the previous behavior. The bug was in a ConfigMap edited in place, and the Deployment revision only changed the image. What has to be in the pod template for undo to bring the old config back?

**Cause.** The image resizer in `identity` was rolled back and the behavior did not return. The bug was a ConfigMap edited in place. The Deployment revision only changed the image, so undo restored the image and left the edited ConfigMap.

**Change.** Put the config in the pod template: a new ConfigMap name or a hash annotation. Then a revision contains the config. Edit-in-place will keep failing rollback.

**Guard.** A rollback test includes the config, not only the image tag.

**Do not.** Undo a second time. The ConfigMap is still the edited one.

## 1251

**Question.** The billing consumer in namespace prod: a rollback does not restore the previous behavior. The bug was in a ConfigMap edited in place, and the Deployment revision only changed the image. What has to be in the pod template for undo to bring the old config back?

**Cause.** The billing consumer in `prod` was rolled back and the behavior did not return. The bug was a ConfigMap edited in place. The Deployment revision only changed the image, so undo restored the image and left the edited ConfigMap.

**Change.** Put the config in the pod template: a new ConfigMap name or a hash annotation. Then a revision contains the config. Edit-in-place will keep failing rollback.

**Guard.** A rollback test includes the config, not only the image tag.

**Do not.** Undo a second time. The ConfigMap is still the edited one.

## 1252

**Question.** The billing consumer in namespace payments: a rollback does not restore the previous behavior. The bug was in a ConfigMap edited in place, and the Deployment revision only changed the image. What has to be in the pod template for undo to bring the old config back?

**Cause.** The billing consumer in `payments` was rolled back and the behavior did not return. The bug was a ConfigMap edited in place. The Deployment revision only changed the image, so undo restored the image and left the edited ConfigMap.

**Change.** Put the config in the pod template: a new ConfigMap name or a hash annotation. Then a revision contains the config. Edit-in-place will keep failing rollback.

**Guard.** A rollback test includes the config, not only the image tag.

**Do not.** Undo a second time. The ConfigMap is still the edited one.

## 1253

**Question.** The billing consumer in namespace edge: a rollback does not restore the previous behavior. The bug was in a ConfigMap edited in place, and the Deployment revision only changed the image. What has to be in the pod template for undo to bring the old config back?

**Cause.** The billing consumer in `edge` was rolled back and the behavior did not return. The bug was a ConfigMap edited in place. The Deployment revision only changed the image, so undo restored the image and left the edited ConfigMap.

**Change.** Put the config in the pod template: a new ConfigMap name or a hash annotation. Then a revision contains the config. Edit-in-place will keep failing rollback.

**Guard.** A rollback test includes the config, not only the image tag.

**Do not.** Undo a second time. The ConfigMap is still the edited one.

## 1254

**Question.** The billing consumer in namespace batch: a rollback does not restore the previous behavior. The bug was in a ConfigMap edited in place, and the Deployment revision only changed the image. What has to be in the pod template for undo to bring the old config back?

**Cause.** The billing consumer in `batch` was rolled back and the behavior did not return. The bug was a ConfigMap edited in place. The Deployment revision only changed the image, so undo restored the image and left the edited ConfigMap.

**Change.** Put the config in the pod template: a new ConfigMap name or a hash annotation. Then a revision contains the config. Edit-in-place will keep failing rollback.

**Guard.** A rollback test includes the config, not only the image tag.

**Do not.** Undo a second time. The ConfigMap is still the edited one.

## 1255

**Question.** The billing consumer in namespace identity: a rollback does not restore the previous behavior. The bug was in a ConfigMap edited in place, and the Deployment revision only changed the image. What has to be in the pod template for undo to bring the old config back?

**Cause.** The billing consumer in `identity` was rolled back and the behavior did not return. The bug was a ConfigMap edited in place. The Deployment revision only changed the image, so undo restored the image and left the edited ConfigMap.

**Change.** Put the config in the pod template: a new ConfigMap name or a hash annotation. Then a revision contains the config. Edit-in-place will keep failing rollback.

**Guard.** A rollback test includes the config, not only the image tag.

**Do not.** Undo a second time. The ConfigMap is still the edited one.

## 1256

**Question.** The notification sender in namespace prod: a rollback does not restore the previous behavior. The bug was in a ConfigMap edited in place, and the Deployment revision only changed the image. What has to be in the pod template for undo to bring the old config back?

**Cause.** The notification sender in `prod` was rolled back and the behavior did not return. The bug was a ConfigMap edited in place. The Deployment revision only changed the image, so undo restored the image and left the edited ConfigMap.

**Change.** Put the config in the pod template: a new ConfigMap name or a hash annotation. Then a revision contains the config. Edit-in-place will keep failing rollback.

**Guard.** A rollback test includes the config, not only the image tag.

**Do not.** Undo a second time. The ConfigMap is still the edited one.

## 1257

**Question.** The notification sender in namespace payments: a rollback does not restore the previous behavior. The bug was in a ConfigMap edited in place, and the Deployment revision only changed the image. What has to be in the pod template for undo to bring the old config back?

**Cause.** The notification sender in `payments` was rolled back and the behavior did not return. The bug was a ConfigMap edited in place. The Deployment revision only changed the image, so undo restored the image and left the edited ConfigMap.

**Change.** Put the config in the pod template: a new ConfigMap name or a hash annotation. Then a revision contains the config. Edit-in-place will keep failing rollback.

**Guard.** A rollback test includes the config, not only the image tag.

**Do not.** Undo a second time. The ConfigMap is still the edited one.

## 1258

**Question.** The notification sender in namespace edge: a rollback does not restore the previous behavior. The bug was in a ConfigMap edited in place, and the Deployment revision only changed the image. What has to be in the pod template for undo to bring the old config back?

**Cause.** The notification sender in `edge` was rolled back and the behavior did not return. The bug was a ConfigMap edited in place. The Deployment revision only changed the image, so undo restored the image and left the edited ConfigMap.

**Change.** Put the config in the pod template: a new ConfigMap name or a hash annotation. Then a revision contains the config. Edit-in-place will keep failing rollback.

**Guard.** A rollback test includes the config, not only the image tag.

**Do not.** Undo a second time. The ConfigMap is still the edited one.

## 1259

**Question.** The notification sender in namespace batch: a rollback does not restore the previous behavior. The bug was in a ConfigMap edited in place, and the Deployment revision only changed the image. What has to be in the pod template for undo to bring the old config back?

**Cause.** The notification sender in `batch` was rolled back and the behavior did not return. The bug was a ConfigMap edited in place. The Deployment revision only changed the image, so undo restored the image and left the edited ConfigMap.

**Change.** Put the config in the pod template: a new ConfigMap name or a hash annotation. Then a revision contains the config. Edit-in-place will keep failing rollback.

**Guard.** A rollback test includes the config, not only the image tag.

**Do not.** Undo a second time. The ConfigMap is still the edited one.

## 1260

**Question.** The notification sender in namespace identity: a rollback does not restore the previous behavior. The bug was in a ConfigMap edited in place, and the Deployment revision only changed the image. What has to be in the pod template for undo to bring the old config back?

**Cause.** The notification sender in `identity` was rolled back and the behavior did not return. The bug was a ConfigMap edited in place. The Deployment revision only changed the image, so undo restored the image and left the edited ConfigMap.

**Change.** Put the config in the pod template: a new ConfigMap name or a hash annotation. Then a revision contains the config. Edit-in-place will keep failing rollback.

**Guard.** A rollback test includes the config, not only the image tag.

**Do not.** Undo a second time. The ConfigMap is still the edited one.

## 1261

**Question.** The graphql gateway in namespace prod: a rollback does not restore the previous behavior. The bug was in a ConfigMap edited in place, and the Deployment revision only changed the image. What has to be in the pod template for undo to bring the old config back?

**Cause.** The graphql gateway in `prod` was rolled back and the behavior did not return. The bug was a ConfigMap edited in place. The Deployment revision only changed the image, so undo restored the image and left the edited ConfigMap.

**Change.** Put the config in the pod template: a new ConfigMap name or a hash annotation. Then a revision contains the config. Edit-in-place will keep failing rollback.

**Guard.** A rollback test includes the config, not only the image tag.

**Do not.** Undo a second time. The ConfigMap is still the edited one.

## 1262

**Question.** The graphql gateway in namespace payments: a rollback does not restore the previous behavior. The bug was in a ConfigMap edited in place, and the Deployment revision only changed the image. What has to be in the pod template for undo to bring the old config back?

**Cause.** The graphql gateway in `payments` was rolled back and the behavior did not return. The bug was a ConfigMap edited in place. The Deployment revision only changed the image, so undo restored the image and left the edited ConfigMap.

**Change.** Put the config in the pod template: a new ConfigMap name or a hash annotation. Then a revision contains the config. Edit-in-place will keep failing rollback.

**Guard.** A rollback test includes the config, not only the image tag.

**Do not.** Undo a second time. The ConfigMap is still the edited one.

## 1263

**Question.** The graphql gateway in namespace edge: a rollback does not restore the previous behavior. The bug was in a ConfigMap edited in place, and the Deployment revision only changed the image. What has to be in the pod template for undo to bring the old config back?

**Cause.** The graphql gateway in `edge` was rolled back and the behavior did not return. The bug was a ConfigMap edited in place. The Deployment revision only changed the image, so undo restored the image and left the edited ConfigMap.

**Change.** Put the config in the pod template: a new ConfigMap name or a hash annotation. Then a revision contains the config. Edit-in-place will keep failing rollback.

**Guard.** A rollback test includes the config, not only the image tag.

**Do not.** Undo a second time. The ConfigMap is still the edited one.

## 1264

**Question.** The graphql gateway in namespace batch: a rollback does not restore the previous behavior. The bug was in a ConfigMap edited in place, and the Deployment revision only changed the image. What has to be in the pod template for undo to bring the old config back?

**Cause.** The graphql gateway in `batch` was rolled back and the behavior did not return. The bug was a ConfigMap edited in place. The Deployment revision only changed the image, so undo restored the image and left the edited ConfigMap.

**Change.** Put the config in the pod template: a new ConfigMap name or a hash annotation. Then a revision contains the config. Edit-in-place will keep failing rollback.

**Guard.** A rollback test includes the config, not only the image tag.

**Do not.** Undo a second time. The ConfigMap is still the edited one.

## 1265

**Question.** The graphql gateway in namespace identity: a rollback does not restore the previous behavior. The bug was in a ConfigMap edited in place, and the Deployment revision only changed the image. What has to be in the pod template for undo to bring the old config back?

**Cause.** The graphql gateway in `identity` was rolled back and the behavior did not return. The bug was a ConfigMap edited in place. The Deployment revision only changed the image, so undo restored the image and left the edited ConfigMap.

**Change.** Put the config in the pod template: a new ConfigMap name or a hash annotation. Then a revision contains the config. Edit-in-place will keep failing rollback.

**Guard.** A rollback test includes the config, not only the image tag.

**Do not.** Undo a second time. The ConfigMap is still the edited one.

## 1266

**Question.** The feature-flag service in namespace prod: a rollback does not restore the previous behavior. The bug was in a ConfigMap edited in place, and the Deployment revision only changed the image. What has to be in the pod template for undo to bring the old config back?

**Cause.** The feature-flag service in `prod` was rolled back and the behavior did not return. The bug was a ConfigMap edited in place. The Deployment revision only changed the image, so undo restored the image and left the edited ConfigMap.

**Change.** Put the config in the pod template: a new ConfigMap name or a hash annotation. Then a revision contains the config. Edit-in-place will keep failing rollback.

**Guard.** A rollback test includes the config, not only the image tag.

**Do not.** Undo a second time. The ConfigMap is still the edited one.

## 1267

**Question.** The feature-flag service in namespace payments: a rollback does not restore the previous behavior. The bug was in a ConfigMap edited in place, and the Deployment revision only changed the image. What has to be in the pod template for undo to bring the old config back?

**Cause.** The feature-flag service in `payments` was rolled back and the behavior did not return. The bug was a ConfigMap edited in place. The Deployment revision only changed the image, so undo restored the image and left the edited ConfigMap.

**Change.** Put the config in the pod template: a new ConfigMap name or a hash annotation. Then a revision contains the config. Edit-in-place will keep failing rollback.

**Guard.** A rollback test includes the config, not only the image tag.

**Do not.** Undo a second time. The ConfigMap is still the edited one.

## 1268

**Question.** The feature-flag service in namespace edge: a rollback does not restore the previous behavior. The bug was in a ConfigMap edited in place, and the Deployment revision only changed the image. What has to be in the pod template for undo to bring the old config back?

**Cause.** The feature-flag service in `edge` was rolled back and the behavior did not return. The bug was a ConfigMap edited in place. The Deployment revision only changed the image, so undo restored the image and left the edited ConfigMap.

**Change.** Put the config in the pod template: a new ConfigMap name or a hash annotation. Then a revision contains the config. Edit-in-place will keep failing rollback.

**Guard.** A rollback test includes the config, not only the image tag.

**Do not.** Undo a second time. The ConfigMap is still the edited one.

## 1269

**Question.** The feature-flag service in namespace batch: a rollback does not restore the previous behavior. The bug was in a ConfigMap edited in place, and the Deployment revision only changed the image. What has to be in the pod template for undo to bring the old config back?

**Cause.** The feature-flag service in `batch` was rolled back and the behavior did not return. The bug was a ConfigMap edited in place. The Deployment revision only changed the image, so undo restored the image and left the edited ConfigMap.

**Change.** Put the config in the pod template: a new ConfigMap name or a hash annotation. Then a revision contains the config. Edit-in-place will keep failing rollback.

**Guard.** A rollback test includes the config, not only the image tag.

**Do not.** Undo a second time. The ConfigMap is still the edited one.

## 1270

**Question.** The feature-flag service in namespace identity: a rollback does not restore the previous behavior. The bug was in a ConfigMap edited in place, and the Deployment revision only changed the image. What has to be in the pod template for undo to bring the old config back?

**Cause.** The feature-flag service in `identity` was rolled back and the behavior did not return. The bug was a ConfigMap edited in place. The Deployment revision only changed the image, so undo restored the image and left the edited ConfigMap.

**Change.** Put the config in the pod template: a new ConfigMap name or a hash annotation. Then a revision contains the config. Edit-in-place will keep failing rollback.

**Guard.** A rollback test includes the config, not only the image tag.

**Do not.** Undo a second time. The ConfigMap is still the edited one.

## 1271

**Question.** The audit logger in namespace prod: a rollback does not restore the previous behavior. The bug was in a ConfigMap edited in place, and the Deployment revision only changed the image. What has to be in the pod template for undo to bring the old config back?

**Cause.** The audit logger in `prod` was rolled back and the behavior did not return. The bug was a ConfigMap edited in place. The Deployment revision only changed the image, so undo restored the image and left the edited ConfigMap.

**Change.** Put the config in the pod template: a new ConfigMap name or a hash annotation. Then a revision contains the config. Edit-in-place will keep failing rollback.

**Guard.** A rollback test includes the config, not only the image tag.

**Do not.** Undo a second time. The ConfigMap is still the edited one.

## 1272

**Question.** The audit logger in namespace payments: a rollback does not restore the previous behavior. The bug was in a ConfigMap edited in place, and the Deployment revision only changed the image. What has to be in the pod template for undo to bring the old config back?

**Cause.** The audit logger in `payments` was rolled back and the behavior did not return. The bug was a ConfigMap edited in place. The Deployment revision only changed the image, so undo restored the image and left the edited ConfigMap.

**Change.** Put the config in the pod template: a new ConfigMap name or a hash annotation. Then a revision contains the config. Edit-in-place will keep failing rollback.

**Guard.** A rollback test includes the config, not only the image tag.

**Do not.** Undo a second time. The ConfigMap is still the edited one.

## 1273

**Question.** The audit logger in namespace edge: a rollback does not restore the previous behavior. The bug was in a ConfigMap edited in place, and the Deployment revision only changed the image. What has to be in the pod template for undo to bring the old config back?

**Cause.** The audit logger in `edge` was rolled back and the behavior did not return. The bug was a ConfigMap edited in place. The Deployment revision only changed the image, so undo restored the image and left the edited ConfigMap.

**Change.** Put the config in the pod template: a new ConfigMap name or a hash annotation. Then a revision contains the config. Edit-in-place will keep failing rollback.

**Guard.** A rollback test includes the config, not only the image tag.

**Do not.** Undo a second time. The ConfigMap is still the edited one.

## 1274

**Question.** The audit logger in namespace batch: a rollback does not restore the previous behavior. The bug was in a ConfigMap edited in place, and the Deployment revision only changed the image. What has to be in the pod template for undo to bring the old config back?

**Cause.** The audit logger in `batch` was rolled back and the behavior did not return. The bug was a ConfigMap edited in place. The Deployment revision only changed the image, so undo restored the image and left the edited ConfigMap.

**Change.** Put the config in the pod template: a new ConfigMap name or a hash annotation. Then a revision contains the config. Edit-in-place will keep failing rollback.

**Guard.** A rollback test includes the config, not only the image tag.

**Do not.** Undo a second time. The ConfigMap is still the edited one.

## 1275

**Question.** The audit logger in namespace identity: a rollback does not restore the previous behavior. The bug was in a ConfigMap edited in place, and the Deployment revision only changed the image. What has to be in the pod template for undo to bring the old config back?

**Cause.** The audit logger in `identity` was rolled back and the behavior did not return. The bug was a ConfigMap edited in place. The Deployment revision only changed the image, so undo restored the image and left the edited ConfigMap.

**Change.** Put the config in the pod template: a new ConfigMap name or a hash annotation. Then a revision contains the config. Edit-in-place will keep failing rollback.

**Guard.** A rollback test includes the config, not only the image tag.

**Do not.** Undo a second time. The ConfigMap is still the edited one.

## 1276

**Question.** The pdf renderer in namespace prod: a rollback does not restore the previous behavior. The bug was in a ConfigMap edited in place, and the Deployment revision only changed the image. What has to be in the pod template for undo to bring the old config back?

**Cause.** The pdf renderer in `prod` was rolled back and the behavior did not return. The bug was a ConfigMap edited in place. The Deployment revision only changed the image, so undo restored the image and left the edited ConfigMap.

**Change.** Put the config in the pod template: a new ConfigMap name or a hash annotation. Then a revision contains the config. Edit-in-place will keep failing rollback.

**Guard.** A rollback test includes the config, not only the image tag.

**Do not.** Undo a second time. The ConfigMap is still the edited one.

## 1277

**Question.** The pdf renderer in namespace payments: a rollback does not restore the previous behavior. The bug was in a ConfigMap edited in place, and the Deployment revision only changed the image. What has to be in the pod template for undo to bring the old config back?

**Cause.** The pdf renderer in `payments` was rolled back and the behavior did not return. The bug was a ConfigMap edited in place. The Deployment revision only changed the image, so undo restored the image and left the edited ConfigMap.

**Change.** Put the config in the pod template: a new ConfigMap name or a hash annotation. Then a revision contains the config. Edit-in-place will keep failing rollback.

**Guard.** A rollback test includes the config, not only the image tag.

**Do not.** Undo a second time. The ConfigMap is still the edited one.

## 1278

**Question.** The pdf renderer in namespace edge: a rollback does not restore the previous behavior. The bug was in a ConfigMap edited in place, and the Deployment revision only changed the image. What has to be in the pod template for undo to bring the old config back?

**Cause.** The pdf renderer in `edge` was rolled back and the behavior did not return. The bug was a ConfigMap edited in place. The Deployment revision only changed the image, so undo restored the image and left the edited ConfigMap.

**Change.** Put the config in the pod template: a new ConfigMap name or a hash annotation. Then a revision contains the config. Edit-in-place will keep failing rollback.

**Guard.** A rollback test includes the config, not only the image tag.

**Do not.** Undo a second time. The ConfigMap is still the edited one.

## 1279

**Question.** The pdf renderer in namespace batch: a rollback does not restore the previous behavior. The bug was in a ConfigMap edited in place, and the Deployment revision only changed the image. What has to be in the pod template for undo to bring the old config back?

**Cause.** The pdf renderer in `batch` was rolled back and the behavior did not return. The bug was a ConfigMap edited in place. The Deployment revision only changed the image, so undo restored the image and left the edited ConfigMap.

**Change.** Put the config in the pod template: a new ConfigMap name or a hash annotation. Then a revision contains the config. Edit-in-place will keep failing rollback.

**Guard.** A rollback test includes the config, not only the image tag.

**Do not.** Undo a second time. The ConfigMap is still the edited one.

## 1280

**Question.** The pdf renderer in namespace identity: a rollback does not restore the previous behavior. The bug was in a ConfigMap edited in place, and the Deployment revision only changed the image. What has to be in the pod template for undo to bring the old config back?

**Cause.** The pdf renderer in `identity` was rolled back and the behavior did not return. The bug was a ConfigMap edited in place. The Deployment revision only changed the image, so undo restored the image and left the edited ConfigMap.

**Change.** Put the config in the pod template: a new ConfigMap name or a hash annotation. Then a revision contains the config. Edit-in-place will keep failing rollback.

**Guard.** A rollback test includes the config, not only the image tag.

**Do not.** Undo a second time. The ConfigMap is still the edited one.

## 1281

**Question.** The catalog API in namespace prod: a rollback does not restore the previous behavior. The bug was in a ConfigMap edited in place, and the Deployment revision only changed the image. What has to be in the pod template for undo to bring the old config back?

**Cause.** The catalog API in `prod` was rolled back and the behavior did not return. The bug was a ConfigMap edited in place. The Deployment revision only changed the image, so undo restored the image and left the edited ConfigMap.

**Change.** Put the config in the pod template: a new ConfigMap name or a hash annotation. Then a revision contains the config. Edit-in-place will keep failing rollback.

**Guard.** A rollback test includes the config, not only the image tag.

**Do not.** Undo a second time. The ConfigMap is still the edited one.

## 1282

**Question.** The catalog API in namespace payments: a rollback does not restore the previous behavior. The bug was in a ConfigMap edited in place, and the Deployment revision only changed the image. What has to be in the pod template for undo to bring the old config back?

**Cause.** The catalog API in `payments` was rolled back and the behavior did not return. The bug was a ConfigMap edited in place. The Deployment revision only changed the image, so undo restored the image and left the edited ConfigMap.

**Change.** Put the config in the pod template: a new ConfigMap name or a hash annotation. Then a revision contains the config. Edit-in-place will keep failing rollback.

**Guard.** A rollback test includes the config, not only the image tag.

**Do not.** Undo a second time. The ConfigMap is still the edited one.

## 1283

**Question.** The catalog API in namespace edge: a rollback does not restore the previous behavior. The bug was in a ConfigMap edited in place, and the Deployment revision only changed the image. What has to be in the pod template for undo to bring the old config back?

**Cause.** The catalog API in `edge` was rolled back and the behavior did not return. The bug was a ConfigMap edited in place. The Deployment revision only changed the image, so undo restored the image and left the edited ConfigMap.

**Change.** Put the config in the pod template: a new ConfigMap name or a hash annotation. Then a revision contains the config. Edit-in-place will keep failing rollback.

**Guard.** A rollback test includes the config, not only the image tag.

**Do not.** Undo a second time. The ConfigMap is still the edited one.

## 1284

**Question.** The catalog API in namespace batch: a rollback does not restore the previous behavior. The bug was in a ConfigMap edited in place, and the Deployment revision only changed the image. What has to be in the pod template for undo to bring the old config back?

**Cause.** The catalog API in `batch` was rolled back and the behavior did not return. The bug was a ConfigMap edited in place. The Deployment revision only changed the image, so undo restored the image and left the edited ConfigMap.

**Change.** Put the config in the pod template: a new ConfigMap name or a hash annotation. Then a revision contains the config. Edit-in-place will keep failing rollback.

**Guard.** A rollback test includes the config, not only the image tag.

**Do not.** Undo a second time. The ConfigMap is still the edited one.

## 1285

**Question.** The catalog API in namespace identity: a rollback does not restore the previous behavior. The bug was in a ConfigMap edited in place, and the Deployment revision only changed the image. What has to be in the pod template for undo to bring the old config back?

**Cause.** The catalog API in `identity` was rolled back and the behavior did not return. The bug was a ConfigMap edited in place. The Deployment revision only changed the image, so undo restored the image and left the edited ConfigMap.

**Change.** Put the config in the pod template: a new ConfigMap name or a hash annotation. Then a revision contains the config. Edit-in-place will keep failing rollback.

**Guard.** A rollback test includes the config, not only the image tag.

**Do not.** Undo a second time. The ConfigMap is still the edited one.

## 1406

**Question.** On checkout API, the first response was: deleted the pod. Result: the controller recreated the same unschedulable spec. The underlying fact: the pod was Pending with a node affinity that matches no node. Why did the delete change nothing, and which field do you edit instead?

**Cause.** Deleting a pod of checkout API did nothing. The controller wrote the same spec back. The pod is Pending because required node affinity matches no node.

**Change.** Edit the affinity or the label. A delete is not a change to a controller-owned spec.

**Guard.** Unschedulable pods are fixed in the template.

**Do not.** Delete the pod again.

## 1407

**Question.** On invoice worker, the first response was: deleted the pod. Result: the controller recreated the same unschedulable spec. The underlying fact: the pod was Pending with a node affinity that matches no node. Why did the delete change nothing, and which field do you edit instead?

**Cause.** Deleting a pod of invoice worker did nothing. The controller wrote the same spec back. The pod is Pending because required node affinity matches no node.

**Change.** Edit the affinity or the label. A delete is not a change to a controller-owned spec.

**Guard.** Unschedulable pods are fixed in the template.

**Do not.** Delete the pod again.

## 1408

**Question.** On session service, the first response was: deleted the pod. Result: the controller recreated the same unschedulable spec. The underlying fact: the pod was Pending with a node affinity that matches no node. Why did the delete change nothing, and which field do you edit instead?

**Cause.** Deleting a pod of session service did nothing. The controller wrote the same spec back. The pod is Pending because required node affinity matches no node.

**Change.** Edit the affinity or the label. A delete is not a change to a controller-owned spec.

**Guard.** Unschedulable pods are fixed in the template.

**Do not.** Delete the pod again.

## 1409

**Question.** On search indexer, the first response was: deleted the pod. Result: the controller recreated the same unschedulable spec. The underlying fact: the pod was Pending with a node affinity that matches no node. Why did the delete change nothing, and which field do you edit instead?

**Cause.** Deleting a pod of search indexer did nothing. The controller wrote the same spec back. The pod is Pending because required node affinity matches no node.

**Change.** Edit the affinity or the label. A delete is not a change to a controller-owned spec.

**Guard.** Unschedulable pods are fixed in the template.

**Do not.** Delete the pod again.

## 1410

**Question.** On webhook receiver, the first response was: deleted the pod. Result: the controller recreated the same unschedulable spec. The underlying fact: the pod was Pending with a node affinity that matches no node. Why did the delete change nothing, and which field do you edit instead?

**Cause.** Deleting a pod of webhook receiver did nothing. The controller wrote the same spec back. The pod is Pending because required node affinity matches no node.

**Change.** Edit the affinity or the label. A delete is not a change to a controller-owned spec.

**Guard.** Unschedulable pods are fixed in the template.

**Do not.** Delete the pod again.

## 1411

**Question.** On report exporter, the first response was: deleted the pod. Result: the controller recreated the same unschedulable spec. The underlying fact: the pod was Pending with a node affinity that matches no node. Why did the delete change nothing, and which field do you edit instead?

**Cause.** Deleting a pod of report exporter did nothing. The controller wrote the same spec back. The pod is Pending because required node affinity matches no node.

**Change.** Edit the affinity or the label. A delete is not a change to a controller-owned spec.

**Guard.** Unschedulable pods are fixed in the template.

**Do not.** Delete the pod again.

## 1412

**Question.** On auth gateway, the first response was: deleted the pod. Result: the controller recreated the same unschedulable spec. The underlying fact: the pod was Pending with a node affinity that matches no node. Why did the delete change nothing, and which field do you edit instead?

**Cause.** Deleting a pod of auth gateway did nothing. The controller wrote the same spec back. The pod is Pending because required node affinity matches no node.

**Change.** Edit the affinity or the label. A delete is not a change to a controller-owned spec.

**Guard.** Unschedulable pods are fixed in the template.

**Do not.** Delete the pod again.

## 1413

**Question.** On image resizer, the first response was: deleted the pod. Result: the controller recreated the same unschedulable spec. The underlying fact: the pod was Pending with a node affinity that matches no node. Why did the delete change nothing, and which field do you edit instead?

**Cause.** Deleting a pod of image resizer did nothing. The controller wrote the same spec back. The pod is Pending because required node affinity matches no node.

**Change.** Edit the affinity or the label. A delete is not a change to a controller-owned spec.

**Guard.** Unschedulable pods are fixed in the template.

**Do not.** Delete the pod again.

## 1414

**Question.** On billing consumer, the first response was: deleted the pod. Result: the controller recreated the same unschedulable spec. The underlying fact: the pod was Pending with a node affinity that matches no node. Why did the delete change nothing, and which field do you edit instead?

**Cause.** Deleting a pod of billing consumer did nothing. The controller wrote the same spec back. The pod is Pending because required node affinity matches no node.

**Change.** Edit the affinity or the label. A delete is not a change to a controller-owned spec.

**Guard.** Unschedulable pods are fixed in the template.

**Do not.** Delete the pod again.

## 1415

**Question.** On notification sender, the first response was: deleted the pod. Result: the controller recreated the same unschedulable spec. The underlying fact: the pod was Pending with a node affinity that matches no node. Why did the delete change nothing, and which field do you edit instead?

**Cause.** Deleting a pod of notification sender did nothing. The controller wrote the same spec back. The pod is Pending because required node affinity matches no node.

**Change.** Edit the affinity or the label. A delete is not a change to a controller-owned spec.

**Guard.** Unschedulable pods are fixed in the template.

**Do not.** Delete the pod again.

## 1416

**Question.** On checkout API, the first response was: raised replicas from 3 to 10. Result: ten pods are now CrashLooping. The underlying fact: the process exits because a required env var is missing. Why does scale multiply a bad spec, and where must the env come from?

**Cause.** Scaling checkout API from 3 to 10 started ten crash loops. The process exits because a required env var is missing. Scale multiplies a bad spec.

**Change.** Put the env var in a Secret or ConfigMap the pod can see, in this namespace. Then one replica is enough to prove it starts.

**Guard.** A missing required env fails one pod in CI, not ten in prod.

**Do not.** Scale further.

## 1417

**Question.** On invoice worker, the first response was: raised replicas from 3 to 10. Result: ten pods are now CrashLooping. The underlying fact: the process exits because a required env var is missing. Why does scale multiply a bad spec, and where must the env come from?

**Cause.** Scaling invoice worker from 3 to 10 started ten crash loops. The process exits because a required env var is missing. Scale multiplies a bad spec.

**Change.** Put the env var in a Secret or ConfigMap the pod can see, in this namespace. Then one replica is enough to prove it starts.

**Guard.** A missing required env fails one pod in CI, not ten in prod.

**Do not.** Scale further.

## 1418

**Question.** On session service, the first response was: raised replicas from 3 to 10. Result: ten pods are now CrashLooping. The underlying fact: the process exits because a required env var is missing. Why does scale multiply a bad spec, and where must the env come from?

**Cause.** Scaling session service from 3 to 10 started ten crash loops. The process exits because a required env var is missing. Scale multiplies a bad spec.

**Change.** Put the env var in a Secret or ConfigMap the pod can see, in this namespace. Then one replica is enough to prove it starts.

**Guard.** A missing required env fails one pod in CI, not ten in prod.

**Do not.** Scale further.

## 1419

**Question.** On search indexer, the first response was: raised replicas from 3 to 10. Result: ten pods are now CrashLooping. The underlying fact: the process exits because a required env var is missing. Why does scale multiply a bad spec, and where must the env come from?

**Cause.** Scaling search indexer from 3 to 10 started ten crash loops. The process exits because a required env var is missing. Scale multiplies a bad spec.

**Change.** Put the env var in a Secret or ConfigMap the pod can see, in this namespace. Then one replica is enough to prove it starts.

**Guard.** A missing required env fails one pod in CI, not ten in prod.

**Do not.** Scale further.

## 1420

**Question.** On webhook receiver, the first response was: raised replicas from 3 to 10. Result: ten pods are now CrashLooping. The underlying fact: the process exits because a required env var is missing. Why does scale multiply a bad spec, and where must the env come from?

**Cause.** Scaling webhook receiver from 3 to 10 started ten crash loops. The process exits because a required env var is missing. Scale multiplies a bad spec.

**Change.** Put the env var in a Secret or ConfigMap the pod can see, in this namespace. Then one replica is enough to prove it starts.

**Guard.** A missing required env fails one pod in CI, not ten in prod.

**Do not.** Scale further.

## 1421

**Question.** On report exporter, the first response was: raised replicas from 3 to 10. Result: ten pods are now CrashLooping. The underlying fact: the process exits because a required env var is missing. Why does scale multiply a bad spec, and where must the env come from?

**Cause.** Scaling report exporter from 3 to 10 started ten crash loops. The process exits because a required env var is missing. Scale multiplies a bad spec.

**Change.** Put the env var in a Secret or ConfigMap the pod can see, in this namespace. Then one replica is enough to prove it starts.

**Guard.** A missing required env fails one pod in CI, not ten in prod.

**Do not.** Scale further.

## 1422

**Question.** On auth gateway, the first response was: raised replicas from 3 to 10. Result: ten pods are now CrashLooping. The underlying fact: the process exits because a required env var is missing. Why does scale multiply a bad spec, and where must the env come from?

**Cause.** Scaling auth gateway from 3 to 10 started ten crash loops. The process exits because a required env var is missing. Scale multiplies a bad spec.

**Change.** Put the env var in a Secret or ConfigMap the pod can see, in this namespace. Then one replica is enough to prove it starts.

**Guard.** A missing required env fails one pod in CI, not ten in prod.

**Do not.** Scale further.

## 1423

**Question.** On image resizer, the first response was: raised replicas from 3 to 10. Result: ten pods are now CrashLooping. The underlying fact: the process exits because a required env var is missing. Why does scale multiply a bad spec, and where must the env come from?

**Cause.** Scaling image resizer from 3 to 10 started ten crash loops. The process exits because a required env var is missing. Scale multiplies a bad spec.

**Change.** Put the env var in a Secret or ConfigMap the pod can see, in this namespace. Then one replica is enough to prove it starts.

**Guard.** A missing required env fails one pod in CI, not ten in prod.

**Do not.** Scale further.

## 1424

**Question.** On billing consumer, the first response was: raised replicas from 3 to 10. Result: ten pods are now CrashLooping. The underlying fact: the process exits because a required env var is missing. Why does scale multiply a bad spec, and where must the env come from?

**Cause.** Scaling billing consumer from 3 to 10 started ten crash loops. The process exits because a required env var is missing. Scale multiplies a bad spec.

**Change.** Put the env var in a Secret or ConfigMap the pod can see, in this namespace. Then one replica is enough to prove it starts.

**Guard.** A missing required env fails one pod in CI, not ten in prod.

**Do not.** Scale further.

## 1425

**Question.** On notification sender, the first response was: raised replicas from 3 to 10. Result: ten pods are now CrashLooping. The underlying fact: the process exits because a required env var is missing. Why does scale multiply a bad spec, and where must the env come from?

**Cause.** Scaling notification sender from 3 to 10 started ten crash loops. The process exits because a required env var is missing. Scale multiplies a bad spec.

**Change.** Put the env var in a Secret or ConfigMap the pod can see, in this namespace. Then one replica is enough to prove it starts.

**Guard.** A missing required env fails one pod in CI, not ten in prod.

**Do not.** Scale further.

## 1426

**Question.** On checkout API, the first response was: turned liveness off. Result: deadlocked processes stay in the Service forever. The underlying fact: the original probe was failing only because it called the database. What probe do you keep, and what check do you remove from it?

**Cause.** Turning liveness off on checkout API left deadlocked processes in the Service. The original probe was only failing because it called the database.

**Change.** Keep a local liveness check. Remove the database call from it. Readiness can still shed traffic if you choose that.

**Guard.** Liveness does not call the database, and it is still on.

**Do not.** Leave liveness off because the restarts stopped.

## 1427

**Question.** On invoice worker, the first response was: turned liveness off. Result: deadlocked processes stay in the Service forever. The underlying fact: the original probe was failing only because it called the database. What probe do you keep, and what check do you remove from it?

**Cause.** Turning liveness off on invoice worker left deadlocked processes in the Service. The original probe was only failing because it called the database.

**Change.** Keep a local liveness check. Remove the database call from it. Readiness can still shed traffic if you choose that.

**Guard.** Liveness does not call the database, and it is still on.

**Do not.** Leave liveness off because the restarts stopped.

## 1428

**Question.** On session service, the first response was: turned liveness off. Result: deadlocked processes stay in the Service forever. The underlying fact: the original probe was failing only because it called the database. What probe do you keep, and what check do you remove from it?

**Cause.** Turning liveness off on session service left deadlocked processes in the Service. The original probe was only failing because it called the database.

**Change.** Keep a local liveness check. Remove the database call from it. Readiness can still shed traffic if you choose that.

**Guard.** Liveness does not call the database, and it is still on.

**Do not.** Leave liveness off because the restarts stopped.

## 1429

**Question.** On search indexer, the first response was: turned liveness off. Result: deadlocked processes stay in the Service forever. The underlying fact: the original probe was failing only because it called the database. What probe do you keep, and what check do you remove from it?

**Cause.** Turning liveness off on search indexer left deadlocked processes in the Service. The original probe was only failing because it called the database.

**Change.** Keep a local liveness check. Remove the database call from it. Readiness can still shed traffic if you choose that.

**Guard.** Liveness does not call the database, and it is still on.

**Do not.** Leave liveness off because the restarts stopped.

## 1430

**Question.** On webhook receiver, the first response was: turned liveness off. Result: deadlocked processes stay in the Service forever. The underlying fact: the original probe was failing only because it called the database. What probe do you keep, and what check do you remove from it?

**Cause.** Turning liveness off on webhook receiver left deadlocked processes in the Service. The original probe was only failing because it called the database.

**Change.** Keep a local liveness check. Remove the database call from it. Readiness can still shed traffic if you choose that.

**Guard.** Liveness does not call the database, and it is still on.

**Do not.** Leave liveness off because the restarts stopped.

## 1431

**Question.** On report exporter, the first response was: turned liveness off. Result: deadlocked processes stay in the Service forever. The underlying fact: the original probe was failing only because it called the database. What probe do you keep, and what check do you remove from it?

**Cause.** Turning liveness off on report exporter left deadlocked processes in the Service. The original probe was only failing because it called the database.

**Change.** Keep a local liveness check. Remove the database call from it. Readiness can still shed traffic if you choose that.

**Guard.** Liveness does not call the database, and it is still on.

**Do not.** Leave liveness off because the restarts stopped.

## 1432

**Question.** On auth gateway, the first response was: turned liveness off. Result: deadlocked processes stay in the Service forever. The underlying fact: the original probe was failing only because it called the database. What probe do you keep, and what check do you remove from it?

**Cause.** Turning liveness off on auth gateway left deadlocked processes in the Service. The original probe was only failing because it called the database.

**Change.** Keep a local liveness check. Remove the database call from it. Readiness can still shed traffic if you choose that.

**Guard.** Liveness does not call the database, and it is still on.

**Do not.** Leave liveness off because the restarts stopped.

## 1433

**Question.** On image resizer, the first response was: turned liveness off. Result: deadlocked processes stay in the Service forever. The underlying fact: the original probe was failing only because it called the database. What probe do you keep, and what check do you remove from it?

**Cause.** Turning liveness off on image resizer left deadlocked processes in the Service. The original probe was only failing because it called the database.

**Change.** Keep a local liveness check. Remove the database call from it. Readiness can still shed traffic if you choose that.

**Guard.** Liveness does not call the database, and it is still on.

**Do not.** Leave liveness off because the restarts stopped.

## 1434

**Question.** On billing consumer, the first response was: turned liveness off. Result: deadlocked processes stay in the Service forever. The underlying fact: the original probe was failing only because it called the database. What probe do you keep, and what check do you remove from it?

**Cause.** Turning liveness off on billing consumer left deadlocked processes in the Service. The original probe was only failing because it called the database.

**Change.** Keep a local liveness check. Remove the database call from it. Readiness can still shed traffic if you choose that.

**Guard.** Liveness does not call the database, and it is still on.

**Do not.** Leave liveness off because the restarts stopped.

## 1435

**Question.** On notification sender, the first response was: turned liveness off. Result: deadlocked processes stay in the Service forever. The underlying fact: the original probe was failing only because it called the database. What probe do you keep, and what check do you remove from it?

**Cause.** Turning liveness off on notification sender left deadlocked processes in the Service. The original probe was only failing because it called the database.

**Change.** Keep a local liveness check. Remove the database call from it. Readiness can still shed traffic if you choose that.

**Guard.** Liveness does not call the database, and it is still on.

**Do not.** Leave liveness off because the restarts stopped.

## 1436

**Question.** On checkout API, the first response was: set resources.limits.memory to 64Gi. Result: one pod can now kill the node. The underlying fact: the process was OOMKilled at 512Mi because of a leak. Why is a bigger limit not a leak fix, and what eviction behavior did you just change?

**Cause.** Raising the memory limit of checkout API to 64Gi lets one leaking pod kill the node. The process was OOMKilled at 512Mi because of a leak, not because 512Mi was a small machine.

**Change.** Fix the leak or keep a limit near the real working set and alert on OOMKilled. A bigger limit changes eviction: the pod may use far past its request before anyone stops it.

**Guard.** OOMKilled at the intended limit pages the owner of the leak.

**Do not.** Set the limit to the node size.

## 1437

**Question.** On invoice worker, the first response was: set resources.limits.memory to 64Gi. Result: one pod can now kill the node. The underlying fact: the process was OOMKilled at 512Mi because of a leak. Why is a bigger limit not a leak fix, and what eviction behavior did you just change?

**Cause.** Raising the memory limit of invoice worker to 64Gi lets one leaking pod kill the node. The process was OOMKilled at 512Mi because of a leak, not because 512Mi was a small machine.

**Change.** Fix the leak or keep a limit near the real working set and alert on OOMKilled. A bigger limit changes eviction: the pod may use far past its request before anyone stops it.

**Guard.** OOMKilled at the intended limit pages the owner of the leak.

**Do not.** Set the limit to the node size.

## 1438

**Question.** On session service, the first response was: set resources.limits.memory to 64Gi. Result: one pod can now kill the node. The underlying fact: the process was OOMKilled at 512Mi because of a leak. Why is a bigger limit not a leak fix, and what eviction behavior did you just change?

**Cause.** Raising the memory limit of session service to 64Gi lets one leaking pod kill the node. The process was OOMKilled at 512Mi because of a leak, not because 512Mi was a small machine.

**Change.** Fix the leak or keep a limit near the real working set and alert on OOMKilled. A bigger limit changes eviction: the pod may use far past its request before anyone stops it.

**Guard.** OOMKilled at the intended limit pages the owner of the leak.

**Do not.** Set the limit to the node size.

## 1439

**Question.** On search indexer, the first response was: set resources.limits.memory to 64Gi. Result: one pod can now kill the node. The underlying fact: the process was OOMKilled at 512Mi because of a leak. Why is a bigger limit not a leak fix, and what eviction behavior did you just change?

**Cause.** Raising the memory limit of search indexer to 64Gi lets one leaking pod kill the node. The process was OOMKilled at 512Mi because of a leak, not because 512Mi was a small machine.

**Change.** Fix the leak or keep a limit near the real working set and alert on OOMKilled. A bigger limit changes eviction: the pod may use far past its request before anyone stops it.

**Guard.** OOMKilled at the intended limit pages the owner of the leak.

**Do not.** Set the limit to the node size.

## 1440

**Question.** On webhook receiver, the first response was: set resources.limits.memory to 64Gi. Result: one pod can now kill the node. The underlying fact: the process was OOMKilled at 512Mi because of a leak. Why is a bigger limit not a leak fix, and what eviction behavior did you just change?

**Cause.** Raising the memory limit of webhook receiver to 64Gi lets one leaking pod kill the node. The process was OOMKilled at 512Mi because of a leak, not because 512Mi was a small machine.

**Change.** Fix the leak or keep a limit near the real working set and alert on OOMKilled. A bigger limit changes eviction: the pod may use far past its request before anyone stops it.

**Guard.** OOMKilled at the intended limit pages the owner of the leak.

**Do not.** Set the limit to the node size.

## 1441

**Question.** On report exporter, the first response was: set resources.limits.memory to 64Gi. Result: one pod can now kill the node. The underlying fact: the process was OOMKilled at 512Mi because of a leak. Why is a bigger limit not a leak fix, and what eviction behavior did you just change?

**Cause.** Raising the memory limit of report exporter to 64Gi lets one leaking pod kill the node. The process was OOMKilled at 512Mi because of a leak, not because 512Mi was a small machine.

**Change.** Fix the leak or keep a limit near the real working set and alert on OOMKilled. A bigger limit changes eviction: the pod may use far past its request before anyone stops it.

**Guard.** OOMKilled at the intended limit pages the owner of the leak.

**Do not.** Set the limit to the node size.

## 1442

**Question.** On auth gateway, the first response was: set resources.limits.memory to 64Gi. Result: one pod can now kill the node. The underlying fact: the process was OOMKilled at 512Mi because of a leak. Why is a bigger limit not a leak fix, and what eviction behavior did you just change?

**Cause.** Raising the memory limit of auth gateway to 64Gi lets one leaking pod kill the node. The process was OOMKilled at 512Mi because of a leak, not because 512Mi was a small machine.

**Change.** Fix the leak or keep a limit near the real working set and alert on OOMKilled. A bigger limit changes eviction: the pod may use far past its request before anyone stops it.

**Guard.** OOMKilled at the intended limit pages the owner of the leak.

**Do not.** Set the limit to the node size.

## 1443

**Question.** On image resizer, the first response was: set resources.limits.memory to 64Gi. Result: one pod can now kill the node. The underlying fact: the process was OOMKilled at 512Mi because of a leak. Why is a bigger limit not a leak fix, and what eviction behavior did you just change?

**Cause.** Raising the memory limit of image resizer to 64Gi lets one leaking pod kill the node. The process was OOMKilled at 512Mi because of a leak, not because 512Mi was a small machine.

**Change.** Fix the leak or keep a limit near the real working set and alert on OOMKilled. A bigger limit changes eviction: the pod may use far past its request before anyone stops it.

**Guard.** OOMKilled at the intended limit pages the owner of the leak.

**Do not.** Set the limit to the node size.

## 1444

**Question.** On billing consumer, the first response was: set resources.limits.memory to 64Gi. Result: one pod can now kill the node. The underlying fact: the process was OOMKilled at 512Mi because of a leak. Why is a bigger limit not a leak fix, and what eviction behavior did you just change?

**Cause.** Raising the memory limit of billing consumer to 64Gi lets one leaking pod kill the node. The process was OOMKilled at 512Mi because of a leak, not because 512Mi was a small machine.

**Change.** Fix the leak or keep a limit near the real working set and alert on OOMKilled. A bigger limit changes eviction: the pod may use far past its request before anyone stops it.

**Guard.** OOMKilled at the intended limit pages the owner of the leak.

**Do not.** Set the limit to the node size.

## 1445

**Question.** On notification sender, the first response was: set resources.limits.memory to 64Gi. Result: one pod can now kill the node. The underlying fact: the process was OOMKilled at 512Mi because of a leak. Why is a bigger limit not a leak fix, and what eviction behavior did you just change?

**Cause.** Raising the memory limit of notification sender to 64Gi lets one leaking pod kill the node. The process was OOMKilled at 512Mi because of a leak, not because 512Mi was a small machine.

**Change.** Fix the leak or keep a limit near the real working set and alert on OOMKilled. A bigger limit changes eviction: the pod may use far past its request before anyone stops it.

**Guard.** OOMKilled at the intended limit pages the owner of the leak.

**Do not.** Set the limit to the node size.

## 1446

**Question.** On checkout API, the first response was: added hostNetwork: true. Result: the pod binds the node's ports and collides with the CNI. The underlying fact: the Service had no endpoints because targetPort was wrong. What was the actual break, and what isolation did hostNetwork cost?

**Cause.** hostNetwork on checkout API made the pod bind node ports and collide with the CNI. The original failure was an empty endpoint set because targetPort was wrong.

**Change.** Fix targetPort. Remove hostNetwork. You dropped a network namespace to avoid fixing a port number.

**Guard.** targetPort is the process port, and hostNetwork is off.

**Do not.** Keep hostNetwork now that the port happens to be free.

## 1447

**Question.** On invoice worker, the first response was: added hostNetwork: true. Result: the pod binds the node's ports and collides with the CNI. The underlying fact: the Service had no endpoints because targetPort was wrong. What was the actual break, and what isolation did hostNetwork cost?

**Cause.** hostNetwork on invoice worker made the pod bind node ports and collide with the CNI. The original failure was an empty endpoint set because targetPort was wrong.

**Change.** Fix targetPort. Remove hostNetwork. You dropped a network namespace to avoid fixing a port number.

**Guard.** targetPort is the process port, and hostNetwork is off.

**Do not.** Keep hostNetwork now that the port happens to be free.

## 1448

**Question.** On session service, the first response was: added hostNetwork: true. Result: the pod binds the node's ports and collides with the CNI. The underlying fact: the Service had no endpoints because targetPort was wrong. What was the actual break, and what isolation did hostNetwork cost?

**Cause.** hostNetwork on session service made the pod bind node ports and collide with the CNI. The original failure was an empty endpoint set because targetPort was wrong.

**Change.** Fix targetPort. Remove hostNetwork. You dropped a network namespace to avoid fixing a port number.

**Guard.** targetPort is the process port, and hostNetwork is off.

**Do not.** Keep hostNetwork now that the port happens to be free.

## 1449

**Question.** On search indexer, the first response was: added hostNetwork: true. Result: the pod binds the node's ports and collides with the CNI. The underlying fact: the Service had no endpoints because targetPort was wrong. What was the actual break, and what isolation did hostNetwork cost?

**Cause.** hostNetwork on search indexer made the pod bind node ports and collide with the CNI. The original failure was an empty endpoint set because targetPort was wrong.

**Change.** Fix targetPort. Remove hostNetwork. You dropped a network namespace to avoid fixing a port number.

**Guard.** targetPort is the process port, and hostNetwork is off.

**Do not.** Keep hostNetwork now that the port happens to be free.

## 1450

**Question.** On webhook receiver, the first response was: added hostNetwork: true. Result: the pod binds the node's ports and collides with the CNI. The underlying fact: the Service had no endpoints because targetPort was wrong. What was the actual break, and what isolation did hostNetwork cost?

**Cause.** hostNetwork on webhook receiver made the pod bind node ports and collide with the CNI. The original failure was an empty endpoint set because targetPort was wrong.

**Change.** Fix targetPort. Remove hostNetwork. You dropped a network namespace to avoid fixing a port number.

**Guard.** targetPort is the process port, and hostNetwork is off.

**Do not.** Keep hostNetwork now that the port happens to be free.

## 1451

**Question.** On report exporter, the first response was: added hostNetwork: true. Result: the pod binds the node's ports and collides with the CNI. The underlying fact: the Service had no endpoints because targetPort was wrong. What was the actual break, and what isolation did hostNetwork cost?

**Cause.** hostNetwork on report exporter made the pod bind node ports and collide with the CNI. The original failure was an empty endpoint set because targetPort was wrong.

**Change.** Fix targetPort. Remove hostNetwork. You dropped a network namespace to avoid fixing a port number.

**Guard.** targetPort is the process port, and hostNetwork is off.

**Do not.** Keep hostNetwork now that the port happens to be free.

## 1452

**Question.** On auth gateway, the first response was: added hostNetwork: true. Result: the pod binds the node's ports and collides with the CNI. The underlying fact: the Service had no endpoints because targetPort was wrong. What was the actual break, and what isolation did hostNetwork cost?

**Cause.** hostNetwork on auth gateway made the pod bind node ports and collide with the CNI. The original failure was an empty endpoint set because targetPort was wrong.

**Change.** Fix targetPort. Remove hostNetwork. You dropped a network namespace to avoid fixing a port number.

**Guard.** targetPort is the process port, and hostNetwork is off.

**Do not.** Keep hostNetwork now that the port happens to be free.

## 1453

**Question.** On image resizer, the first response was: added hostNetwork: true. Result: the pod binds the node's ports and collides with the CNI. The underlying fact: the Service had no endpoints because targetPort was wrong. What was the actual break, and what isolation did hostNetwork cost?

**Cause.** hostNetwork on image resizer made the pod bind node ports and collide with the CNI. The original failure was an empty endpoint set because targetPort was wrong.

**Change.** Fix targetPort. Remove hostNetwork. You dropped a network namespace to avoid fixing a port number.

**Guard.** targetPort is the process port, and hostNetwork is off.

**Do not.** Keep hostNetwork now that the port happens to be free.

## 1454

**Question.** On billing consumer, the first response was: added hostNetwork: true. Result: the pod binds the node's ports and collides with the CNI. The underlying fact: the Service had no endpoints because targetPort was wrong. What was the actual break, and what isolation did hostNetwork cost?

**Cause.** hostNetwork on billing consumer made the pod bind node ports and collide with the CNI. The original failure was an empty endpoint set because targetPort was wrong.

**Change.** Fix targetPort. Remove hostNetwork. You dropped a network namespace to avoid fixing a port number.

**Guard.** targetPort is the process port, and hostNetwork is off.

**Do not.** Keep hostNetwork now that the port happens to be free.

## 1455

**Question.** On notification sender, the first response was: added hostNetwork: true. Result: the pod binds the node's ports and collides with the CNI. The underlying fact: the Service had no endpoints because targetPort was wrong. What was the actual break, and what isolation did hostNetwork cost?

**Cause.** hostNetwork on notification sender made the pod bind node ports and collide with the CNI. The original failure was an empty endpoint set because targetPort was wrong.

**Change.** Fix targetPort. Remove hostNetwork. You dropped a network namespace to avoid fixing a port number.

**Guard.** targetPort is the process port, and hostNetwork is off.

**Do not.** Keep hostNetwork now that the port happens to be free.

## 1456

**Question.** On checkout API, the first response was: set imagePullPolicy: Never. Result: new nodes run nothing because they have never pulled the image. The underlying fact: ImagePullBackOff was an expired registry credential. What policy do you want in production, and where does the credential have to live?

**Cause.** imagePullPolicy Never made checkout API run only on nodes that already had the image. New nodes have no copy. The original ImagePullBackOff was an expired registry credential.

**Change.** Use IfNotPresent or Always, and put a real pull identity in this namespace. Never is for a local image you loaded on purpose.

**Guard.** A new node can pull this image.

**Do not.** Preload the image by hand on every node.

## 1457

**Question.** On invoice worker, the first response was: set imagePullPolicy: Never. Result: new nodes run nothing because they have never pulled the image. The underlying fact: ImagePullBackOff was an expired registry credential. What policy do you want in production, and where does the credential have to live?

**Cause.** imagePullPolicy Never made invoice worker run only on nodes that already had the image. New nodes have no copy. The original ImagePullBackOff was an expired registry credential.

**Change.** Use IfNotPresent or Always, and put a real pull identity in this namespace. Never is for a local image you loaded on purpose.

**Guard.** A new node can pull this image.

**Do not.** Preload the image by hand on every node.

## 1458

**Question.** On session service, the first response was: set imagePullPolicy: Never. Result: new nodes run nothing because they have never pulled the image. The underlying fact: ImagePullBackOff was an expired registry credential. What policy do you want in production, and where does the credential have to live?

**Cause.** imagePullPolicy Never made session service run only on nodes that already had the image. New nodes have no copy. The original ImagePullBackOff was an expired registry credential.

**Change.** Use IfNotPresent or Always, and put a real pull identity in this namespace. Never is for a local image you loaded on purpose.

**Guard.** A new node can pull this image.

**Do not.** Preload the image by hand on every node.

## 1459

**Question.** On search indexer, the first response was: set imagePullPolicy: Never. Result: new nodes run nothing because they have never pulled the image. The underlying fact: ImagePullBackOff was an expired registry credential. What policy do you want in production, and where does the credential have to live?

**Cause.** imagePullPolicy Never made search indexer run only on nodes that already had the image. New nodes have no copy. The original ImagePullBackOff was an expired registry credential.

**Change.** Use IfNotPresent or Always, and put a real pull identity in this namespace. Never is for a local image you loaded on purpose.

**Guard.** A new node can pull this image.

**Do not.** Preload the image by hand on every node.

## 1460

**Question.** On webhook receiver, the first response was: set imagePullPolicy: Never. Result: new nodes run nothing because they have never pulled the image. The underlying fact: ImagePullBackOff was an expired registry credential. What policy do you want in production, and where does the credential have to live?

**Cause.** imagePullPolicy Never made webhook receiver run only on nodes that already had the image. New nodes have no copy. The original ImagePullBackOff was an expired registry credential.

**Change.** Use IfNotPresent or Always, and put a real pull identity in this namespace. Never is for a local image you loaded on purpose.

**Guard.** A new node can pull this image.

**Do not.** Preload the image by hand on every node.

## 1461

**Question.** On report exporter, the first response was: set imagePullPolicy: Never. Result: new nodes run nothing because they have never pulled the image. The underlying fact: ImagePullBackOff was an expired registry credential. What policy do you want in production, and where does the credential have to live?

**Cause.** imagePullPolicy Never made report exporter run only on nodes that already had the image. New nodes have no copy. The original ImagePullBackOff was an expired registry credential.

**Change.** Use IfNotPresent or Always, and put a real pull identity in this namespace. Never is for a local image you loaded on purpose.

**Guard.** A new node can pull this image.

**Do not.** Preload the image by hand on every node.

## 1462

**Question.** On auth gateway, the first response was: set imagePullPolicy: Never. Result: new nodes run nothing because they have never pulled the image. The underlying fact: ImagePullBackOff was an expired registry credential. What policy do you want in production, and where does the credential have to live?

**Cause.** imagePullPolicy Never made auth gateway run only on nodes that already had the image. New nodes have no copy. The original ImagePullBackOff was an expired registry credential.

**Change.** Use IfNotPresent or Always, and put a real pull identity in this namespace. Never is for a local image you loaded on purpose.

**Guard.** A new node can pull this image.

**Do not.** Preload the image by hand on every node.

## 1463

**Question.** On image resizer, the first response was: set imagePullPolicy: Never. Result: new nodes run nothing because they have never pulled the image. The underlying fact: ImagePullBackOff was an expired registry credential. What policy do you want in production, and where does the credential have to live?

**Cause.** imagePullPolicy Never made image resizer run only on nodes that already had the image. New nodes have no copy. The original ImagePullBackOff was an expired registry credential.

**Change.** Use IfNotPresent or Always, and put a real pull identity in this namespace. Never is for a local image you loaded on purpose.

**Guard.** A new node can pull this image.

**Do not.** Preload the image by hand on every node.

## 1464

**Question.** On billing consumer, the first response was: set imagePullPolicy: Never. Result: new nodes run nothing because they have never pulled the image. The underlying fact: ImagePullBackOff was an expired registry credential. What policy do you want in production, and where does the credential have to live?

**Cause.** imagePullPolicy Never made billing consumer run only on nodes that already had the image. New nodes have no copy. The original ImagePullBackOff was an expired registry credential.

**Change.** Use IfNotPresent or Always, and put a real pull identity in this namespace. Never is for a local image you loaded on purpose.

**Guard.** A new node can pull this image.

**Do not.** Preload the image by hand on every node.

## 1465

**Question.** On notification sender, the first response was: set imagePullPolicy: Never. Result: new nodes run nothing because they have never pulled the image. The underlying fact: ImagePullBackOff was an expired registry credential. What policy do you want in production, and where does the credential have to live?

**Cause.** imagePullPolicy Never made notification sender run only on nodes that already had the image. New nodes have no copy. The original ImagePullBackOff was an expired registry credential.

**Change.** Use IfNotPresent or Always, and put a real pull identity in this namespace. Never is for a local image you loaded on purpose.

**Guard.** A new node can pull this image.

**Do not.** Preload the image by hand on every node.

## 1466

**Question.** On checkout API, the first response was: cordoned every NotReady node. Result: you have cordoned the whole cluster and the control plane cannot place replacements. The underlying fact: the nodes were NotReady because CoreDNS was pending on them. What was the circular move, and which object do you recover first?

**Cause.** Cordon of every NotReady node removed the capacity checkout API needed. The nodes were NotReady because CoreDNS was Pending on them, not because the hardware was dead.

**Change.** Recover CoreDNS first, on a node that can run it. Uncordon once heartbeats return. Cordon is not a fix for a cluster add-on being Pending.

**Guard.** NotReady sends you to the kubelet and to cluster DNS before you cordon the fleet.

**Do not.** Cordon the rest of the nodes.

## 1467

**Question.** On invoice worker, the first response was: cordoned every NotReady node. Result: you have cordoned the whole cluster and the control plane cannot place replacements. The underlying fact: the nodes were NotReady because CoreDNS was pending on them. What was the circular move, and which object do you recover first?

**Cause.** Cordon of every NotReady node removed the capacity invoice worker needed. The nodes were NotReady because CoreDNS was Pending on them, not because the hardware was dead.

**Change.** Recover CoreDNS first, on a node that can run it. Uncordon once heartbeats return. Cordon is not a fix for a cluster add-on being Pending.

**Guard.** NotReady sends you to the kubelet and to cluster DNS before you cordon the fleet.

**Do not.** Cordon the rest of the nodes.

## 1468

**Question.** On session service, the first response was: cordoned every NotReady node. Result: you have cordoned the whole cluster and the control plane cannot place replacements. The underlying fact: the nodes were NotReady because CoreDNS was pending on them. What was the circular move, and which object do you recover first?

**Cause.** Cordon of every NotReady node removed the capacity session service needed. The nodes were NotReady because CoreDNS was Pending on them, not because the hardware was dead.

**Change.** Recover CoreDNS first, on a node that can run it. Uncordon once heartbeats return. Cordon is not a fix for a cluster add-on being Pending.

**Guard.** NotReady sends you to the kubelet and to cluster DNS before you cordon the fleet.

**Do not.** Cordon the rest of the nodes.

## 1469

**Question.** On search indexer, the first response was: cordoned every NotReady node. Result: you have cordoned the whole cluster and the control plane cannot place replacements. The underlying fact: the nodes were NotReady because CoreDNS was pending on them. What was the circular move, and which object do you recover first?

**Cause.** Cordon of every NotReady node removed the capacity search indexer needed. The nodes were NotReady because CoreDNS was Pending on them, not because the hardware was dead.

**Change.** Recover CoreDNS first, on a node that can run it. Uncordon once heartbeats return. Cordon is not a fix for a cluster add-on being Pending.

**Guard.** NotReady sends you to the kubelet and to cluster DNS before you cordon the fleet.

**Do not.** Cordon the rest of the nodes.

## 1470

**Question.** On webhook receiver, the first response was: cordoned every NotReady node. Result: you have cordoned the whole cluster and the control plane cannot place replacements. The underlying fact: the nodes were NotReady because CoreDNS was pending on them. What was the circular move, and which object do you recover first?

**Cause.** Cordon of every NotReady node removed the capacity webhook receiver needed. The nodes were NotReady because CoreDNS was Pending on them, not because the hardware was dead.

**Change.** Recover CoreDNS first, on a node that can run it. Uncordon once heartbeats return. Cordon is not a fix for a cluster add-on being Pending.

**Guard.** NotReady sends you to the kubelet and to cluster DNS before you cordon the fleet.

**Do not.** Cordon the rest of the nodes.

## 1471

**Question.** On report exporter, the first response was: cordoned every NotReady node. Result: you have cordoned the whole cluster and the control plane cannot place replacements. The underlying fact: the nodes were NotReady because CoreDNS was pending on them. What was the circular move, and which object do you recover first?

**Cause.** Cordon of every NotReady node removed the capacity report exporter needed. The nodes were NotReady because CoreDNS was Pending on them, not because the hardware was dead.

**Change.** Recover CoreDNS first, on a node that can run it. Uncordon once heartbeats return. Cordon is not a fix for a cluster add-on being Pending.

**Guard.** NotReady sends you to the kubelet and to cluster DNS before you cordon the fleet.

**Do not.** Cordon the rest of the nodes.

## 1472

**Question.** On auth gateway, the first response was: cordoned every NotReady node. Result: you have cordoned the whole cluster and the control plane cannot place replacements. The underlying fact: the nodes were NotReady because CoreDNS was pending on them. What was the circular move, and which object do you recover first?

**Cause.** Cordon of every NotReady node removed the capacity auth gateway needed. The nodes were NotReady because CoreDNS was Pending on them, not because the hardware was dead.

**Change.** Recover CoreDNS first, on a node that can run it. Uncordon once heartbeats return. Cordon is not a fix for a cluster add-on being Pending.

**Guard.** NotReady sends you to the kubelet and to cluster DNS before you cordon the fleet.

**Do not.** Cordon the rest of the nodes.

## 1473

**Question.** On image resizer, the first response was: cordoned every NotReady node. Result: you have cordoned the whole cluster and the control plane cannot place replacements. The underlying fact: the nodes were NotReady because CoreDNS was pending on them. What was the circular move, and which object do you recover first?

**Cause.** Cordon of every NotReady node removed the capacity image resizer needed. The nodes were NotReady because CoreDNS was Pending on them, not because the hardware was dead.

**Change.** Recover CoreDNS first, on a node that can run it. Uncordon once heartbeats return. Cordon is not a fix for a cluster add-on being Pending.

**Guard.** NotReady sends you to the kubelet and to cluster DNS before you cordon the fleet.

**Do not.** Cordon the rest of the nodes.

## 1474

**Question.** On billing consumer, the first response was: cordoned every NotReady node. Result: you have cordoned the whole cluster and the control plane cannot place replacements. The underlying fact: the nodes were NotReady because CoreDNS was pending on them. What was the circular move, and which object do you recover first?

**Cause.** Cordon of every NotReady node removed the capacity billing consumer needed. The nodes were NotReady because CoreDNS was Pending on them, not because the hardware was dead.

**Change.** Recover CoreDNS first, on a node that can run it. Uncordon once heartbeats return. Cordon is not a fix for a cluster add-on being Pending.

**Guard.** NotReady sends you to the kubelet and to cluster DNS before you cordon the fleet.

**Do not.** Cordon the rest of the nodes.

## 1475

**Question.** On notification sender, the first response was: cordoned every NotReady node. Result: you have cordoned the whole cluster and the control plane cannot place replacements. The underlying fact: the nodes were NotReady because CoreDNS was pending on them. What was the circular move, and which object do you recover first?

**Cause.** Cordon of every NotReady node removed the capacity notification sender needed. The nodes were NotReady because CoreDNS was Pending on them, not because the hardware was dead.

**Change.** Recover CoreDNS first, on a node that can run it. Uncordon once heartbeats return. Cordon is not a fix for a cluster add-on being Pending.

**Guard.** NotReady sends you to the kubelet and to cluster DNS before you cordon the fleet.

**Do not.** Cordon the rest of the nodes.

## 1476

**Question.** On checkout API, the first response was: removed the PDB. Result: a voluntary drain now takes the service to zero. The underlying fact: the drain was blocked because minAvailable equaled replicas. What budget matches a three-replica Deployment that must keep two?

**Cause.** Removing the PDB let a drain take checkout API to zero. The drain was blocked because minAvailable equaled replicas. That block was the budget working.

**Change.** For three replicas that must keep two, set minAvailable: 2 or maxUnavailable: 1. Do not delete the budget.

**Guard.** The PDB is looser than the replica count and tighter than zero.

**Do not.** Leave the PDB off so drains finish faster.

## 1477

**Question.** On invoice worker, the first response was: removed the PDB. Result: a voluntary drain now takes the service to zero. The underlying fact: the drain was blocked because minAvailable equaled replicas. What budget matches a three-replica Deployment that must keep two?

**Cause.** Removing the PDB let a drain take invoice worker to zero. The drain was blocked because minAvailable equaled replicas. That block was the budget working.

**Change.** For three replicas that must keep two, set minAvailable: 2 or maxUnavailable: 1. Do not delete the budget.

**Guard.** The PDB is looser than the replica count and tighter than zero.

**Do not.** Leave the PDB off so drains finish faster.

## 1478

**Question.** On session service, the first response was: removed the PDB. Result: a voluntary drain now takes the service to zero. The underlying fact: the drain was blocked because minAvailable equaled replicas. What budget matches a three-replica Deployment that must keep two?

**Cause.** Removing the PDB let a drain take session service to zero. The drain was blocked because minAvailable equaled replicas. That block was the budget working.

**Change.** For three replicas that must keep two, set minAvailable: 2 or maxUnavailable: 1. Do not delete the budget.

**Guard.** The PDB is looser than the replica count and tighter than zero.

**Do not.** Leave the PDB off so drains finish faster.

## 1479

**Question.** On search indexer, the first response was: removed the PDB. Result: a voluntary drain now takes the service to zero. The underlying fact: the drain was blocked because minAvailable equaled replicas. What budget matches a three-replica Deployment that must keep two?

**Cause.** Removing the PDB let a drain take search indexer to zero. The drain was blocked because minAvailable equaled replicas. That block was the budget working.

**Change.** For three replicas that must keep two, set minAvailable: 2 or maxUnavailable: 1. Do not delete the budget.

**Guard.** The PDB is looser than the replica count and tighter than zero.

**Do not.** Leave the PDB off so drains finish faster.

## 1480

**Question.** On webhook receiver, the first response was: removed the PDB. Result: a voluntary drain now takes the service to zero. The underlying fact: the drain was blocked because minAvailable equaled replicas. What budget matches a three-replica Deployment that must keep two?

**Cause.** Removing the PDB let a drain take webhook receiver to zero. The drain was blocked because minAvailable equaled replicas. That block was the budget working.

**Change.** For three replicas that must keep two, set minAvailable: 2 or maxUnavailable: 1. Do not delete the budget.

**Guard.** The PDB is looser than the replica count and tighter than zero.

**Do not.** Leave the PDB off so drains finish faster.

## 1481

**Question.** On report exporter, the first response was: removed the PDB. Result: a voluntary drain now takes the service to zero. The underlying fact: the drain was blocked because minAvailable equaled replicas. What budget matches a three-replica Deployment that must keep two?

**Cause.** Removing the PDB let a drain take report exporter to zero. The drain was blocked because minAvailable equaled replicas. That block was the budget working.

**Change.** For three replicas that must keep two, set minAvailable: 2 or maxUnavailable: 1. Do not delete the budget.

**Guard.** The PDB is looser than the replica count and tighter than zero.

**Do not.** Leave the PDB off so drains finish faster.

## 1482

**Question.** On auth gateway, the first response was: removed the PDB. Result: a voluntary drain now takes the service to zero. The underlying fact: the drain was blocked because minAvailable equaled replicas. What budget matches a three-replica Deployment that must keep two?

**Cause.** Removing the PDB let a drain take auth gateway to zero. The drain was blocked because minAvailable equaled replicas. That block was the budget working.

**Change.** For three replicas that must keep two, set minAvailable: 2 or maxUnavailable: 1. Do not delete the budget.

**Guard.** The PDB is looser than the replica count and tighter than zero.

**Do not.** Leave the PDB off so drains finish faster.

## 1483

**Question.** On image resizer, the first response was: removed the PDB. Result: a voluntary drain now takes the service to zero. The underlying fact: the drain was blocked because minAvailable equaled replicas. What budget matches a three-replica Deployment that must keep two?

**Cause.** Removing the PDB let a drain take image resizer to zero. The drain was blocked because minAvailable equaled replicas. That block was the budget working.

**Change.** For three replicas that must keep two, set minAvailable: 2 or maxUnavailable: 1. Do not delete the budget.

**Guard.** The PDB is looser than the replica count and tighter than zero.

**Do not.** Leave the PDB off so drains finish faster.

## 1484

**Question.** On billing consumer, the first response was: removed the PDB. Result: a voluntary drain now takes the service to zero. The underlying fact: the drain was blocked because minAvailable equaled replicas. What budget matches a three-replica Deployment that must keep two?

**Cause.** Removing the PDB let a drain take billing consumer to zero. The drain was blocked because minAvailable equaled replicas. That block was the budget working.

**Change.** For three replicas that must keep two, set minAvailable: 2 or maxUnavailable: 1. Do not delete the budget.

**Guard.** The PDB is looser than the replica count and tighter than zero.

**Do not.** Leave the PDB off so drains finish faster.

## 1485

**Question.** On notification sender, the first response was: removed the PDB. Result: a voluntary drain now takes the service to zero. The underlying fact: the drain was blocked because minAvailable equaled replicas. What budget matches a three-replica Deployment that must keep two?

**Cause.** Removing the PDB let a drain take notification sender to zero. The drain was blocked because minAvailable equaled replicas. That block was the budget working.

**Change.** For three replicas that must keep two, set minAvailable: 2 or maxUnavailable: 1. Do not delete the budget.

**Guard.** The PDB is looser than the replica count and tighter than zero.

**Do not.** Leave the PDB off so drains finish faster.

## 1526

**Question.** On kind: a LoadBalancer Service stays Pending. Why (kind has no cloud controller unless you add one; port mapping on the kind node is a different mechanism)? What do you tell someone who compares this to EKS or GKE?

**Cause.** kind has no cloud controller, so a LoadBalancer Service stays Pending unless you add one. Port mapping on the kind node is a different mechanism from a cloud load balancer.

**Change.** Do not compare this Pending address to EKS or GKE. Use extraPortMappings or an ingress you installed. A cloud LoadBalancer gets an address because a controller talks to the cloud.

**Guard.** Local LoadBalancer behavior is documented next to the kind config.

**Do not.** Wait for an external IP that will not be allocated.

## 1527

**Question.** On minikube: the ingress addon and a second ingress controller both claim port 80. Why (you are running two controllers and one of them is the addon)? What do you tell someone who compares this to EKS or GKE?

**Cause.** The minikube ingress addon and a second ingress controller both want port 80. You are running two controllers.

**Change.** Disable the one you do not mean to use. EKS and GKE do not install minikube's addon. A local port clash is not a cloud load-balancer quota.

**Guard.** One ingress controller owns host port 80 in this cluster.

**Do not.** Install a third controller.

## 1528

**Question.** On k3d: images built on the host are invisible inside the cluster. Why (the cluster has its own containerd; you must import or push to a registry it can pull)? What do you tell someone who compares this to EKS or GKE?

**Cause.** The image was built in the host Docker daemon. k3d's nodes have their own containerd, so they cannot see it. That is why the pod cannot pull an image that docker images lists.

**Change.** k3d image import, or push to a registry the cluster pulls. A cloud cluster also cannot see your laptop daemon. It pulls from a registry.

**Guard.** The cluster runtime, not the host docker images list, is what the pod uses.

**Do not.** Set imagePullPolicy Never and expect the host image to appear inside k3d.

## 1529

**Question.** On Docker Desktop Kubernetes: the docker CLI and the cluster runtime do not share images the way people assume. Why (build and load into the cluster's runtime explicitly)? What do you tell someone who compares this to EKS or GKE?

**Cause.** Docker Desktop's Kubernetes runtime does not share images with the docker CLI the way people assume. The image you built is not the image the cluster pulls.

**Change.** Load or push it the way that Desktop version documents. A managed cluster will not see either store. It pulls from a registry.

**Guard.** You can say which containerd the pod is scheduled onto.

**Do not.** Rebuild twice and hope the kubelet notices the local tag.

## 1530

**Question.** On a single-node kind cluster: pod anti-affinity on hostname cannot place two replicas. Why (the constraint is stronger than the cluster)? What do you tell someone who compares this to EKS or GKE?

**Cause.** Required pod anti-affinity on hostname cannot place two pods on one node. The cluster has one node. The constraint is stronger than the cluster.

**Change.** Relax the anti-affinity for kind, or add nodes. EKS can satisfy the same rule because it has more than one node. kind cannot invent a second hostname.

**Guard.** Anti-affinity is checked against the number of nodes in this cluster.

**Do not.** Delete the pods and wait for a second node that was never created.

## 1531

**Question.** On minikube tunnel: a LoadBalancer address exists only while the tunnel process lives. Why (that address is not a cloud load balancer)? What do you tell someone who compares this to EKS or GKE?

**Cause.** minikube tunnel holds the LoadBalancer address open only while that process lives. It is not a cloud load balancer. When the process dies, the address dies.

**Change.** Treat it as a local dev tunnel. EKS and GKE addresses survive without a process on your laptop.

**Guard.** The tunnel is documented as local-only.

**Do not.** Put the tunnel address in a DNS record and close the laptop.

## 1532

**Question.** On EKS: the node IAM role can pull from ECR but the pod still gets ImagePullBackOff on a private GHCR image. Why (the node role is not a credential for every registry)? What did the cluster abstraction hide?

**Cause.** The EKS node role can pull ECR. GHCR is a different registry. The node role is not a credential for every registry.

**Change.** Add an imagePullSecret or an identity that GHCR grants. Test that identity. ECR success does not travel with the pod.

**Guard.** Each registry has an identity you can name.

**Do not.** Attach a broader node IAM policy and expect GHCR to accept AWS credentials.

## 1533

**Question.** On EKS: IRSA is annotated on the ServiceAccount and the SDK still uses the node role. Why (the app has to use a token-file credentials chain; the annotation alone does not swap credentials inside an old SDK)? What did the cluster abstraction hide?

**Cause.** The ServiceAccount annotation does not swap credentials inside an old SDK. The SDK is still using the node role because it never read the projected token file.

**Change.** Use a credentials chain that reads the web identity token file. The annotation alone is not a code change.

**Guard.** The process env or credential log shows the assumed role, not the node role.

**Do not.** Annotate the ServiceAccount again and restart with the same binary.

## 1534

**Question.** On GKE: Workload Identity is on and the pod uses the node pool's default service account in GCP. Why (the Kubernetes ServiceAccount was not bound to the Google service account)? What did the cluster abstraction hide?

**Cause.** GKE Workload Identity is enabled and the pod still uses the node pool's Google service account. The Kubernetes ServiceAccount was not bound to the Google service account.

**Change.** Bind that Kubernetes ServiceAccount to the Google service account you intend. Enabling the feature on the cluster is not the binding.

**Guard.** The token audience and the bound service account match.

**Do not.** Give the node pool service account more IAM roles.

## 1535

**Question.** On GKE: Autopilot rejects a pod that sets a privileged sidecar. Why (the mode is an admission policy, not just a billing plan)? What did the cluster abstraction hide?

**Cause.** GKE Autopilot rejected a privileged sidecar. Autopilot is an admission policy, not only a billing plan. The same YAML is accepted on a standard cluster and refused here.

**Change.** Drop the privileged sidecar or run it on a cluster mode that allows it. Do not expect a support ticket to disable Autopilot admission for one pod.

**Guard.** Autopilot constraints are in CI for this manifest.

**Do not.** Switch the workload to privileged and keep the Autopilot cluster.

## 1536

**Question.** On AKS: the pod uses a user-assigned identity that is attached to the VMSS and not to the pod identity add-on. Why (node identity and workload identity are different principals)? What did the cluster abstraction hide?

**Cause.** The identity is attached to the AKS node VMSS. That is the node identity. Workload identity is a different principal. The pod is not that VM.

**Change.** Bind the workload identity the pod's ServiceAccount should use. Do not add API permissions to the node identity so the pod happens to work.

**Guard.** Node identity and pod identity are separate in the design.

**Do not.** Put the application permission on the node pool identity.

## 1537

**Question.** On AKS: Azure CNI overlay plus a NetworkPolicy provider that was not installed. Why (the policy objects are inert)? What did the cluster abstraction hide?

**Cause.** NetworkPolicy objects are present and the Azure CNI overlay has no policy provider installed. The objects are inert. Traffic that should be denied still flows.

**Change.** Install the policy engine you think you turned on, then test a deny. A YAML apply is not enforcement. EKS and GKE also do nothing with NetworkPolicy if the CNI feature is off.

**Guard.** A deny test fails closed on this cluster.

**Do not.** Add more NetworkPolicy objects.

## 1538

**Question.** On a managed control plane: you cannot SSH to etcd to compact it. Why (you use the cloud API and you still alert on etcd size)? What did the cluster abstraction hide?

**Cause.** The control plane is managed. You cannot SSH to etcd to compact it. The failure mode is the same quota. The access path is not.

**Change.** Use the cloud API and the documented compact path, and still alert on etcd size. Managed does not mean the database cannot fill.

**Guard.** etcd size is an alert even though you cannot see the process.

**Do not.** Open a shell on a worker and look for etcd. It is not there.

## 1539

**Question.** On a managed node pool: you patched a node by hand and the pool replace wiped it. Why (node pools are cattle; the change belongs in the pool spec or in a DaemonSet)? What did the cluster abstraction hide?

**Cause.** A package installed over SSH was wiped when the managed node pool replaced the node. Nodes are cattle. The pool spec is the source.

**Change.** Put the change in the image, a DaemonSet, or the node pool spec. Do not SSH a fix onto one node and expect it to survive.

**Guard.** A replaced node still has the change.

**Do not.** SSH to the replacement and install the package again.

## 1540

**Question.** The checkout API runs today from Compose using depends_on. What is the Kubernetes replacement (init container or a probe, not a Kubernetes equivalent of depends_on)? What incident do you get if you translate it literally?

**Cause.** checkout API uses Compose `depends_on. What is the Kubernetes replacement (init container or a probe, not a Kubernetes equivalent of depends_on)? What incident do you get if you translate it literally?`. Copying that key into a Kubernetes manifest does not preserve the behavior.

**Change.** Translate the intent, not the Compose key.

**Guard.** The Kubernetes manifest is reviewed against the runtime behavior, not against a line-by-line Compose mapping.

**Do not.** Paste the Compose file into a ConfigMap and expect the cluster to run it.

## 1541

**Question.** The billing consumer runs today from Compose using depends_on. What is the Kubernetes replacement (init container or a probe, not a Kubernetes equivalent of depends_on)? What incident do you get if you translate it literally?

**Cause.** billing consumer uses Compose `depends_on. What is the Kubernetes replacement (init container or a probe, not a Kubernetes equivalent of depends_on)? What incident do you get if you translate it literally?`. Copying that key into a Kubernetes manifest does not preserve the behavior.

**Change.** Translate the intent, not the Compose key.

**Guard.** The Kubernetes manifest is reviewed against the runtime behavior, not against a line-by-line Compose mapping.

**Do not.** Paste the Compose file into a ConfigMap and expect the cluster to run it.

## 1542

**Question.** The auth gateway runs today from Compose using depends_on. What is the Kubernetes replacement (init container or a probe, not a Kubernetes equivalent of depends_on)? What incident do you get if you translate it literally?

**Cause.** auth gateway uses Compose `depends_on. What is the Kubernetes replacement (init container or a probe, not a Kubernetes equivalent of depends_on)? What incident do you get if you translate it literally?`. Copying that key into a Kubernetes manifest does not preserve the behavior.

**Change.** Translate the intent, not the Compose key.

**Guard.** The Kubernetes manifest is reviewed against the runtime behavior, not against a line-by-line Compose mapping.

**Do not.** Paste the Compose file into a ConfigMap and expect the cluster to run it.

## 1543

**Question.** The catalog API runs today from Compose using depends_on. What is the Kubernetes replacement (init container or a probe, not a Kubernetes equivalent of depends_on)? What incident do you get if you translate it literally?

**Cause.** catalog API uses Compose `depends_on. What is the Kubernetes replacement (init container or a probe, not a Kubernetes equivalent of depends_on)? What incident do you get if you translate it literally?`. Copying that key into a Kubernetes manifest does not preserve the behavior.

**Change.** Translate the intent, not the Compose key.

**Guard.** The Kubernetes manifest is reviewed against the runtime behavior, not against a line-by-line Compose mapping.

**Do not.** Paste the Compose file into a ConfigMap and expect the cluster to run it.

## 1544

**Question.** The checkout API runs today from Compose using docker compose ports. What is the Kubernetes replacement (a Service plus containerPort, and the host port is not automatically the NodePort)? What incident do you get if you translate it literally?

**Cause.** checkout API uses Compose `docker compose ports. What is the Kubernetes replacement (a Service plus containerPort, and the host port is not automatically the NodePort)? What incident do you get if you translate it literally?`. Copying that key into a Kubernetes manifest does not preserve the behavior.

**Change.** Translate the intent, not the Compose key.

**Guard.** The Kubernetes manifest is reviewed against the runtime behavior, not against a line-by-line Compose mapping.

**Do not.** Paste the Compose file into a ConfigMap and expect the cluster to run it.

## 1545

**Question.** The billing consumer runs today from Compose using docker compose ports. What is the Kubernetes replacement (a Service plus containerPort, and the host port is not automatically the NodePort)? What incident do you get if you translate it literally?

**Cause.** billing consumer uses Compose `docker compose ports. What is the Kubernetes replacement (a Service plus containerPort, and the host port is not automatically the NodePort)? What incident do you get if you translate it literally?`. Copying that key into a Kubernetes manifest does not preserve the behavior.

**Change.** Translate the intent, not the Compose key.

**Guard.** The Kubernetes manifest is reviewed against the runtime behavior, not against a line-by-line Compose mapping.

**Do not.** Paste the Compose file into a ConfigMap and expect the cluster to run it.

## 1546

**Question.** The auth gateway runs today from Compose using docker compose ports. What is the Kubernetes replacement (a Service plus containerPort, and the host port is not automatically the NodePort)? What incident do you get if you translate it literally?

**Cause.** auth gateway uses Compose `docker compose ports. What is the Kubernetes replacement (a Service plus containerPort, and the host port is not automatically the NodePort)? What incident do you get if you translate it literally?`. Copying that key into a Kubernetes manifest does not preserve the behavior.

**Change.** Translate the intent, not the Compose key.

**Guard.** The Kubernetes manifest is reviewed against the runtime behavior, not against a line-by-line Compose mapping.

**Do not.** Paste the Compose file into a ConfigMap and expect the cluster to run it.

## 1547

**Question.** The catalog API runs today from Compose using docker compose ports. What is the Kubernetes replacement (a Service plus containerPort, and the host port is not automatically the NodePort)? What incident do you get if you translate it literally?

**Cause.** catalog API uses Compose `docker compose ports. What is the Kubernetes replacement (a Service plus containerPort, and the host port is not automatically the NodePort)? What incident do you get if you translate it literally?`. Copying that key into a Kubernetes manifest does not preserve the behavior.

**Change.** Translate the intent, not the Compose key.

**Guard.** The Kubernetes manifest is reviewed against the runtime behavior, not against a line-by-line Compose mapping.

**Do not.** Paste the Compose file into a ConfigMap and expect the cluster to run it.

## 1548

**Question.** The checkout API runs today from Compose using env_file. What is the Kubernetes replacement (a Secret or ConfigMap you have to create; Kubernetes will not read your .env)? What incident do you get if you translate it literally?

**Cause.** checkout API uses Compose `env_file. What is the Kubernetes replacement (a Secret or ConfigMap you have to create; Kubernetes will not read your .env)? What incident do you get if you translate it literally?`. Copying that key into a Kubernetes manifest does not preserve the behavior.

**Change.** Translate the intent, not the Compose key.

**Guard.** The Kubernetes manifest is reviewed against the runtime behavior, not against a line-by-line Compose mapping.

**Do not.** Paste the Compose file into a ConfigMap and expect the cluster to run it.

## 1549

**Question.** The billing consumer runs today from Compose using env_file. What is the Kubernetes replacement (a Secret or ConfigMap you have to create; Kubernetes will not read your .env)? What incident do you get if you translate it literally?

**Cause.** billing consumer uses Compose `env_file. What is the Kubernetes replacement (a Secret or ConfigMap you have to create; Kubernetes will not read your .env)? What incident do you get if you translate it literally?`. Copying that key into a Kubernetes manifest does not preserve the behavior.

**Change.** Translate the intent, not the Compose key.

**Guard.** The Kubernetes manifest is reviewed against the runtime behavior, not against a line-by-line Compose mapping.

**Do not.** Paste the Compose file into a ConfigMap and expect the cluster to run it.

## 1550

**Question.** The auth gateway runs today from Compose using env_file. What is the Kubernetes replacement (a Secret or ConfigMap you have to create; Kubernetes will not read your .env)? What incident do you get if you translate it literally?

**Cause.** auth gateway uses Compose `env_file. What is the Kubernetes replacement (a Secret or ConfigMap you have to create; Kubernetes will not read your .env)? What incident do you get if you translate it literally?`. Copying that key into a Kubernetes manifest does not preserve the behavior.

**Change.** Translate the intent, not the Compose key.

**Guard.** The Kubernetes manifest is reviewed against the runtime behavior, not against a line-by-line Compose mapping.

**Do not.** Paste the Compose file into a ConfigMap and expect the cluster to run it.

## 1551

**Question.** The catalog API runs today from Compose using env_file. What is the Kubernetes replacement (a Secret or ConfigMap you have to create; Kubernetes will not read your .env)? What incident do you get if you translate it literally?

**Cause.** catalog API uses Compose `env_file. What is the Kubernetes replacement (a Secret or ConfigMap you have to create; Kubernetes will not read your .env)? What incident do you get if you translate it literally?`. Copying that key into a Kubernetes manifest does not preserve the behavior.

**Change.** Translate the intent, not the Compose key.

**Guard.** The Kubernetes manifest is reviewed against the runtime behavior, not against a line-by-line Compose mapping.

**Do not.** Paste the Compose file into a ConfigMap and expect the cluster to run it.

## 1552

**Question.** The checkout API runs today from Compose using build: . What is the Kubernetes replacement (a registry image reference; the apiserver does not build)? What incident do you get if you translate it literally?

**Cause.** checkout API uses Compose `build: . What is the Kubernetes replacement (a registry image reference; the apiserver does not build)? What incident do you get if you translate it literally?`. Copying that key into a Kubernetes manifest does not preserve the behavior.

**Change.** Translate the intent, not the Compose key.

**Guard.** The Kubernetes manifest is reviewed against the runtime behavior, not against a line-by-line Compose mapping.

**Do not.** Paste the Compose file into a ConfigMap and expect the cluster to run it.

## 1553

**Question.** The billing consumer runs today from Compose using build: . What is the Kubernetes replacement (a registry image reference; the apiserver does not build)? What incident do you get if you translate it literally?

**Cause.** billing consumer uses Compose `build: . What is the Kubernetes replacement (a registry image reference; the apiserver does not build)? What incident do you get if you translate it literally?`. Copying that key into a Kubernetes manifest does not preserve the behavior.

**Change.** Translate the intent, not the Compose key.

**Guard.** The Kubernetes manifest is reviewed against the runtime behavior, not against a line-by-line Compose mapping.

**Do not.** Paste the Compose file into a ConfigMap and expect the cluster to run it.

## 1554

**Question.** The auth gateway runs today from Compose using build: . What is the Kubernetes replacement (a registry image reference; the apiserver does not build)? What incident do you get if you translate it literally?

**Cause.** auth gateway uses Compose `build: . What is the Kubernetes replacement (a registry image reference; the apiserver does not build)? What incident do you get if you translate it literally?`. Copying that key into a Kubernetes manifest does not preserve the behavior.

**Change.** Translate the intent, not the Compose key.

**Guard.** The Kubernetes manifest is reviewed against the runtime behavior, not against a line-by-line Compose mapping.

**Do not.** Paste the Compose file into a ConfigMap and expect the cluster to run it.

## 1555

**Question.** The catalog API runs today from Compose using build: . What is the Kubernetes replacement (a registry image reference; the apiserver does not build)? What incident do you get if you translate it literally?

**Cause.** catalog API uses Compose `build: . What is the Kubernetes replacement (a registry image reference; the apiserver does not build)? What incident do you get if you translate it literally?`. Copying that key into a Kubernetes manifest does not preserve the behavior.

**Change.** Translate the intent, not the Compose key.

**Guard.** The Kubernetes manifest is reviewed against the runtime behavior, not against a line-by-line Compose mapping.

**Do not.** Paste the Compose file into a ConfigMap and expect the cluster to run it.

## 1556

**Question.** The checkout API runs today from Compose using restart: always. What is the Kubernetes replacement (a controller's restartPolicy and replica count)? What incident do you get if you translate it literally?

**Cause.** checkout API uses Compose `restart: always. What is the Kubernetes replacement (a controller's restartPolicy and replica count)? What incident do you get if you translate it literally?`. Copying that key into a Kubernetes manifest does not preserve the behavior.

**Change.** Translate the intent, not the Compose key.

**Guard.** The Kubernetes manifest is reviewed against the runtime behavior, not against a line-by-line Compose mapping.

**Do not.** Paste the Compose file into a ConfigMap and expect the cluster to run it.

## 1557

**Question.** The billing consumer runs today from Compose using restart: always. What is the Kubernetes replacement (a controller's restartPolicy and replica count)? What incident do you get if you translate it literally?

**Cause.** billing consumer uses Compose `restart: always. What is the Kubernetes replacement (a controller's restartPolicy and replica count)? What incident do you get if you translate it literally?`. Copying that key into a Kubernetes manifest does not preserve the behavior.

**Change.** Translate the intent, not the Compose key.

**Guard.** The Kubernetes manifest is reviewed against the runtime behavior, not against a line-by-line Compose mapping.

**Do not.** Paste the Compose file into a ConfigMap and expect the cluster to run it.

## 1558

**Question.** The auth gateway runs today from Compose using restart: always. What is the Kubernetes replacement (a controller's restartPolicy and replica count)? What incident do you get if you translate it literally?

**Cause.** auth gateway uses Compose `restart: always. What is the Kubernetes replacement (a controller's restartPolicy and replica count)? What incident do you get if you translate it literally?`. Copying that key into a Kubernetes manifest does not preserve the behavior.

**Change.** Translate the intent, not the Compose key.

**Guard.** The Kubernetes manifest is reviewed against the runtime behavior, not against a line-by-line Compose mapping.

**Do not.** Paste the Compose file into a ConfigMap and expect the cluster to run it.

## 1559

**Question.** The catalog API runs today from Compose using restart: always. What is the Kubernetes replacement (a controller's restartPolicy and replica count)? What incident do you get if you translate it literally?

**Cause.** catalog API uses Compose `restart: always. What is the Kubernetes replacement (a controller's restartPolicy and replica count)? What incident do you get if you translate it literally?`. Copying that key into a Kubernetes manifest does not preserve the behavior.

**Change.** Translate the intent, not the Compose key.

**Guard.** The Kubernetes manifest is reviewed against the runtime behavior, not against a line-by-line Compose mapping.

**Do not.** Paste the Compose file into a ConfigMap and expect the cluster to run it.

## 1560

**Question.** The checkout API runs today from Compose using a named volume with the local driver. What is the Kubernetes replacement (a PVC and a StorageClass, and it will not be 'the same disk' on another node unless the class says so)? What incident do you get if you translate it literally?

**Cause.** checkout API uses Compose `a named volume with the local driver. What is the Kubernetes replacement (a PVC and a StorageClass, and it will not be 'the same disk' on another node unless the class says so)? What incident do you get if you translate it literally?`. Copying that key into a Kubernetes manifest does not preserve the behavior.

**Change.** Translate the intent, not the Compose key.

**Guard.** The Kubernetes manifest is reviewed against the runtime behavior, not against a line-by-line Compose mapping.

**Do not.** Paste the Compose file into a ConfigMap and expect the cluster to run it.

## 1561

**Question.** The billing consumer runs today from Compose using a named volume with the local driver. What is the Kubernetes replacement (a PVC and a StorageClass, and it will not be 'the same disk' on another node unless the class says so)? What incident do you get if you translate it literally?

**Cause.** billing consumer uses Compose `a named volume with the local driver. What is the Kubernetes replacement (a PVC and a StorageClass, and it will not be 'the same disk' on another node unless the class says so)? What incident do you get if you translate it literally?`. Copying that key into a Kubernetes manifest does not preserve the behavior.

**Change.** Translate the intent, not the Compose key.

**Guard.** The Kubernetes manifest is reviewed against the runtime behavior, not against a line-by-line Compose mapping.

**Do not.** Paste the Compose file into a ConfigMap and expect the cluster to run it.

## 1562

**Question.** The auth gateway runs today from Compose using a named volume with the local driver. What is the Kubernetes replacement (a PVC and a StorageClass, and it will not be 'the same disk' on another node unless the class says so)? What incident do you get if you translate it literally?

**Cause.** auth gateway uses Compose `a named volume with the local driver. What is the Kubernetes replacement (a PVC and a StorageClass, and it will not be 'the same disk' on another node unless the class says so)? What incident do you get if you translate it literally?`. Copying that key into a Kubernetes manifest does not preserve the behavior.

**Change.** Translate the intent, not the Compose key.

**Guard.** The Kubernetes manifest is reviewed against the runtime behavior, not against a line-by-line Compose mapping.

**Do not.** Paste the Compose file into a ConfigMap and expect the cluster to run it.

## 1563

**Question.** The catalog API runs today from Compose using a named volume with the local driver. What is the Kubernetes replacement (a PVC and a StorageClass, and it will not be 'the same disk' on another node unless the class says so)? What incident do you get if you translate it literally?

**Cause.** catalog API uses Compose `a named volume with the local driver. What is the Kubernetes replacement (a PVC and a StorageClass, and it will not be 'the same disk' on another node unless the class says so)? What incident do you get if you translate it literally?`. Copying that key into a Kubernetes manifest does not preserve the behavior.

**Change.** Translate the intent, not the Compose key.

**Guard.** The Kubernetes manifest is reviewed against the runtime behavior, not against a line-by-line Compose mapping.

**Do not.** Paste the Compose file into a ConfigMap and expect the cluster to run it.

## 1564

**Question.** The checkout API runs today from Compose using localhost between containers. What is the Kubernetes replacement (a Service DNS name)? What incident do you get if you translate it literally?

**Cause.** checkout API uses Compose `localhost between containers. What is the Kubernetes replacement (a Service DNS name)? What incident do you get if you translate it literally?`. Copying that key into a Kubernetes manifest does not preserve the behavior.

**Change.** Translate the intent, not the Compose key.

**Guard.** The Kubernetes manifest is reviewed against the runtime behavior, not against a line-by-line Compose mapping.

**Do not.** Paste the Compose file into a ConfigMap and expect the cluster to run it.

## 1565

**Question.** The billing consumer runs today from Compose using localhost between containers. What is the Kubernetes replacement (a Service DNS name)? What incident do you get if you translate it literally?

**Cause.** billing consumer uses Compose `localhost between containers. What is the Kubernetes replacement (a Service DNS name)? What incident do you get if you translate it literally?`. Copying that key into a Kubernetes manifest does not preserve the behavior.

**Change.** Translate the intent, not the Compose key.

**Guard.** The Kubernetes manifest is reviewed against the runtime behavior, not against a line-by-line Compose mapping.

**Do not.** Paste the Compose file into a ConfigMap and expect the cluster to run it.

## 1566

**Question.** The auth gateway runs today from Compose using localhost between containers. What is the Kubernetes replacement (a Service DNS name)? What incident do you get if you translate it literally?

**Cause.** auth gateway uses Compose `localhost between containers. What is the Kubernetes replacement (a Service DNS name)? What incident do you get if you translate it literally?`. Copying that key into a Kubernetes manifest does not preserve the behavior.

**Change.** Translate the intent, not the Compose key.

**Guard.** The Kubernetes manifest is reviewed against the runtime behavior, not against a line-by-line Compose mapping.

**Do not.** Paste the Compose file into a ConfigMap and expect the cluster to run it.

## 1567

**Question.** The catalog API runs today from Compose using localhost between containers. What is the Kubernetes replacement (a Service DNS name)? What incident do you get if you translate it literally?

**Cause.** catalog API uses Compose `localhost between containers. What is the Kubernetes replacement (a Service DNS name)? What incident do you get if you translate it literally?`. Copying that key into a Kubernetes manifest does not preserve the behavior.

**Change.** Translate the intent, not the Compose key.

**Guard.** The Kubernetes manifest is reviewed against the runtime behavior, not against a line-by-line Compose mapping.

**Do not.** Paste the Compose file into a ConfigMap and expect the cluster to run it.

## 1568

**Question.** The checkout API runs today from Compose using cap_add and privileged in compose. What is the Kubernetes replacement (a securityContext that Pod Security will reject in a restricted namespace)? What incident do you get if you translate it literally?

**Cause.** checkout API uses Compose `cap_add and privileged in compose. What is the Kubernetes replacement (a securityContext that Pod Security will reject in a restricted namespace)? What incident do you get if you translate it literally?`. Copying that key into a Kubernetes manifest does not preserve the behavior.

**Change.** Translate the intent, not the Compose key.

**Guard.** The Kubernetes manifest is reviewed against the runtime behavior, not against a line-by-line Compose mapping.

**Do not.** Paste the Compose file into a ConfigMap and expect the cluster to run it.

## 1569

**Question.** The billing consumer runs today from Compose using cap_add and privileged in compose. What is the Kubernetes replacement (a securityContext that Pod Security will reject in a restricted namespace)? What incident do you get if you translate it literally?

**Cause.** billing consumer uses Compose `cap_add and privileged in compose. What is the Kubernetes replacement (a securityContext that Pod Security will reject in a restricted namespace)? What incident do you get if you translate it literally?`. Copying that key into a Kubernetes manifest does not preserve the behavior.

**Change.** Translate the intent, not the Compose key.

**Guard.** The Kubernetes manifest is reviewed against the runtime behavior, not against a line-by-line Compose mapping.

**Do not.** Paste the Compose file into a ConfigMap and expect the cluster to run it.

## 1570

**Question.** The auth gateway runs today from Compose using cap_add and privileged in compose. What is the Kubernetes replacement (a securityContext that Pod Security will reject in a restricted namespace)? What incident do you get if you translate it literally?

**Cause.** auth gateway uses Compose `cap_add and privileged in compose. What is the Kubernetes replacement (a securityContext that Pod Security will reject in a restricted namespace)? What incident do you get if you translate it literally?`. Copying that key into a Kubernetes manifest does not preserve the behavior.

**Change.** Translate the intent, not the Compose key.

**Guard.** The Kubernetes manifest is reviewed against the runtime behavior, not against a line-by-line Compose mapping.

**Do not.** Paste the Compose file into a ConfigMap and expect the cluster to run it.

## 1571

**Question.** The catalog API runs today from Compose using cap_add and privileged in compose. What is the Kubernetes replacement (a securityContext that Pod Security will reject in a restricted namespace)? What incident do you get if you translate it literally?

**Cause.** catalog API uses Compose `cap_add and privileged in compose. What is the Kubernetes replacement (a securityContext that Pod Security will reject in a restricted namespace)? What incident do you get if you translate it literally?`. Copying that key into a Kubernetes manifest does not preserve the behavior.

**Change.** Translate the intent, not the Compose key.

**Guard.** The Kubernetes manifest is reviewed against the runtime behavior, not against a line-by-line Compose mapping.

**Do not.** Paste the Compose file into a ConfigMap and expect the cluster to run it.

## 1572

**Question.** The checkout API runs today from Compose using profiles for optional tools. What is the Kubernetes replacement (a separate Deployment or a debug namespace, not a compose profile)? What incident do you get if you translate it literally?

**Cause.** checkout API uses Compose `profiles for optional tools. What is the Kubernetes replacement (a separate Deployment or a debug namespace, not a compose profile)? What incident do you get if you translate it literally?`. Copying that key into a Kubernetes manifest does not preserve the behavior.

**Change.** Translate the intent, not the Compose key.

**Guard.** The Kubernetes manifest is reviewed against the runtime behavior, not against a line-by-line Compose mapping.

**Do not.** Paste the Compose file into a ConfigMap and expect the cluster to run it.

## 1573

**Question.** The billing consumer runs today from Compose using profiles for optional tools. What is the Kubernetes replacement (a separate Deployment or a debug namespace, not a compose profile)? What incident do you get if you translate it literally?

**Cause.** billing consumer uses Compose `profiles for optional tools. What is the Kubernetes replacement (a separate Deployment or a debug namespace, not a compose profile)? What incident do you get if you translate it literally?`. Copying that key into a Kubernetes manifest does not preserve the behavior.

**Change.** Translate the intent, not the Compose key.

**Guard.** The Kubernetes manifest is reviewed against the runtime behavior, not against a line-by-line Compose mapping.

**Do not.** Paste the Compose file into a ConfigMap and expect the cluster to run it.

## 1574

**Question.** The auth gateway runs today from Compose using profiles for optional tools. What is the Kubernetes replacement (a separate Deployment or a debug namespace, not a compose profile)? What incident do you get if you translate it literally?

**Cause.** auth gateway uses Compose `profiles for optional tools. What is the Kubernetes replacement (a separate Deployment or a debug namespace, not a compose profile)? What incident do you get if you translate it literally?`. Copying that key into a Kubernetes manifest does not preserve the behavior.

**Change.** Translate the intent, not the Compose key.

**Guard.** The Kubernetes manifest is reviewed against the runtime behavior, not against a line-by-line Compose mapping.

**Do not.** Paste the Compose file into a ConfigMap and expect the cluster to run it.

## 1575

**Question.** The catalog API runs today from Compose using profiles for optional tools. What is the Kubernetes replacement (a separate Deployment or a debug namespace, not a compose profile)? What incident do you get if you translate it literally?

**Cause.** catalog API uses Compose `profiles for optional tools. What is the Kubernetes replacement (a separate Deployment or a debug namespace, not a compose profile)? What incident do you get if you translate it literally?`. Copying that key into a Kubernetes manifest does not preserve the behavior.

**Change.** Translate the intent, not the Compose key.

**Guard.** The Kubernetes manifest is reviewed against the runtime behavior, not against a line-by-line Compose mapping.

**Do not.** Paste the Compose file into a ConfigMap and expect the cluster to run it.

## 1576

**Question.** The checkout API runs today from Compose using one compose file with prod and dev. What is the Kubernetes replacement (two namespaces or two overlays, with different resource and replica settings)? What incident do you get if you translate it literally?

**Cause.** checkout API uses Compose `one compose file with prod and dev. What is the Kubernetes replacement (two namespaces or two overlays, with different resource and replica settings)? What incident do you get if you translate it literally?`. Copying that key into a Kubernetes manifest does not preserve the behavior.

**Change.** Translate the intent, not the Compose key.

**Guard.** The Kubernetes manifest is reviewed against the runtime behavior, not against a line-by-line Compose mapping.

**Do not.** Paste the Compose file into a ConfigMap and expect the cluster to run it.

## 1577

**Question.** The billing consumer runs today from Compose using one compose file with prod and dev. What is the Kubernetes replacement (two namespaces or two overlays, with different resource and replica settings)? What incident do you get if you translate it literally?

**Cause.** billing consumer uses Compose `one compose file with prod and dev. What is the Kubernetes replacement (two namespaces or two overlays, with different resource and replica settings)? What incident do you get if you translate it literally?`. Copying that key into a Kubernetes manifest does not preserve the behavior.

**Change.** Translate the intent, not the Compose key.

**Guard.** The Kubernetes manifest is reviewed against the runtime behavior, not against a line-by-line Compose mapping.

**Do not.** Paste the Compose file into a ConfigMap and expect the cluster to run it.

## 1578

**Question.** The auth gateway runs today from Compose using one compose file with prod and dev. What is the Kubernetes replacement (two namespaces or two overlays, with different resource and replica settings)? What incident do you get if you translate it literally?

**Cause.** auth gateway uses Compose `one compose file with prod and dev. What is the Kubernetes replacement (two namespaces or two overlays, with different resource and replica settings)? What incident do you get if you translate it literally?`. Copying that key into a Kubernetes manifest does not preserve the behavior.

**Change.** Translate the intent, not the Compose key.

**Guard.** The Kubernetes manifest is reviewed against the runtime behavior, not against a line-by-line Compose mapping.

**Do not.** Paste the Compose file into a ConfigMap and expect the cluster to run it.

## 1579

**Question.** The catalog API runs today from Compose using one compose file with prod and dev. What is the Kubernetes replacement (two namespaces or two overlays, with different resource and replica settings)? What incident do you get if you translate it literally?

**Cause.** catalog API uses Compose `one compose file with prod and dev. What is the Kubernetes replacement (two namespaces or two overlays, with different resource and replica settings)? What incident do you get if you translate it literally?`. Copying that key into a Kubernetes manifest does not preserve the behavior.

**Change.** Translate the intent, not the Compose key.

**Guard.** The Kubernetes manifest is reviewed against the runtime behavior, not against a line-by-line Compose mapping.

**Do not.** Paste the Compose file into a ConfigMap and expect the cluster to run it.

## 1580

**Question.** You are paged for the checkout API. kubectl get pods shows 0/1 Running and RESTARTS 0. That means it is not crashing; it is not ready. Why is the next check `describe the readiness probe and the endpoints` rather than a restart?

**Cause.** You are paged for checkout API. kubectl get pods shows 0/1 Running and RESTARTS 0. That means it is not crashing; it is not ready. Why is the next check `describe the readiness probe and the endpoints` rather than a restart? It is not crashing. It is not Ready. Restarts would be climbing if the process were exiting.

**Change.** Describe the readiness probe and the endpoints. A restart throws away the pod that is telling you why it is unready.

**Guard.** The first command is the one that distinguishes this status from a restart.

**Do not.** Restart the workload because a page arrived.

## 1581

**Question.** You are paged for the invoice worker. kubectl get pods shows 0/1 Running and RESTARTS 0. That means it is not crashing; it is not ready. Why is the next check `describe the readiness probe and the endpoints` rather than a restart?

**Cause.** You are paged for invoice worker. kubectl get pods shows 0/1 Running and RESTARTS 0. That means it is not crashing; it is not ready. Why is the next check `describe the readiness probe and the endpoints` rather than a restart? It is not crashing. It is not Ready. Restarts would be climbing if the process were exiting.

**Change.** Describe the readiness probe and the endpoints. A restart throws away the pod that is telling you why it is unready.

**Guard.** The first command is the one that distinguishes this status from a restart.

**Do not.** Restart the workload because a page arrived.

## 1582

**Question.** You are paged for the auth gateway. kubectl get pods shows 0/1 Running and RESTARTS 0. That means it is not crashing; it is not ready. Why is the next check `describe the readiness probe and the endpoints` rather than a restart?

**Cause.** You are paged for auth gateway. kubectl get pods shows 0/1 Running and RESTARTS 0. That means it is not crashing; it is not ready. Why is the next check `describe the readiness probe and the endpoints` rather than a restart? It is not crashing. It is not Ready. Restarts would be climbing if the process were exiting.

**Change.** Describe the readiness probe and the endpoints. A restart throws away the pod that is telling you why it is unready.

**Guard.** The first command is the one that distinguishes this status from a restart.

**Do not.** Restart the workload because a page arrived.

## 1583

**Question.** You are paged for the catalog API. kubectl get pods shows 0/1 Running and RESTARTS 0. That means it is not crashing; it is not ready. Why is the next check `describe the readiness probe and the endpoints` rather than a restart?

**Cause.** You are paged for catalog API. kubectl get pods shows 0/1 Running and RESTARTS 0. That means it is not crashing; it is not ready. Why is the next check `describe the readiness probe and the endpoints` rather than a restart? It is not crashing. It is not Ready. Restarts would be climbing if the process were exiting.

**Change.** Describe the readiness probe and the endpoints. A restart throws away the pod that is telling you why it is unready.

**Guard.** The first command is the one that distinguishes this status from a restart.

**Do not.** Restart the workload because a page arrived.

## 1584

**Question.** You are paged for the notification sender. kubectl get pods shows 0/1 Running and RESTARTS 0. That means it is not crashing; it is not ready. Why is the next check `describe the readiness probe and the endpoints` rather than a restart?

**Cause.** You are paged for notification sender. kubectl get pods shows 0/1 Running and RESTARTS 0. That means it is not crashing; it is not ready. Why is the next check `describe the readiness probe and the endpoints` rather than a restart? It is not crashing. It is not Ready. Restarts would be climbing if the process were exiting.

**Change.** Describe the readiness probe and the endpoints. A restart throws away the pod that is telling you why it is unready.

**Guard.** The first command is the one that distinguishes this status from a restart.

**Do not.** Restart the workload because a page arrived.

## 1585

**Question.** You are paged for the checkout API. RESTARTS is 40 and STATUS is CrashLoopBackOff. That means the process is exiting. Why is the next check `logs --previous and lastState.terminated` rather than a restart?

**Cause.** You are paged for checkout API. RESTARTS is 40 and STATUS is CrashLoopBackOff. That means the process is exiting. Why is the next check `logs --previous and lastState.terminated` rather than a restart? The process is exiting, and the kubelet is backing off. The status word is the wait, not the cause.

**Change.** logs --previous and lastState.terminated. A restart of a Deployment recreates the same exit.

**Guard.** The first command is the one that distinguishes this status from a restart.

**Do not.** Restart the workload because a page arrived.

## 1586

**Question.** You are paged for the invoice worker. RESTARTS is 40 and STATUS is CrashLoopBackOff. That means the process is exiting. Why is the next check `logs --previous and lastState.terminated` rather than a restart?

**Cause.** You are paged for invoice worker. RESTARTS is 40 and STATUS is CrashLoopBackOff. That means the process is exiting. Why is the next check `logs --previous and lastState.terminated` rather than a restart? The process is exiting, and the kubelet is backing off. The status word is the wait, not the cause.

**Change.** logs --previous and lastState.terminated. A restart of a Deployment recreates the same exit.

**Guard.** The first command is the one that distinguishes this status from a restart.

**Do not.** Restart the workload because a page arrived.

## 1587

**Question.** You are paged for the auth gateway. RESTARTS is 40 and STATUS is CrashLoopBackOff. That means the process is exiting. Why is the next check `logs --previous and lastState.terminated` rather than a restart?

**Cause.** You are paged for auth gateway. RESTARTS is 40 and STATUS is CrashLoopBackOff. That means the process is exiting. Why is the next check `logs --previous and lastState.terminated` rather than a restart? The process is exiting, and the kubelet is backing off. The status word is the wait, not the cause.

**Change.** logs --previous and lastState.terminated. A restart of a Deployment recreates the same exit.

**Guard.** The first command is the one that distinguishes this status from a restart.

**Do not.** Restart the workload because a page arrived.

## 1588

**Question.** You are paged for the catalog API. RESTARTS is 40 and STATUS is CrashLoopBackOff. That means the process is exiting. Why is the next check `logs --previous and lastState.terminated` rather than a restart?

**Cause.** You are paged for catalog API. RESTARTS is 40 and STATUS is CrashLoopBackOff. That means the process is exiting. Why is the next check `logs --previous and lastState.terminated` rather than a restart? The process is exiting, and the kubelet is backing off. The status word is the wait, not the cause.

**Change.** logs --previous and lastState.terminated. A restart of a Deployment recreates the same exit.

**Guard.** The first command is the one that distinguishes this status from a restart.

**Do not.** Restart the workload because a page arrived.

## 1589

**Question.** You are paged for the notification sender. RESTARTS is 40 and STATUS is CrashLoopBackOff. That means the process is exiting. Why is the next check `logs --previous and lastState.terminated` rather than a restart?

**Cause.** You are paged for notification sender. RESTARTS is 40 and STATUS is CrashLoopBackOff. That means the process is exiting. Why is the next check `logs --previous and lastState.terminated` rather than a restart? The process is exiting, and the kubelet is backing off. The status word is the wait, not the cause.

**Change.** logs --previous and lastState.terminated. A restart of a Deployment recreates the same exit.

**Guard.** The first command is the one that distinguishes this status from a restart.

**Do not.** Restart the workload because a page arrived.

## 1590

**Question.** You are paged for the checkout API. STATUS is Pending and there are no events yet. That means the pod may not have been scheduled or the event TTL expired. Why is the next check `describe anyway and check quota and PVC` rather than a restart?

**Cause.** You are paged for checkout API. STATUS is Pending and there are no events yet. That means the pod may not have been scheduled or the event TTL expired. Why is the next check `describe anyway and check quota and PVC` rather than a restart? The pod may not have been scheduled, or the event TTL expired. Absence of events is not proof the spec is valid.

**Change.** Describe it anyway, and check quota and PVCs. A restart does not create a node or a quota.

**Guard.** The first command is the one that distinguishes this status from a restart.

**Do not.** Restart the workload because a page arrived.

## 1591

**Question.** You are paged for the invoice worker. STATUS is Pending and there are no events yet. That means the pod may not have been scheduled or the event TTL expired. Why is the next check `describe anyway and check quota and PVC` rather than a restart?

**Cause.** You are paged for invoice worker. STATUS is Pending and there are no events yet. That means the pod may not have been scheduled or the event TTL expired. Why is the next check `describe anyway and check quota and PVC` rather than a restart? The pod may not have been scheduled, or the event TTL expired. Absence of events is not proof the spec is valid.

**Change.** Describe it anyway, and check quota and PVCs. A restart does not create a node or a quota.

**Guard.** The first command is the one that distinguishes this status from a restart.

**Do not.** Restart the workload because a page arrived.

## 1592

**Question.** You are paged for the auth gateway. STATUS is Pending and there are no events yet. That means the pod may not have been scheduled or the event TTL expired. Why is the next check `describe anyway and check quota and PVC` rather than a restart?

**Cause.** You are paged for auth gateway. STATUS is Pending and there are no events yet. That means the pod may not have been scheduled or the event TTL expired. Why is the next check `describe anyway and check quota and PVC` rather than a restart? The pod may not have been scheduled, or the event TTL expired. Absence of events is not proof the spec is valid.

**Change.** Describe it anyway, and check quota and PVCs. A restart does not create a node or a quota.

**Guard.** The first command is the one that distinguishes this status from a restart.

**Do not.** Restart the workload because a page arrived.

## 1593

**Question.** You are paged for the catalog API. STATUS is Pending and there are no events yet. That means the pod may not have been scheduled or the event TTL expired. Why is the next check `describe anyway and check quota and PVC` rather than a restart?

**Cause.** You are paged for catalog API. STATUS is Pending and there are no events yet. That means the pod may not have been scheduled or the event TTL expired. Why is the next check `describe anyway and check quota and PVC` rather than a restart? The pod may not have been scheduled, or the event TTL expired. Absence of events is not proof the spec is valid.

**Change.** Describe it anyway, and check quota and PVCs. A restart does not create a node or a quota.

**Guard.** The first command is the one that distinguishes this status from a restart.

**Do not.** Restart the workload because a page arrived.

## 1594

**Question.** You are paged for the notification sender. STATUS is Pending and there are no events yet. That means the pod may not have been scheduled or the event TTL expired. Why is the next check `describe anyway and check quota and PVC` rather than a restart?

**Cause.** You are paged for notification sender. STATUS is Pending and there are no events yet. That means the pod may not have been scheduled or the event TTL expired. Why is the next check `describe anyway and check quota and PVC` rather than a restart? The pod may not have been scheduled, or the event TTL expired. Absence of events is not proof the spec is valid.

**Change.** Describe it anyway, and check quota and PVCs. A restart does not create a node or a quota.

**Guard.** The first command is the one that distinguishes this status from a restart.

**Do not.** Restart the workload because a page arrived.

## 1595

**Question.** You are paged for the checkout API. kubectl get endpoints shows <none>. That means no ready pod matches. Why is the next check `selector and Ready, in that order` rather than a restart?

**Cause.** You are paged for checkout API. kubectl get endpoints shows <none>. That means no ready pod matches. Why is the next check `selector and Ready, in that order` rather than a restart? No Ready pod matches the selector.

**Change.** Check the selector and Ready, in that order. Restarting pods that do not match the selector keeps the list empty.

**Guard.** The first command is the one that distinguishes this status from a restart.

**Do not.** Restart the workload because a page arrived.

## 1596

**Question.** You are paged for the invoice worker. kubectl get endpoints shows <none>. That means no ready pod matches. Why is the next check `selector and Ready, in that order` rather than a restart?

**Cause.** You are paged for invoice worker. kubectl get endpoints shows <none>. That means no ready pod matches. Why is the next check `selector and Ready, in that order` rather than a restart? No Ready pod matches the selector.

**Change.** Check the selector and Ready, in that order. Restarting pods that do not match the selector keeps the list empty.

**Guard.** The first command is the one that distinguishes this status from a restart.

**Do not.** Restart the workload because a page arrived.

## 1597

**Question.** You are paged for the auth gateway. kubectl get endpoints shows <none>. That means no ready pod matches. Why is the next check `selector and Ready, in that order` rather than a restart?

**Cause.** You are paged for auth gateway. kubectl get endpoints shows <none>. That means no ready pod matches. Why is the next check `selector and Ready, in that order` rather than a restart? No Ready pod matches the selector.

**Change.** Check the selector and Ready, in that order. Restarting pods that do not match the selector keeps the list empty.

**Guard.** The first command is the one that distinguishes this status from a restart.

**Do not.** Restart the workload because a page arrived.

## 1598

**Question.** You are paged for the catalog API. kubectl get endpoints shows <none>. That means no ready pod matches. Why is the next check `selector and Ready, in that order` rather than a restart?

**Cause.** You are paged for catalog API. kubectl get endpoints shows <none>. That means no ready pod matches. Why is the next check `selector and Ready, in that order` rather than a restart? No Ready pod matches the selector.

**Change.** Check the selector and Ready, in that order. Restarting pods that do not match the selector keeps the list empty.

**Guard.** The first command is the one that distinguishes this status from a restart.

**Do not.** Restart the workload because a page arrived.

## 1599

**Question.** You are paged for the notification sender. kubectl get endpoints shows <none>. That means no ready pod matches. Why is the next check `selector and Ready, in that order` rather than a restart?

**Cause.** You are paged for notification sender. kubectl get endpoints shows <none>. That means no ready pod matches. Why is the next check `selector and Ready, in that order` rather than a restart? No Ready pod matches the selector.

**Change.** Check the selector and Ready, in that order. Restarting pods that do not match the selector keeps the list empty.

**Guard.** The first command is the one that distinguishes this status from a restart.

**Do not.** Restart the workload because a page arrived.

## 1600

**Question.** You are paged for the checkout API. kubectl top pod fails. That means metrics-server or auth, not the app. Why is the next check `do not conclude the app has no CPU` rather than a restart?

**Cause.** You are paged for checkout API. kubectl top pod fails. That means metrics-server or auth, not the app. Why is the next check `do not conclude the app has no CPU` rather than a restart? metrics-server or RBAC for metrics is the failure. It does not prove the app is using no CPU.

**Change.** Fix the metrics pipeline. Do not scale from a missing number. A restart of the app does not install metrics-server.

**Guard.** The first command is the one that distinguishes this status from a restart.

**Do not.** Restart the workload because a page arrived.

## 1601

**Question.** You are paged for the invoice worker. kubectl top pod fails. That means metrics-server or auth, not the app. Why is the next check `do not conclude the app has no CPU` rather than a restart?

**Cause.** You are paged for invoice worker. kubectl top pod fails. That means metrics-server or auth, not the app. Why is the next check `do not conclude the app has no CPU` rather than a restart? metrics-server or RBAC for metrics is the failure. It does not prove the app is using no CPU.

**Change.** Fix the metrics pipeline. Do not scale from a missing number. A restart of the app does not install metrics-server.

**Guard.** The first command is the one that distinguishes this status from a restart.

**Do not.** Restart the workload because a page arrived.

## 1602

**Question.** You are paged for the auth gateway. kubectl top pod fails. That means metrics-server or auth, not the app. Why is the next check `do not conclude the app has no CPU` rather than a restart?

**Cause.** You are paged for auth gateway. kubectl top pod fails. That means metrics-server or auth, not the app. Why is the next check `do not conclude the app has no CPU` rather than a restart? metrics-server or RBAC for metrics is the failure. It does not prove the app is using no CPU.

**Change.** Fix the metrics pipeline. Do not scale from a missing number. A restart of the app does not install metrics-server.

**Guard.** The first command is the one that distinguishes this status from a restart.

**Do not.** Restart the workload because a page arrived.

## 1603

**Question.** You are paged for the catalog API. kubectl top pod fails. That means metrics-server or auth, not the app. Why is the next check `do not conclude the app has no CPU` rather than a restart?

**Cause.** You are paged for catalog API. kubectl top pod fails. That means metrics-server or auth, not the app. Why is the next check `do not conclude the app has no CPU` rather than a restart? metrics-server or RBAC for metrics is the failure. It does not prove the app is using no CPU.

**Change.** Fix the metrics pipeline. Do not scale from a missing number. A restart of the app does not install metrics-server.

**Guard.** The first command is the one that distinguishes this status from a restart.

**Do not.** Restart the workload because a page arrived.

## 1604

**Question.** You are paged for the notification sender. kubectl top pod fails. That means metrics-server or auth, not the app. Why is the next check `do not conclude the app has no CPU` rather than a restart?

**Cause.** You are paged for notification sender. kubectl top pod fails. That means metrics-server or auth, not the app. Why is the next check `do not conclude the app has no CPU` rather than a restart? metrics-server or RBAC for metrics is the failure. It does not prove the app is using no CPU.

**Change.** Fix the metrics pipeline. Do not scale from a missing number. A restart of the app does not install metrics-server.

**Guard.** The first command is the one that distinguishes this status from a restart.

**Do not.** Restart the workload because a page arrived.

## 1605

**Question.** You are paged for the checkout API. kubectl get hpa shows <unknown>. That means no metric. Why is the next check `requests and the metrics pipeline` rather than a restart?

**Cause.** You are paged for checkout API. kubectl get hpa shows <unknown>. That means no metric. Why is the next check `requests and the metrics pipeline` rather than a restart? The HPA has no metric. That is a missing request or a broken metrics pipeline.

**Change.** Check requests and metrics-server. Restarting the pods does not invent a CPU request.

**Guard.** The first command is the one that distinguishes this status from a restart.

**Do not.** Restart the workload because a page arrived.

## 1606

**Question.** You are paged for the invoice worker. kubectl get hpa shows <unknown>. That means no metric. Why is the next check `requests and the metrics pipeline` rather than a restart?

**Cause.** You are paged for invoice worker. kubectl get hpa shows <unknown>. That means no metric. Why is the next check `requests and the metrics pipeline` rather than a restart? The HPA has no metric. That is a missing request or a broken metrics pipeline.

**Change.** Check requests and metrics-server. Restarting the pods does not invent a CPU request.

**Guard.** The first command is the one that distinguishes this status from a restart.

**Do not.** Restart the workload because a page arrived.

## 1607

**Question.** You are paged for the auth gateway. kubectl get hpa shows <unknown>. That means no metric. Why is the next check `requests and the metrics pipeline` rather than a restart?

**Cause.** You are paged for auth gateway. kubectl get hpa shows <unknown>. That means no metric. Why is the next check `requests and the metrics pipeline` rather than a restart? The HPA has no metric. That is a missing request or a broken metrics pipeline.

**Change.** Check requests and metrics-server. Restarting the pods does not invent a CPU request.

**Guard.** The first command is the one that distinguishes this status from a restart.

**Do not.** Restart the workload because a page arrived.

## 1608

**Question.** You are paged for the catalog API. kubectl get hpa shows <unknown>. That means no metric. Why is the next check `requests and the metrics pipeline` rather than a restart?

**Cause.** You are paged for catalog API. kubectl get hpa shows <unknown>. That means no metric. Why is the next check `requests and the metrics pipeline` rather than a restart? The HPA has no metric. That is a missing request or a broken metrics pipeline.

**Change.** Check requests and metrics-server. Restarting the pods does not invent a CPU request.

**Guard.** The first command is the one that distinguishes this status from a restart.

**Do not.** Restart the workload because a page arrived.

## 1609

**Question.** You are paged for the notification sender. kubectl get hpa shows <unknown>. That means no metric. Why is the next check `requests and the metrics pipeline` rather than a restart?

**Cause.** You are paged for notification sender. kubectl get hpa shows <unknown>. That means no metric. Why is the next check `requests and the metrics pipeline` rather than a restart? The HPA has no metric. That is a missing request or a broken metrics pipeline.

**Change.** Check requests and metrics-server. Restarting the pods does not invent a CPU request.

**Guard.** The first command is the one that distinguishes this status from a restart.

**Do not.** Restart the workload because a page arrived.

## 1610

**Question.** You are paged for the checkout API. a node is Ready,SchedulingDisabled. That means someone cordoned it. Why is the next check `see who, then decide whether to uncordon or keep it drained` rather than a restart?

**Cause.** You are paged for checkout API. a node is Ready,SchedulingDisabled. That means someone cordoned it. Why is the next check `see who, then decide whether to uncordon or keep it drained` rather than a restart? Someone cordoned it. The node is up. New pods are not placed there.

**Change.** See who cordoned it, then uncordon or keep it drained on purpose. A restart of the workload does not uncordon the node.

**Guard.** The first command is the one that distinguishes this status from a restart.

**Do not.** Restart the workload because a page arrived.

## 1611

**Question.** You are paged for the invoice worker. a node is Ready,SchedulingDisabled. That means someone cordoned it. Why is the next check `see who, then decide whether to uncordon or keep it drained` rather than a restart?

**Cause.** You are paged for invoice worker. a node is Ready,SchedulingDisabled. That means someone cordoned it. Why is the next check `see who, then decide whether to uncordon or keep it drained` rather than a restart? Someone cordoned it. The node is up. New pods are not placed there.

**Change.** See who cordoned it, then uncordon or keep it drained on purpose. A restart of the workload does not uncordon the node.

**Guard.** The first command is the one that distinguishes this status from a restart.

**Do not.** Restart the workload because a page arrived.

## 1612

**Question.** You are paged for the auth gateway. a node is Ready,SchedulingDisabled. That means someone cordoned it. Why is the next check `see who, then decide whether to uncordon or keep it drained` rather than a restart?

**Cause.** You are paged for auth gateway. a node is Ready,SchedulingDisabled. That means someone cordoned it. Why is the next check `see who, then decide whether to uncordon or keep it drained` rather than a restart? Someone cordoned it. The node is up. New pods are not placed there.

**Change.** See who cordoned it, then uncordon or keep it drained on purpose. A restart of the workload does not uncordon the node.

**Guard.** The first command is the one that distinguishes this status from a restart.

**Do not.** Restart the workload because a page arrived.

## 1613

**Question.** You are paged for the catalog API. a node is Ready,SchedulingDisabled. That means someone cordoned it. Why is the next check `see who, then decide whether to uncordon or keep it drained` rather than a restart?

**Cause.** You are paged for catalog API. a node is Ready,SchedulingDisabled. That means someone cordoned it. Why is the next check `see who, then decide whether to uncordon or keep it drained` rather than a restart? Someone cordoned it. The node is up. New pods are not placed there.

**Change.** See who cordoned it, then uncordon or keep it drained on purpose. A restart of the workload does not uncordon the node.

**Guard.** The first command is the one that distinguishes this status from a restart.

**Do not.** Restart the workload because a page arrived.

## 1614

**Question.** You are paged for the notification sender. a node is Ready,SchedulingDisabled. That means someone cordoned it. Why is the next check `see who, then decide whether to uncordon or keep it drained` rather than a restart?

**Cause.** You are paged for notification sender. a node is Ready,SchedulingDisabled. That means someone cordoned it. Why is the next check `see who, then decide whether to uncordon or keep it drained` rather than a restart? Someone cordoned it. The node is up. New pods are not placed there.

**Change.** See who cordoned it, then uncordon or keep it drained on purpose. A restart of the workload does not uncordon the node.

**Guard.** The first command is the one that distinguishes this status from a restart.

**Do not.** Restart the workload because a page arrived.

## 1615

**Question.** You are paged for the checkout API. a node is NotReady and pods are still listed. That means they may be terminated by the controller after the pod-eviction timeout. Why is the next check `do not start them by hand on another node without a controller` rather than a restart?

**Cause.** You are paged for checkout API. a node is NotReady and pods are still listed. That means they may be terminated by the controller after the pod-eviction timeout. Why is the next check `do not start them by hand on another node without a controller` rather than a restart? The pods may still be running or may be waiting out the eviction timeout. The node stopped heartbeating.

**Change.** Debug the kubelet or the network. Do not start those pods by hand on another node. A controller has to own them.

**Guard.** The first command is the one that distinguishes this status from a restart.

**Do not.** Restart the workload because a page arrived.

## 1616

**Question.** You are paged for the invoice worker. a node is NotReady and pods are still listed. That means they may be terminated by the controller after the pod-eviction timeout. Why is the next check `do not start them by hand on another node without a controller` rather than a restart?

**Cause.** You are paged for invoice worker. a node is NotReady and pods are still listed. That means they may be terminated by the controller after the pod-eviction timeout. Why is the next check `do not start them by hand on another node without a controller` rather than a restart? The pods may still be running or may be waiting out the eviction timeout. The node stopped heartbeating.

**Change.** Debug the kubelet or the network. Do not start those pods by hand on another node. A controller has to own them.

**Guard.** The first command is the one that distinguishes this status from a restart.

**Do not.** Restart the workload because a page arrived.

## 1617

**Question.** You are paged for the auth gateway. a node is NotReady and pods are still listed. That means they may be terminated by the controller after the pod-eviction timeout. Why is the next check `do not start them by hand on another node without a controller` rather than a restart?

**Cause.** You are paged for auth gateway. a node is NotReady and pods are still listed. That means they may be terminated by the controller after the pod-eviction timeout. Why is the next check `do not start them by hand on another node without a controller` rather than a restart? The pods may still be running or may be waiting out the eviction timeout. The node stopped heartbeating.

**Change.** Debug the kubelet or the network. Do not start those pods by hand on another node. A controller has to own them.

**Guard.** The first command is the one that distinguishes this status from a restart.

**Do not.** Restart the workload because a page arrived.

## 1618

**Question.** You are paged for the catalog API. a node is NotReady and pods are still listed. That means they may be terminated by the controller after the pod-eviction timeout. Why is the next check `do not start them by hand on another node without a controller` rather than a restart?

**Cause.** You are paged for catalog API. a node is NotReady and pods are still listed. That means they may be terminated by the controller after the pod-eviction timeout. Why is the next check `do not start them by hand on another node without a controller` rather than a restart? The pods may still be running or may be waiting out the eviction timeout. The node stopped heartbeating.

**Change.** Debug the kubelet or the network. Do not start those pods by hand on another node. A controller has to own them.

**Guard.** The first command is the one that distinguishes this status from a restart.

**Do not.** Restart the workload because a page arrived.

## 1619

**Question.** You are paged for the notification sender. a node is NotReady and pods are still listed. That means they may be terminated by the controller after the pod-eviction timeout. Why is the next check `do not start them by hand on another node without a controller` rather than a restart?

**Cause.** You are paged for notification sender. a node is NotReady and pods are still listed. That means they may be terminated by the controller after the pod-eviction timeout. Why is the next check `do not start them by hand on another node without a controller` rather than a restart? The pods may still be running or may be waiting out the eviction timeout. The node stopped heartbeating.

**Change.** Debug the kubelet or the network. Do not start those pods by hand on another node. A controller has to own them.

**Guard.** The first command is the one that distinguishes this status from a restart.

**Do not.** Restart the workload because a page arrived.

## 1620

**Question.** You are paged for the checkout API. docker ps shows Up 2 seconds for the tenth time. That means a restart loop local to the daemon. Why is the next check `inspect State.Error and logs` rather than a restart?

**Cause.** You are paged for checkout API. docker ps shows Up 2 seconds for the tenth time. That means a restart loop local to the daemon. Why is the next check `inspect State.Error and logs` rather than a restart? The engine is restarting this container. It is a local restart loop.

**Change.** docker inspect State and the logs. Raising a Kubernetes replica count is the wrong plane if this is Docker on one host.

**Guard.** The first command is the one that distinguishes this status from a restart.

**Do not.** Restart the workload because a page arrived.

## 1621

**Question.** You are paged for the invoice worker. docker ps shows Up 2 seconds for the tenth time. That means a restart loop local to the daemon. Why is the next check `inspect State.Error and logs` rather than a restart?

**Cause.** You are paged for invoice worker. docker ps shows Up 2 seconds for the tenth time. That means a restart loop local to the daemon. Why is the next check `inspect State.Error and logs` rather than a restart? The engine is restarting this container. It is a local restart loop.

**Change.** docker inspect State and the logs. Raising a Kubernetes replica count is the wrong plane if this is Docker on one host.

**Guard.** The first command is the one that distinguishes this status from a restart.

**Do not.** Restart the workload because a page arrived.

## 1622

**Question.** You are paged for the auth gateway. docker ps shows Up 2 seconds for the tenth time. That means a restart loop local to the daemon. Why is the next check `inspect State.Error and logs` rather than a restart?

**Cause.** You are paged for auth gateway. docker ps shows Up 2 seconds for the tenth time. That means a restart loop local to the daemon. Why is the next check `inspect State.Error and logs` rather than a restart? The engine is restarting this container. It is a local restart loop.

**Change.** docker inspect State and the logs. Raising a Kubernetes replica count is the wrong plane if this is Docker on one host.

**Guard.** The first command is the one that distinguishes this status from a restart.

**Do not.** Restart the workload because a page arrived.

## 1623

**Question.** You are paged for the catalog API. docker ps shows Up 2 seconds for the tenth time. That means a restart loop local to the daemon. Why is the next check `inspect State.Error and logs` rather than a restart?

**Cause.** You are paged for catalog API. docker ps shows Up 2 seconds for the tenth time. That means a restart loop local to the daemon. Why is the next check `inspect State.Error and logs` rather than a restart? The engine is restarting this container. It is a local restart loop.

**Change.** docker inspect State and the logs. Raising a Kubernetes replica count is the wrong plane if this is Docker on one host.

**Guard.** The first command is the one that distinguishes this status from a restart.

**Do not.** Restart the workload because a page arrived.

## 1624

**Question.** You are paged for the notification sender. docker ps shows Up 2 seconds for the tenth time. That means a restart loop local to the daemon. Why is the next check `inspect State.Error and logs` rather than a restart?

**Cause.** You are paged for notification sender. docker ps shows Up 2 seconds for the tenth time. That means a restart loop local to the daemon. Why is the next check `inspect State.Error and logs` rather than a restart? The engine is restarting this container. It is a local restart loop.

**Change.** docker inspect State and the logs. Raising a Kubernetes replica count is the wrong plane if this is Docker on one host.

**Guard.** The first command is the one that distinguishes this status from a restart.

**Do not.** Restart the workload because a page arrived.

## 1625

**Question.** You are paged for the checkout API. docker stats memory is at the limit. That means throttle or imminent OOM. Why is the next check `the limit you set, not the host size` rather than a restart?

**Cause.** You are paged for checkout API. docker stats memory is at the limit. That means throttle or imminent OOM. Why is the next check `the limit you set, not the host size` rather than a restart? The container is at its own cap. The host being mostly idle does not matter. OOM or throttle is next.

**Change.** Read the container limit. Restarting without changing the limit repeats the kill.

**Guard.** The first command is the one that distinguishes this status from a restart.

**Do not.** Restart the workload because a page arrived.

## 1626

**Question.** You are paged for the invoice worker. docker stats memory is at the limit. That means throttle or imminent OOM. Why is the next check `the limit you set, not the host size` rather than a restart?

**Cause.** You are paged for invoice worker. docker stats memory is at the limit. That means throttle or imminent OOM. Why is the next check `the limit you set, not the host size` rather than a restart? The container is at its own cap. The host being mostly idle does not matter. OOM or throttle is next.

**Change.** Read the container limit. Restarting without changing the limit repeats the kill.

**Guard.** The first command is the one that distinguishes this status from a restart.

**Do not.** Restart the workload because a page arrived.

## 1627

**Question.** You are paged for the auth gateway. docker stats memory is at the limit. That means throttle or imminent OOM. Why is the next check `the limit you set, not the host size` rather than a restart?

**Cause.** You are paged for auth gateway. docker stats memory is at the limit. That means throttle or imminent OOM. Why is the next check `the limit you set, not the host size` rather than a restart? The container is at its own cap. The host being mostly idle does not matter. OOM or throttle is next.

**Change.** Read the container limit. Restarting without changing the limit repeats the kill.

**Guard.** The first command is the one that distinguishes this status from a restart.

**Do not.** Restart the workload because a page arrived.

## 1628

**Question.** You are paged for the catalog API. docker stats memory is at the limit. That means throttle or imminent OOM. Why is the next check `the limit you set, not the host size` rather than a restart?

**Cause.** You are paged for catalog API. docker stats memory is at the limit. That means throttle or imminent OOM. Why is the next check `the limit you set, not the host size` rather than a restart? The container is at its own cap. The host being mostly idle does not matter. OOM or throttle is next.

**Change.** Read the container limit. Restarting without changing the limit repeats the kill.

**Guard.** The first command is the one that distinguishes this status from a restart.

**Do not.** Restart the workload because a page arrived.

## 1629

**Question.** You are paged for the notification sender. docker stats memory is at the limit. That means throttle or imminent OOM. Why is the next check `the limit you set, not the host size` rather than a restart?

**Cause.** You are paged for notification sender. docker stats memory is at the limit. That means throttle or imminent OOM. Why is the next check `the limit you set, not the host size` rather than a restart? The container is at its own cap. The host being mostly idle does not matter. OOM or throttle is next.

**Change.** Read the container limit. Restarting without changing the limit repeats the kill.

**Guard.** The first command is the one that distinguishes this status from a restart.

**Do not.** Restart the workload because a page arrived.

## 1630

**Question.** You are paged for the checkout API. the Deployment condition ProgressDeadlineExceeded is True. That means the rollout gave up. Why is the next check `the new ReplicaSet's pods, not a cluster outage by default` rather than a restart?

**Cause.** You are paged for checkout API. the Deployment condition ProgressDeadlineExceeded is True. That means the rollout gave up. Why is the next check `the new ReplicaSet's pods, not a cluster outage by default` rather than a restart? The Deployment stopped waiting. The usual cause is the new ReplicaSet, not a cluster-wide outage.

**Change.** Inspect the new ReplicaSet's pods. Restarting old pods deletes the copy that was still serving.

**Guard.** The first command is the one that distinguishes this status from a restart.

**Do not.** Restart the workload because a page arrived.

## 1631

**Question.** You are paged for the invoice worker. the Deployment condition ProgressDeadlineExceeded is True. That means the rollout gave up. Why is the next check `the new ReplicaSet's pods, not a cluster outage by default` rather than a restart?

**Cause.** You are paged for invoice worker. the Deployment condition ProgressDeadlineExceeded is True. That means the rollout gave up. Why is the next check `the new ReplicaSet's pods, not a cluster outage by default` rather than a restart? The Deployment stopped waiting. The usual cause is the new ReplicaSet, not a cluster-wide outage.

**Change.** Inspect the new ReplicaSet's pods. Restarting old pods deletes the copy that was still serving.

**Guard.** The first command is the one that distinguishes this status from a restart.

**Do not.** Restart the workload because a page arrived.

## 1632

**Question.** You are paged for the auth gateway. the Deployment condition ProgressDeadlineExceeded is True. That means the rollout gave up. Why is the next check `the new ReplicaSet's pods, not a cluster outage by default` rather than a restart?

**Cause.** You are paged for auth gateway. the Deployment condition ProgressDeadlineExceeded is True. That means the rollout gave up. Why is the next check `the new ReplicaSet's pods, not a cluster outage by default` rather than a restart? The Deployment stopped waiting. The usual cause is the new ReplicaSet, not a cluster-wide outage.

**Change.** Inspect the new ReplicaSet's pods. Restarting old pods deletes the copy that was still serving.

**Guard.** The first command is the one that distinguishes this status from a restart.

**Do not.** Restart the workload because a page arrived.

## 1633

**Question.** You are paged for the catalog API. the Deployment condition ProgressDeadlineExceeded is True. That means the rollout gave up. Why is the next check `the new ReplicaSet's pods, not a cluster outage by default` rather than a restart?

**Cause.** You are paged for catalog API. the Deployment condition ProgressDeadlineExceeded is True. That means the rollout gave up. Why is the next check `the new ReplicaSet's pods, not a cluster outage by default` rather than a restart? The Deployment stopped waiting. The usual cause is the new ReplicaSet, not a cluster-wide outage.

**Change.** Inspect the new ReplicaSet's pods. Restarting old pods deletes the copy that was still serving.

**Guard.** The first command is the one that distinguishes this status from a restart.

**Do not.** Restart the workload because a page arrived.

## 1634

**Question.** You are paged for the notification sender. the Deployment condition ProgressDeadlineExceeded is True. That means the rollout gave up. Why is the next check `the new ReplicaSet's pods, not a cluster outage by default` rather than a restart?

**Cause.** You are paged for notification sender. the Deployment condition ProgressDeadlineExceeded is True. That means the rollout gave up. Why is the next check `the new ReplicaSet's pods, not a cluster outage by default` rather than a restart? The Deployment stopped waiting. The usual cause is the new ReplicaSet, not a cluster-wide outage.

**Change.** Inspect the new ReplicaSet's pods. Restarting old pods deletes the copy that was still serving.

**Guard.** The first command is the one that distinguishes this status from a restart.

**Do not.** Restart the workload because a page arrived.

## 1635

**Question.** You are paged for the checkout API. PodReadyToStartContainers is False. That means the sandbox or the runtime is the problem. Why is the next check `CNI and containerd, before the app binary` rather than a restart?

**Cause.** You are paged for checkout API. PodReadyToStartContainers is False. That means the sandbox or the runtime is the problem. Why is the next check `CNI and containerd, before the app binary` rather than a restart? The sandbox or the runtime has not started the containers. The app has not run.

**Change.** Check CNI and containerd. An application rollback does not create a sandbox.

**Guard.** The first command is the one that distinguishes this status from a restart.

**Do not.** Restart the workload because a page arrived.

## 1636

**Question.** You are paged for the invoice worker. PodReadyToStartContainers is False. That means the sandbox or the runtime is the problem. Why is the next check `CNI and containerd, before the app binary` rather than a restart?

**Cause.** You are paged for invoice worker. PodReadyToStartContainers is False. That means the sandbox or the runtime is the problem. Why is the next check `CNI and containerd, before the app binary` rather than a restart? The sandbox or the runtime has not started the containers. The app has not run.

**Change.** Check CNI and containerd. An application rollback does not create a sandbox.

**Guard.** The first command is the one that distinguishes this status from a restart.

**Do not.** Restart the workload because a page arrived.

## 1637

**Question.** You are paged for the auth gateway. PodReadyToStartContainers is False. That means the sandbox or the runtime is the problem. Why is the next check `CNI and containerd, before the app binary` rather than a restart?

**Cause.** You are paged for auth gateway. PodReadyToStartContainers is False. That means the sandbox or the runtime is the problem. Why is the next check `CNI and containerd, before the app binary` rather than a restart? The sandbox or the runtime has not started the containers. The app has not run.

**Change.** Check CNI and containerd. An application rollback does not create a sandbox.

**Guard.** The first command is the one that distinguishes this status from a restart.

**Do not.** Restart the workload because a page arrived.

## 1638

**Question.** You are paged for the catalog API. PodReadyToStartContainers is False. That means the sandbox or the runtime is the problem. Why is the next check `CNI and containerd, before the app binary` rather than a restart?

**Cause.** You are paged for catalog API. PodReadyToStartContainers is False. That means the sandbox or the runtime is the problem. Why is the next check `CNI and containerd, before the app binary` rather than a restart? The sandbox or the runtime has not started the containers. The app has not run.

**Change.** Check CNI and containerd. An application rollback does not create a sandbox.

**Guard.** The first command is the one that distinguishes this status from a restart.

**Do not.** Restart the workload because a page arrived.

## 1639

**Question.** You are paged for the notification sender. PodReadyToStartContainers is False. That means the sandbox or the runtime is the problem. Why is the next check `CNI and containerd, before the app binary` rather than a restart?

**Cause.** You are paged for notification sender. PodReadyToStartContainers is False. That means the sandbox or the runtime is the problem. Why is the next check `CNI and containerd, before the app binary` rather than a restart? The sandbox or the runtime has not started the containers. The app has not run.

**Change.** Check CNI and containerd. An application rollback does not create a sandbox.

**Guard.** The first command is the one that distinguishes this status from a restart.

**Do not.** Restart the workload because a page arrived.

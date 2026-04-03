# Lab Q&A Reference

---

## 📁 Health Probes Lab (S12)

### Tasks
1. Liveness Probe — HTTP GET Method
2. Liveness Probe — Exec Command Method
3. Readiness Probe — Remove from Service When Not Ready
4. Startup Probe — Protect Slow-Starting Apps
5. Production Pod — All 3 Probes Combined

### Q&A

**Task 1 — Liveness Probe: HTTP GET Method**

✍️ What happened to the pod after the liveness probe failed 3 times?
> It was recreated

✍️ What does the RESTARTS column show?
> Number of restarts of the pod

![alt text](Health/1.1.png)
![alt text](Health/1.2.png)

---

**Task 2 — Liveness Probe: Exec Command Method**

✍️ How long did it take for the restart to happen after the file was deleted?
> It took about 37 seconds

✍️ Formula: time-to-restart = initialDelaySeconds + (failureThreshold × periodSeconds). Calculate it.
> 5 + 2 x 5 = 15 initial delay only applies when pod starts not after long time fail
> The pod took much time (37s) to restart because of graceful shutdown delay (30s time limit). Adding small terminationGracePeriodSeconds fixes this.

![alt text](Health/2.png)

---

**Task 3 — Readiness Probe: Remove from Service When Not Ready**

✍️ Was the unhealthy pod RESTARTED or just REMOVED from endpoints?
> Just removed

✍️ Key difference between Liveness and Readiness probe — when to use each:
> Readiness restart pod when not alive
> Readiness removes it from endpoints when not ready
> Use readiness when app takes time to load
> Use liveness to fix deadlocks

![alt text](Health/3.1.png)
![alt text](Health/3.2.png)

---

**Task 4 — Startup Probe: Protect Slow-Starting Apps**

✍️ If failureThreshold=30 and periodSeconds=10 — how long does the app have to start?
> 300 seconds max

✍️ What happens to liveness probe while startup probe is still running?
> It's not working until startup probe finishes

![alt text](Health/4.png)

---

**Task 5 — Production Pod: All 3 Probes Combined**

✍️ In what ORDER do the 3 probes run? (Which one first?)
> Startup then both readiness/liveness concurrent

✍️ What would you change to give an app 5 minutes to start?
> Startup probe with failureThreshold * periodSeconds = 300

![alt text](Health/5.png)

---

## 📁 Security Lab (S09)

### Tasks
1. Create a Role and RoleBinding — Read-only Access
2. ClusterRole and ClusterRoleBinding — Cluster-wide Access
3. ServiceAccount — Attach to a Pod
4. SecurityContext — Run as Non-Root
5. NetworkPolicy — Deny All Ingress
6. kubeconfig — Inspect and Switch Contexts

### Q&A

**Task 1 — Create a Role and RoleBinding — Read-only Access**

✍️ Why is alice allowed to get pods but not delete them?
> Because the role says to only use (get, list, watch) verbs

![alt text](Security/1.png)

---

**Task 2 — ClusterRole and ClusterRoleBinding — Cluster-wide Access**

✍️ Can bob list pods? Why / why not?
> No, because he only took get,list nodes

✍️ What is the difference between Role and ClusterRole?
> Role has specific namespace to work with
> Cluster role is cluster wise (apply to all cluster)

![alt text](Security/2.png)

---

**Task 3 — ServiceAccount — Attach to a Pod**

✍️ What files are inside /var/run/secrets/kubernetes.io/serviceaccount/?
> ca.crt, token, namespace

![alt text](Security/3.png)

---

**Task 4 — SecurityContext — Run as Non-Root**

✍️ What uid/gid does the container run as?
> Uid: 1000 gid: 0

✍️ What error do you get when writing to the root filesystem?
> sh: can't create /test.txt: Read-only file system
> command terminated with exit code 1

![alt text](Security/4.png)

---

**Task 5 — NetworkPolicy — Deny All Ingress**

✍️ What happened in Step 3 vs Step 5? Explain why.
> Step 3: the request was not allowed to go to backend because of deny all ingress policy (exit code 28)
> Step 5: backend ingress is allowed for frontend pods, so request works

![alt text](Security/5.png)

---

**Task 6 — kubeconfig — Inspect and Switch Contexts**

✍️ What are the 3 main sections in a kubeconfig file?
> Clusters
> Contexts
> Users

✍️ What does a 'context' tie together in kubeconfig?
> Cluster
> Extensions
> Namespace
> User

![alt text](Security/6.png)
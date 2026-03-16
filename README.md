# ConfigMap & Secret Labs — CKA Level

This README covers Labs on ConfigMaps and Secrets, including step-by-step explanations, commands, YAML snippets, and answers to key questions.

---

## **Lab 1 — Create a ConfigMap (Imperative)**

**Goal:** Create a ConfigMap named `app-config` using the imperative method.

**Command:**
```bash
kubectl create configmap app-config \
  --from-literal=APP_ENV=production \
  --from-literal=APP_PORT=8080 \
  --from-literal=APP_COLOR=blue \
  --from-literal=MAX_CONNECTIONS=100


Verify:
kubectl describe configmap app-config
kubectl get configmap app-config -o yaml


Question: What is the difference between ConfigMap and a hardcoded variable?
Answer:
ConfigMap: Stores configuration outside the pod, allows centralized updates, reusable across multiple pods.
Hardcoded variable: Fixed inside pod YAML, requires pod restart or YAML change for updates, not reusable.


lab 2 — Inject ConfigMap as Environment Variables

Goal: Inject all keys from app-config into a Pod as environment variables using envFrom.

Questions:
What did you see from grep APP?
All ConfigMap keys prefixed with APP_ or custom names appear as environment variables in the pod.

Difference between envFrom and individual env: keys?
envFrom: Injects all keys at once, fast and simple.
env: Allows precise control, custom names, or selective keys.


Lab 3 — Inject Specific Keys with Custom Names
Goal: Inject selected ConfigMap keys with custom variable names.

Questions:

Is MAX_CONNECTIONS visible? Why not?
No, because we only selected APP_COLOR and APP_PORT. MAX_CONNECTIONS is not injected.

When to use selective injection instead of envFrom?
When you want precise control, custom variable names, or only a few keys.


Lab 4 — Create a Secret
Goal: Create a Secret to store database credentials

kubectl create secret generic db-secret \
  --from-literal=DB_USER=admin \
  --from-literal=DB_PASSWORD=p@ssw0rd123 \
  --from-literal=DB_NAME=myapp

  Questions:

How are values stored in the Secret YAML?
Stored in base64 encoded format.

Why is base64 NOT encryption?
Base64 is just encoding for transport; it does not hide data securely. Anyone can decode it.


Lab 5 — Inject Secret as Environment Variables

Goal: Inject Secret values into a Pod as environment variables
Questions:

Are values decoded in logs? What did you see?
Yes, values appear decoded in logs. DB_USER=admin, DB_NAME=myapp.

Are values visible in kubectl describe pod?
No, only references are shown; secret values are hidden for security.


Lab 6 — Inject ConfigMap + Secret Together
Goal: Use both app-config (ConfigMap) and db-secret (Secret) in the same Pod.

Questions:
ConfigMap vars (non-sensitive): APP_ENV, APP_PORT, APP_COLOR, MAX_CONNECTIONS

Secret vars (sensitive): DB_USER, DB_PASSWORD, DB_NAME
Rule: how do you decide which goes where?
Non-sensitive configs → ConfigMap
Sensitive credentials → Secret



lab 7 — Deployment Using ConfigMap + Secret

Goal: Apply Deployment using both ConfigMap and Secret to 3 pods.

Questions:

Did both pods have the same vars? Yes
Advantage of ConfigMap + Secret over hardcoding values:
Centralized configuration management
Automatic propagation to all pods
Secure storage of sensitive data
Flexibility and scalability without pod YAML changes




✅ Key Notes Across All Labs

envFrom: Quickly inject all keys from a ConfigMap or Secret.

env (selective): Inject specific keys, rename variables inside the container.

Secrets are base64 encoded, not encrypted.

Use ConfigMap for non-sensitive data, Secret for sensitive data.

**Deployment + ConfigMap/Secret ensures all replicas get same config automatically.
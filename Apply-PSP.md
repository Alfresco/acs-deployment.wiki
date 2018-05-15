[Pod Security Policy](https://kubernetes.io/docs/concepts/policy/pod-security-policy) allows administrators to define a set of conditions that a pod must run with in order to be accepted into the system.

The following recommendations need to be applied to the k8s cluster before tiller is deployed.

* Edit cluster configuration by running:
```
kops edit cluster
```
and adding the following:
```
spec:
  kubeAPIServer:
    admissionControl:
    - PodSecurityPolicy
    - NamespaceLifecycle
    - LimitRanger
    - ServiceAccount
    - DefaultStorageClass
    - DefaultTolerationSeconds
    - MutatingAdmissionWebhook
    - ValidatingAdmissionWebhook
    - ResourceQuota
```
Please note the presence of _PodSecurityPolicy_ admission controller.

* Update the cluster by running:
```
kops update cluster --yes
kops rolling-update cluster --yes
```

* Once the cluster is back in operation check if the default Pod Security Policy (psp) was created by running:
```
kubectl get psp
```
The output should show a default psp named _kube-system_.

* Modify the psp by running:
```
kubectl edit psp kube-system
```
Change the following configuration:
```
spec:
  allowPrivilegeEscalation: false
  privileged: false
  hostNetwork: false
  hostIPC: false
  hostPID: false
  volumes:
  - configMap
  - emptyDir
  - projected
  - secret
  - downwardAPI
  - persistentVolumeClaim
```
Note that the containers are still allowed to use _root_ user as tiller requires it, see [this issue](https://github.com/kubernetes/helm/issues/3992). Also using root filesystem (_readOnlyRootFilesystem_) is allowed as nginx ingress needs it.

* Install tiller and proceed with the deployment as normal.
**kubeadm with stacked ETCD** (ETCD runs as static pods on the control-plane nodes

considerations for ETCD that managed through static pod manifests.

## **1. Cluster initial architecture**

Three control-plane nodes, each running:

- kube-apiserver
- kube-controller-manager
- kube-scheduler
- ETCD static pod
- kubelet


![[Screenshot 1405-09-22 at 2.06.59 AM.png]]


Kubelet manages the static pods independently of the Kubernetes API server. Therefore, even when the API server cannot communicate with ETCD, the surviving kubelet can continue managing its local static pods.


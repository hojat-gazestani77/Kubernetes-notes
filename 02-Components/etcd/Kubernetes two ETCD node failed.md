**Scenario: Three-node ETCD cluster, two nodes fail**

![[Screenshot 1405-09-22 at 12.56.49 AM.png]]

Kubernetes workloads do not automatically stop just because ETCD loses quorum.

1. ETCD cannot achieve quorum.
2. The remaining ETCD member cannot commit new transactions.
3. Kubernetes API server cannot reliably read or write cluster state.
4. [[Operations that require the API server may fail]].
5. Controllers cannot reliably reconcile the desired state.
6. New pods cannot be scheduled.
7. Existing workloads generally continue running on worker nodes.

## Cluster recovery

**Step 1: Assess the situation - [[Check ETCD cluster health]]**


**Step 2: Determine whether failed nodes can recover**

**Situation A:[[ Temporary failure]]**

**Situation B: [[Permanent failure]]**
	**[[Restore from an ETCD snapshot]]**



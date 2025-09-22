# Debug Operations in Kubernetes

The many benefits Kubernetes offers with respect to containerization come with tradeoffs. For instance, when a cluster experiences problems, figuring out exactly what's going wrong and where can be challenging. Fortunately, the [kubectl Command Line Interface (CLI)](https://kubernetes.io/docs/reference/kubectl/) provides many helpful commands for diagnosing a range of issues.

This link provides instructions for [installing kubectl](https://kubernetes.io/docs/tasks/tools/#kubectl), if it's not already available on your local machine. Once installed, open a terminal window to try out the following commands.


### Kubectl Get

The [kubectl get](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_get/) command returns the status, restart count, and age of resources from the current namespace. This can help you to quickly identify the specific pod, service, or other resource that's experiencing a problem. Type or copy/paste the command as shown, then press **Return** to see output similar to the example below.


```shell
kubectl get pods 
```


```shell
NAME                                 READY   STATUS    RESTARTS        AGE
mongo-deployment-5bc5db8db6-mhwfn    1/1     Running   1 (3d22h ago)   3d23h
webapp-deployment-67c784bbc6-6p669   1/1     Running   1 (3d22h ago)   3d23h
```


Add the `-o wide` parameter to fetch additional information. To fetch resources from a different namespace, include the `namespace` flag. Replace `my-namespace` with the name of your own namespace.


```shell
kubectl get pods -o wide --namespace my-namespace
```


```shell
NAME                                 READY   STATUS    RESTARTS        AGE     IP           NODE       NOMINATED NODE   READINESS GATES
mongo-deployment-5bc5db8db6-mhwfn    1/1     Running   1 (3d22h ago)   3d23h   10.244.0.6   minikube   <none>           <none>
webapp-deployment-67c784bbc6-6p669   1/1     Running   1 (3d22h ago)   3d23h   10.244.0.7   minikube   <none>           <none>
```


### Kubectl Logs

The [kubectl logs](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_logs/) command retrieves snapshot logs for an active pod or container. Since the output might be large, you may wish to transfer it to a text file using the pipe operator `>`. The command below returns no CLI output when it executes successfully. Replace `my-pod` with the name of your own pod.


```shell
kubectl logs my-pod > my-pod_log.txt
```


You can then open the newly created file **my-pod_log.txt** in a text editor and review its contents.

Use the `previous` flag to retrieve logs for the previous instance of the container in a pod. This may allow you to see what went wrong with a pod that crashed. Replace `my-pod` with the name of your own pod. Search the output for words like "error."


```shell
kubectl logs my-pod --previous
```


```shell
... 
{"t":{"$date":"2025-09-18T13:17:24.522+00:00"},"s":"I",  "c":"CONTROL",  "id":20712,   "ctx":"LogicalSessionCacheReap","msg":"Sessions collection is not set up; waiting until next sessions reap interval","attr":{"error":"NamespaceNotFound: config.system.sessions does not exist"}}
...
```


### Kubectl Exec

The [kubectl exec](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_exec/) command executes a command within a container, providing direct access to its environment. This is a good way to troubleshoot an application that starts up properly, but then experiences runtime errors.

The example below opens a bash shell within the specified pod and issues the `date` command to it. Replace `my-pod` with the name of your own pod. 


```shell
kubectl exec my-pod -- date
```


```shell
Mon Sep 22 13:06:01 UTC 2025
```


### Kubectl Debug

The [kubectl debug](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_debug/) command creates interactive debugging containers for specified resources. These containers don't terminate if an error occurs within them. This is also useful for troubleshooting issues related to resource allocation, configuration, and crashing. Replace `my-pod` with the name of your own pod.


```shell
kubectl debug my-pod -it --image=busybox
```


```shell
Defaulting debug container name to debugger-tfqq9.
All commands and output from this session will be recorded in container logs, including credentials and sensitive information passed through the command prompt.
If you don't see a command prompt, try pressing enter.
/ # 
```


### References

For more detailed information on `kubectl` commands and further Kubernetes troubleshooting suggestions, refer to the links below.

- [Kubectl Command Reference](https://kubernetes.io/docs/reference/generated/kubectl/kubectl-commands#-strong-getting-started-strong-)

- [Monitoring, Logging, and Debugging (Kubernetes)](https://kubernetes.io/docs/tasks/debug/)
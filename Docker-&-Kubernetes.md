# Kubernetes
![](https://d33wubrfki0l68.cloudfront.net/e298a92e2454520dddefc3b4df28ad68f9b91c6f/70d52/images/docs/pre-ccm-arch.png)

### Liveness and Readiness Probes
[Configure Liveness and Readiness Probes - docs](https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-probes/)

- **livenessProbe**: Indicates whether the Container is running.
- **readinessProbe**: Indicates whether the Container is ready to service requests.

#### Handlers

- ExecAction
- TCPSocketAction
- HTTPGetAction

```yaml
livenessProbe: 
  httpGet:              
    path: /api/ready    
    port: 8080  
```

#### Probes ([http probes](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.15/#httpgetaction-v1-core))
- **initialDelaySeconds**: Number of seconds after the container has started before liveness or readiness probes are initiated.
- ****periodSeconds****: How often (in seconds) to perform the probe. Default to 10 seconds. Minimum value is 1.
- **timeoutSeconds**: Number of seconds after which the probe times out. Defaults to 1 second. Minimum value is 1.
- **successThreshold**: Minimum consecutive successes for the probe to be considered successful after having failed. Defaults to 1. Must be 1 for liveness. Minimum value is 1.
- **failureThreshold**: When a Pod starts and the probe fails, Kubernetes will try failureThreshold times before giving up. Giving up in case of liveness probe means restarting the Pod. In case of readiness probe the Pod will be marked Unready. Defaults to 3. Minimum value is 1.
![](https://www.orange-networks.com/images/Blog/Kubernetes/probes/Pod_container_lifecycles.png)
### Certified Kubernetes Application Developer
- [Certified Kubernetes Application Developer (CKAD) in a nutshell](https://medium.com/@tuannvm/certified-kubernetes-application-developer-ckad-in-a-nutshell-9540ff58c542)
- [twajr/ckad-prep-notes](https://github.com/twajr/ckad-prep-notes)
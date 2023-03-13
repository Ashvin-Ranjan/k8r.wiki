## A pod's HPAs current replicas is equal to its max

### How to Debug

There may be excessive load from other programs. First, run `kubectl get hpa`. You should see something similar to the following:
```
NAME         REFERENCE               TARGETS   MINPODS   MAXPODS   REPLICAS   AGE
[name]       Deployment/[name]       [y]%/50%  1         [x]       [x]        [age]
```

If the number under `MAXPODS` and `REPLICAS` are the same, you may want to check anything that could be generating load on that HPA.
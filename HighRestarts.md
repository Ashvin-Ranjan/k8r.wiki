## A pod keeps restarting which can indicate a problem

### How to Debug

This usually means that a pod is either completing its tasks and restarting many times, or it is repeatedly crashing. An important thing to check for is if it is in a `CrashLoopBackoff` state.

### Related Resources
- https://github.com/getoutreach/devenv/wiki/PodCrashLoopBackOff
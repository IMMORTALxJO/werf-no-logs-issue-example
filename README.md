# Werf --no-pod-logs issue example

Werf converge has option:
```
      --no-pod-logs=false
            Disable Pod logs collection and printing (default $WERF_NO_POD_LOGS or false)
```

But that doesn't work.

### --no-pod-logs

```
➜ werf converge --no-pod-logs
Version: v2.65.4
...
┌ Logs for Pod/werf-example-logs-9-4dvz5, container/logs
│ CONTAINER LOGS HERE
└ Logs for Pod/werf-example-logs-9-4dvz5, container/logs
```

### WERF_NO_POD_LOGS env var

```
➜ WERF_NO_POD_LOGS=true werf converge
Version: v2.65.4
...
┌ Logs for Pod/werf-example-logs-10-n7v6t, container/logs
│ CONTAINER LOGS HERE
└ Logs for Pod/werf-example-logs-10-n7v6t, container/logs
```


To override settings on your production server, create a `docker-compose.override.yml` in the `codalab-competitions` source directory.

### Disable compute worker from running on web machine

Add this to your `docker-compose.override.yml`:

```
version: '2'
services:
  worker_compute:
    command: "/bin/true"
```

This forces the worker to close instantly instead of running on the web host.
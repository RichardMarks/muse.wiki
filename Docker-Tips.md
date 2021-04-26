# Docker Tips

### Changing a Docker container’s restart policy

```bash
docker update --restart=always CONTAINER
```

There are a few other flags that you could specify to the `--restart` argument. [Docs](https://docs.docker.com/config/containers/start-containers-automatically/#use-a-restart-policy)

Argument|Description
---|----
no|This is the default value, it means that the containers would not be restarted
on-failure|This would restart the container in case that there is an error and the container crashes
always|Always restart the container if it stops
unless-stopped|The container would always be restarted unless it was manually stopped


### Copying the Filesystem

Sometimes you need to explore the filesystem of a docker container that is stopped and/or cannot be run. The solution is to export all the filesystem contents from the container to browse it as you would any other folder on your host filesystem. [Docs](https://docs.docker.com/engine/reference/commandline/cp/)

```bash
docker cp CONTAINER:/ ./container_name-contents
```
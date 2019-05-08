The Docker image runs ApiCenter in the 'monoBuild' configuration, ie. the frontend resources are included in the static resources of the backend.

### Windows 10
Install Docker Desktop for Windows. Check Docker is working correctly by running Docker's sample image with:

`docker run hello-world`

To build a new image of ApiCenter, execute:

`./gradlew :buildDockerImage`

Which creates an image with a certain ID.

In Docker lexicon, an image is an executable package: code + libraries + configuration, etc. A container is a running instance of an image in memory, ie. image + state.

`docker images` will list all images

#### Running Images Locally

Create a new container with:

`docker run -it <image-ID> -P`

On Windows, as is, this port is not accessible from the host machine. Docker for Windows creates a private network for its containers, inaccessible to the host. Open a route from the host to the container network by running the following command in a Powershell prompt with Admin privileges.

`route add 172.17.0.0 mask 255.255.0.0 10.0.75.2 -p`

(^^HT to [this](https://www.dotnetcatch.com/2016/11/11/access-a-docker-container-from-the-docker-for-windows-host/) blog post)

Find the IP address of the container with:

`docker inspect -f "{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}" <container-ID>`

(Most likely on the 172.17.0.0 subnet). ApiCenter should be running on this address at port 8080. This port can be reassigned with the `-p` flag in the `docker run` command.

#### Interacting with the Registry

Create an account on Docker Hub, and a repository.

On the command-line of the Windows host, authenticate yourself with `docker login`.

Execute `docker push <username>/<respository-name>:<tag-name>` (eg. in my case this is `catenoid/apicenter:1.0`)

#### Useful Commands

`docker ps` lists all running containers.

`docker inspect <ID>` provides information about a specific image or container.

#### Troubleshooting

If this message appears when trying to build:

```
Execution failed for task ':backend:dockerBuildImage'.
> com.bmuschko.gradle.docker.shaded.org.apache.http.conn.HttpHostConnectException: Connect to 127.0.0.1:2375 [/127.0.0.1] failed: Connection refused: connect
```

Open Docker Desktop Settings > General, and tick `Expose daemon on tcp://localhost:2375 without TLS`. (TODO configure Docker Desktop with TLS certificates)

---

If remote commands to Docker Hub (login, push, pull) start to fail, restart Docker Desktop.

For example:
```
$ docker login
Authenticating with existing credentials...
Login did not succeed, error: Error response from daemon: Get https://registry-1.docker.io/v2/: net/http: request canceled while waiting for connection (Client.Timeout exceeded while awaiting headers)
Login with your Docker ID to push and pull images from Docker Hub. If you don't have a Docker ID, head over to https://hub.docker.com to create one.
Username (catenoid):
```

From the [FAQs](https://docs.docker.com/docker-for-windows/faqs/): "Networking is not yet fully stable across network changes and system sleep cycles. Exit and start Docker to restore connectivity."

After:
```
$ docker login
Authenticating with existing credentials...
Login Succeeded
```

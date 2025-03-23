Welcome to the docker-container wiki!

# Docker Desktop Setup:

Install docker:

# What is image?

Code + Dockerfile -> Creates Images which runs in container.

![image](https://github.com/user-attachments/assets/92dab7eb-f966-41dd-9f2e-3fad3555fd10)


What is Dockerfile:

Build the image:

docker build -t welcome-to-docker .
The -t flag tags your image with a name. (welcome-to-docker in this case). And the . lets Docker know where it can find the Dockerfile.

Run image as container:

Run Images from Docker hub:

# Multi Container Application: Docker Compose
compose.yaml
services:
  app1:
  #
  app2:
  #

docker compose up -d
The -d flag tells docker compose to run in detached mode.

During Development:
Run the following command to run your project with compose watch.

docker compose watch


docker compose up -To restart again 

# Persist Data between Containers:
Docker isolates all content, code, and data in a container from your local filesystem. This means, that when you delete a container within Docker Desktop, all the content within it is deleted.

Sometimes you may want to persist data that a container generated. This is when you can use volumes.

_Volume:_
If you want to persist data even after a container is deleted, you can use a volume. A volume is a location in your local filesystem, managed by Docker.

todo-database:
    # ...
    volumes:
      - database:/data/db
                      
# ...
volumes:
  database:

To check the mapped volume on the filesystem, you can use the docker volume inspect command. This command provides detailed information about a Docker volume, including its mount point on the host filesystem.

Here's how you can do it:

List all volumes to find the name of the volume you are interested in:

docker volume ls
Inspect the volume to get detailed information, including the mount point:

docker volume inspect <volume_name>
Replace <volume_name> with the name of your volume.

Look for the Mountpoint field in the output. This field shows the path on the host where the volume data is stored. For example:

[
    {
        "CreatedAt": "2023-10-01T12:34:56Z",
        "Driver": "local",
        "Labels": {},
     **   "Mountpoint": "/var/lib/docker/volumes/my-volume/_data",**
        "Name": "my-volume",
        "Options": {},
        "Scope": "local"
    }
]
In this example, the Mountpoint is /var/lib/docker/volumes/my-volume/_data.


















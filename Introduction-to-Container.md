Welcome to the docker-container wiki!

Docker Best Practices: https://docs.docker.com/build/building/best-practices/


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

 remove it with docker volume rm multi-container-app_database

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

Copy Files from Container to local:
Identify the Container: First, you need to know the name or ID of the container from which you want to copy files. You can list all running containers with:

docker ps
If the container is not running, you can list all containers (including stopped ones) with:

docker ps -a
Copy Files from the Container: Use the docker cp command to copy files from the container to your Windows filesystem. The syntax is:

docker cp <container_id>:<source_path_in_container> <destination_path_on_host>
For example, to copy a file named app.log from the /var/logs directory in a container to C:\Users\YourUsername\Documents on your Windows machine, you would run:

docker cp <container_id>:/var/logs/app.log C:\Users\YourUsername\Documents

# Access your local folder from a container:
Using bind mounts:

todo-app:
    # ...
    volumes:
      - ./app:/usr/src/app
      - /usr/src/app/node_modules
    

The volumes element tells Compose to mount the local folder ./app to /usr/src/app in the container for the todo-app service. This particular bind mount overwrites the static contents of the /usr/src/app directory in the container and creates what is known as a development container. The second instruction, /usr/src/app/node_modules, prevents the bind mount from overwriting the container's node_modules directory to preserve the packages installed in the container.

TODO: Test it?


# # Containerize your application:
docker init
--Creates .dockerignore, compose.yaml,Dockerfile and README.Docker.MD files
docker compose up --build


**Dockers multi-stage builds advantages:**

Separation of Concerns: By separating the source code and the compiled application, you maintain a clear distinction between the build environment and the runtime environment. This separation helps in managing dependencies and build artifacts more effectively.

Efficiency: The build stage can be optimized with caching, and only the necessary files are copied to the final image, reducing the image size and improving security by excluding unnecessary files.

Modularity: Using different directories allows for more modular and maintainable Dockerfiles, where each stage has a specific role and set of responsibilities.

















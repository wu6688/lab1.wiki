Welcome!

To use Nginx with Docker, you first need to create a Dockerfile to specify the container configuration. In this file, you can specify the base image to use, copy any necessary files to the container, and set the necessary environment variables.
![image](https://user-images.githubusercontent.com/126193839/221335048-e9e29a95-fec1-42f9-9f25-f2751f59e0cc.png)

After creating a Dockerfile, you can use Docker CLI to build a container. After building the container, you can use Docker CLI to run it, which will start the Nginx web server in the container.


To access the Nginx web server from outside the container, you need to expose the port of the container to the host system. This can be done by using the - p flag when running the container.
![image](https://user-images.githubusercontent.com/126193839/221338286-1fce975d-6082-44bc-b59a-f716b057b042.png)


In short, using Nginx with Docker involves creating Dockerfile, building container, running container, and exposing container ports to host systems. With this setting, you can use Nginx to provide web content in a container environment.

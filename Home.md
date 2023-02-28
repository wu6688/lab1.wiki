Welcome!

To use Nginx with Docker, you first need to create a Dockerfile to specify the container configuration. In this file, you can specify the base image to use, copy any necessary files to the container, and set the necessary environment variables.
![image](https://user-images.githubusercontent.com/126193839/221335048-e9e29a95-fec1-42f9-9f25-f2751f59e0cc.png)

After creating a Dockerfile, you can use Docker CLI to build a container. After building the container, you can use Docker CLI to run it, which will start the Nginx web server in the container.


To access the Nginx web server from outside the container, you need to expose the port of the container to the host system. This can be done by using the - p flag when running the container.
![image](https://user-images.githubusercontent.com/126193839/221338286-1fce975d-6082-44bc-b59a-f716b057b042.png)


In short, using Nginx with Docker involves creating Dockerfile, building containers, running container, and exposing container ports to host systems. With this setting, you can use Nginx to provide web content in a container environment.


Here are the screenshots of our todo app interface:

Enter the name of new tasks in the input box and click "add Task" button. 
![image](https://user-images.githubusercontent.com/126193839/221729077-3f479b49-6ba3-4a4c-be4c-e340e460d611.png)
 

select the checkboxes in front of the task name you added, and press the completed button.
![image](https://user-images.githubusercontent.com/126193839/221730966-573c4764-3f29-4054-a9ca-476a011de34d.png)


then can see the Completed task list below.
![image](https://user-images.githubusercontent.com/126193839/221730893-969a00c1-4542-493a-9d5e-b655387bd32f.png)

Here is the screenshot of the source code
![image](https://user-images.githubusercontent.com/126193839/221731712-93f9b3b8-a55f-4659-92a3-12fca0940306.png)


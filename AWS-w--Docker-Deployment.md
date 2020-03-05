**Intro and Purpose**

In this R2 Project the main goal is to deploy our project to Docker container and then launch it on an Amazon EC2 instance.

**Docker**
For Docker implementation we tried severarl methods like- Docker Desktop, Virtual Box with ubuntu and Docker Toolbox. Finally we found a successful way to deploy through Docker Hub.

![](https://user-images.githubusercontent.com/55904811/75943263-621e5500-5e49-11ea-8c78-d269713092be.png)

On this dockerhub we create a repository and push our project into it.

![](https://user-images.githubusercontent.com/55904811/75943279-6cd8ea00-5e49-11ea-9436-ca2e14604515.png)

We use the following commands to push the created image to the docker hub repository

1.docker login

2.docker build -t xyz .

3.docker-compose up

4.docker tag xxxxxxx name/repository:latest

5.docker push name/repository

After doing this we launch an Amazon AWS EC2 instance.
![](https://user-images.githubusercontent.com/55904811/75943759-c0980300-5e4a-11ea-836d-07a95f47d181.png)

Using the key pairs we open a putty ssh shell where we can get the image from docker hub.
![](https://user-images.githubusercontent.com/55904811/75945131-3d78ac00-5e4e-11ea-84b8-0263a78a9168.png)

Using these commands we install docker onto the instance and then pull it from the docker hub

1.sudo snap install docker

2.docker run -d -p 3000:3000 name/repository:latest

3.docker pull name/repository

**YouTube URL**

Part1 Docker - https://www.youtube.com/watch?v=GEibgXQqheM

Part2 Amazon EC2 - https://www.youtube.com/watch?v=ICmY4XlElio

Part3 Issues and Solutions - https://www.youtube.com/watch?v=hcQxfWjEKbY

**Special Issue 1**
When an instance stops running we can freeze it by using AMIs (Amazon Machine Image). This will store a state of the application and there won't be any data loss. For Complete implementation we need to create an Amazon S3 bucket and export this EC2 image to it. However, our account is free tier so this is not possible.

![](https://user-images.githubusercontent.com/55904811/75943766-c68de400-5e4a-11ea-82cb-96c80195aaf8.png)

**Special Issue 2**

The solution to IP address changing is creating Elastic IPs. In EC2 we can create elastic IPs andallocate them to one instance. This way we can have the same IP even if the Instance stops or reeboots.

![](https://user-images.githubusercontent.com/55904811/75943770-c988d480-5e4a-11ea-9a2f-59ae103b0604.png)

**What did not work for me**

I successfully uploaded the image to docker hub, created the amazon ec2 instance, installed docker on it and pulled the image. But, I guess the image file on Amazon was broken/corrupted. I was getting a bundler warning while pushing but none of the online solutions helped this. While all other aspects of this project worked perfectly for me, I can't display it on the server. I tried all solutions given on various forums, but none helped.

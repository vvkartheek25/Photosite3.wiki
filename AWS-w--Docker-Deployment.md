**Intro and Purpose**

In this R2 Project the main goal is to deploy our project to Docker container and then launch it on an Amazon EC2 instance.

**Docker**
For Docker implementation we tried severarl methods like- Docker Desktop, Virtual Box with ubuntu and Docker Toolbox. Finally we found a successful way to deploy through Docker Hub.

![](https://user-images.githubusercontent.com/55904811/75943263-621e5500-5e49-11ea-8c78-d269713092be.png)

On this dockerhub we create a repository and push our project into it.

![](https://user-images.githubusercontent.com/55904811/76019260-4745f200-5ed6-11ea-9d2a-300f8448dbd7.png)

We use the following commands to push the created image to the docker hub repository

1.docker login

2.docker build -t xyz .

3.docker-compose up

4.docker tag xxxxxxx name/repository:latest

5.docker push name/repository

After doing this we launch an Amazon AWS EC2 instance.
![](https://user-images.githubusercontent.com/55904811/76002346-54091c80-5ebb-11ea-8807-3d9cd56e0dfa.png)
![](https://user-images.githubusercontent.com/55904811/76002355-59666700-5ebb-11ea-8b62-dc3308fde182.png)
![](https://user-images.githubusercontent.com/55904811/75943759-c0980300-5e4a-11ea-836d-07a95f47d181.png)

Using the key pairs we open a putty ssh shell where we can get the image from docker hub.
![](https://user-images.githubusercontent.com/55904811/75945131-3d78ac00-5e4e-11ea-84b8-0263a78a9168.png)

Using these commands we install docker onto the instance and then pull it from the docker hub

1.sudo snap install docker

2.docker run -d -p 3000:3000 name/repository:latest

3.docker pull name/repository

![](https://user-images.githubusercontent.com/55904811/76019135-18c81700-5ed6-11ea-867d-d8728e090662.png)

![](https://user-images.githubusercontent.com/55904811/76019144-1c5b9e00-5ed6-11ea-9347-94cbe98ea037.png)

**YouTube URL**

Part1 Docker - https://www.youtube.com/watch?v=GEibgXQqheM

Part2 Amazon EC2 - https://www.youtube.com/watch?v=ICmY4XlElio

Part3 Issues and Solutions - https://www.youtube.com/watch?v=hcQxfWjEKbY

UPDATE- Part4 - In part3 I talk about how the app didn't work. In this video I show the app workin on Amazon EC2
LINK - https://youtu.be/oSiiYe8EkfU

**Special Issue 1**
When an instance stops running we can freeze it by using AMIs (Amazon Machine Image). This will store a state of the application and there won't be any data loss. For Complete implementation we need to create an Amazon S3 bucket and export this EC2 image to it. However, our account is free tier so this is not possible.

![](https://user-images.githubusercontent.com/55904811/75943766-c68de400-5e4a-11ea-82cb-96c80195aaf8.png)

**Special Issue 2**

The solution to IP address changing is creating Elastic IPs. In EC2 we can create elastic IPs andallocate them to one instance. This way we can have the same IP even if the Instance stops or reeboots.

![](https://user-images.githubusercontent.com/55904811/75943770-c988d480-5e4a-11ea-9a2f-59ae103b0604.png)

![](https://user-images.githubusercontent.com/55904811/76002372-5c615780-5ebb-11ea-9d2a-a0b688586bc4.png)

**EC2 vs ElasticBeanstalk**

In Amazon EC2 the user has to do most of the installation (of ruby, gems, etc.) and push/pull of images. In ElasticBeanstalk this is done automatically. Another difference is that EBS is completely free of cost unlike EC2.

**Project Status**
Successfully completed project. Indcluded all aspects - Docker push, Amazon Instance, Image pull and Application run.
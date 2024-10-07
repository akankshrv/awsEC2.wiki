Welcome to the Project1_Part2 wiki!
Let's see the procedure to dockerize a static website:
1. As the website involves client interaction, we are using Webstorm IDE.We need to build a dockerfile as shown in the Fig 1.1 where dockerfile contains nginx server to host the website on local machine on port 80.The working directory denotes the directory in which we can copy project on the container. Expose 80 helps in using port 80 of the docker container to run nginx server.
<img width="1470" alt="Screenshot 2024-10-07 at 12 39 09 PM" src="https://github.com/user-attachments/assets/f2b25250-e25d-4d40-a8d5-f9eb3bb24afb">
Fig 1.1

***


2. Now we need to build the dockerimage for the project. We run the following command to build the docker image: "docker build -t project1 ." as shown in Fig 1.2
<img width="1470" alt="Screenshot 2024-10-07 at 12 32 53 PM" src="https://github.com/user-attachments/assets/24ba0924-409d-4320-acdf-2effefdcb789">
Fig 1.2


***
3. As we have built the image,now we need to run the image and mention the port on which it can run. We can do this by the following command: "docker run -d -p 8083:80 project1" as shown in Fig 1.3, it returns the container id of the Docker image.
In the command we want to run project on port 8083, so we are exposing port 8083 and copying the nginx server from port 80 of docker container to port 8083 of the localhost.

<img width="1470" alt="Screenshot 2024-10-07 at 12 33 52 PM" src="https://github.com/user-attachments/assets/0d8854ac-2f01-4f6e-a6a1-beb4f2f58451">
Fig 1.3


***
As we are now done with dockering the project on the local machine, we can follow the same step on an EC2 instance, which is a virtual machine.

Let's learn how to create an EC2 instance and deploy the project in it.
Before we proceed, the method that we are following requires git. The project can be pushed to the repo, here Project1_Part2 repo.

The following steps can be followed to create an EC2 instance:
1. Login to AWS and search EC2. Now we launch new EC2 instance. We need to give the server name, here we are giving "project1" as shown in Fig 2.1. We are selecting the Ubuntu OS image as shown in Fig 2.2.

<img width="1152" alt="Screenshot 2024-10-07 at 12 53 01 PM" src="https://github.com/user-attachments/assets/87007b0c-27af-4621-9c63-824ae3d4feb7">

Fig 2.1

<img width="1470" alt="Screenshot 2024-10-07 at 1 41 02 PM" src="https://github.com/user-attachments/assets/dbbd2a88-d1f4-4f6c-8ec6-2782738b831b">

Fig 2.2

***

2. Now we need to create a key pair, which helps in ssh to the remote server. We can give of our choice, here "part2" and proceed with default settings as shown in Fig 2.3 .
<img width="1470" alt="Screenshot 2024-10-07 at 12 56 48 PM" src="https://github.com/user-attachments/assets/a7e47004-b8ea-4584-b4e3-be1186704bd9">
Fig 2.3


***
3. Now we need to enable traffic from HTTP and HTTPS as shown in FIg 2.4. After enabling, we need to create a new Inbound Security Group Rules. We need the port range to be 8083, and be accesible from anywhere, it can be seen in Fig 2.5 .
<img width="1470" alt="Screenshot 2024-10-07 at 12 57 05 PM" src="https://github.com/user-attachments/assets/2f68c457-bc07-40f8-bfe6-3a01f434455d">
Fig 2.4

<img width="1470" alt="Screenshot 2024-10-07 at 12 57 37 PM" src="https://github.com/user-attachments/assets/e55fff67-e2fa-41c3-bd42-2d9f38696337">
Fig 2.5

***


4. After completing the above steps, we can now launch the instance and console will look as shown in Fig 2.6 .
<img width="1470" alt="Screenshot 2024-10-06 at 21 42 41" src="https://github.com/user-attachments/assets/7a89cadb-5ae2-4956-9264-bdce66298b36">
Fig 2.6


***

Once we are done setting up an AWS EC2 instance we can now connect to it using ssh. Steps to SSH are shown below:

1. We need to click on the instance ID and then proceed to connect as shown in Fig 3.1 . Once we click on SSH , we will be able to see commands that can be run on the local desktop terminal.

<img width="1470" alt="Screenshot 2024-10-06 at 21 42 52" src="https://github.com/user-attachments/assets/1bd5f1a5-1d5d-41d5-a07e-50e21d75b384">

Fig 3.1

***

2. Open terminal on your local desktop, cd into the folder where the key pair is download, which in our case is "Downloads" . We now need to activate the key pair by entering the command that was given by AWS ,that is :
"chmod 400 "part2. pem" " , which can be seen in Fig 3.2 .

<img width="593" alt="Screenshot 2024-10-07 at 1 20 06 PM" src="https://github.com/user-attachments/assets/2fe6cded-5224-4445-81e3-40b501c3bc40">

Fig 3.2 
 
***


3. Now we can SSH into the remote ec2 server using the command given by AWS, that is :
" ssh -i "part.pem" ubuntu@ec2-50-17-59-34.compute-1.amazonaws. com ", as shown in Fig 3.3 .

<img width="752" alt="Screenshot 2024-10-07 at 1 21 09 PM" src="https://github.com/user-attachments/assets/9f888ee0-39b6-43f9-ade5-ae4285254c17">

Fig 3.3
 
***

4. Now we have entered the remote server, which can be confirmed by changed in the username. Since we are using Ubuntu, we need to update OS using following command:
" sudo apt update" as shown in Fig 3.4 .

<img width="718" alt="Screenshot 2024-10-07 at 1 23 22 PM" src="https://github.com/user-attachments/assets/084a81cd-5b7d-4762-b149-df78d9e01d3c">

Fig 3.4


***


5. Now we need to install docker and git in our remote server. This can be done by using following commands:
" sudo apt install docker.io "," sudo apt install git " , as shown in Fig 3.5 and Fig 3.6 respectively.

<img width="722" alt="Screenshot 2024-10-07 at 1 26 55 PM" src="https://github.com/user-attachments/assets/a3e6cef4-3258-4881-96f4-e2a0399a4f5f">

Fig 3.5

<img width="395" alt="Screenshot 2024-10-07 at 1 28 36 PM" src="https://github.com/user-attachments/assets/bdedb777-898d-40d3-a64d-dc215ca8c858">

Fig 3.6

***


6. Now we can git clone the repository of the project. After cloning the project, we need to cd into it and run docker commands which were perviously used to dockerize the project on the virtual machine and containering it . This can bee seen in the Fig 3.7 . We can as well see the container id in Fig 3.7.
<img width="631" alt="Screenshot 2024-10-07 at 1 30 44 PM" src="https://github.com/user-attachments/assets/797aebc2-a9ef-42c6-ad75-7a484de204c8">

Fig 3.7


***

Now that we are done dockering the project in the virtual machine of AWS using EC2, we can see the website being hosted using public ipv4 address and using port 8083 of the public ip address. This can be seen in the following snapshots:

1. Fig 5.1 is the index page of the project. We have addded Javascript functionality of back to top which is enabled as we scroll down the index page, shown in Fig 5.2 .

<img width="1470" alt="ec2 7" src="https://github.com/user-attachments/assets/6d7a27fc-cb0f-4702-a8c3-027380a948a3">

Fig 5.1

<img width="1470" alt="Screenshot 2024-10-07 at 2 09 57 PM" src="https://github.com/user-attachments/assets/bd466e2e-7ce4-41e4-b176-f2a56bd0d03f">

Fig 5.2 


***

2. Fig 5.3 shows about page of the project. We have added Javascript functionality onmouseover, which shows the role of the person when we move the mouse over their name.

<img width="1470" alt="ec2 5" src="https://github.com/user-attachments/assets/9cadfd0f-5e44-4d90-84f9-ae8dbde71827">

Fig 5.3 


***

3. Fig 5.4 shows contact page of the project. We have added two Javascript functionalities. One, form validation , which prevents from entering wrong input in the form field, as shown in Fig 5.5. Second, sending automated email from the admin mail id to the user mail id,using EmailJS, shown in Fig 5.6 and Fig 5.7 .

<img width="1470" alt="ec2 10" src="https://github.com/user-attachments/assets/4472153f-f406-47a8-86fa-9a12c32852df">

Fig 5.4

<img width="1470" alt="Screenshot 2024-10-07 at 2 16 08 PM" src="https://github.com/user-attachments/assets/cf28bda1-ae0f-4319-b405-61ea953d8780">

Fig 5.5

<img width="1470" alt="ec2 6" src="https://github.com/user-attachments/assets/21b61d18-39f7-4ee5-9842-1a5723390ca3">

Fig 5.6


<img width="1470" alt="Screenshot 2024-10-06 at 21 43 28" src="https://github.com/user-attachments/assets/3bbd56a4-b82a-4a27-a8d3-80d0d6e7f7f7">

Fig 5.7


***
4. Fig 5.8 , Fig 5.9 and Fig 5.10 shows the mobile responsive functionality of the website using Bootstrap.


<img width="1470" alt="Screenshot 2024-10-07 at 2 18 44 PM" src="https://github.com/user-attachments/assets/feff0a34-6ea6-4d00-b823-d3758ae3d334">

Fig 5.8

<img width="1470" alt="Screenshot 2024-10-07 at 2 19 17 PM" src="https://github.com/user-attachments/assets/74780302-e3b4-418d-a7fc-4048ab00ca5f">

Fig 5.9

<img width="1470" alt="Screenshot 2024-10-07 at 2 20 15 PM" src="https://github.com/user-attachments/assets/098a8456-f8c9-48ad-b91c-e01e516912ae">

Fig 5.10

***
Special Issues

[Special Issues Documentation.pdf](https://github.com/user-attachments/files/17284737/Special.Issues.Documentation.pdf)


***

Youtube Video link
[Youtube Video for Project 1 Part2](https://youtu.be/iMLD_LiX6M0)




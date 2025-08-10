# Basic Spring Boot & Angular App

The present repository contains a simple Spring Boot backend and an Angular frontend to manage products and categories.


## Github Link:

[Github Repository](https://github.com/Cotbert2/SpringDeploy2)

## Production URI:

You can access the production version of the application at: [http://3.150.56.243](http://3.150.56.243)

The project was deployed using Docker and Docker Compose on an AWS EC2 instance; specifically, a t3.small instance running Amazon Linux.

** Why t3.small? **

The t3.small instance type was chosen for its balance of compute, memory, and network resources, making it suitable for running the application in a production environment. It provides enough power to handle moderate traffic while remaining cost-effective.

It is important to notice that the app contains the following containers:
- Products API (Spring Boot)
- Categories API (Spring Boot)
- Angular Frontend
- MySQL Database

Therefore, the t3.small instance was selected to ensure that all these components can run smoothly without resource contention.

## Instructions to clone and reploy on another server:

1. **Clone the Repository:**
```bash
git clone https://github.com/Cotbert2/SpringDeploy2.git
```

2. **Navigate to the Project Directory:**
```bash
cd SpringDeploy2
```
3. **Set up an instance in a PaaS provider:**

For example, you can use AWS EC2, Google Cloud Compute Engine, or Azure Virtual Machines. Make sure to choose an instance type that meets the resource requirements of your application.

In this case we used AWS EC2 with the following specifications:
- Instance Type: t3.small
- Operating System: Amazon Linux 2
- Security Group: Allow inbound traffic on ports 22 (SSH), 80 (HTTP), 8081 (Products API), 8082 (Categories API).
- SSH Key Pair: Create or use an existing key pair to access the instance via SSH. (make sure to download the .pem file).

**Note:** AWS needs a specific permission set on your .pem file to allow SSH access.
```bash
chmod 400 /path/to/your-key.pem
```

4. **Set a static IP address:**
Assign an Elastic IP to your instance to ensure it has a static public IP address.

5. **Replace the ip in frontend configuration:**

Make sure to update the API endpoints in the Angular frontend configuration file to point to the static IP address of your instance.

6. ** Build and publish the new angular image:**
```bash
yarn build
docker build -t your_dockerhub_username/angular-frontend:latest -f Dockerfile.angular
docker push your_dockerhub_username/angular-frontend:latest
```

7. **Config Docker compose file:**
Make sure to update the `docker-compose.yml` file with your Docker Hub username in the image tags for the Angular frontend.

8. **Enter the instance via SSH:**
```bash
ssh -i /path/to/your-key.pem ec2-user@your-instance-public-ip
```
9. **Install Docker and Docker Compose:**
```bash
sudo yum update -y
sudo yum install docker -y
sudo systemctl enable docker
sudo systemctl start docker
sudo usermod -aG docker $USER
```

Log out and log back in to apply the usermod changes.

10. **Install Docker Compose:**
In this case we use wget from github to download the file:
```bash
wget https://raw.githubusercontent.com/Cotbert2/SpringDeploy2/refs/heads/main/docker-compose.yml
```
Make sure to download the `docker-compose.yml` file from the repository.

11. **Run Docker Compose:**
```bash
docker compose up -d
```
This command will pull the necessary images and start the containers in detached mode.

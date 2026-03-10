# docker-three-tier-appli-deploy

🧪 Lab: Deploy EasyCRUD Application using Docker and AWS RDS
🎯 Aim

To deploy the EasyCRUD full-stack application using Docker containers and connect it to an AWS RDS MySQL database.

1️⃣ Update System Packages
sudo apt update -y
Explanation

Updates package lists so the system installs the latest versions.

2️⃣ Clone the Application Repository
git clone https://github.com/mukundDeo9325/EasyCRUD-v0
cd EasyCRUD-v0
Explanation

Downloads the project from GitHub.

Moves into the project directory.

Project structure:

EasyCRUD-v0
 ├── backend
 └── frontend
3️⃣ Configure Backend Database Settings

Navigate to backend configuration:

cd backend/src/main/resources
vim application.properties
Explanation

This file stores database configuration for the Spring Boot backend.

Example configuration:

spring.datasource.url=jdbc:mysql://database-host:3306/dbname
spring.datasource.username=admin
spring.datasource.password=password

This connects the backend to AWS RDS MySQL.

4️⃣ Configure Backend Environment Variables
cd ~/EasyCRUD-v0/backend
vim .env

Example:

DB_HOST=database-host
DB_USER=admin
DB_PASSWORD=password
5️⃣ Configure Frontend Environment
cd ~/EasyCRUD-v0/frontend
vim .env

Example:

REACT_APP_API_URL=http://localhost:8080
Explanation

Allows the frontend to communicate with the backend API.

6️⃣ Install MySQL Client
sudo apt install mysql-client -y
Explanation

Installs MySQL command-line client to connect to the remote database.

7️⃣ Connect to AWS RDS Database
mysql -h database-1.cloisia4sjz0.ap-south-1.rds.amazonaws.com -u admin -p

After login:

show databases;
8️⃣ Build Backend Docker Image
cd ~/EasyCRUD-v0/backend
docker build -t backend:v1 .
Explanation

Creates a Docker image for the backend application.

9️⃣ Run Backend Container
docker run -d -p 8080:8080 --name backend backend:v1

Port mapping:

Host 8080 → Container 8080
🔟 Build Frontend Docker Image
cd ~/EasyCRUD-v0/frontend
docker build -t frontend:v1 .
1️⃣1️⃣ Run Frontend Container
docker run -d -p 80:80 --name frontend frontend:v1

Port mapping:

Host 80 → Container 80

Access application:

http://server-ip
1️⃣2️⃣ Check Running Containers
docker ps

Example output:

CONTAINER ID   IMAGE        PORTS
abcd1234       backend:v1   0.0.0.0:8080->8080/tcp
abcd5678       frontend:v1  0.0.0.0:80->80/tcp
✅ Result

The EasyCRUD application was successfully deployed using Docker containers and connected to an AWS RDS MySQL database.

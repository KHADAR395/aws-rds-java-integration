# AWS RDS Java Integration

A beginner-friendly Java 21 + Spring Boot + Maven application with a small HTML frontend and MySQL database integration. Intended for practice on an Ubuntu EC2 instance with a private Amazon RDS MySQL database.

## Project structure

```text
aws-rds-java-integration/
├── pom.xml
├── .gitignore
├── README.md
└── src/
    └── main/
        ├── java/com/practice/rds/
        │   ├── RdsIntegrationApplication.java
        │   ├── controller/StudentController.java
        │   ├── model/Student.java
        │   └── repository/StudentRepository.java
        └── resources/
            ├── application.properties
            └── static/index.html
```

## 1. Create the database in RDS

In your MySQL RDS database, create a database:

```sql
CREATE DATABASE studentdb;
```

The application creates the `students` table automatically when it starts (`spring.jpa.hibernate.ddl-auto=update`).

## 2. Configure AWS networking

For the simplest private setup:
- Put the EC2 application server and RDS database in the same VPC (they may be in different subnets).
- RDS should be **Public access: No**.
- On the RDS security group, add an inbound MySQL/Aurora rule, TCP port `3306`, with **Source = the EC2 application's security group**.
- Do not open port 3306 to `0.0.0.0/0`.
- The EC2 instance needs outbound connectivity to the RDS port. The VPC route tables and network ACLs must also permit the traffic.
- If EC2 and RDS are in different VPCs or Regions, configure private connectivity and routes first.

## 3. Install Java and Maven on Ubuntu EC2

```bash
sudo apt update
sudo apt install -y openjdk-21-jdk maven git
java -version
mvn -version
git --version
```

## 4. Clone and build

After pushing this project to your own GitHub repository:

```bash
git clone https://github.com/YOUR-USERNAME/aws-rds-java-integration.git
cd aws-rds-java-integration
mvn clean package
```

The JAR will be created under `target/`.

## 5. Set database connection details on EC2

Replace the endpoint, username and password with your own RDS values. Do not put real passwords in GitHub.

```bash
export DB_URL='jdbc:mysql://YOUR-RDS-ENDPOINT:3306/studentdb'
export DB_USERNAME='YOUR_RDS_USERNAME'
read -s -p 'RDS password: ' DB_PASSWORD
export DB_PASSWORD
echo
```

Keep the endpoint as the RDS endpoint hostname, not an IP address. RDS endpoints can change during certain operations.

## 6. Run the application

```bash
java -jar target/aws-rds-java-integration-1.0.0.jar
```

Open this in your browser:

```text
http://YOUR-EC2-PUBLIC-IP:8080/
```

In the EC2 security group, allow inbound TCP port `8080` from **your own public IP** for testing. Do not expose the database port publicly. For a production setup, put Nginx or an application load balancer in front and use HTTPS.

## 7. API endpoints

| Method | URL | Purpose |
|---|---|---|
| GET | `/api/students` | List students |
| POST | `/api/students` | Add a student |
| PUT | `/api/students/{id}` | Update a student |
| DELETE | `/api/students/{id}` | Delete a student |

Example POST JSON:

```json
{
  "name": "Rahul",
  "email": "rahul@example.com",
  "course": "Java"
}
```

## 8. Push this project to GitHub

Create an empty GitHub repository, then run these commands from the project folder:

```bash
git init
git add .
git commit -m "Initial Spring Boot RDS integration project"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/aws-rds-java-integration.git
git push -u origin main
```

## Security reminders

- Never commit database passwords, AWS access keys, `.pem` files, or `.env` files.
- Never make a private RDS database publicly accessible just to make the connection work.
- This is a learning project. Before production use, add authentication/authorization, HTTPS, stronger validation, database migration management, and managed secrets.

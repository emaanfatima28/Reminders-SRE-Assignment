## Docker Execution Steps

This project was containerized using Docker to create an isolated and reproducible environment.

### Prerequisites
- Docker Desktop installed and running

### Steps

1. Clone the repository:
   ```bash
   git clone https://github.com/emaanfatima28/Reminders-SRE-Assignment.git
   cd Reminders

2. Build the Docker image:
    docker build -t reminders-app .

3. Run docker container
    docker run reminders-app

### Expected Output 
#### The container runs successfully and displays the installed Python version, confirming that the Docker image was built and executed correctly.

## SonarQube Analysis Steps
SonarQube was used to perform static code analysis and identify code smells and maintainability issues.

### Prerequisites
- Docker Desktop installed and running

### Steps

1. Pull the SonarQube Docker image:
   ```bash
   docker pull sonarqube:lts

2. Run the SonarQube container:
   docker run -d --name sonarqube -p 9000:9000 sonarqube:lts

3. Open SonarQube in a browser:
http://localhost:9000

4. Login using:
Username: admin
Password: admin

Create a new project in SonarQube:
Project Name: Reminders
Project Key: reminders

Generate an authentication token

5. Run SonarScanner using Docker:

docker run --rm `
  -e SONAR_HOST_URL=http://host.docker.internal:9000 `
  -e SONAR_LOGIN=<YOUR_SONAR_TOKEN> `
  -v "${PWD}:/usr/src" `
  sonarsource/sonar-scanner-cli `
  -Dsonar.projectKey=reminders `
  -Dsonar.projectName=Reminders


6. View analysis results:

Open the project dashboard in SonarQube
Review code smells, maintainability rating, and issue severity

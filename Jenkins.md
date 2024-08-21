Github reference: https://github.com/toolbox-playground/pipelines-jenkins-exemplo-basico

# Jenkins

Jenkins is a popular open source automation server widely used for continuous integration and continuous delivery (CI/CD) pipelines. It provides a powerful and flexible platform for automating software development processes.

In this repository the jenkins docker image will be used [jenkins/jenkins:lts-jdk17](https://hub.docker.com/r/jenkins/jenkins/)

## Pré-requisitos

1. Make sure you have Docker installed on your machine. You can download and install Docker from the official website: [https://docs.docker.com/get-docker/](https://docs.docker.com/get-docker/).

2. Make sure you have Git installed on your machine: [https://git-scm.com/book/en/v2/Getting-Started-Installing-Git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git).

3. Create a Docker Hub account, [https://hub.docker.com/signup/](https://hub.docker.com/signup/), e crie um repositório.

4. Faça um fork do repositório [ https://github.com/toolbox-playground/pipelines-jenkins-exemplo-basico]( https://github.com/toolbox-playground/pipelines-jenkins-exemplo-basico). Siga os passos abaixo para fazer um fork:

4. Fork the [https://github.com/toolbox-playground/pipelines-jenkins-basic-example](https://github.com/toolbox-playground/pipelines-jenkins-basic-example) repository. Follow the steps below to fork:

a. Navigate to the [https://github.com/toolbox-playground/pipelines-jenkins-basic-example](https://github.com/toolbox-playground/pipelines-jenkins-basic-example) repository.

b. In the top right corner of the page, click the "Fork" button.

c. This will create a copy of the repository in your GitHub account.

5. Once you have forked, you can clone the repository to your local machine with the following command:

```bash
git clone https://github.com/seu-usuario/pipelines-jenkins-exemplo-basico
```
Lembre-se de substituir `seu-usuario` pelo seu usuário do GitHub.

6. Go to the directory you just cloned: `pipelines-jenkins-basic-example`.

7. Using your preferred IDE, make the following changes:

Navigate to the `dotnet` folder, open the [Jenkinsfile](./dotnet/Jenkinsfile) file, and change the values ​​of the following variables as created on Docker Hub:

`DOCKER_NAMESPACE`: Namespace created in Docker Hub.

`DOCKER_REPOSITORY`: Name of the repository created in Docker Hub.

Note: Do not change DOCKER_TAG and DOCKER_CREDS.

8. After changing, save the file and commit and push it to your repository with the following commands:
```bash
git commit -m "Edit Jenkinsfile"
git push
```
## Start Jenkins

1. Inside the `pipelines-jenkins-basic-example` directory build the Docker image with the following command:

```bash
docker build -t jenkins:local -f DockerfileJenkins
```
Obs.: Make sure your Docker is running.

2. Run the Docker container with the following command (Linux and Mac):
```bash
docker run --name jenkins --rm -p 8080:8080 -p 50000:50000 
--volume jenkins-data:/var/jenkins_home 
--volume /var/run/docker.sock:/var/run/docker.sock 
--env JENKINS_ADMIN_ID=admin --env JENKINS_ADMIN_PASSWORD=password 
jenkins:local
```

This `— volume /var/run/docker.sock:/var/run/docker.sock` part of the above command mounts the host machine's Docker socket in the container to allow the container to use the host machine's Docker.

For machines using Windows, you should replace this part with `— volume //var/run/docker.sock:/var/run/docker.sock`. As per the command below:

```bash
docker run  --name jenkins --rm -p 8080:8080 -p 50000:50000 
--volume jenkins-data:/var/jenkins_home 
--volume //var/run/docker.sock:/var/run/docker.sock 
--env JENKINS_ADMIN_ID=admin 
--env JENKINS_ADMIN_PASSWORD=password
jenkins:local
```

## Setting up a Multibranch Pipeline

To set up a Multibranch Pipeline in Jenkins and define secrets for the Docker and GitHub user and password, follow the steps below:

1. Access Jenkins in your browser, typing the address `http://localhost:8080`.

2. Log in with your administrator credentials provided in `docker run`. In the model above, they are `admin` and `password`.

3. Click `Manage Jenkins`.

4. Go to Security and click `Credentials`.

5. Click `System`.

6. Click `Global credentials (unrestricted)`.

7. Click `Add Credentials`

a. Let's add GitHub credentials:
- In `Kind`, select `Username with password` and fill in the `Username` with your GitHub user. We will use a token in `Password`, to create it access [https://github.com/settings/tokens/new?scopes=repo,user](https://github.com/settings/tokens/new?scopes=repo,user).
- On the Token creation screen, in note put `Jenkins Token` and click on `Generate token`.
- Copy the generated token and put it in `Password`
- Fill in the `ID` and `Description` with `toolboxgithub`.
- Click on `Add`

b. Click on `Add Credentials` again, let's create the Docker Hub token:
- In `Kind` select `Username with password` and fill in the `Username` with your Docker Hub user. We will use a token in `Password`. To create the token, go to [https://hub.docker.com/settings/security](https://hub.docker.com/settings/security) and click on `New Access Token`.
- Fill in the `Access Token Description` with `Jenkins Token` and click on `generate`.
- Copy the generated token and put it in `Password`
- Fill in the `ID` and `Description` with `toolboxdocker`.
- Click on `Add`

8. Click on `Control Panel` and then click on `New Task` to create a new project.

9. On the project creation page, enter a name for the project, in this example `Pipeline Jenkins` was used, and select "Multibranch Pipeline" as the project type.

10. Click on `All done` to confirm the project creation.

11. On the project configuration page, go to the `Branch Sources` section and click `Add source` and then `GitHub`.

12. In Credentials select `toolboxgithub`.

13. In `Repository HTTPS URL`: enter the address of the repository you cloned, which should be something like this: `https://github.com/your-user/pipelines-jenkins-basic-example`. Replace your-user with your GitHub username.

14. In the `Build Configuration` section, leave the `Mode by Jenkinsfile` and in the `Script Path` write `dotnet/Jenkinsfile`.

15. Click `Save`.

Now that you have configured a Multibranch Pipeline in Jenkins and defined secrets for the Docker Hub and GitHub user and password, on the screen that will appear, wait until the pipeline is finished. That's right, the pipeline has already been triggered.

After successfully finishing, click on `Build History`.

Click on the `Jenkins Pipeline >> main` link and you will see what was done by the pipeline.

As a challenge, within the same repository there is a folder called nodejs that has a simple application in Node.js with the Dockerfile and Jenkinsfile files. Try running this pipeline in Jenkins.


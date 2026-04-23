# Step-by-step Guide to Building Docker Images and Pushing to a Registry with Jenkins
Jenkins is one of the most widely used and powerful tools in the DevOps world for implementing Continuous Integration (CI) and Continuous Delivery (CD) pipelines. As an open-source automation server, it enables teams to build, test, and deploy software efficiently through automated workflows. Highly extensible by design, Jenkins supports a vast range of plugins that integrate seamlessly with various tools and technologies. It serves as a centralized automation platform that orchestrates and streamlines repetitive tasks involved in software development, such as : Building software (compiling code), Testing software (running automated tests), Deploying software (sending it to servers or Kubernetes clusters) and Monitoring the execution of these tasks. Enhancing productivity, consistency, and delivery speed.
Previously, we learned how to run a basic shell command in Jenkins. In this project, we are going to take a significant step towards a real CI/CD pipeline: using Jenkins to build Docker images from your application code and then push them to a Docker registry like Docker Hub.

This comprehensive step-by-step guide walks you through the process of Building Docker Images and Pushing them to a Registry. This is a very common task in modern software development. When a developer commits code, the CI pipeline (Jenkins, in this case) automatically builds a new Docker image, tags it, and makes it available in a registry for later deployment. To achieve this, your Jenkins container will need access to the Docker daemon running on your host machine. This is a pattern often called "Docker-out-of-Docker" (DooD) and is a practical way to enable Jenkins to interact with Docker. The aim of this project is to learn : 
- How to configure your Jenkins Docker container to interact with the host's Docker daemon.
- How to build a Docker image from a Dockerfile within a Jenkins job.
- How to securely log into a Docker registry (Docker Hub).
- How to push a Docker image to a Docker registry.
- The importance of Docker registries in CI/CD.

## Prerequisites
- Jenkins server running and accessible 
- Docker installed and running on your computer
- A Docker Hub account
- A GitHub repository for this lab
- Your application folder for this lab: jenkins-docker-app (created below)


## Step-by-step instructions
### Step 1: Prepare Your Docker Application and Re-run Jenkins Container
We need a simple Docker application. In this step, we will create the application folder and files. We will use a Python app and a Dockerfile. Crucially, we need to stop your existing Jenkins container and restart it with an additional parameter that allows it to use your host machine's Docker daemon. To complete Step 1, follow the instructions below : 
- Create the application folder and files :
- Create a folder on your terminal named jenkins-docker-app and get inside it using the command line :  mkdir jenkins-docker-app && cd jenkins-docker-app
<img width="714" height="47" alt="1" src="https://github.com/user-attachments/assets/be55506c-5b57-4211-928f-1e53fb0611e4" />


- Inside this folder, create the following files app.py, requirements.txt, Dockerfile.
- Paste the following contents.
- Save the files
<img width="634" height="259" alt="2" src="https://github.com/user-attachments/assets/ca8d0c80-2f17-46e4-908a-127e9cb21b3b" />

<img width="534" height="80" alt="3" src="https://github.com/user-attachments/assets/e3eb3334-8a30-412c-8bcb-148d937fe91f" />

<img width="471" height="161" alt="4" src="https://github.com/user-attachments/assets/90ff3b7f-e587-4c4f-99a2-85c1b63771ec" />

- Commit and push the application files to GitHub
- Inside the jenkins-docker-app folder, run the commands :
- git init
- git checkout -b <new-branch>
- git add .
- git commit -m "Initial commit of Python app and Dockerfile"
- git remote add origin <https://github.com/YOUR_GITHUB_USERNAME/jenkins-docker-app.git>
- git push -u origin <new-branch>

<img width="861" height="731" alt="5" src="https://github.com/user-attachments/assets/3d048e05-b70c-4474-8ea8-dda3414bb42c" />




- Stop and remove your existing Jenkins container : Open your command line or terminal and run the commands line : docker stop jenkins-server docker && docker rm jenkins-server.
  
**Note** : Your jenkins_home volume still exists, so your Jenkins configuration and plugins are safe.
<img width="610" height="59" alt="0" src="https://github.com/user-attachments/assets/2d9d2b3d-86b5-4493-8941-8557fa2701a9" />

- Run the Jenkins Docker container with Docker socket mounted : docker run -d -p 8080:8080 -p 50000:50000 --name jenkins-server -v jenkins_home:/var/jenkins_home -v /var/run/docker.sock:/var/run/docker.sock jenkins/jenkins:lts
New part : v /var/run/docker.sock:/var/run/docker.sock. 

**Explanation**: This mounts the Docker socket from your host machine into the Jenkins container. The Docker socket is how the Docker client (inside Jenkins) communicates with the Docker daemon (on your host). This allows Jenkins to execute docker commands.
<img width="660" height="100" alt="6" src="https://github.com/user-attachments/assets/fa8284b9-a66f-4086-8e1f-655a64b51c73" />

- Wait for Jenkins to start up again, monitor docker logs jenkins-server -f
<img width="1469" height="397" alt="7" src="https://github.com/user-attachments/assets/c7843351-6fc4-4caf-9863-bef9f941fa06" />

### Step 2: Create Jenkins Credentials for Docker Hub
To push Docker images to Docker Hub, Jenkins needs your Docker Hub username and password (or Personal Access Token). We'll store these securely in Jenkins's Credentials Manager. To complete Step 2, follow the instructions below : 
- Open your web browser and go to your Jenkins Dashboard and run http://localhost:8080 or http://<ec2-public-ip>:8080.

- In the left navigation, click "Manage Jenkins."
- Click "Credentials."
<img width="1424" height="721" alt="8" src="https://github.com/user-attachments/assets/39916786-2eb4-41e9-96b5-82e29f47a8ca" />

- In the left navigation, click "System."
<img width="1413" height="349" alt="9" src="https://github.com/user-attachments/assets/9d42b0c0-9d62-4de9-8ed0-64bf3f2341ee" />

- Click "Global credentials (unrestricted)."
<img width="1400" height="234" alt="10" src="https://github.com/user-attachments/assets/1576c067-c261-4fc1-8eb5-b83e1b910829" />

- Click "Add Credentials."
<img width="1351" height="259" alt="11" src="https://github.com/user-attachments/assets/8dffac65-5cca-40a2-bbd5-ecd0b267845f" />

- Fill in the details:
- **Kind**: "Username with password"
- **Scope**: "Global" (for now, for simplicity)
- **Username**: Your Docker Hub username.
- **Password**: Your Docker Hub password (or Personal Access Token).
- **ID**: dockerhub-credentials (This is the ID you'll reference in your Jenkins job).
- **Description**: Docker Hub credentials for image push
<img width="1418" height="796" alt="12" src="https://github.com/user-attachments/assets/b90cb13b-9d85-47c0-8178-a60fd49a3f30" />

- Click "Create."
<img width="1406" height="307" alt="13" src="https://github.com/user-attachments/assets/b2b4ed66-c78c-4568-ad00-a450763c89f6" />

### Step 3: Install required Plugins
To complete Step 3, follow the instructions below : 
- Navigate to "Manage Jenkins" —> "Plugins"
<img width="1408" height="722" alt="21" src="https://github.com/user-attachments/assets/81bdfe31-5dc0-402d-888f-c0c9baa0a3c3" />

- Go to the Available plugins tab.
<img width="1430" height="339" alt="22" src="https://github.com/user-attachments/assets/d4dc11b8-6312-4dd1-a1bb-58d0f39b9806" />

- In the Filter (search bar), type and select the following two plugins or make sure they are already installed :
- **CloudBees Docker Build and Publish plugin**
- **Credentials Binding Plugin**
<img width="1445" height="560" alt="2" src="https://github.com/user-attachments/assets/040c9db9-1153-448c-90d6-7053cd369878" />
<img width="1451" height="652" alt="3" src="https://github.com/user-attachments/assets/c345ac47-0bbc-468a-8d82-3143fe204c66" />

- Click the "Install without restart" button.

### Step 4: Create a New Jenkins Job for Docker Build and Push
We'll create a new Freestyle project. It will pull the code from Git, build the Docker image, log into Docker Hub using the credentials we just created, and then push the image. To complete Step 4, follow the instructions below : 
- From the Jenkins Dashboard, click "New Item."
- In the "Enter an item name" field, type Docker-Image-Builder.
- Select "Freestyle project" and click "OK."
<img width="1432" height="377" alt="14" src="https://github.com/user-attachments/assets/7e49dc87-5e29-4384-94fd-843e36551655" />
<img width="1206" height="814" alt="15" src="https://github.com/user-attachments/assets/4a8c876e-e6a2-4057-8687-0cb585db470b" />

- You will be taken to the project configuration page. Fill up the fields :
- **General section**: In the "Description" field, type: Builds and pushes a Docker image to Docker Hub.
- Source Code Management section:
- Select "Git"
- Repository URL: https://github.com/YOUR
- GITHUB : USERNAME/jenkins-python-app.git (replace with your repo).
- Branches to build: /your-git-branch.
<img width="1424" height="807" alt="16" src="https://github.com/user-attachments/assets/23a9604f-a3f8-472b-9627-afce6310a2cb" />

- **Environment section**:
- Specify Username Variable : DOCKERHUB USERNAME.
- Specify Password Variable : DOCKERHUB PASSWORD.
- Specify Dockerhub credentials : (we have previously added to Jenkins).v
<img width="809" height="445" alt="Screenshot 2026-04-23 at 1 38 01 PM" src="https://github.com/user-attachments/assets/e09c7ad7-33a3-49cb-9d7e-f0437c5f305b" />

- **Build Steps section**:
- Click "Add build step.
- Select "Execute shell.
- Add the content below.
**Note** : This content will : build the docker image from the Dockerfile, tag it, login in the dockerhub account and push the image to a private repository.
<img width="820" height="465" alt="Screenshot 2026-04-23 at 1 40 16 PM" src="https://github.com/user-attachments/assets/65951e1c-8546-4f31-b871-985ecb706e69" />

- Click "Save."
- Before running the Job, make sure Docker is installed inside the Jenkins Container.
<img width="823" height="271" alt="Screenshot 2026-04-23 at 1 40 53 PM" src="https://github.com/user-attachments/assets/64fceb85-4804-4a45-bf95-8b16922f2cd3" />

<img width="1418" height="859" alt="11" src="https://github.com/user-attachments/assets/91f52457-d05e-4af8-8655-51ed13c54356" />
<img width="1426" height="871" alt="12" src="https://github.com/user-attachments/assets/92273e76-797f-49e6-92a0-34c415620450" />
<img width="1116" height="870" alt="13" src="https://github.com/user-attachments/assets/23eca20f-165e-4e29-82ee-b2aa7d9d2ae4" />


### Step 5: Run the Job and Verify Image in Docker Hub
Now, let's run our job. Jenkins will clone your Git repository, build the Docker image, and then use the "Docker build and publish" action to log in and push the image to Docker Hub. To complete Step 5, follow the instructions below : 
- From your Docker-Image-Builder dashboard page, click "Build Now" in the left navigation.
- A new build will start. Click on the build number (e.g., #1) that just appeared.
<img width="1444" height="589" alt="18" src="https://github.com/user-attachments/assets/7a9d2b4c-1e2b-4fec-a80d-8f6b1d2e86ab" />


- In the left navigation for that specific build, click "Console Output."
<img width="1449" height="760" alt="19" src="https://github.com/user-attachments/assets/ae64e77e-ca97-4e2b-a868-acd252ce222a" />

- You should see Jenkins cloning your Git repository, building the Docker image, and then messages about pushing the image to Docker Hub.
- Look for Finished: SUCCESS.

<img width="1439" height="761" alt="20" src="https://github.com/user-attachments/assets/285a0561-cf92-4db4-8cc9-e11a3a4f1019" />

<img width="1446" height="471" alt="21" src="https://github.com/user-attachments/assets/814de233-2374-40d4-851a-fa721fd3ef89" />

- Verify the image in Docker Hub:
- Open your web browser and go to hub.docker.com.
- Log in to your Docker Hub account.
- Navigate to your repositories. You should see YOUR_DOCKERHUB_USERNAME/jenkins-python-app listed.
- Click on it, and you should see the latest tag and a tag matching your Jenkins build number (e.g., 1).

<img width="1438" height="744" alt="22" src="https://github.com/user-attachments/assets/6735bfb7-7fc8-4b4d-abaf-fcc7f6e24e38" />

Congratulations! You've successfully automated the Docker image build and push process using Jenkins. This is a core component of any modern CI pipeline.

### Step 6 : Clean Up (Optional but Recommended)
To clean up, you can delete the Jenkins job. You should also delete the Docker images from your Docker Hub repository to keep it clean. To complete Step 6, follow the instructions below : 
- Open your web browser to the Jenkins Dashboard.
- Click on Docker-Image-Builder.
- In the left navigation, click "Delete Project." Confirm the deletion.

<img width="1442" height="582" alt="23" src="https://github.com/user-attachments/assets/cccd4588-d418-483a-a609-f1ea79a9839e" />

<img width="1447" height="408" alt="24" src="https://github.com/user-attachments/assets/dbb26c9d-0b83-4a57-806d-f49b61ca3e2b" />

- Delete Docker images from Docker Hub:
- Go to hub.docker.com, log in, and navigate to your YOUR_DOCKERHUB_USERNAME/jenkins-python-apprepository.
- Go to the "Tags" tab.
- Select the latest tag and the tag matching your build number, then click "Delete."

<img width="1447" height="612" alt="26" src="https://github.com/user-attachments/assets/1297980f-0b28-4e5b-83a2-232dad0065e7" />

- Stop and remove Jenkins Docker container and volume (if completely finished): docker stop jenkins-server docker && rm jenkins-server && docker volume rm jenkins_home # DANGER: Deletes all Jenkins data!

<img width="687" height="118" alt="27" src="https://github.com/user-attachments/assets/3345d4c1-41e6-4484-b39c-fb00031f449f" />


### Summary
This breakdown provides a step-by-step guide to Building Docker Images and Pushing them to a Registry. By completing this project, we successfully integrated Jenkins with Docker to automate one of the most essential stages of the CI/CD process : building and pushing container images to a registry. By connecting Jenkins to the host’s Docker daemon, we enabled our automation server to build Docker images directly from application source code and securely push them to Docker Hub. Through this process, we gained a deeper understanding of how Jenkins orchestrates containerized workflows, manages credentials securely, and ensures consistent, reproducible builds.

This project not only demonstrated the technical steps involved but also highlighted the importance of image versioning, secure credential management, and registry integration in modern software delivery pipelines. Overall, this lab reinforced how Jenkins, when combined with Docker, provides a powerful foundation for scalable, automated, and reliable CI/CD environments.



Registry
Description

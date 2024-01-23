# Image Information (my-flask-webapp 1.0)
The image name is `my-flask-webapp`, and it has been tagged as `1.0`. The image was pushed to Docker Hub under the username `edunseng`, making the full Docker Hub repository name `edunseng/my-flask-webapp:1.0`.

This image contains a Flask application, and it exposes `port 5000` for interaction. To run a container from this image, use the command `docker run -p 5000:5000 edunseng/my-flask-webapp:1.0`, then navigate to `http://127.0.0.1:5000` in your web browser.
# Dockerfile Creation and Build

This documentation covers the creation and build of a Dockerfile for our application, encapsulating all necessary dependencies and configuration settings. This containerization process enables consistent application packaging and simplifies deployment.

## Prerequisites

Ensure you have Docker installed on your system to build and run the Dockerfile.

## Dockerfile Instructions

### Base Image Selection

The Dockerfile starts by choosing an official Python runtime as the parent image. The chosen image is `python:3.8-slim`, which is suitable for a Flask application. For M1/M2 chip Mac users, the following image is used instead: `--platform=linux/amd64 public.ecr.aws/docker/library/python:3.9.10-slim-buster`.

```Dockerfile
# Use an official Python runtime as a parent image
FROM python:3.8-slim
```

### Set the Working Directory

The `WORKDIR` instruction is used to set the working directory in the container to `/app`.

```Dockerfile
# Set the working directory in the container
WORKDIR /app
```

### Copy Application Files

The `COPY` instruction is used to copy the contents of the local directory into the container's `/app` directory.

```Dockerfile
# Copy the current directory contents into the container at /app
COPY . /app
```

### Install Python Packages from requirements.txt

Python packages specified in the `requirements.txt` file are installed using pip.

```Dockerfile
# Install any needed packages specified in requirements.txt
RUN pip install --trusted-host pypi.python.org -r requirements.txt
```

### Expose Port 5000

Port 5000 is exposed to make the Flask application accessible from outside the container.

```Dockerfile
# Make port 5000 available to the world outside this container
EXPOSE 5000
```

### Define Startup Command

The `CMD` instruction is used to specify the command that should be executed when the container launches. This command runs the file that starts the Flask application.

```Dockerfile
# Run app.py when the container launches
CMD ["python", "app.py"]
```
## Building the Docker Image

To build the Docker image, use the following command:
```Dockerfile
# Build the Docker image
docker build -t my-flask-webapp:1.0 .
```

This will build a Docker image using the Dockerfile in the current directory and tag it as my-flask-webapp:1.0.

## Running the Docker Container Locally

To run the Docker container locally and ensure the application functions correctly within the containerized environment, follow these steps:
1. Run the container locally:
```Dockerfile
# Execute the following command to initiate the Docker container:
docker run -p 5000:5000 my-flask-webapp:1.0
```
2. Open a web browser and navigate to `http://127.0.0.1:5000`. This will allow you to interact with the application within the Docker container.

3. Confirm the application works as expected by testing its functionality within the containerized environment.

## Tagging and Pushing the Docker Image to Docker Hub
First, you need to tag your Docker image. Use the docker tag command followed by the name of your image, your Docker Hub username, the image name, and the tag (usually the version). The format should be as follows:
```Dockerfile
# Tag Docker image format: 
# docker tag <name of the image> <docker-hub-username>/<image-name>:<tag>
docker tag my-flask-webapp:1.0 edunseng/my-flask-webapp:1.0
```
Before you can push an image to Docker Hub, you need to log in to your Docker Hub account. If you haven't already done so, use the docker login command and enter your Docker Hub credentials when prompted:
```Dockerfile
# log in to your Docker Hub account.
docker login
```
Once you're logged in, you can push your tagged image to Docker Hub using the `docker push` command. Make sure to replace `<docker-hub-username>, <image-name>`, and `<tag>` with your own information:
```Dockerfile
# push your tagged image to Docker Hub 
docker push edunseng/my-flask-webapp:1.0
```
# Including the Feature

To include this Docker build, merge the branch containing these changes into your main branch. The branch name is `devops-01`.

```bash
# Navigate to your project directory
cd your-project-directory

# Switch to the branch that contains the Dockerfile
git checkout devops-01

# Merge this branch into your main branch
git checkout main
git merge devops-01

# Push the changes to your remote repository
git push origin main
```

# Removing the Feature

If you need to remove this Docker build from your application, you have two options: using `git revert` or `git reset --hard`.

```bash
# Using git revert
# Navigate to your project directory
cd your-project-directory

# Create a new branch and switch to it
git checkout -b revert-devops-01-to-commit-hash

# Revert the commit that introduced the Dockerfile
# Replace 'commit_hash' with the hash of the commit that needs to be reverted
git revert --no-commit commit_hash..HEAD

# Push this new branch to your remote repository
git push origin revert-devops-01-to-commit-hash

# (Optional) Merge this branch into your main branch if you want to reflect the change in main
git checkout main
git merge revert-devops-01-to-commit-hash

# (Optional) Push the changes to your remote repository
git push origin main
```

```bash
# Using git reset --hard
# Navigate to your project directory
cd your-project-directory

# Reset your current HEAD to the specified commit
# Replace 'commit_hash' with the hash of the commit you want to reset to
git reset --hard commit_hash

# Push the changes to your remote repository
git push origin main --force
```
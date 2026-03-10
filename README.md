

# Practical Assignment


### requirements.txt

```
flask
```

---

# Requirements

## 1. Clone or Download the Provided Codebase

Students must start by downloading the application provided by the instructor.

---

# 2. Create a Dockerfile

Students must write a **Dockerfile** that:

* Uses a **Python base image**
* Installs dependencies from `requirements.txt`
* Copies application files
* Exposes **port 5000**
* Runs the Flask application

---

# 3. Build the Docker Image

Build the image locally using Docker.

Example concept:

```
docker build -t flask-ecs-app .
```

---

# 4. Test the Container Locally

Run the container locally to confirm the application works.

Requirements:

* Run container in **detached mode**
* Map **port 5000**

Example concept:

```
docker run -d -p 5000:5000 flask-ecs-app
```

Verify in browser:

```
http://localhost:5000
```

---

# 5. Push the Image to Amazon ECR

Students must:

1. Create an **ECR repository**
2. Authenticate Docker to AWS
3. Tag the Docker image
4. Push the image to **Amazon ECR**

---

# 6. Deploy the Application on ECS

Students must deploy the container using **Amazon ECS**.

Required steps:

* Create an **ECS Cluster**
* Create a **Task Definition**
* Configure container image from **ECR**
* Set container port to **5000**
* Run the task using **Fargate** or **EC2 Launch Type**

---

# 7. Verify Deployment

Students must confirm the application is running by accessing it via:

* Public IP, or
* Load balancer DNS

The browser should display:

```
Hello from ECS Deployment!
My Name is YOUR NAME
```

---

# Submission Requirements

Students must submit:

### 1. GitHub Repository

Repository must contain:

* Flask application
* Dockerfile
* requirements.txt
* README with deployment steps

---

### 2. Screenshots

Provide screenshots of:

* Successful Docker image build
* Running container (`docker ps`)
* Image pushed to ECR
* ECS task running
* Browser showing deployed application

---

### 3. Links

Submit:

* GitHub repository link
* ECR repository screenshot
* ECS deployment screenshot


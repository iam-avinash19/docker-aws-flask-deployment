# docker-aws-flask-deployment
# 🚀 Dockerized Flask App on AWS EC2

## 📌 Project Overview

This project demonstrates how to containerize a simple Python Flask application using Docker and deploy it on an AWS EC2 instance.

---

## 🧠 Architecture

Local Machine → Docker → AWS EC2 → Web Access

---

## ⚙️ Tech Stack

* Python (Flask)
* Docker
* AWS EC2

---

## 📂 Project Structure

```
.
├── app.py
├── requirements.txt
├── Dockerfile
```

---

## 🐳 Docker Setup

### Build Image

```
docker build -t myapp .
```

### Run Container

```
docker run -d -p 5000:5000 myapp
```

---

## ☁️ AWS Deployment Steps

1. Launch EC2 instance (Ubuntu)
2. Open ports 22 and 5000
3. Install Docker
4. Clone repository
5. Build & run container

---

## 🌐 Access Application

```
http://<EC2-PUBLIC-IP>:5000
```

---

## 🎯 Key Features

* Containerized Python app
* Cloud deployment on AWS
* Simple and scalable setup

---

## 🧠 Learnings

* Docker basics
* EC2 deployment
* Container networking

---

## 💼 Author

Avinash Bagul


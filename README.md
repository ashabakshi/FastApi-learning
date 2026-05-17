# What is FastAPI? 🚀

FastAPI is a modern and high-performance Python web framework used to build APIs quickly and easily.

It is mainly used for:

* REST APIs
* Backend development
* AI/ML model deployment
* Authentication systems
* Real-time applications

FastAPI is built on:

* Starlette → for web handling
* Pydantic → for data validation

---

# Why FastAPI is Popular?

* Very fast performance
* Easy syntax
* Automatic API documentation
* Async support
* Built-in data validation
* Beginner friendly
* Less code compared to Django

---

# FastAPI vs Flask vs Django vs Flutter

| Feature             | FastAPI           | Flask             | Django               | Flutter      |
| ------------------- | ----------------- | ----------------- | -------------------- | ------------ |
| Type                | Backend Framework | Backend Framework | Full Stack Framework | Frontend SDK |
| Language            | Python            | Python            | Python               | Dart         |
| Speed               | Very Fast         | Medium            | Medium               | Fast UI      |
| API Support         | Excellent         | Good              | Good                 | Not for APIs |
| Built-in Validation | Yes               | No                | Limited              | No           |
| Async Support       | Yes               | Limited           | Partial              | No           |
| Auto Docs           | Yes               | No                | No                   | No           |
| Best For            | APIs & AI Backend | Small Projects    | Large Web Apps       | Mobile Apps  |

---

# Difference Between FastAPI and Flask

## Flask

* Lightweight framework
* More manual coding
* No automatic validation
* No automatic documentation

## FastAPI

* Modern framework
* Faster development
* Automatic validation
* Automatic Swagger docs
* Better performance

FastAPI is usually preferred for APIs and AI projects.

---

# Difference Between FastAPI and Django

## Django

* Full-stack framework
* Includes authentication, admin panel, ORM, templates
* Better for complete websites

## FastAPI

* Mainly for APIs
* Lightweight and faster
* Better for microservices and AI backends

Use Django when building:

* Large websites
* Admin dashboards
* E-commerce systems

Use FastAPI when building:

* APIs
* AI/ML backends
* Real-time systems
* Microservices

---

# Difference Between FastAPI and Flutter

FastAPI and Flutter are completely different technologies.

## FastAPI

* Backend framework
* Handles server, database, APIs

## Flutter

* Frontend SDK
* Used to create mobile apps and UI

Usually:

* Flutter = Frontend
* FastAPI = Backend

They are often used together.

---

# Which One is Best?

There is no single “best” framework.

| Use Case             | Best Choice |
| -------------------- | ----------- |
| AI/ML APIs           | FastAPI     |
| Small Python Web App | Flask       |
| Large Full Website   | Django      |
| Mobile App UI        | Flutter     |

---

# Where FastAPI is Used?

FastAPI is used in:

* AI applications
* Chatbots
* Machine learning deployment
* REST APIs
* Authentication systems
* Real-time chat apps
* Data science projects
* Automation tools

Companies use FastAPI because it is fast and scalable.

---

# When Should We Use FastAPI?

Use FastAPI when:

* Building APIs
* Need high speed
* Working with AI/ML
* Need async programming
* Want automatic documentation
* Need less code with better performance

---

# How FastAPI Works?

1. Client sends request
2. FastAPI receives request
3. Route handles request
4. Data validation happens
5. Response is returned in JSON format

---

# Basic FastAPI Example

```python
from fastapi import FastAPI

app = FastAPI()

@app.get("/")
def home():
    return {"message": "Hello FastAPI"}
```

---

# Running FastAPI Server

```bash
uvicorn main:app --reload
```

* `main` → filename
* `app` → FastAPI object
* `--reload` → auto restart server

---

# Automatic Documentation

FastAPI automatically creates API docs.

Swagger UI:

```bash
http://127.0.0.1:8000/docs
```

Redoc:

```bash
http://127.0.0.1:8000/redoc
```

---

# Advantages of FastAPI

* Fast performance
* Automatic docs
* Type validation
* Async support
* Easy learning curve
* Modern Python features
* Clean code structure

---

# Limitations of FastAPI

* Smaller community than Django
* Less built-in tools
* Mostly API-focused
* Not ideal for full frontend websites

---

# Conclusion

FastAPI is a modern Python framework mainly used for building fast and scalable APIs.

It is especially useful in:

* AI/ML projects
* Backend systems
* Microservices
* Real-time applications

FastAPI is faster and more modern than Flask for APIs, while Django is better for complete full-stack web applications. Flutter is completely different because it is used for frontend mobile app development.

# What is HTTP? 🌐

HTTP stands for:

# HyperText Transfer Protocol

It is a communication protocol used between:

* Client 🧑‍💻
* Server 🖥️

HTTP helps them send and receive data through the internet.

---

# Simple Understanding 🧠

When you open a website or use an API:

1. Client sends request 📤
2. Server processes request ⚙️
3. Server sends response 📥

This whole communication happens using HTTP.

---

# In AI/ML/DL Context 🤖

In AI applications:

* Frontend sends data using HTTP
* FastAPI receives request
* ML model predicts result
* Server returns prediction

---

# Real AI Example 🚀

Suppose you made:

* Image classifier
* Chatbot
* Spam detector
* Disease prediction model

User sends input through HTTP request.

Example:

```json id="b9wjjx"
{
  "text": "This movie is amazing"
}
```

Server returns response:

```json id="h18hwm"
{
  "prediction": "Positive"
}
```

---

# HTTP Request Methods 🔥

| Method | Work        |
| ------ | ----------- |
| GET    | Get data    |
| POST   | Send data   |
| PUT    | Update data |
| DELETE | Delete data |

---

# Mostly Used in FastAPI ⚡

## GET Request

Used to fetch data.

```python id="zd5tt9"
@app.get("/")
def home():
    return {"message": "Hello"}
```

---

## POST Request

Used to send data to ML model.

```python id="nn75u4"
@app.post("/predict")
def predict(data: dict):
    return {"prediction": "Positive"}
```

---

# HTTP Status Codes 📡

| Code | Meaning         |
| ---- | --------------- |
| 200  | Success ✅       |
| 404  | Not Found ❌     |
| 500  | Server Error ⚠️ |

---

# HTTP Flow in FastAPI 🚀

```text
User → HTTP Request → FastAPI Server → ML Model → Response
```

---

# Why HTTP is Important in AI/ML? 🤖

HTTP helps to:

* Connect frontend with backend
* Deploy ML models
* Create APIs
* Send predictions online
* Build chatbots and AI apps

Without HTTP, frontend and backend cannot communicate properly.

---

# Example of Real Workflow 🌍

```text
Mobile App 📱
      ↓
HTTP Request 🌐
      ↓
FastAPI Backend ⚡
      ↓
Machine Learning Model 🤖
      ↓
Prediction Returned 📤
```

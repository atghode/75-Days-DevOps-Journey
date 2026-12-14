# Day 26 - YAML, JSON and REST APIs

## Overview

Day 26 focuses on three important technologies used in modern DevOps environments: YAML, JSON and REST APIs.

YAML and JSON are data serialization formats used to store and exchange structured information. REST APIs allow different applications and services to communicate over HTTP.

These concepts are widely used in Kubernetes, Ansible, Docker Compose, AWS, Python automation, GitHub integrations and cloud infrastructure management.

## Learning Objectives

- Understand YAML syntax, structure and indentation.
- Work with YAML data types, lists and nested dictionaries.
- Understand JSON objects, arrays and data types.
- Compare YAML and JSON.
- Convert YAML to JSON and JSON to YAML using Python.
- Understand APIs and REST architecture.
- Learn HTTP methods and status codes.
- Test REST APIs using cURL and Postman.
- Automate API requests using Python Requests.
- Understand practical DevOps use cases.

---

## 1. YAML Fundamentals

YAML stands for YAML Ain't Markup Language.

It is a human-readable data serialization format commonly used for configuration management and automation.

### Common YAML use cases

- Ansible Playbooks
- Kubernetes Manifests
- Docker Compose
- CI/CD Pipelines
- Application Configuration

### YAML file extensions

```text
.yaml
.yml
```

### Basic YAML Example

```yaml
application:
  name: myapp
  version: "1.0"
  port: 8080
  environment: production
```

### YAML Syntax Rules

1. Use spaces for indentation, not tabs.
2. Indentation defines the structure.
3. Key-value pairs use a colon.
4. Lists use a hyphen.
5. Comments begin with `#`.
6. Maintain consistent indentation.

### YAML Data Types

**String**

```yaml
name: Amit
role: DevOps Engineer
```

**Integer**

```yaml
port: 8080
replicas: 3
```

**Float**

```yaml
cpu: 2.5
```

**Boolean**

```yaml
monitoring: true
debug: false
```

**Null**

```yaml
password: null
```

**List**

```yaml
tools:
  - Linux
  - Docker
  - Kubernetes
  - Ansible
```

**Nested Dictionary**

```yaml
server:
  hostname: web01
  ip: 192.168.1.10
  resources:
    cpu: 4
    memory: 8
```

### Practical YAML Configuration

File: `server-config.yaml`

```yaml
server:
  hostname: webserver01
  operating_system: RHEL 9
  ip_address: 192.168.1.100

  resources:
    cpu: 2
    memory: 4GB
    storage: 50GB

  services:
    - ssh
    - httpd
    - firewalld

  monitoring:
    enabled: true
    interval: 30
```

---

## 2. YAML in Ansible

Ansible uses YAML to define automation instructions in playbooks.

Example: `install-nginx.yaml`

```yaml
---
- name: Install and start Nginx
  hosts: webservers
  become: true

  tasks:
    - name: Install Nginx
      ansible.builtin.package:
        name: nginx
        state: present

    - name: Start and enable Nginx
      ansible.builtin.service:
        name: nginx
        state: started
        enabled: true
```

Important keywords:

| Keyword | Description |
|---|---|
| hosts | Target machines |
| become | Privilege escalation |
| tasks | List of automation tasks |
| package | Package management module |
| service | Service management module |
| present | Ensure package is installed |
| started | Ensure service is running |

---

## 3. YAML in Kubernetes

Kubernetes uses YAML manifests to describe resources.

Example: `nginx-deployment.yaml`

```yaml
apiVersion: apps/v1
kind: Deployment

metadata:
  name: nginx-deployment

spec:
  replicas: 2

  selector:
    matchLabels:
      app: nginx

  template:
    metadata:
      labels:
        app: nginx

    spec:
      containers:
        - name: nginx
          image: nginx:latest
          ports:
            - containerPort: 80
```

Important Kubernetes fields:

| Field | Description |
|---|---|
| apiVersion | Kubernetes API version |
| kind | Resource type |
| metadata | Resource information |
| name | Resource name |
| replicas | Desired Pod count |
| selector | Selects managed Pods |
| template | Pod definition |
| containers | Container configuration |
| image | Container image |
| containerPort | Container port |

Apply the manifest to a configured Kubernetes cluster:

```bash
kubectl apply -f nginx-deployment.yaml
```

Check deployment:

```bash
kubectl get deployments
```

Check Pods:

```bash
kubectl get pods
```

Note: These commands require access to a Kubernetes cluster.

---

## 4. JSON Fundamentals

JSON stands for JavaScript Object Notation.

It is a lightweight data-interchange format used to exchange structured data between applications.

### Common JSON use cases

- REST APIs
- Cloud services
- Python applications
- Application integrations
- Configuration files
- Automation tools

### JSON Example

```json
{
  "name": "Amit",
  "role": "DevOps Engineer",
  "experience": 9,
  "location": "India"
}
```

### JSON Data Types

**String**

```json
{
  "name": "Amit"
}
```

**Number**

```json
{
  "port": 8080,
  "cpu": 2.5
}
```

**Boolean**

```json
{
  "enabled": true,
  "debug": false
}
```

**Null**

```json
{
  "password": null
}
```

**Array**

```json
{
  "tools": [
    "Linux",
    "Docker",
    "Kubernetes",
    "Ansible"
  ]
}
```

**Object**

```json
{
  "server": {
    "hostname": "web01",
    "ip": "192.168.1.10",
    "port": 8080
  }
}
```

---

## 5. YAML vs JSON

| Feature | YAML | JSON |
|---|---|---|
| Readability | Human-friendly | Structured and readable |
| Syntax | Indentation-based | Braces and brackets |
| Comments | Supported | Not supported |
| Strings | Quotes often optional | Double quotes required |
| Lists | Hyphen | Square brackets |
| Objects | Indentation | Curly braces |
| Common use | DevOps configuration | API data exchange |

### Same Configuration in YAML

```yaml
server:
  name: web01
  port: 8080
  enabled: true
  tools:
    - Linux
    - Docker
    - Kubernetes
```

### Same Configuration in JSON

```json
{
  "server": {
    "name": "web01",
    "port": 8080,
    "enabled": true,
    "tools": [
      "Linux",
      "Docker",
      "Kubernetes"
    ]
  }
}
```

---

## 6. Convert YAML to JSON Using Python

Install PyYAML:

```bash
python -m pip install PyYAML
```

Create `convert_yaml_json.py`:

```python
import json
import yaml

# Read YAML file
with open("server-config.yaml", "r") as file:
    data = yaml.safe_load(file)

# Convert YAML data into JSON
json_data = json.dumps(data, indent=4)

print(json_data)

# Save JSON output
with open("server-config.json", "w") as file:
    file.write(json_data)

print("YAML converted to JSON successfully")
```

Execute:

```bash
python convert_yaml_json.py
```

### Convert JSON to YAML

```python
import json
import yaml

with open("server-config.json", "r") as file:
    data = json.load(file)

yaml_data = yaml.safe_dump(data, sort_keys=False)

with open("server-config.yaml", "w") as file:
    file.write(yaml_data)

print("JSON converted to YAML successfully")
```

Important Python functions:

| Function | Purpose |
|---|---|
| `yaml.safe_load()` | Read YAML safely |
| `yaml.safe_dump()` | Write YAML |
| `json.load()` | Read JSON file |
| `json.dump()` | Write JSON file |
| `json.dumps()` | Convert Python data to JSON string |
| `json.loads()` | Convert JSON string to Python data |

---

## 7. API Fundamentals

API stands for Application Programming Interface.

An API allows different software applications to communicate with each other using a defined interface.

Examples:

- Python communicating with AWS.
- Jenkins communicating with GitHub.
- Applications retrieving database information.
- Monitoring tools collecting infrastructure information.

### Basic API Communication

1. Client sends a request.
2. API receives the request.
3. Server processes the request.
4. Server returns a response.
5. Client processes the response.

---

## 8. REST API Fundamentals

REST stands for Representational State Transfer.

REST is an architectural style for designing network-based APIs.

REST APIs commonly use HTTP methods to perform operations on resources.

Example endpoint:

```text
https://api.example.com/servers
```

Other examples:

```text
GET    /servers
GET    /servers/101
POST   /servers
PUT    /servers/101
PATCH  /servers/101
DELETE /servers/101
```

### Important REST API Components

- Client
- Server
- Endpoint
- HTTP Method
- Request Headers
- Request Body
- Response Body
- HTTP Status Code

---

## 9. HTTP Methods

| Method | Purpose |
|---|---|
| GET | Retrieve information |
| POST | Create a resource |
| PUT | Replace a resource representation |
| PATCH | Partially update a resource |
| DELETE | Delete a resource |

### GET Example

```http
GET /servers
```

Retrieves server information.

### POST Example

```http
POST /servers
```

Creates a new server resource.

### PUT Example

```http
PUT /servers/101
```

Replaces the resource representation.

### PATCH Example

```http
PATCH /servers/101
```

Updates selected fields.

### DELETE Example

```http
DELETE /servers/101
```

Deletes the resource.

---

## 10. HTTP Status Codes

| Code | Meaning |
|---|---|
| 200 | OK |
| 201 | Created |
| 202 | Accepted |
| 204 | No Content |
| 301 | Moved Permanently |
| 400 | Bad Request |
| 401 | Unauthorized |
| 403 | Forbidden |
| 404 | Not Found |
| 405 | Method Not Allowed |
| 409 | Conflict |
| 429 | Too Many Requests |
| 500 | Internal Server Error |
| 502 | Bad Gateway |
| 503 | Service Unavailable |
| 504 | Gateway Timeout |

Important distinction:

- 401 means valid authentication credentials have not been provided.
- 403 means the server refuses access to the requested resource.

---

## 11. API Request Structure

Example HTTP request:

```http
POST /servers HTTP/1.1
Host: api.example.com
Content-Type: application/json
Authorization: Bearer YOUR_ACCESS_TOKEN

{
  "name": "webserver01",
  "ip": "192.168.1.100"
}
```

Explanation:

| Component | Purpose |
|---|---|
| POST | HTTP method |
| Host | API server |
| Content-Type | Request data format |
| Authorization | Authentication information |
| JSON body | Submitted data |

Never commit actual passwords, API keys or access tokens to a public GitHub repository.

---

## 12. REST API Testing Using cURL

cURL is a command-line utility used to transfer data over network protocols.

Check cURL:

```bash
curl --version
```

Install on RHEL if required:

```bash
sudo dnf install curl -y
```

### Public Testing API

JSONPlaceholder:

https://jsonplaceholder.typicode.com/

It provides sample endpoints for learning API operations.

### GET Request

```bash
curl https://jsonplaceholder.typicode.com/posts/1
```

### GET with Response Headers

```bash
curl -i https://jsonplaceholder.typicode.com/posts/1
```

### Headers Only

```bash
curl -I https://jsonplaceholder.typicode.com/posts/1
```

### POST Request

```bash
curl -X POST https://jsonplaceholder.typicode.com/posts \
-H "Content-Type: application/json" \
-d '{"title":"DevOps Learning","body":"Learning REST APIs","userId":1}'
```

### PUT Request

```bash
curl -X PUT https://jsonplaceholder.typicode.com/posts/1 \
-H "Content-Type: application/json" \
-d '{"id":1,"title":"Updated DevOps","body":"Updated content","userId":1}'
```

### PATCH Request

```bash
curl -X PATCH https://jsonplaceholder.typicode.com/posts/1 \
-H "Content-Type: application/json" \
-d '{"title":"Updated Title Only"}'
```

### DELETE Request

```bash
curl -X DELETE https://jsonplaceholder.typicode.com/posts/1
```

Note: JSONPlaceholder simulates create, update and delete operations. It does not permanently save these changes.

---

## 13. API Testing Using Postman

Postman is a graphical API testing tool.

It allows users to create and test HTTP requests.

### GET Testing Steps

1. Open Postman.
2. Create a new HTTP request.
3. Select GET.
4. Enter:

```text
https://jsonplaceholder.typicode.com/posts/1
```

5. Click Send.
6. Review the response body.
7. Check the HTTP status code.

### POST Testing Steps

1. Select POST.
2. Enter:

```text
https://jsonplaceholder.typicode.com/posts
```

3. Open Body.
4. Select raw.
5. Select JSON.
6. Enter:

```json
{
  "title": "DevOps Practice",
  "body": "Testing REST API using Postman",
  "userId": 1
}
```

7. Click Send.
8. Review the response.

---

## 14. REST API Automation Using Python

Install Requests:

```bash
python -m pip install requests
```

### GET API Request

Create `api_get.py`:

```python
import requests

url = "https://jsonplaceholder.typicode.com/posts/1"

response = requests.get(url, timeout=10)

print("Status Code:", response.status_code)

if response.status_code == 200:
    data = response.json()

    print("Post ID:", data["id"])
    print("Title:", data["title"])
    print("Body:", data["body"])
else:
    print("API request failed")
```

Run:

```bash
python api_get.py
```

### POST API Request

Create `api_post.py`:

```python
import requests

url = "https://jsonplaceholder.typicode.com/posts"

payload = {
    "title": "Python DevOps",
    "body": "Learning API automation",
    "userId": 1
}

response = requests.post(
    url,
    json=payload,
    timeout=10
)

print("Status Code:", response.status_code)
print("Response:", response.json())
```

Run:

```bash
python api_post.py
```

### Python API Error Handling

```python
import requests

url = "https://jsonplaceholder.typicode.com/posts/1"

try:
    response = requests.get(url, timeout=10)
    response.raise_for_status()

    data = response.json()

    print("API request successful")
    print("Title:", data["title"])

except requests.exceptions.Timeout:
    print("API request timed out")

except requests.exceptions.HTTPError as error:
    print("HTTP error:", error)

except requests.exceptions.RequestException as error:
    print("API connection error:", error)
```

---

## 15. DevOps Applications

| Technology | YAML, JSON or API usage |
|---|---|
| Ansible | YAML Playbooks |
| Kubernetes | YAML Manifests and API Server |
| Docker Compose | YAML Configuration |
| Jenkins | API integrations and JSON |
| GitHub | REST APIs and JSON responses |
| AWS | JSON Policies, CLI output and service APIs |
| Terraform | HCL Configuration, JSON output and provider APIs |
| Python | YAML/JSON processing and API automation |
| Prometheus | HTTP endpoints and API queries |

Important:

- Terraform primarily uses HCL for its normal configuration.
- Jenkins Pipeline commonly uses a Jenkinsfile written in Groovy.
- Kubernetes supports YAML and JSON manifests.

---

## 16. Practical Lab Checklist

- [ ] Create Day26 working directory.
- [ ] Open directory in VS Code.
- [ ] Create server-config.yaml.
- [ ] Practise YAML key-value pairs.
- [ ] Practise YAML indentation.
- [ ] Create YAML lists.
- [ ] Create nested YAML configuration.
- [ ] Add YAML comments.
- [ ] Create nginx-deployment.yaml.
- [ ] Understand Kubernetes YAML fields.
- [ ] Create server-config.json.
- [ ] Practise JSON objects and arrays.
- [ ] Identify JSON data types.
- [ ] Compare YAML and JSON.
- [ ] Install Python PyYAML.
- [ ] Convert YAML to JSON using Python.
- [ ] Convert JSON to YAML using Python.
- [ ] Check cURL installation.
- [ ] Perform GET using cURL.
- [ ] Perform POST using cURL.
- [ ] Perform PUT using cURL.
- [ ] Perform PATCH using cURL.
- [ ] Perform DELETE using cURL.
- [ ] Test GET using Postman.
- [ ] Test POST using Postman.
- [ ] Install Python Requests library.
- [ ] Create and execute api_get.py.
- [ ] Create and execute api_post.py.
- [ ] Practise Python API error handling.
- [ ] Understand HTTP methods and status codes.
- [ ] Document Day 26 learning in README.md.

---

## 17. Interview Preparation Questions

1. What is YAML?
2. What is JSON?
3. What is the difference between YAML and JSON?
4. Why is indentation important in YAML?
5. What is an API?
6. What is REST?
7. What is the difference between REST and an API?
8. What is the difference between GET and POST?
9. What is the difference between PUT and PATCH?
10. What is HTTP status code 200?
11. What is the difference between 401 and 403?
12. What is HTTP status code 500?
13. What is cURL?
14. What is Postman?
15. How can Python communicate with a REST API?
16. What is the purpose of the Content-Type header?
17. What is a JSON response?
18. How are YAML files used in Kubernetes?
19. Why do DevOps engineers use REST APIs?
20. What is API authentication?

---

## 18. Key Takeaways

- YAML is widely used for human-readable DevOps configuration.
- JSON is widely used for structured data exchange.
- REST APIs enable communication between applications and services.
- HTTP methods define operations on resources.
- HTTP status codes describe request results.
- cURL and Postman help test APIs.
- Python Requests enables API automation.
- YAML, JSON and APIs are important for cloud and DevOps engineering.

## Conclusion

Day 26 strengthened my understanding of YAML, JSON and REST APIs through theoretical learning and hands-on practice.

These fundamentals will help me work with automation, cloud integrations, Kubernetes, Ansible and modern DevOps pipelines.

**Learning by doing – one day at a time!**

#77DaysOfDevOps #Day26 #DevOps #YAML #JSON #RESTAPI #Python #Automation #Kubernetes #Ansible #Docker #AWS #ContinuousLearning

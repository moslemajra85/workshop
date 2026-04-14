# Microservices in JavaScript — Complete Beginner's Course

> **A practical, runnable introduction to microservices for master's degree students**

---

## 📚 Course Overview

This course teaches microservices architecture through a complete, runnable example. You will learn not just the theory, but how to build, run, test, and understand a real distributed system.

**What you'll learn:**
- What microservices are and why they exist
- How microservices differ from monolithic architecture
- How to build a multi-service system in JavaScript
- How services communicate over HTTP
- How to handle distributed system failures
- Why Docker is essential for microservices
- How to containerize and orchestrate multiple services

**Prerequisites:**
- Basic JavaScript knowledge
- Understanding of Node.js and npm
- Familiarity with REST APIs
- Terminal/command line basics

**Time required:** 4-6 hours

---

## 📖 Table of Contents

1. [Understanding Microservices](#1-understanding-microservices)
2. [Monolith vs Microservices](#2-monolith-vs-microservices)
3. [Our Teaching Example](#3-our-teaching-example)
4. [Project Setup](#4-project-setup)
5. [Building the Services](#5-building-the-services)
6. [Running Without Docker](#6-running-without-docker)
7. [Understanding Docker](#7-understanding-docker)
8. [Containerizing Services](#8-containerizing-services)
9. [Docker Compose](#9-docker-compose)
10. [Testing the System](#10-testing-the-system)
11. [Understanding Distributed Systems](#11-understanding-distributed-systems)
12. [Best Practices & Next Steps](#12-best-practices--next-steps)

---

## 1. Understanding Microservices

### What is a Microservice?

A **microservice** is a small, independent application responsible for **one specific business capability**.

Instead of building one large application that does everything, we split the system into smaller services, where each service:
- Has its own codebase
- Runs as its own process
- Exposes its own API
- Focuses on one clear responsibility
- Can be deployed independently

### Real-World Analogy

Think of a company with different departments:

```
Company (Traditional Monolith)
└── One giant office where everyone does everything

Company (Microservices)
├── Product Department (manages inventory)
├── Payment Department (handles transactions)
├── Notification Department (sends emails/SMS)
└── Order Department (coordinates customer orders)
```

Each department:
- Has specialized expertise
- Works independently
- Collaborates when needed
- Can scale its team separately

This is exactly how microservices work.

---

## 2. Monolith vs Microservices

### The Monolithic Approach

A **monolith** is one large application containing all features:

```
┌─────────────────────────────┐
│     One Big Application     │
│                             │
│  ┌─────────────────────┐   │
│  │  Product Logic      │   │
│  ├─────────────────────┤   │
│  │  Order Logic        │   │
│  ├─────────────────────┤   │
│  │  Payment Logic      │   │
│  ├─────────────────────┤   │
│  │  Notification Logic │   │
│  └─────────────────────┘   │
│                             │
│  One Database, One Deploy  │
└─────────────────────────────┘
```

**Advantages:**
- ✅ Simple to develop initially
- ✅ Easy local setup
- ✅ Straightforward debugging
- ✅ Single deployment

**Disadvantages:**
- ❌ Becomes large and hard to maintain
- ❌ Teams conflict over shared code
- ❌ One bug can crash everything
- ❌ Must deploy entire app for small changes
- ❌ Difficult to scale specific features

### The Microservices Approach

**Microservices** split the system by business capability:

```
┌──────────────┐   ┌──────────────┐   ┌──────────────┐   ┌──────────────┐
│   Product    │   │    Order     │   │   Payment    │   │ Notification │
│   Service    │   │   Service    │   │   Service    │   │   Service    │
│              │   │              │   │              │   │              │
│  Port 3001   │   │  Port 3004   │   │  Port 3002   │   │  Port 3003   │
│              │   │              │   │              │   │              │
│  Own DB      │   │  Own DB      │   │  Own DB      │   │  Own DB      │
└──────────────┘   └──────────────┘   └──────────────┘   └──────────────┘
```

**Advantages:**
- ✅ Clear separation of concerns
- ✅ Teams work independently
- ✅ Independent scaling
- ✅ Independent deployment
- ✅ Technology flexibility per service

**Disadvantages:**
- ❌ More operational complexity
- ❌ Network failures become real issues
- ❌ Harder debugging across services
- ❌ Data consistency challenges
- ❌ Requires mature DevOps practices

### ⚠️ Important Lesson

**Microservices are not automatically better.** They are a **trade-off**.

Use microservices when:
- ✅ System is large and complex
- ✅ Clear business boundaries exist
- ✅ Teams need independence
- ✅ Different scaling needs per feature
- ✅ Organization has operational maturity

Start with a monolith when:
- ✅ Building a new product
- ✅ Team is small
- ✅ Requirements are unclear
- ✅ Speed to market matters most

---

## 3. Our Teaching Example

We'll build a **simple online ordering system** with four microservices:

### System Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                         Client                               │
└────────────────────────┬────────────────────────────────────┘
                         │
                         │ POST /orders
                         ▼
              ┌──────────────────────┐
              │   Order Service      │
              │   (Orchestrator)     │
              │   Port: 3004         │
              └──────────┬───────────┘
                         │
        ┌────────────────┼────────────────┐
        │                │                │
        ▼                ▼                ▼
┌──────────────┐  ┌──────────────┐  ┌──────────────┐
│   Product    │  │   Payment    │  │ Notification │
│   Service    │  │   Service    │  │   Service    │
│  Port: 3001  │  │  Port: 3002  │  │  Port: 3003  │
└──────────────┘  └──────────────┘  └──────────────┘
```

### Service Responsibilities

| Service | Responsibility | Port |
|---------|---------------|------|
| **Product Service** | Manages product catalog | 3001 |
| **Order Service** | Creates orders, orchestrates workflow | 3004 |
| **Payment Service** | Processes payments | 3002 |
| **Notification Service** | Sends confirmations | 3003 |

### Request Flow

When a customer places an order:

1. **Client** → sends order request to **Order Service**
2. **Order Service** → asks **Product Service** for product details
3. **Order Service** → asks **Payment Service** to process payment
4. **Order Service** → saves the order
5. **Order Service** → asks **Notification Service** to send confirmation
6. **Order Service** → returns success to client

This demonstrates real **service orchestration** and **distributed communication**.

---

## 4. Project Setup

### Step 1: Create Project Structure

```bash
mkdir microservices-demo
cd microservices-demo

mkdir product-service
mkdir payment-service
mkdir notification-service
mkdir order-service
```

### Step 2: Root Configuration

Create `package.json` in the root:

```json
{
  "name": "microservices-demo",
  "version": "1.0.0",
  "private": true,
  "scripts": {
    "start:product": "npm start --prefix product-service",
    "start:payment": "npm start --prefix payment-service",
    "start:notification": "npm start --prefix notification-service",
    "start:order": "npm start --prefix order-service"
  }
}
```

**Final structure:**
```
microservices-demo/
├── package.json
├── product-service/
├── payment-service/
├── notification-service/
└── order-service/
```

---

## 5. Building the Services

### 5.1 Product Service

**Responsibility:** Manages product catalog

#### `product-service/package.json`

```json
{
  "name": "product-service",
  "version": "1.0.0",
  "main": "index.js",
  "scripts": {
    "start": "node index.js"
  },
  "dependencies": {
    "express": "^4.19.2"
  }
}
```

#### `product-service/index.js`

```javascript
const express = require("express");

const app = express();
const PORT = 3001;

// In-memory product catalog
const products = [
  { id: 1, name: "Laptop", price: 2500, stock: 5 },
  { id: 2, name: "Mouse", price: 80, stock: 20 },
  { id: 3, name: "Keyboard", price: 150, stock: 10 }
];

// Get all products
app.get("/products", (req, res) => {
  res.json(products);
});

// Get product by ID
app.get("/products/:id", (req, res) => {
  const productId = Number(req.params.id);
  const product = products.find((p) => p.id === productId);

  if (!product) {
    return res.status(404).json({ message: "Product not found" });
  }

  res.json(product);
});

app.listen(PORT, () => {
  console.log(`✅ Product Service running on http://localhost:${PORT}`);
});
```

**Key Concepts:**
- ✅ Service owns product data
- ✅ Exposes simple REST API
- ✅ No knowledge of orders/payments
- ✅ Clear boundary of responsibility

---

### 5.2 Payment Service

**Responsibility:** Processes payment transactions

#### `payment-service/package.json`

```json
{
  "name": "payment-service",
  "version": "1.0.0",
  "main": "index.js",
  "scripts": {
    "start": "node index.js"
  },
  "dependencies": {
    "express": "^4.19.2"
  }
}
```

#### `payment-service/index.js`

```javascript
const express = require("express");

const app = express();
const PORT = 3002;

app.use(express.json());

// Process payment
app.post("/payments", (req, res) => {
  const { orderId, amount } = req.body;

  // Validation
  if (typeof orderId !== "number" || typeof amount !== "number") {
    return res.status(400).json({ 
      message: "orderId and amount are required" 
    });
  }

  // Business rule: payments above 2000 fail (for demo)
  if (amount > 2000) {
    return res.status(400).json({
      status: "FAILED",
      message: "Payment rejected: amount exceeds allowed demo limit"
    });
  }

  // Success case
  res.json({
    status: "PAID",
    transactionId: `TX-${Date.now()}`,
    orderId,
    amount
  });
});

app.listen(PORT, () => {
  console.log(`✅ Payment Service running on http://localhost:${PORT}`);
});
```

**Key Concepts:**
- ✅ Payment logic is isolated
- ✅ Business rules enforced here
- ✅ Returns transaction ID on success
- ✅ Can be replaced with real gateway later

---

### 5.3 Notification Service

**Responsibility:** Sends customer notifications

#### `notification-service/package.json`

```json
{
  "name": "notification-service",
  "version": "1.0.0",
  "main": "index.js",
  "scripts": {
    "start": "node index.js"
  },
  "dependencies": {
    "express": "^4.19.2"
  }
}
```

#### `notification-service/index.js`

```javascript
const express = require("express");

const app = express();
const PORT = 3003;

app.use(express.json());

// Send notification
app.post("/notifications", (req, res) => {
  const { orderId, message } = req.body;

  // Validation
  if (typeof orderId !== "number" || typeof message !== "string") {
    return res.status(400).json({ 
      message: "orderId and message are required" 
    });
  }

  // Simulate sending notification (log for demo)
  console.log("📧 Notification sent:", { orderId, message });

  res.json({
    status: "SENT",
    orderId,
    message
  });
});

app.listen(PORT, () => {
  console.log(`✅ Notification Service running on http://localhost:${PORT}`);
});
```

**Key Concepts:**
- ✅ Simple, focused service
- ✅ Can be extended to email/SMS later
- ✅ Demonstrates single responsibility
- ✅ Independent of order logic

---

### 5.4 Order Service (The Orchestrator)

**Responsibility:** Creates orders and coordinates other services

#### `order-service/package.json`

```json
{
  "name": "order-service",
  "version": "1.0.0",
  "main": "index.js",
  "scripts": {
    "start": "node index.js"
  },
  "dependencies": {
    "express": "^4.19.2"
  }
}
```

#### `order-service/index.js`

```javascript
const express = require("express");

const app = express();
const PORT = 3004;

// Service URLs (will use env vars for Docker later)
const PRODUCT_SERVICE_URL = process.env.PRODUCT_SERVICE_URL || "http://localhost:3001";
const PAYMENT_SERVICE_URL = process.env.PAYMENT_SERVICE_URL || "http://localhost:3002";
const NOTIFICATION_SERVICE_URL = process.env.NOTIFICATION_SERVICE_URL || "http://localhost:3003";

app.use(express.json());

let nextOrderId = 1;
const orders = [];

// Helper: Get product from Product Service
async function getProductById(productId) {
  const response = await fetch(`${PRODUCT_SERVICE_URL}/products/${productId}`);
  
  if (!response.ok) {
    return null;
  }
  
  return response.json();
}

// Helper: Process payment via Payment Service
async function processPayment(orderId, amount) {
  const response = await fetch(`${PAYMENT_SERVICE_URL}/payments`, {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({ orderId, amount })
  });

  const data = await response.json();

  if (!response.ok) {
    throw new Error(data.message || "Payment failed");
  }

  return data;
}

// Helper: Send notification via Notification Service
async function sendNotification(orderId, message) {
  const response = await fetch(`${NOTIFICATION_SERVICE_URL}/notifications`, {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({ orderId, message })
  });

  const data = await response.json();

  if (!response.ok) {
    throw new Error(data.message || "Notification failed");
  }

  return data;
}

// Get all orders
app.get("/orders", (req, res) => {
  res.json(orders);
});

// Create new order (orchestrates the entire workflow)
app.post("/orders", async (req, res) => {
  try {
    const { productId, quantity } = req.body;

    // Validation
    if (typeof productId !== "number" || typeof quantity !== "number") {
      return res.status(400).json({ 
        message: "productId and quantity are required" 
      });
    }

    if (quantity <= 0) {
      return res.status(400).json({ 
        message: "quantity must be greater than 0" 
      });
    }

    // Step 1: Get product details from Product Service
    const product = await getProductById(productId);

    if (!product) {
      return res.status(404).json({ message: "Product not found" });
    }

    // Step 2: Calculate total amount
    const totalAmount = product.price * quantity;
    const orderId = nextOrderId++;

    // Step 3: Process payment via Payment Service
    const payment = await processPayment(orderId, totalAmount);

    // Step 4: Create order record
    const order = {
      id: orderId,
      productId: product.id,
      productName: product.name,
      quantity,
      totalAmount,
      paymentStatus: payment.status,
      transactionId: payment.transactionId,
      status: "CONFIRMED"
    };

    orders.push(order);

    // Step 5: Send notification via Notification Service
    await sendNotification(
      orderId,
      `Your order #${orderId} for ${quantity} ${product.name}(s) has been confirmed.`
    );

    // Step 6: Return final order
    res.status(201).json(order);

  } catch (error) {
    console.error("❌ Order creation failed:", error.message);
    res.status(500).json({
      message: "Order creation failed",
      error: error.message
    });
  }
});

app.listen(PORT, () => {
  console.log(`✅ Order Service running on http://localhost:${PORT}`);
});
```

**Key Concepts:**
- ✅ **Orchestrator pattern:** coordinates multiple services
- ✅ Makes HTTP calls to other services
- ✅ Handles failures gracefully
- ✅ Demonstrates distributed transaction flow
- ✅ Uses environment variables for flexibility

---

## 6. Running Without Docker

### Why Start Without Docker?

Before using Docker, students should:
1. ✅ Understand what microservices are
2. ✅ See services running as separate processes
3. ✅ Experience the operational complexity
4. ✅ Understand why Docker becomes necessary

### Installation

From the root directory:

```bash
npm install
npm install --prefix product-service
npm install --prefix payment-service
npm install --prefix notification-service
npm install --prefix order-service
```

### Running the Services

**Open 4 separate terminal windows:**

**Terminal 1 - Product Service:**
```bash
npm run start:product
```

**Terminal 2 - Payment Service:**
```bash
npm run start:payment
```

**Terminal 3 - Notification Service:**
```bash
npm run start:notification
```

**Terminal 4 - Order Service:**
```bash
npm run start:order
```

You should see:
```
✅ Product Service running on http://localhost:3001
✅ Payment Service running on http://localhost:3002
✅ Notification Service running on http://localhost:3003
✅ Order Service running on http://localhost:3004
```

### Testing the System

**Test 1: Get all products**
```bash
curl http://localhost:3001/products
```

**Expected output:**
```json
[
  { "id": 1, "name": "Laptop", "price": 2500, "stock": 5 },
  { "id": 2, "name": "Mouse", "price": 80, "stock": 20 },
  { "id": 3, "name": "Keyboard", "price": 150, "stock": 10 }
]
```

**Test 2: Create a successful order (Mouse)**
```bash
curl -X POST http://localhost:3004/orders \
  -H "Content-Type: application/json" \
  -d '{"productId":2,"quantity":2}'
```

**Why this succeeds:**
- Mouse costs $80
- 2 × $80 = $160
- Payment limit is $2000
- ✅ Payment approved

**Expected output:**
```json
{
  "id": 1,
  "productId": 2,
  "productName": "Mouse",
  "quantity": 2,
  "totalAmount": 160,
  "paymentStatus": "PAID",
  "transactionId": "TX-...",
  "status": "CONFIRMED"
}
```

**Test 3: Create a failing order (Laptop)**
```bash
curl -X POST http://localhost:3004/orders \
  -H "Content-Type: application/json" \
  -d '{"productId":1,"quantity":1}'
```

**Why this fails:**
- Laptop costs $2500
- Payment limit is $2000
- ❌ Payment rejected

**Expected output:**
```json
{
  "message": "Order creation failed",
  "error": "Payment rejected: amount exceeds allowed demo limit"
}
```

**Test 4: View all orders**
```bash
curl http://localhost:3004/orders
```

### The Pain Points (Why We Need Docker)

Running without Docker exposes problems:

1. **Manual startup:** Must start 4 terminals manually
2. **Port conflicts:** Ports might be in use
3. **Environment differences:** Node versions vary between machines
4. **Dependency hell:** npm install might fail differently
5. **Shutdown complexity:** Must stop 4 processes manually
6. **No isolation:** Services share system resources

**This pain is intentional** — it motivates learning Docker.

---

## 7. Understanding Docker

### Why Docker Matters for Microservices

**The Problem:**
- Multiple services
- Multiple ports
- Multiple dependencies
- Multiple Node.js versions
- Multiple team members with different setups

**The Solution:**
Docker packages each service with everything it needs to run **consistently** across all environments.

### Core Docker Concepts

#### 1️⃣ Dockerfile
A **recipe** that tells Docker how to build an image.

```dockerfile
FROM node:20-alpine
WORKDIR /app
COPY package.json ./
RUN npm install
COPY . .
CMD ["npm", "start"]
```

#### 2️⃣ Image
A **packaged template** built from the Dockerfile.

Think of it as a frozen snapshot of your app + environment.

```bash
docker build -t product-service .
```

#### 3️⃣ Container
A **running instance** created from an image.

```bash
docker run -p 3001:3001 product-service
```

### Simple Analogy

```
Dockerfile  =  Recipe
Image       =  Packaged meal kit
Container   =  Actual meal being served
```

### Port Mapping

When you run:
```bash
docker run -p 3001:3001 product-service
```

This means:
- **First 3001:** Port on your machine
- **Second 3001:** Port inside container

```
Your Computer (localhost:3001)
       ↓
   Port Mapping
       ↓
Container (port 3001)
```

### Critical Concept: localhost in Containers

**Outside Docker:**
```javascript
// This works when services run on your machine
fetch("http://localhost:3001/products")
```

**Inside Docker:**
```javascript
// localhost means "this container only"
// Must use service name instead
fetch("http://product-service:3001/products")
```

This is **one of the most important Docker concepts** for microservices.

---

## 8. Containerizing Services

### Step 1: Practice with One Service

Before containerizing everything, practice with Product Service.

#### Create `product-service/Dockerfile`

```dockerfile
# Start from official Node.js image
FROM node:20-alpine

# Set working directory inside container
WORKDIR /app

# Copy dependency files
COPY package.json package-lock.json* ./

# Install dependencies inside container
RUN npm install

# Copy application code
COPY . .

# Document which port the service uses
EXPOSE 3001

# Command to run when container starts
CMD ["npm", "start"]
```

#### Build the Image

```bash
cd product-service
docker build -t product-service-demo .
```

**What happens:**
1. Downloads Node.js 20 base image
2. Creates /app directory
3. Copies package files
4. Runs npm install
5. Copies source code
6. Creates final image

#### Run the Container

```bash
docker run -p 3001:3001 product-service-demo
```

#### Test It

```bash
curl http://localhost:3001/products
```

**Success!** You've containerized your first service.

### Step 2: Containerize All Services

Create identical Dockerfiles in each service directory:

#### `payment-service/Dockerfile`

```dockerfile
FROM node:20-alpine
WORKDIR /app
COPY package.json package-lock.json* ./
RUN npm install
COPY . .
EXPOSE 3002
CMD ["npm", "start"]
```

#### `notification-service/Dockerfile`

```dockerfile
FROM node:20-alpine
WORKDIR /app
COPY package.json package-lock.json* ./
RUN npm install
COPY . .
EXPOSE 3003
CMD ["npm", "start"]
```

#### `order-service/Dockerfile`

```dockerfile
FROM node:20-alpine
WORKDIR /app
COPY package.json package-lock.json* ./
RUN npm install
COPY . .
EXPOSE 3004
CMD ["npm", "start"]
```

---

## 9. Docker Compose

### What is Docker Compose?

**Docker Compose** lets you define and run multiple containers together using one configuration file.

**Without Compose:**
```bash
docker build -t product-service ./product-service
docker run -p 3001:3001 product-service

docker build -t payment-service ./payment-service
docker run -p 3002:3002 payment-service

docker build -t notification-service ./notification-service
docker run -p 3003:3003 notification-service

docker build -t order-service ./order-service
docker run -p 3004:3004 order-service
```

**With Compose:**
```bash
docker compose up --build
```

### Create `docker-compose.yml`

In the root directory:

```yaml
services:
  product-service:
    build: ./product-service
    ports:
      - "3001:3001"

  payment-service:
    build: ./payment-service
    ports:
      - "3002:3002"

  notification-service:
    build: ./notification-service
    ports:
      - "3003:3003"

  order-service:
    build: ./order-service
    ports:
      - "3004:3004"
    environment:
      PRODUCT_SERVICE_URL: http://product-service:3001
      PAYMENT_SERVICE_URL: http://payment-service:3002
      NOTIFICATION_SERVICE_URL: http://notification-service:3003
    depends_on:
      - product-service
      - payment-service
      - notification-service
```

### Understanding the Configuration

#### `build: ./product-service`
Tells Docker Compose where to find the Dockerfile.

#### `ports: - "3001:3001"`
Maps host port to container port.

#### `environment:`
Sets environment variables inside the container.

**This is critical:** Order Service uses service names instead of localhost:
```yaml
PRODUCT_SERVICE_URL: http://product-service:3001
```

#### `depends_on:`
Ensures other services start before Order Service.

**Note:** This ensures startup order, but doesn't guarantee services are fully ready.

### Running with Docker Compose

**Start all services:**
```bash
docker compose up --build
```

**Stop all services:**
```bash
docker compose down
```

**View logs:**
```bash
docker compose logs -f
```

---

## 10. Testing the System

### Test Suite

Now test the Docker Compose version exactly like before:

**1. Get products:**
```bash
curl http://localhost:3001/products
```

**2. Create successful order:**
```bash
curl -X POST http://localhost:3004/orders \
  -H "Content-Type: application/json" \
  -d '{"productId":2,"quantity":2}'
```

**3. Create failing order:**
```bash
curl -X POST http://localhost:3004/orders \
  -H "Content-Type: application/json" \
  -d '{"productId":1,"quantity":1}'
```

**4. View all orders:**
```bash
curl http://localhost:3004/orders
```

### Detailed Request Flow Analysis

Let's trace what happens during a successful order:

```
Client
  │
  │ POST /orders {"productId": 2, "quantity": 2}
  ▼
Order Service (port 3004)
  │
  │ 1. Validates input
  │ 2. GET http://product-service:3001/products/2
  ▼
Product Service (port 3001)
  │
  │ Returns: { id: 2, name: "Mouse", price: 80, ... }
  ▼
Order Service
  │
  │ 3. Calculates total: 80 × 2 = 160
  │ 4. POST http://payment-service:3002/payments
  │    Body: { orderId: 1, amount: 160 }
  ▼
Payment Service (port 3002)
  │
  │ Checks: 160 < 2000 ✅
  │ Returns: { status: "PAID", transactionId: "TX-..." }
  ▼
Order Service
  │
  │ 5. Saves order in memory
  │ 6. POST http://notification-service:3003/notifications
  │    Body: { orderId: 1, message: "Order confirmed" }
  ▼
Notification Service (port 3003)
  │
  │ Logs notification
  │ Returns: { status: "SENT" }
  ▼
Order Service
  │
  │ 7. Returns final order to client
  ▼
Client (receives order confirmation)
```

---

## 11. Understanding Distributed Systems

### The Core Difference

| Monolith | Microservices |
|----------|---------------|
| Function call | HTTP request |
| Always fast | Can be slow |
| Rarely fails | Can fail |
| Easy to debug | Hard to trace |
| One process | Many processes |

### Real Problems This Example Teaches

#### Problem 1: Network Failures

**Scenario:** Payment Service crashes

```bash
# Stop only payment service
docker compose stop payment-service
```

**Now create an order:**
```bash
curl -X POST http://localhost:3004/orders \
  -H "Content-Type: application/json" \
  -d '{"productId":2,"quantity":2}'
```

**Result:** Order fails because Payment Service is unreachable.

**Lesson:** In microservices, **any service being down affects the business flow**.

#### Problem 2: Partial Failures

**Scenario:** Payment succeeds but notification fails

What happens:
- ✅ Money charged
- ✅ Order created
- ❌ Customer not notified

This is called a **partial failure** — one of the hardest distributed systems problems.

**Solutions might include:**
- Retry notifications
- Use message queue
- Implement saga pattern
- Accept eventual consistency

#### Problem 3: Data Duplication

Notice Order Service stores:
```javascript
{
  productName: "Mouse",  // Duplicated from Product Service
  totalAmount: 160       // Calculated, not fetched each time
}
```

**Why duplicate?**
- ✅ Snapshot of order at purchase time
- ✅ Product name/price might change later
- ✅ Order history stays accurate

**Trade-off:**
- ❌ Data exists in multiple places
- ✅ Services are more independent

#### Problem 4: Consistency

**Question:** If product price changes, should old orders update?

**Answer:** Usually no! Orders are historical records.

**Lesson:** Different services maintain different views of data **intentionally**.

### Service Boundaries — The Most Important Design Decision

**Good boundary:**
```
Product Service owns:
- Product catalog
- Stock levels
- Pricing

Order Service owns:
- Order history
- Order status
- Order snapshots
```

**Bad boundary:**
```
Product Service owns:
- Products
- Orders for those products ❌
- Customer purchase history ❌
```

**Key principle:** Each service owns **one business capability**.

---

## 12. Best Practices & Next Steps

### What Makes a Good Microservice?

✅ **Single Responsibility**
- One clear business capability
- Easy to explain what it does

✅ **Clear API**
- Well-defined endpoints
- Predictable responses

✅ **Data Ownership**
- Service owns its data
- Others access via API, not database

✅ **Independent**
- Can be deployed separately
- Can scale separately

✅ **Resilient**
- Handles failures gracefully
- Has timeouts and retries

### Common Mistakes to Avoid

❌ **Too many dependencies**
- Services shouldn't call 10 other services

❌ **Shared database**
- Services should not share one database

❌ **Wrong boundaries**
- Split by technical layer (UI/Logic/DB) ❌
- Split by business capability ✅

❌ **Distributed monolith**
- Services so coupled they must deploy together

❌ **No monitoring**
- Can't debug without logs/traces

### Progressive Improvements

#### Level 1: Add Databases (Current → Better)

Replace in-memory arrays with real databases:

```
Product Service → MongoDB (products collection)
Order Service   → MongoDB (orders collection)
Payment Service → PostgreSQL (transactions table)
```

**Key principle:** Each service gets its **own database**.

#### Level 2: Add API Gateway

Instead of client calling services directly:

```
Client
  │
  ▼
API Gateway (port 3000)
  │
  ├──▶ Product Service
  ├──▶ Order Service
  ├──▶ Payment Service
  └──▶ Notification Service
```

Benefits:
- Single entry point
- Authentication/authorization
- Rate limiting
- Request routing

#### Level 3: Add Message Broker (Async Communication)

Replace direct Notification call with events:

```
Order Service
  │
  │ publishes event
  ▼
Message Queue (RabbitMQ/Kafka)
  │
  │ consumes event
  ▼
Notification Service
```

Benefits:
- Notification doesn't block order
- Automatic retry
- Better scalability

#### Level 4: Add Resilience Patterns

- **Circuit Breaker:** Stop calling failing services
- **Retry Logic:** Automatic retry with backoff
- **Timeout:** Don't wait forever
- **Fallback:** Graceful degradation

#### Level 5: Add Observability

- **Logging:** Centralized logs (ELK stack)
- **Tracing:** Request flow visualization (Jaeger)
- **Metrics:** Performance monitoring (Prometheus)

### Suggested Teaching Progression

**Lesson 1 (This Course):**
- ✅ Microservice concepts
- ✅ Service boundaries
- ✅ HTTP communication
- ✅ Docker basics
- ✅ Docker Compose

**Lesson 2:**
- Add MongoDB per service
- Database per service pattern
- Data consistency challenges

**Lesson 3:**
- Add RabbitMQ
- Event-driven architecture
- Async vs sync communication

**Lesson 4:**
- Add API Gateway
- Authentication
- Rate limiting

**Lesson 5:**
- Add monitoring
- Distributed tracing
- Error handling patterns

### Discussion Questions for Students

These questions test deep understanding:

1. **Why should Product Service not create orders?**

2. **What happens if Payment Service is down for 10 minutes?**

3. **Should Order Service store product prices, or fetch them each time?**

4. **If we add a User Service, which service should handle user authentication?**

5. **How would you handle a scenario where payment succeeds but order saving fails?**

6. **Is it better to call services synchronously or use a message queue?**

7. **Should all services share one database or have separate databases?**

8. **When should you choose microservices over a monolith?**

9. **How do you debug a request that touches 5 different services?**

10. **What is the role of the orchestrator in this system?**

### Student Exercises

**Exercise 1: Add Stock Checking**
- Modify Product Service to check stock
- Reject orders when quantity > stock
- Update stock after successful orders

**Exercise 2: Add Order Cancellation**
- Add `DELETE /orders/:id` endpoint
- Refund payment when order cancelled
- Send cancellation notification

**Exercise 3: Handle Notification Failures**
- Simulate notification service being down
- Implement retry logic
- Queue failed notifications

**Exercise 4: Add New Service**
- Create Inventory Service
- Move stock management there
- Update Product Service to call it

**Exercise 5: Add Monitoring**
- Add logging to all services
- Track request/response times
- Count failures per service

---

## 📚 Additional Resources

### Official Documentation
- [Node.js Documentation](https://nodejs.org/docs)
- [Express.js Guide](https://expressjs.com/en/guide)
- [Docker Documentation](https://docs.docker.com)
- [Docker Compose Documentation](https://docs.docker.com/compose)

### Recommended Reading
- *Building Microservices* by Sam Newman
- *Microservices Patterns* by Chris Richardson
- *Designing Data-Intensive Applications* by Martin Kleppmann

### Next Technologies to Learn
- **Message Brokers:** RabbitMQ, Apache Kafka
- **API Gateways:** Kong, AWS API Gateway
- **Service Mesh:** Istio, Linkerd
- **Container Orchestration:** Kubernetes
- **Monitoring:** Prometheus, Grafana, ELK Stack

---

## 🎯 Course Summary

### What You've Learned

✅ **Microservices Architecture**
- Definition and core principles
- When to use vs monoliths
- Service boundaries and responsibilities

✅ **Practical Implementation**
- Built 4 working microservices
- Implemented service-to-service communication
- Created orchestration workflow

✅ **Docker Fundamentals**
- Containerization concepts
- Dockerfile creation
- Image building and container running

✅ **Docker Compose**
- Multi-container orchestration
- Service networking
- Environment configuration

✅ **Distributed Systems Challenges**
- Network failures
- Partial failures
- Data consistency
- Service dependencies

### Key Takeaways

1. **Microservices are a trade-off**, not automatically better than monoliths

2. **Service boundaries** matter more than just splitting code

3. **Network communication** introduces complexity and failure modes

4. **Docker** makes microservices practical by providing consistency

5. **Distributed systems** require different thinking than monoliths

### You're Ready For

- Building more complex microservice systems
- Adding databases to services
- Implementing message-driven architecture
- Working with Kubernetes
- Enterprise microservices development

---

## 🤝 Contributing & Feedback

This is a teaching resource. Suggestions for improvement are welcome!

**Areas for future enhancement:**
- Adding database integration examples
- Message queue implementation
- API Gateway pattern
- Kubernetes deployment
- CI/CD pipeline setup

---

## 📄 License

This educational material is provided as-is for teaching purposes.

---

**Happy Learning! 🚀**

*Built with ❤️ for master's degree students learning microservices architecture*

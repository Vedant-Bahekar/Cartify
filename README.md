# Cartify

## Table of Contents

- [About](#about)
- [Features](#features)
- [Technology Stack](#technology-stack)
- [AI Features Setup](#ai-features-setup)
- [Getting Started](#getting-started)
- [Contact](#contact)

## About

**Cartify** is an e-commerce platform built with the MERN stack, focused on delivering a smooth shopping experience for users and providing admin tools for inventory and order management.  
The project integrates an AI-powered chatbot to provide real-time, context-aware support to users.

## Features

### Core E-Commerce Features

- **User Authentication**: Secure registration and login using JWT.
- **Admin Panel**: Dedicated admin section for managing inventory and listings.
- **Product Listings**: Browse available products with advanced search and filtering.
- **Shopping Cart**: Add, update, or remove products before checkout.
- **Inventory Management (Admin)**: Add, update, or delete products and manage stock levels.
- **Location-Aware Delivery**: Users can input precise delivery details via interactive maps.
- **WebSockets**: Real-time notifications between users and admin for orders and status updates.

### AI Chatbot Features

- **Conversational Assistant**: Provides instant answers to product-related questions and platform policies.
- **Retrieval-Augmented Generation (RAG) & Tools**: Retrieves information from the product database and website pages to generate accurate, up-to-date responses.
- **Real-Time Streaming**: Uses Server-Sent Events (SSE) for token-by-token response streaming.
- **Microservice Architecture**: AI chatbot runs as a separate Python service for scalability and performance.

## Technology Stack

### Frontend

- **Framework**: Next.js (App Router) & React
- **Styling**: Tailwind CSS & shadcn/ui
- **State Management**: Redux Toolkit & TanStack Query
- **Data Fetching**: Axios & Server-Sent Events (SSE)
- **Mapping**: Leaflet & Geoapify
- **Forms**: Formik & Yup

### Backend (Express.js)

- **Server**: Node.js & Express.js
- **Database**: MongoDB Atlas & Mongoose
- **Authentication**: JSON Web Tokens (JWT) & bcryptjs
- **Real-time**: Socket.io

### Backend (FastAPI / AI)

- **API Framework**: FastAPI
- **Orchestration**: LangGraph
- **Tooling**: `fastmcp` & LangChain
- **LLM Integration**: `langchain-ollama`
- **Database Integration**: `langchain-mongodb` & `pymongo`
- **Web Scraping**: `beautifulsoup4` & `playwright`
- **Embeddings**: `sentence-transformers` (`all-MiniLM-L6-v2`)

## Getting Started

To run the app locally:

### Prerequisites

- Node.js (LTS recommended)
- Python 3.10+
- MongoDB Atlas (vector indexing supported only on Atlas)
- Ollama
- Recommended RAM: **16 GB**

---

### Clone the Repository

```bash
git clone https://github.com/Vedant-Bahekar/Cartify.git
cd Cartify
````

---

### MongoDB Atlas Setup

1. Create a MongoDB Atlas account.
2. Create a free cluster.
3. Create a database user with read/write access.
4. Allow network access from `0.0.0.0/0`.
5. Copy the MongoDB connection string.

---

### Geoapify

Get a free API key from:
[https://www.geoapify.com/get-started-with-maps-api/](https://www.geoapify.com/get-started-with-maps-api/)

---

### Environment Variables

Create `.env` files for each service.

#### Frontend (`/client/.env`)

```env
NEXT_PUBLIC_EXPRESS_API_URL=http://localhost:7000
NEXT_PUBLIC_FASTAPI_URL=http://localhost:8001
NEXT_PUBLIC_GEOAPIFY_KEY=your_geoapify_key
JWT_SECRET=your_jwt_secret
```

#### Express Backend (`/express_server/.env`)

```env
JWT_SECRET=your_jwt_secret
EXPRESS_PORT=7000
CLIENT_URL=http://localhost:3000
FASTAPI_URL=http://localhost:8001
MONGODB_USER=your_user
MONGODB_CLUSTER=cluster.mongodb.net
MONGODB_PASSWORD=your_password
MONGODB_DB=cartify
```

#### FastAPI Backend (`/fastapi_server/.env`)

```env
FASTAPI_PORT=8001
MONGODB_USER=your_user
MONGODB_CLUSTER=cluster.mongodb.net
MONGODB_PASSWORD=your_password
MONGODB_DB=cartify
CLIENT_URL=http://localhost:3000
```

> MongoDB and CLIENT_URL values must match across services.

---

## Installation

### Frontend

```bash
cd client
npm install
```

### Express Backend

```bash
cd express_server
npm install
```

### FastAPI Backend

```bash
cd fastapi_server
pip install -r requirements.txt
```

---

## Running the Project

### Start Express Server

```bash
cd express_server
npm run dev
```

### Start FastAPI Server

```bash
cd fastapi_server
python main.py
```

### Start Frontend

```bash
cd client
npm run dev
```

Open: `http://localhost:3000`

---

## AI Features Setup

To run AI features locally:

1. Start Ollama:

   ```bash
   ollama serve
   ```

2. Pull the model:

   ```bash
   ollama pull hf.co/unsloth/Qwen3-4B-Instruct-2507-GGUF:Q4_K_M
   ```

3. Create local alias:

   ```bash
   ollama cp hf.co/unsloth/Qwen3-4B-Instruct-2507-GGUF:Q4_K_M cartify-ai
   ```

4. Create vector index:

   ```bash
   cd fastapi_server
   python vector_index.py
   ```

5. (Optional) Ingest existing data:

   ```bash
   python ingest.py
   ```

---

## Contact

For questions, feedback, or contributions:

* **Project**: Cartify
* **GitHub**: [https://github.com/Vedant-Bahekar](https://github.com/Vedant-Bahekar)

# 🚀 Bajaj Backend API (BFHL Challenge)

A lightweight **Node.js + Express** REST API built for the **Bajaj Finserv Health Level (BFHL)** coding challenge. It provides a suite of mathematical utilities and integrates **Google Gemini 2.5 Flash AI** for one-word question answering — all through a single clean endpoint.

---

## 📋 Table of Contents

- [Features](#-features)
- [Tech Stack](#-tech-stack)
- [Getting Started](#-getting-started)
- [Environment Variables](#-environment-variables)
- [API Endpoints](#-api-endpoints)
- [Usage Examples](#-usage-examples)
- [Project Structure](#-project-structure)

---

## ✨ Features

- 🔢 **Fibonacci Series** — Generate the first N Fibonacci numbers
- 🔍 **Prime Filter** — Filter only prime numbers from an array
- ➗ **LCM Calculator** — Find the Least Common Multiple of an array of numbers
- 📐 **HCF / GCD Calculator** — Find the Highest Common Factor of an array of numbers
- 🤖 **AI Integration** — Ask any question and get a one-word answer powered by **Google Gemini 2.5 Flash**
- ❤️ **Health Check** — Simple endpoint to verify server status

---

## 🛠 Tech Stack

| Technology | Purpose |
|---|---|
| **Node.js** | Runtime environment |
| **Express.js v5** | Web framework & routing |
| **Axios** | HTTP client for Gemini API calls |
| **dotenv** | Environment variable management |
| **CORS** | Cross-Origin Resource Sharing support |

---

## 🚀 Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) v16 or higher
- A [Google Gemini API Key](https://aistudio.google.com/app/apikey)

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/your-username/Bajaj-Backend-Project.git
   cd Bajaj-Backend-Project
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Set up environment variables** — create a `.env` file in the root directory:
   ```env
   GEMINI_API_KEY=your_gemini_api_key_here
   OFFICIAL_EMAIL=your_official_email@example.com
   PORT=3000
   ```

4. **Start the server**
   ```bash
   node index.js
   ```

   The server will start at `http://localhost:3000`

---

## 🔐 Environment Variables

| Variable | Required | Description |
|---|---|---|
| `GEMINI_API_KEY` | ✅ Yes | Your Google Gemini API key for AI features |
| `OFFICIAL_EMAIL` | ✅ Yes | Your email, returned in all API responses |
| `PORT` | ❌ No | Server port (defaults to `3000`) |

---

## 📡 API Endpoints

### `GET /health`

Health check to verify the server is running.

**Response:**
```json
{
  "is_success": true,
  "official_email": "your@email.com"
}
```

---

### `POST /bfhl`

The main endpoint. Send a JSON body with **exactly one** of the following keys:

| Key | Type | Description |
|---|---|---|
| `fibonacci` | `number` | Returns first N Fibonacci numbers |
| `prime` | `number[]` | Filters and returns only prime numbers |
| `lcm` | `number[]` | Returns the LCM of all numbers in the array |
| `hcf` | `number[]` | Returns the HCF/GCD of all numbers in the array |
| `AI` | `string` | Sends question to Gemini AI, returns one-word answer |

**Success Response Format:**
```json
{
  "is_success": true,
  "official_email": "your@email.com",
  "data": "<result>"
}
```

**Error Response Format:**
```json
{
  "is_success": false,
  "error": "Error message here"
}
```

---

## 💡 Usage Examples

### Fibonacci Series
```bash
curl -X POST http://localhost:3000/bfhl \
  -H "Content-Type: application/json" \
  -d '{ "fibonacci": 8 }'
```
```json
{ "is_success": true, "data": [0, 1, 1, 2, 3, 5, 8, 13] }
```

---

### Prime Number Filter
```bash
curl -X POST http://localhost:3000/bfhl \
  -H "Content-Type: application/json" \
  -d '{ "prime": [1, 2, 3, 4, 5, 6, 7, 8, 9, 10] }'
```
```json
{ "is_success": true, "data": [2, 3, 5, 7] }
```

---

### LCM of Array
```bash
curl -X POST http://localhost:3000/bfhl \
  -H "Content-Type: application/json" \
  -d '{ "lcm": [4, 6, 8] }'
```
```json
{ "is_success": true, "data": 24 }
```

---

### HCF / GCD of Array
```bash
curl -X POST http://localhost:3000/bfhl \
  -H "Content-Type: application/json" \
  -d '{ "hcf": [12, 18, 24] }'
```
```json
{ "is_success": true, "data": 6 }
```

---

### AI — One Word Answer (Powered by Gemini)
```bash
curl -X POST http://localhost:3000/bfhl \
  -H "Content-Type: application/json" \
  -d '{ "AI": "What is the capital of France?" }'
```
```json
{ "is_success": true, "data": "Paris" }
```

---

## 📁 Project Structure

```
Bajaj-Backend-Project/
├── index.js          # Main server file — all routes and logic
├── .env              # Environment variables (not committed to Git)
├── package.json      # Project metadata and dependencies
└── README.md         # Project documentation
```

---

## 📄 License

This project is open-source and available under the [ISC License](https://opensource.org/licenses/ISC).

---

> Built with ❤️ for the Bajaj Finserv Health Level (BFHL) Backend Challenge

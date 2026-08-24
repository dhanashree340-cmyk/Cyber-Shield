## 🛡️ Key Features

*  **User Authentication** – Secure user registration and login.
* **Security Dashboard** – Provides an overview of security status and scanning activities.
*  **File Scanning** – Scan files and identify potentially suspicious or unsafe content.
*  **Image Scanning** – Analyze images as part of the security scanning process.
*  **Gmail Attachment Scanning** – Scan attachments received through Gmail.
*  **File Management** – View and manage scanned files.
*  **Threat Detection** – Identify potentially harmful or suspicious files.
*  **Security Reports** – View scan results and security-related reports.
*  **AI-Powered Analysis** – Uses AI capabilities to assist with file and threat analysis.
*  **Security Settings** – Provides options for configuring security-related features.

---

## 🏗️ Architecture Pipeline

```text
                         ┌──────────────────┐
                         │       User       │
                         └─────────┬────────┘
                                   ↓
                         ┌──────────────────┐
                         │     Frontend     │
                         │ React + TypeScript│
                         └─────────┬────────┘
                                   ↓
                         ┌──────────────────┐
                         │   REST API /     │
                         │   Axios Client   │
                         └─────────┬────────┘
                                   ↓
                         ┌──────────────────┐
                         │  Node.js +       │
                         │  Express Server  │
                         └─────────┬────────┘
                                   ↓
              ┌────────────────────┼────────────────────┐
              ↓                    ↓                    ↓
       ┌─────────────┐      ┌──────────────┐     ┌──────────────┐
       │Authentication│      │ File Scanner │     │ Gmail Scanner│
       │    Module    │      │    Module    │     │    Module    │
       └──────┬──────┘      └──────┬───────┘     └──────┬───────┘
              │                    │                    │
              └────────────────────┼────────────────────┘
                                   ↓
                         ┌──────────────────┐
                         │   AI Analysis /  │
                         │ Threat Detection │
                         └─────────┬────────┘
                                   ↓
                         ┌──────────────────┐
                         │     MongoDB      │
                         │    Database      │
                         └──────────────────┘
```

### Application Flow

```text
User
  ↓
React Frontend
  ↓
API Request
  ↓
Node.js / Express Backend
  ↓
Authentication & Validation
  ↓
File / Image / Gmail Scanning
  ↓
AI-Based Analysis
  ↓
Threat / Scan Result
  ↓
MongoDB
  ↓
Result Displayed on Dashboard
```

---

## 🛠️ Tech Stack

| Category                   | Technologies            |
| -------------------------- | ----------------------- |
| **Frontend**               | React, TypeScript, Vite |
| **UI**                     | HTML5, CSS3             |
| **Backend**                | Node.js, Express.js     |
| **Database**               | MongoDB, Mongoose       |
| **Authentication**         | JWT, bcryptjs           |
| **API Communication**      | Axios, REST API         |
| **AI**                     | Google Gemini API       |
| **Charts / Visualization** | Recharts                |
| **Development Tools**      | Git, GitHub, VS Code    |

The frontend package configuration confirms React 19, TypeScript, Vite, Axios, Recharts, and the Google GenAI SDK, while the backend uses Express, MongoDB/Mongoose, JWT, bcryptjs, CORS, and dotenv.

---

## 🚀 Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/dhanashree340-cmyk/Cyber-Shield.git
cd Cyber-Shield
```

### 2. Backend Setup

Open a terminal and navigate to the backend:

```bash
cd backend
```

Install dependencies:

```bash
npm install
```

Create a `.env` file and configure the required environment variables, such as your MongoDB connection, JWT secret, and other API configuration used by the backend.

Start the backend:

```bash
npm start
```

The backend uses Node.js and Express and is configured to start through `server.js`.

### 3. Frontend Setup

Open another terminal:

```bash
cd frontend
```

Install dependencies:

```bash
npm install
```

Start the development server:

```bash
npm run dev
```

The frontend is built with React, TypeScript, and Vite.

### 4. Open the Application

After starting the frontend, open the local URL shown by Vite in your browser.

```text
http://localhost:5173
```

### ⚠️ Environment Variables

Do **not** commit API keys, database passwords, JWT secrets, or other sensitive credentials to GitHub.

Use a `.env` file for sensitive configuration and keep it in `.gitignore`.

# GST Taxpayer Details API

A Python Flask-based REST API service that interfaces with the Indian GST portal to fetch taxpayer details. The application handles captcha generation, session management, and secure authentication for retrieving GST information.

## 🚀 Features

- **Captcha Management**: Automatically fetches and provides captcha images in base64 format
- **Session Handling**: Maintains session state for each API request
- **GST Details Retrieval**: Fetches taxpayer information using GSTIN and captcha
- **ASGI Support**: Built with ASGI compatibility for improved performance
- **Docker Containerization**: Easy deployment with Docker and Docker Compose
- **RESTful API**: Clean and intuitive API endpoints
- **Error Handling**: Comprehensive error handling and logging

## 📋 Prerequisites

- Python 3.9 or higher
- Docker (optional, for containerized deployment)
- Docker Compose (optional, for multi-container setup)
- Internet connectivity to access GST portal
- `pip` package manager

## 🔧 Installation

### Local Development Setup

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd gst-api
   ```

2. **Create and activate virtual environment (recommended)**
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Run the application**
   ```bash
   python app.py
   ```

The server will start on: [http://localhost:5000](http://localhost:5000)

---

## 🐳 Docker Deployment

### Using Docker Compose (Recommended)

1. **Build and start the container**
   ```bash
   docker-compose up -d
   ```

2. **Verify the container is running**
   ```bash
   docker-compose ps
   ```

3. **View logs**
   ```bash
   docker-compose logs -f gst-service
   ```

4. **Stop the container**
   ```bash
   docker-compose down
   ```

### Using Docker Only

1. **Build the Docker image**
   ```bash
   docker build -t gst-api .
   ```

2. **Run the container**
   ```bash
   docker run -d -p 5000:5000 --name gst-service gst-api
   ```

3. **Stop and remove the container**
   ```bash
   docker stop gst-service
   docker rm gst-service
   ```

---

## 📡 API Endpoints

### 1. Get Captcha

Fetches a new captcha image and creates a session.

- **Endpoint**: `GET /api/v1/getCaptcha`

#### Success Response

```json
{
  "sessionId": "550e8400-e29b-41d4-a716-446655440000",
  "image": "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAA..."
}
```

| Field      | Description                                      |
|------------|--------------------------------------------------|
| `sessionId`| Unique session identifier for subsequent requests |
| `image`    | Base64 encoded captcha image                      |

#### Error Response

```json
{
  "error": "Error in fetching captcha"
}
```

---

### 2. Get GST Details

Retrieves taxpayer details using GSTIN and captcha.

- **Endpoint**: `POST /api/v1/getGSTDetails`
- **Headers**:
  - `Content-Type: application/json`

#### Request Body

```json
{
  "sessionId": "550e8400-e29b-41d4-a716-446655440000",
  "GSTIN": "22AAAAA0000A1Z5",
  "captcha": "ABCD12"
}
```

| Field       | Description                                  |
|-------------|----------------------------------------------|
| `sessionId` | Session ID obtained from `getCaptcha` endpoint |
| `GSTIN`     | 15-digit GST Identification Number            |
| `captcha`   | Captcha text from the image                   |

#### Success Response

```json
{
  "gstin": "22AAAAA0000A1Z5",
  "legalName": "Company Name",
  "tradeName": "Trade Name",
  "registrationDate": "01/01/2020",
  "status": "Active",
  "businessType": "Private Limited Company",
  "state": "Maharashtra",
  "pinCode": "400001",
  "email": "company@example.com",
  "phone": "9876543210"
}
```

#### Error Response

```json
{
  "error": "Error in fetching GST Details"
}
```

---

## 📂 Project Structure

```text
gst-api/
├── app.py                 # Main Flask application
├── Dockerfile             # Docker image configuration
├── docker-compose.yml     # Docker Compose configuration
├── requirements.txt       # Python dependencies
├── README.md              # Project documentation
└── .gitignore             # Git ignore file
```

---

## ⚠️ Notes

- This service depends on external GST portal availability and response behavior.
- Captcha is required for each GST detail request and is session-bound.
- Ensure secure handling of session IDs and response payloads in production environments.

## 📄 License

Add your license details here (for example, MIT, Apache-2.0, etc.).
## Architecture Overview
# BACKEND
The backend consists of the following microservices:

### 🌐 API Gateway (`api-gateway`)
- **Port**: 3001
- **Technology**: Node.js/TypeScript, Express
- **Purpose**: Central entry point that routes requests to appropriate microservices
- **Routes**:
  - `/api/auth/*` → User Management Service
  - `/api/emails/*` → Email Sync Proxy Service (except summarization)
  - `/api/emails/*/summarize` → AI Services
  - `/api/ai/*` → AI Services

### 👤 User Management Service (`user-management-service`)
- **Port**: 3002
- **Technology**: Node.js/TypeScript, Express
- **Purpose**: Handles user authentication, registration, and profile management
- **Features**:
  - User registration and login
  - JWT token management
  - Google OAuth integration

### 📧 Email Sync Proxy Service (`email-sync-proxy-service`)
- **Port**: 3003
- **Technology**: Node.js/TypeScript, Express
- **Purpose**: Gmail integration and email content management
- **Features**:
  - Gmail inbox fetching
  - Individual email content retrieval
  - Google API integration
  - JWT authentication

### 🤖 AI Services (`ai-services`)
- **Port**: 3004
- **Technology**: Python, Flask
- **Purpose**: AI-powered operations using Google Gemini API
- **Features**:
  - Email content summarization
  - General AI content generation
  - Gemini AI integration
  - JWT authentication

### 🗄️ Shared Components (`shared`)
- **Purpose**: Common utilities and database configurations
- **Features**:
  - Database connection management (Drizzle ORM)
  - Shared TypeScript interfaces
  - Common utility functions

## Environment Variables

The following environment variables are required:

```env
# Service Ports
API_GATEWAY_PORT=3001
USER_SERVICE_PORT=3002
EMAIL_SERVICE_PORT=3003
AI_SERVICE_PORT=3004

# Authentication
JWT_SECRET=your-secret-key

# Database
DATABASE_URL=postgresql://user:password@localhost:5432/lmaa

# Google APIs
GOOGLE_CLIENT_ID=your-google-client-id
GOOGLE_CLIENT_SECRET=your-google-client-secret
GEMINI_API_KEY=your-gemini-api-key
```

## Getting Started

### Prerequisites
- Node.js 18+
- Python 3.11+
- PostgreSQL database
- Google Cloud Console project with Gmail API enabled
- Google AI Studio account for Gemini API

### Installation

1. Install Node.js dependencies:
```bash
npm install
```

2. Install Python dependencies for AI services:
```bash
cd ai-services
pip install -r requirements.txt
cd ..
```

3. Set up environment variables:
```bash
cp .env.example .env
# Edit .env with your configuration
```

4. Set up the database:
```bash
npx drizzle-kit push
```

### Running the Services

#### Development Mode

Start all services individually:

```bash
# Terminal 1 - API Gateway
cd api-gateway
npm run dev

# Terminal 2 - User Management Service
cd user-management-service
npm run dev

# Terminal 3 - Email Sync Proxy Service
cd email-sync-proxy-service
npm run dev

# Terminal 4 - AI Services
cd ai-services
python app.py
```

#### Production Mode

```bash
# Build and start all Node.js services
npm run build
npm start

# Start AI services
cd ai-services
gunicorn --bind 0.0.0.0:3004 --workers 4 app:app
```

### Docker Support

Each service includes Docker support:

```bash
# Build AI services container
cd ai-services
docker build -t ai-services .
docker run -p 3004:3004 --env-file .env ai-services
```

## API Documentation

### Authentication Flow
1. User authenticates via User Management Service
2. JWT token is issued
3. All subsequent requests include the JWT token
4. API Gateway validates and forwards requests

### Service Communication
- API Gateway → All services (HTTP proxy)
- AI Services → Email Service (HTTP requests)
- All services use JWT for authentication

## Technology Stack

- **Backend Framework**: Node.js/Express, Python/Flask
- **Authentication**: JWT tokens
- **Database**: PostgreSQL with Drizzle ORM
- **AI/ML**: Google Gemini API
- **Email Integration**: Gmail API
- **Deployment**: Docker containers
- **API Documentation**: RESTful endpoints

## Health Checks

Each service provides a health check endpoint:
- API Gateway: `GET /health`
- User Service: `GET /health`
- Email Service: `GET /emails/health`
- AI Services: `GET /health`

# FRONTEND

# Getting Started with Create React App

This project was bootstrapped with [Create React App](https://github.com/facebook/create-react-app).

## Available Scripts

In the project directory, you can run:

### `npm start`

Runs the app in the development mode.\
Open [http://localhost:3000](http://localhost:3000) to view it in your browser.

The page will reload when you make changes.\
You may also see any lint errors in the console.

### `npm test`

Launches the test runner in the interactive watch mode.\
See the section about [running tests](https://facebook.github.io/create-react-app/docs/running-tests) for more information.

### `npm run build`

Builds the app for production to the `build` folder.\
It correctly bundles React in production mode and optimizes the build for the best performance.

The build is minified and the filenames include the hashes.\
Your app is ready to be deployed!

See the section about [deployment](https://facebook.github.io/create-react-app/docs/deployment) for more information.

### `npm run eject`

**Note: this is a one-way operation. Once you `eject`, you can't go back!**

If you aren't satisfied with the build tool and configuration choices, you can `eject` at any time. This command will remove the single build dependency from your project.

Instead, it will copy all the configuration files and the transitive dependencies (webpack, Babel, ESLint, etc) right into your project so you have full control over them. All of the commands except `eject` will still work, but they will point to the copied scripts so you can tweak them. At this point you're on your own.

You don't have to ever use `eject`. The curated feature set is suitable for small and middle deployments, and you shouldn't feel obligated to use this feature. However we understand that this tool wouldn't be useful if you couldn't customize it when you are ready for it.

## Learn More

You can learn more in the [Create React App documentation](https://facebook.github.io/create-react-app/docs/getting-started).

To learn React, check out the [React documentation](https://reactjs.org/).

### Code Splitting

This section has moved here: [https://facebook.github.io/create-react-app/docs/code-splitting](https://facebook.github.io/create-react-app/docs/code-splitting)

### Analyzing the Bundle Size

This section has moved here: [https://facebook.github.io/create-react-app/docs/analyzing-the-bundle-size](https://facebook.github.io/create-react-app/docs/analyzing-the-bundle-size)

### Making a Progressive Web App

This section has moved here: [https://facebook.github.io/create-react-app/docs/making-a-progressive-web-app](https://facebook.github.io/create-react-app/docs/making-a-progressive-web-app)

### Advanced Configuration

This section has moved here: [https://facebook.github.io/create-react-app/docs/advanced-configuration](https://facebook.github.io/create-react-app/docs/advanced-configuration)

### Deployment

This section has moved here: [https://facebook.github.io/create-react-app/docs/deployment](https://facebook.github.io/create-react-app/docs/deployment)

### `npm run build` fails to minify

This section has moved here: [https://facebook.github.io/create-react-app/docs/troubleshooting#npm-run-build-fails-to-minify](https://facebook.github.io/create-react-app/docs/troubleshooting#npm-run-build-fails-to-minify)


# Enterprise Cloud Service Catalog

## Project Description
This project is a cloud service catalog developed using Node.js and Express.js. It provides a customized web interface and two REST API endpoints for displaying cloud services and checking system health.

## Port Configuration: Local vs Production

During local development, the application uses port 8080 as its default port through the expression process.env.PORT || 8080. This allows developers to access the application using localhost:8080. However, in production, Vercel manages the application within its cloud infrastructure and provides the appropriate runtime port through the PORT environment variable. The application automatically uses this assigned port instead of the local fallback. This approach ensures portability, flexibility, and compatibility across local development and cloud deployment environments without requiring manual port changes.

## Technologies Used
- Node.js
- Express.js
- HTML
- CSS
- JavaScript
- Vercel
- GitHub

## API Endpoints
- GET /api/services
- GET /api/status

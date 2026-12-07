# MaxOut API

**Backend Development Project | Node.js · Express.js · REST API**

## Project Overview

MaxOut API is the backend service developed for MaxOut, a gym and workout application designed to help users explore workout routines and access exercise information.

The API provides a communication layer between the application and its backend services, allowing workout information to be retrieved through HTTP requests.

The project demonstrates backend development, REST API design, server-side organisation, middleware and data modelling.

## The Problem

Fitness applications need a reliable way to provide workout information to users.

Managing workout content directly within a mobile application can make it difficult to maintain, update and expand the available exercises.

## The Solution

I developed a Node.js and Express.js backend API that provides workout data to the MaxOut application.

By separating backend functionality from the application interface, workout information can be managed centrally and accessed through API requests.

## Key Features

- REST API for workout data.
- Workout retrieval through HTTP requests.
- Structured backend architecture.
- Middleware for handling application requests.
- Workout data models.
- Authentication-related middleware.
- Seed script for initial data setup.
- Administrator setup utility.
- Separate worker functionality.

## Technology Stack

| Technology | Purpose |
|---|---|
| Node.js | Server-side JavaScript runtime |
| Express.js | Backend framework |
| JavaScript | Backend application logic |
| REST API | Communication between application and server |
| Middleware | Request processing and application functionality |
| Git | Version control |
| GitHub | Source code management |
| Render | Backend hosting |

## Application Architecture

MaxOut uses a client-server architecture.

1. **Client application:** The MaxOut application provides the user interface for browsing workouts.
2. **Backend API:** Node.js and Express.js handle incoming requests and provide workout data.
3. **Models:** Organise the application's data structures.
4. **Middleware:** Supports request processing and authentication-related functionality.

## Project Structure

```text
maxout-api/
│
├── middleware/
│   └── Authentication and request middleware
│
├── models/
│   └── Workout.js
│
├── index.js
├── seed.js
├── setAdmin.js
├── worker.js
│
├── package.json
├── package-lock.json
└── README.md
```

## API Endpoints

### Workouts

| Method | Endpoint | Description |
|---|---|---|
| GET | `/workouts` | Retrieves available workouts |

**Example request:**

```http
GET /workouts
```

The workout response supports information used by the MaxOut application, including workout titles, images and descriptions.

## Getting Started

Follow these steps to run the API locally.

### Prerequisites

- Node.js installed.
- npm package manager.
- Git.
- A code editor such as Visual Studio Code.

### 1. Clone the Repository

```bash
git clone YOUR_REPOSITORY_URL
```

### 2. Navigate to the Project

```bash
cd maxout-api
```

### 3. Install Dependencies

```bash
npm install
```

### 4. Configure Environment Variables

Create a `.env` file if required by the application.

Configure the environment variables according to the backend configuration.

Never commit sensitive credentials, authentication secrets or database connection strings to GitHub.

### 5. Start the Server

Check the available scripts in `package.json` and run the appropriate development or production command.

For example, if configured:

```bash
npm start
```

### 6. Test the API

Once the server is running, test the workout endpoint:

```text
http://localhost:5000/workouts
```

The port may differ depending on the server configuration.

## Deployment

The backend API has been hosted using Render.

The deployed API endpoint used by the MaxOut workout frontend is:

https://maxout-api.onrender.com/workouts

This allows the client application to retrieve workout information from the hosted backend rather than relying exclusively on locally stored workout data.

## Learning Outcomes

Through this project, I gained practical experience in:

- Developing backend applications using Node.js.
- Building RESTful APIs with Express.js.
- Understanding client-server communication.
- Organising backend applications using models and middleware.
- Working with HTTP methods and API endpoints.
- Connecting frontend applications to backend services.
- Managing and deploying backend applications.
- Using Git and GitHub for version control.

## Developer Contribution

I worked on the backend development of the MaxOut application.

My contributions included:

- Developing the Node.js backend.
- Implementing Express.js API functionality.
- Creating workout-related data models.
- Organising middleware and backend components.
- Implementing workout data retrieval.
- Supporting communication between the API and the application.
- Configuring and deploying the backend API to Render.

## Future Improvements

Potential improvements include:

- Expanding workout management functionality.
- Implementing comprehensive API documentation.
- Adding automated API testing.
- Improving error handling and logging.
- Strengthening API authentication and authorisation.
- Improving validation and request security.
- Expanding backend functionality to support additional fitness features.

## Project Information

**Project:** MaxOut API

**Category:** Backend Development

**Technologies:** Node.js, Express.js, JavaScript

**Deployment:** Render

**Application:** MaxOut Gym & Workout Application

---

**Developed as part of my software development journey.**

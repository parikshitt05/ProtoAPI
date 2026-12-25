# ProtoAPI – Visual Mock API Generator

ProtoAPI is a full-stack SaaS application that helps frontend developers generate mock REST APIs without building a backend from scratch. Users can create projects, define resource schemas, generate realistic sample data, and access REST endpoints for their frontend applications.

**Live Demo:** [ProtoAPI](https://proto-api-omega.vercel.app)  
**Backend:** https://protoapi-backend.onrender.com  
**GitHub Repository:** https://github.com/parikshitt05/ProtoAPI

---

## 1. CodeZero Usage and AI-Assisted Development

CodeZero, the VS Code extension, was used during the assessment to understand the existing codebase, review a database deletion workflow, and assist with improving that workflow.

The following activities were performed:

### Activity 1: Codebase Architecture Review

**Objective:** Understand the existing project's architecture and how its frontend, backend, database, authentication, and mock API generation components work together.

**CodeZero contribution:**
- Reviewed the frontend and backend folder structure.
- Identified the responsibilities of routes, models, middleware, and utility functions.
- Examined the authentication flow and API communication.
- Reviewed how mock data is generated and served.

**Independent review:** The generated architecture explanation was compared against the existing project structure and source files.

**Evidence:** `screenshots/codezero-review.png`

### Activity 2: Project Deletion Workflow Review

**Objective:** Review the project deletion endpoint and identify possible database consistency issues.

**CodeZero contribution:**
- Examined the project deletion workflow.
- Identified the risk of incomplete cleanup when a project has associated resources and records.
- Suggested using a MongoDB transaction to keep related database operations consistent.

**Independent review:** The original route and the proposed changes were inspected to understand the deletion order and database operations.

### Activity 3: Transaction-Based Deletion Implementation and Refinement

**Objective:** Improve the project deletion workflow using a transaction-based approach.

**CodeZero contribution:**
- Assisted in updating the deletion route to use a MongoDB session and transaction.
- Helped refine the implementation so database operations use the same session.
- Kept the HTTP response handling outside the transaction callback.
- Included handling for projects that cannot be found.

**Independent review:** The resulting route was reviewed to check that the database operations use the transaction session and that the response is sent after the transaction completes.

**Evidence:** The updated route is available in `backend/src/routes/projects.js`. The corresponding code changes can also be reviewed in the Git history.

*Note: CodeZero was used as a development assistant. Its suggestions were reviewed rather than treated as automatically verified results.*

---

## 2. Project Overview

ProtoAPI allows frontend developers to create and use mock REST APIs without setting up a separate backend for every project.

### Key Features

- **Visual Schema Builder:** Define resources and their fields through the interface.
- **Automatic Data Generation:** Generate realistic mock records using Faker.js.
- **REST API Generation:** Automatically expose CRUD endpoints for created resources.
- **Authentication:** JWT-based user authentication.
- **Project Management:** Create and manage multiple API projects.
- **Pagination and Filtering:** Retrieve records using query parameters.
- **Rate Limiting:** Limit mock API requests to 100 requests per minute per IP.
- **Free Plan Restrictions:** Free users can create up to three projects.

## 3. Screenshots

### Dashboard
![Dashboard](screenshots/dashboard.png)

### Resource Schema Builder
![Resource Schema](screenshots/resource-schema.png)

### Generated Records
![Generated Records](screenshots/generated-records.png)

### Generated Mock API Response
![Mock API Response](screenshots/mock-api-response1.png)

![Mock API Response](screenshots/mock-api-response2.png)

### CodeZero Review
![CodeZero Review](screenshots/codezero-review.png)

---

## 4. Technology Stack

| Area | Technologies |
|---|---|
| Frontend | React 18, Vite, Tailwind CSS |
| State Management | Zustand |
| Routing | React Router |
| HTTP Requests | Axios |
| Forms and Validation | React Hook Form, Zod |
| Backend | Node.js, Express.js |
| Database | MongoDB, Mongoose |
| Authentication | JWT, bcryptjs |
| Mock Data | Faker.js |
| Deployment | Vercel, Render, MongoDB Atlas |

---

## 5. Project Architecture

The application follows a frontend-backend architecture.

```text
ProtoAPI/
│
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── store/
│   │   ├── services/
│   │   └── ...
│   └── package.json
│
├── backend/
│   ├── src/
│   │   ├── models/
│   │   ├── routes/
│   │   ├── middleware/
│   │   ├── utils/
│   │   └── ...
│   └── package.json
│
├── screenshots/
├── README.md
└── .gitignore
```

### Backend Organization

- **Models:** Define MongoDB data structures for users, projects, resources, and records.
- **Routes:** Handle authentication, project management, resource management, and mock API requests.
- **Middleware:** Handle authentication, request validation, and rate limiting.
- **Utilities:** Handle mock data generation and related reusable logic.

### Database Models

The application uses the following main models:

- `User`
- `Project`
- `Resource`
- `Record`

---

## 6. Getting Started

Follow these steps to run the project locally.

### Prerequisites

- Node.js 18 or later
- MongoDB local installation or MongoDB Atlas account
- Git
- npm

### Clone the Repository

```bash
git clone https://github.com/parikshitt05/ProtoAPI.git
cd ProtoAPI
```

### Backend Setup

```bash
cd backend
npm install
```

Create a `.env` file inside the backend directory:

```env
PORT=5000
MONGO_URI=mongodb://localhost:27017/mockapidb
JWT_SECRET=your_jwt_secret
CLIENT_URL=http://localhost:5173
```

Start the backend:

```bash
npm run dev
```

### Frontend Setup

Open another terminal:

```bash
cd frontend
npm install
```

Create a `.env` file inside the frontend directory:

```env
VITE_API_URL=http://localhost:5000/api
VITE_MOCK_BASE_URL=http://localhost:5000
```

Start the frontend:

```bash
npm run dev
```

Open the local frontend URL provided by Vite, usually:

```text
http://localhost:5173
```

---

## 7. API Overview

The backend exposes endpoints for authentication, project management, resource management, and generated mock APIs.

### Authentication

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/auth/register` | Register a user |
| POST | `/api/auth/login` | Log in a user |

### Projects

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/projects` | Get user's projects |
| POST | `/api/projects` | Create a project |
| GET | `/api/projects/:slug` | Get project details |
| PUT | `/api/projects/:id` | Update a project |
| DELETE | `/api/projects/:id` | Delete a project and associated data |

### Resources

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/projects/:projectId/resources` | Get project resources |
| POST | `/api/projects/:projectId/resources` | Create a resource |
| PUT | `/api/resources/:id` | Update a resource |
| DELETE | `/api/resources/:id` | Delete a resource |

### Generated Mock APIs

Generated endpoints follow this general structure:

```text
GET    /mock/:slug/:resource
GET    /mock/:slug/:resource/:id
POST   /mock/:slug/:resource
PUT    /mock/:slug/:resource/:id
DELETE /mock/:slug/:resource/:id
```

The collection endpoint supports pagination and filtering through query parameters.

*Refer to the backend route files for the exact request and response formats.*

---

## 8. Mock Data Generation

ProtoAPI uses Faker.js to generate realistic data based on the field types defined in a resource schema.

Supported field types include common data types such as:

- String
- Number
- Boolean
- Email
- Date
- UUID
- Name
- Address

The mock generator maps the configured field types to corresponding Faker.js methods and generates records automatically.

---

## 9. Testing and Debugging

The following areas are important for verifying the application's functionality:

| Area | Verification Scenario | Expected Result |
|---|---|---|
| Authentication | Register and log in | User account and authentication token are returned |
| Protected Routes | Access a protected endpoint without a valid token | Request is rejected |
| Project Management | Create, update, and delete projects | Project operations work for the authenticated owner |
| Resource Management | Create and manage resources | Resource data is associated with the correct project |
| Mock Generation | Generate records from a resource schema | Records follow the configured schema |
| Pagination | Request records using pagination parameters | The requested page of records is returned |
| Mock CRUD | Create, retrieve, update, and delete records | Corresponding CRUD operations work |
| Project Deletion | Delete a project containing resources and records | Associated data is intended to be cleaned up together |
| Rate Limiting | Exceed the configured request limit | Further requests are rate-limited |

These are verification scenarios and expected outcomes, not a claim that every scenario has been executed successfully. A comprehensive automated regression test suite is not included in this release.

---

## 10. Deployment

The application is deployed using the following services:

| Component | Hosting |
|---|---|
| Frontend | Vercel |
| Backend | Render |
| Database | MongoDB Atlas |

### Deployment Configuration

**Backend environment variables:**

```env
PORT=5000
MONGO_URI=your_mongodb_atlas_connection_string
JWT_SECRET=your_secret
CLIENT_URL=your_frontend_url
```

**Frontend environment variables:**

```env
VITE_API_URL=your_backend_url/api
VITE_MOCK_BASE_URL=your_backend_url
```

---

## 11. Known Limitations

- JWT tokens are stored in browser local storage.
- Frontend and backend validation schemas are maintained separately.
- Generated mock API endpoints are publicly accessible by design.
- Resource generation depends on valid schema field definitions.
- A comprehensive automated regression test suite is not included.

## 12. Future Improvements

- Add automated unit and integration tests.
- Improve token storage and authentication security.
- Introduce more schema field types and relationships.
- Add API documentation and endpoint testing tools.
- Improve error reporting and monitoring.

## 13. Assessment Requirement Checklist

| Assessment Requirement | Where to Find It |
|---|---|
| Working MERN application | Live Demo and Project Overview |
| Clean project organization | Project Architecture |
| Input validation and error handling | Technology Stack and Backend Organization |
| Testing and debugging considerations | Testing and Debugging |
| CodeZero usage | CodeZero Usage and AI-Assisted Development |
| Independent review of CodeZero output | Each CodeZero activity |
| Screenshots and visual evidence | Screenshots |
| Public GitHub repository | Project Overview |
| Setup and execution instructions | Getting Started |
| Project documentation | This README |
| Known limitations | Known Limitations |

---

## 14. Author

**Parikshit Tamne**

- GitHub: [parikshitt05](https://github.com/parikshitt05)
- LinkedIn: [LinkedIn Profile](https://www.linkedin.com/)

## License

This project is licensed under the MIT License.
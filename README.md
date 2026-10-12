# Pharmexa — Pharmaceutical Manufacturing Platform

Pharmexa is a full-stack pharmaceutical manufacturing platform built to showcase pharmaceutical products and services and manage customer requests, project requests, and internal project workflows.

The application includes a public-facing website and role-based dashboards for administrators, customer service staff, and team members.

## Technologies Used

### Frontend

- React
- Vite
- Tailwind CSS
- Redux Toolkit
- React Router
- Axios
- Lucide React
- Chart.js
- Swiper

### Backend

- Node.js
- Express.js
- MongoDB
- Mongoose
- JWT Authentication
- bcrypt
- Multer for file uploads

## Features

### 1. Public Website

- Browse pharmaceutical products and services.
- Search and filter products.
- View product details.
- Submit contact requests.
- Submit project requests.
- Upload PDF attachments with supported request forms.

### 2. Authentication and Authorization

- User registration, login, and logout.
- Password hashing using bcrypt.
- JWT-based authentication using HTTP-only cookies.
- Role-based access control to protect routes and operations.

The application supports the following roles:

- `user` — submits requests and views personal project information.
- `admin` — manages products, services, project requests, and projects.
- `service` — manages assigned customer service workflows.
- `teamMember` — views assigned projects and updates permitted project information.

### 3. Product Management

Administrators can:

- Create pharmaceutical products.
- View the product list and individual product details.
- Update existing products.
- Delete products.
- Manage product information displayed on the public website.

### 4. Service Management

Authorized administrators can manage pharmaceutical services through CRUD operations:

- Create services.
- View services.
- Update service information.
- Delete services.

### 5. Contact Request Management

- Users can submit contact requests through the website.
- Customer service staff can review and manage submitted requests.
- Request statuses include `Pending`, `In Progress`, and `Resolved`.
- Users can attach a PDF document to a contact request.
- Authorized staff can access uploaded attachments to help process requests.

### 6. PDF File Uploads

The application supports **PDF files only** for contact request and project request attachments.

- Supported format: `.pdf`
- Unsupported formats include `.doc`, `.docx`, `.jpg`, `.jpeg`, and `.png`.
- File uploads are handled using Multer on the backend.
- Uploaded files are stored on the server and can be accessed by authorized users according to the application's permissions.

The backend should validate the file type and enforce an appropriate file-size limit.

### 7. Project Request Management

Users can submit project requests containing:

- Project name.
- Project description.
- Requested service.
- Deadline.
- Optional PDF attachment.

Administrators can:

- View submitted project requests.
- Review request details.
- Approve or reject requests.
- Track request statuses.

Project request statuses:

- `Pending`
- `Approved`
- `Rejected`

Approved requests can be used to create projects in the project management system.

### 8. Project Management

The project management system connects approved client requests with actual projects.

Administrators can:

- Create projects from approved project requests.
- Assign team members to projects.
- Update project information and status.
- Delete projects.
- Monitor project progress.

Each project includes information such as:

- Project name.
- Description.
- Client.
- Assigned team members.
- Status.
- Progress percentage.

Project statuses:

- `Not Started`
- `In Progress`
- `Completed`
- `On Hold`

Project progress is tracked from `0` to `100%`.

### 9. Team Member Dashboard

Team members can:

- View projects assigned to them.
- Review project details.
- Update permitted project fields, such as status and progress.

Access is restricted according to the user's role and project assignment.

### 10. Dashboards and Statistics

The application provides dashboard functionality for managing operational workflows.

Dashboard features include:

- Product and service management.
- Contact request management.
- Project request review.
- Project assignment and tracking.
- Project statistics and visual charts.

## API Endpoints

The following endpoints document the main authentication, project, and project request operations.

### Authentication

| Method | Endpoint           | Description                          |
| ------ | ------------------ | ------------------------------------ |
| POST   | `/api/register`    | Register a user                      |
| POST   | `/api/login`       | Log in                               |
| GET    | `/api/userDetails` | Get the authenticated user's details |
| POST   | `/api/logout`      | Log out                              |

### Product Management

Product management is available under the `/api/admin/dashboard` route.

The API supports operations for:

- Creating products.
- Retrieving all products.
- Retrieving an individual product.
- Updating products.
- Deleting products.

### Project Management

| Method | Endpoint               | Description                                         |
| ------ | ---------------------- | --------------------------------------------------- |
| POST   | `/api/projects/create` | Create a project (admin)                            |
| GET    | `/api/projects`        | Retrieve projects visible to the authenticated user |
| GET    | `/api/projects/stats`  | Retrieve project statistics                         |
| PUT    | `/api/projects/:id`    | Update a project according to role permissions      |
| DELETE | `/api/projects/:id`    | Delete a project (admin)                            |

### Project Requests

| Method | Endpoint                            | Description                           |
| ------ | ----------------------------------- | ------------------------------------- |
| POST   | `/api/project-requests/create`      | Submit a project request (user)       |
| GET    | `/api/project-requests/my-requests` | Retrieve the current user's requests  |
| GET    | `/api/project-requests/approved`    | Retrieve approved requests (admin)    |
| GET    | `/api/project-requests`             | Retrieve all project requests (admin) |
| PUT    | `/api/project-requests/:id/status`  | Update a request's status (admin)     |

Protected endpoints require authentication and the appropriate role.

## Getting Started

### Prerequisites

- Node.js and npm.
- MongoDB database.
- Git.

### 1. Clone the Repository

```bash
git clone <repository-url>
cd Pharmexa
```

Replace `<repository-url>` with your repository's actual URL.

### 2. Install Backend Dependencies

```bash
cd server
npm install
```

### 3. Configure Environment Variables

Create a `.env` file inside the `server` directory and configure the variables required by the backend.

Example:

```env
DATABASE_CONNECTION=your_mongodb_connection_string
JWT_SECRET_KEY=your_jwt_secret
```

Use the exact environment variable names expected by your server configuration. Do not commit your `.env` file to Git.

### 4. Start the Backend

Run the development script defined in `server/package.json`. If the script is named `dev`, use:

```bash
npm run dev
```

The backend is configured to run on `http://localhost:5000` in the local development setup.

### 5. Install Frontend Dependencies

Open a second terminal and navigate to the frontend directory:

```bash
cd pharma-website
npm install
```

### 6. Start the Frontend

```bash
npm run dev
```

Vite typically serves the frontend at:

`http://localhost:5173`

Make sure the backend is running and the frontend API configuration points to the correct backend URL.

## Project Structure

```text
Pharmexa/
├── pharma-website/             # React frontend
│   ├── src/
│   │   ├── Component/
│   │   ├── pages/
│   │   ├── redux/
│   │   ├── utils/
│   │   └── ...
│   ├── package.json
│   └── ...
│
├── server/                     # Node.js and Express backend
│   ├── controllers/
│   ├── middleware/
│   ├── models/
│   ├── routing/
│   ├── uploads/
│   ├── package.json
│   └── ...
│
└── README.md
```

The structure above is a general overview; adjust folder names if your actual repository uses a different structure.

## Security Considerations

- Passwords are hashed using bcrypt.
- JWT authentication is used to protect private routes.
- HTTP-only cookies are used to store the authentication token.
- Role-based authorization restricts access to protected operations.
- File uploads should validate PDF content and enforce file-size limits.
- Sensitive environment variables and database credentials should never be committed to the repository.
- Production deployment should use secure cookie settings, appropriate CORS configuration, and protected file access.

## Future Improvements

- Add automated frontend and backend tests.
- Add CI/CD workflows.
- Improve API documentation.
- Add production deployment configuration.
- Strengthen file validation and upload security.

---

**Pharmexa — Advancing Medicine Through Precision Manufacturing**

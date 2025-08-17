# 3-Tier Todo Application

A complete 3-tier application with Nginx (frontend), Node.js/Express (backend), and MongoDB (database) running in Docker containers.

## Architecture

- **Frontend (Nginx)**: Serves static HTML, CSS, JS files and proxies API requests
- **Backend (Node.js/Express)**: REST API with CRUD operations
- **Database (MongoDB)**: Document storage for todos

## Project Structure

```
todo-app/
├── docker-compose.yml
├── backend/
│   ├── Dockerfile
│   ├── package.json
│   └── server.js
└── frontend/
    ├── Dockerfile
    ├── nginx.conf
    ├── index.html
    ├── styles.css
    └── script.js
```

## Setup Instructions

### 1. Create the project directory and files

```bash
mkdir todo-app
cd todo-app
```

Create the directory structure:
```bash
mkdir backend frontend
```

### 2. Copy all the provided files into their respective directories

- Copy `docker-compose.yml` to the root directory
- Copy backend files to the `backend/` directory
- Copy frontend files to the `frontend/` directory

### 3. Run the application

Make sure you have Docker and Docker Compose installed, then run:

```bash
docker-compose up --build
```

This will:
- Build and start all three containers
- Create a network for inter-container communication
- Set up a MongoDB volume for data persistence

### 4. Access the application

- **Frontend**: http://localhost (port 80)
- **Backend API**: http://localhost:3000
- **MongoDB**: localhost:27017 (if you need direct access)

## API Endpoints

The backend provides the following REST API endpoints:

- `GET /api/todos` - Get all todos
- `POST /api/todos` - Create a new todo
- `PUT /api/todos/:id` - Update a todo by ID
- `DELETE /api/todos/:id` - Delete a todo by ID
- `GET /api/health` - Health check

## Features

- **Create**: Add new todos with title and description
- **Read**: View all todos with status (completed/pending)
- **Update**: Edit todo title, description, and completion status
- **Delete**: Remove todos with confirmation

## Frontend Features

- Responsive design with modern UI
- Real-time status messages
- Modal for editing todos
- CRUD operation buttons
- Form validation

## Development

To run in development mode with hot reload:

1. For backend development, you can modify the `docker-compose.yml` to mount the backend directory as a volume
2. The backend uses `nodemon` for auto-restart on file changes

### Environment Variables

The application uses the following environment variables (already configured in docker-compose.yml):

- `NODE_ENV`: development
- `PORT`: 3000
- `MONGODB_URI`: Connection string for MongoDB

## Stopping the Application

```bash
docker-compose down
```

To remove volumes (will delete all data):
```bash
docker-compose down -v
```

## Troubleshooting

1. **Port conflicts**: Make sure ports 80, 3000, and 27017 are not being used by other applications
2. **MongoDB connection issues**: Wait a few seconds for MongoDB to fully initialize
3. **Build issues**: Try `docker-compose down` and then `docker-compose up --build --force-recreate`

## Data Persistence

MongoDB data is persisted using Docker volumes. Your todos will survive container restarts unless you explicitly remove the volumes.
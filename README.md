# Manga Hub

[Overview](#overview) · [Features](#features) · [Architecture](#architecture) · [Getting Started](#getting-started)

A full-stack manga reading and content management platform built with React, Node.js, Express and MongoDB.

Developed as my BSc final-year project at Auston College Myanmar in partnership with Liverpool John Moores University.

## Overview

Manga Hub provides a centralised platform where users can discover manga, read chapters, manage personal favourites and participate in discussions.

The application also provides administrative functionality for managing manga titles, chapters, uploaded images and user accounts.

| Project Information | Details |
| --- | --- |
| Project type | Undergraduate Final-Year Project |
| Institution | Auston College Myanmar |
| University | Liverpool John Moores University |
| Role | Full-Stack Developer |
| Architecture | Client–Server |
| Technology stack | MERN |
| Language | JavaScript |

## Project Objectives

The project explores the development of a dynamic web application that combines digital content distribution, user management and community interaction.

The main objectives were to:

- Develop a responsive manga reading platform.
- Implement user authentication and account management.
- Provide personalised content through favourites.
- Support administrative content management.
- Integrate cloud-based image storage.
- Design a REST API connecting the frontend and database.

## Features

### Manga Discovery

- Browse available manga titles
- Explore popular manga
- View ongoing and completed series
- Discover related manga
- Access individual manga information

### Chapter Reader

- Browse chapters associated with a manga
- Read individual chapters
- Navigate between manga and chapter pages
- Access chapter-specific discussions

### User Management

- User registration and authentication
- JWT-based authentication
- Password hashing with bcrypt
- Profile management
- Account management

### Community Features

- Add and remove favourite manga
- Maintain a personal favourites collection
- Post comments on chapters
- Edit and delete comments

### Content Administration

- Create, update and delete manga entries
- Create and update chapters
- Upload images through Cloudinary
- Manage user accounts
- Role-based dashboard navigation

### Notifications

- Email notifications for content updates
- Email integration using Nodemailer

## Technology Stack

| Category | Technologies |
| --- | --- |
| Frontend | React 18, JavaScript |
| Build Tool | Vite |
| Styling | Tailwind CSS |
| Routing | React Router |
| State Management | React Context, useReducer |
| HTTP Client | Axios |
| Animation | Framer Motion |
| Backend | Node.js, Express.js |
| Database | MongoDB |
| ODM | Mongoose |
| Authentication | JSON Web Tokens, bcrypt |
| File Upload | Multer |
| Image Storage | Cloudinary |
| Email | Nodemailer |
| Version Control | Git, GitHub |

## Architecture

The application follows a client–server architecture with separate frontend and backend applications.

The React frontend communicates with an Express REST API through Axios. The backend handles application logic, authentication, database operations and external service integrations.

```mermaid
flowchart TD
    A[User] --> B[React Frontend]
    B --> C[Axios HTTP Client]
    C --> D[Express REST API]
    D --> E[Authentication Middleware]
    D --> F[Controllers]
    E --> F
    F --> G[Mongoose]
    G --> H[(MongoDB)]
    F --> I[Cloudinary]
    F --> J[Nodemailer]
```

## Project Structure

| Directory | Responsibility |
| --- | --- |
| `client/manga/` | React frontend application |
| `client/manga/src/components/` | Reusable interface components |
| `client/manga/src/contexts/` | Shared application state |
| `client/manga/src/helpers/` | Frontend utilities and HTTP configuration |
| `client/manga/src/routes/` | Client-side routing |
| `backend/` | Express backend application |
| `backend/controllers/` | Request handling and application logic |
| `backend/models/` | Mongoose data models |
| `backend/routes/` | REST API routing |
| `backend/middlewares/` | Authentication and request middleware |
| `backend/helpers/` | Backend utility functions |

## API Overview

The backend exposes REST API endpoints organised by application resource.

| Base Endpoint | Responsibility |
| --- | --- |
| `/api/users` | Authentication and user management |
| `/api/manga` | Manga discovery and content management |
| `/api/chapters` | Chapter retrieval and management |
| `/api/comments` | Chapter discussions |
| `/api/favorite` | Personal favourites |
| `/api/images` | Image uploads |
| `/api/contact` | Contact enquiries |

## Technical Decisions

### React and Vite

React provides a component-based approach to building interactive interfaces. Vite supports the frontend development workflow and production builds.

### Express and REST APIs

Express separates HTTP request handling from frontend presentation. Routes and controllers are organised by application resource to make the backend easier to navigate and maintain.

### MongoDB and Mongoose

MongoDB stores application data for users, manga, chapters and community interactions.

Mongoose provides schema definitions and a consistent interface for database operations.

### Authentication

JSON Web Tokens support authenticated requests, while bcrypt handles password hashing.

Authentication middleware allows protected routes to verify user identity before processing requests.

### Cloud-Based Image Storage

Cloudinary handles image storage and delivery, reducing the need to manage uploaded image files directly on the application server.

### React Context

React Context and useReducer manage shared authentication state across components and pages.

## Getting Started

### Prerequisites

- Node.js and npm
- MongoDB
- Cloudinary account for image uploads
- Email account for notification functionality

### 1. Clone the repository

```bash
git clone https://github.com/sheinminnoo/manga-hub.git
cd manga-hub
```

### 2. Install backend dependencies

```bash
cd backend
npm install
```

### 3. Configure the backend

Create a `.env` file inside the `backend` directory.

```env
PORT=3000
MONGODB_URL=
JWT_SECRET=
GMAIL_USER=
GMAIL_PASS=
```

| Variable | Description |
| --- | --- |
| `PORT` | Backend server port |
| `MONGODB_URL` | MongoDB connection string |
| `JWT_SECRET` | Secret used for JWT signing and verification |
| `GMAIL_USER` | Email sender account |
| `GMAIL_PASS` | Email application password |

Image uploads additionally require Cloudinary configuration.

> Use development credentials and keep environment files, API secrets and passwords outside version control.

### 4. Start the backend

```bash
node server.js
```

The backend runs on `http://localhost:3000` by default.

### 5. Install frontend dependencies

Open a second terminal from the repository root.

```bash
cd client/manga
npm install
```

### 6. Configure the frontend

Create a `.env` file inside `client/manga`.

```env
VITE_BACKEND_URL=http://localhost:3000
```

### 7. Start the frontend

```bash
npm run dev
```

Open [http://localhost:5173](http://localhost:5173) in your browser.

## Available Scripts

### Frontend

| Command | Description |
| --- | --- |
| `npm run dev` | Start the development server |
| `npm run build` | Generate a production build |
| `npm run preview` | Preview the production build |
| `npm run lint` | Run ESLint |

### Backend

| Command | Description |
| --- | --- |
| `node server.js` | Start the Express server |
| `npx nodemon server.js` | Start with automatic restarts during development |

## Learning Outcomes

This project provided practical experience across the full web application development lifecycle.

Key areas of learning included:

- Designing client–server applications
- Developing REST APIs
- Implementing authentication and authorisation
- Modelling application data with MongoDB
- Managing shared frontend state
- Integrating third-party cloud services
- Handling asynchronous operations
- Organising frontend and backend codebases

## Future Improvements

The following improvements would support further development and maintainability.

- Migration from JavaScript to TypeScript
- Automated unit and integration testing
- End-to-end testing for reader workflows
- Real-time notifications using Socket.IO
- Reading history and progress tracking
- Improved API error handling
- Expanded role-based access control
- Docker-based development environment
- Continuous integration using GitHub Actions
- Accessibility and performance improvements

## Academic Context

Manga Hub was developed as an undergraduate final-year project to demonstrate the practical application of software engineering principles, database management and full-stack web development.

The repository represents an earlier stage of my software engineering journey and provides a foundation for further improvements in architecture, testing and maintainability.

## Author

**Shein Minn Oo (Kurt)**

Software Developer · United Kingdom

[GitHub](https://github.com/sheinminnoo) · [LinkedIn](https://www.linkedin.com/in/sheinminnoo/)

## Content and Usage

This project was developed for academic and educational purposes.

Manga artwork, images, titles and other third-party materials remain the property of their respective copyright holders.

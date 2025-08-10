# MERN Stack Learning Platform

A full-stack learning platform built with the MERN stack (MongoDB, Express, React, Node.js).

## Features

- User authentication (register, login, logout)
- Course management (create, view, enroll)
- User profiles
- Dashboard with analytics
- Portfolio showcase
- Calendar for scheduling

## Tech Stack

### Frontend
- React.js with Vite
- Context API for state management
- Tailwind CSS for styling

### Backend
- Node.js
- Express.js
- MongoDB with Mongoose
- JWT for authentication

## Project Structure

```
├── public/              # Static files
├── server/              # Backend code
│   ├── controllers/     # Route controllers
│   ├── middleware/      # Custom middleware
│   ├── models/          # Mongoose models
│   └── routes/          # API routes
└── src/                 # Frontend code
    ├── auth/            # Authentication components
    ├── context/         # React Context providers
    ├── courses/         # Course-related components
    ├── dashboard/       # Dashboard components
    ├── home/            # Home page components
    ├── landing-page/    # Landing page components
    ├── portfolio/       # Portfolio components
    └── profile/         # User profile components
```

## Getting Started

### Prerequisites

- Node.js (v14 or higher)
- MongoDB

### Installation

1. Clone the repository
2. Install dependencies:
   ```
   npm install
   ```
3. Create a `.env` file in the root directory based on the provided `.env.example` file:
   ```
   # Server Configuration
   PORT=5000
   NODE_ENV=development

   # MongoDB Connection
   MONGODB_URI=mongodb://localhost:27017/mern-learning-platform

   # JWT Configuration
   JWT_SECRET=your_jwt_secret
   JWT_EXPIRE=30d

   # Frontend API URL (for frontend to access backend)
   VITE_API_URL=http://localhost:5000
   
   # Frontend URL (for backend CORS configuration)
   FRONTEND_URL=http://localhost:5173
   ```

### Running the Application

#### Development Mode

Run both frontend and backend concurrently:
```
npm run dev:full
```

Or run them separately:

Backend only:
```
npm run dev:server
```

Frontend only:
```
npm run dev
```

#### Production Mode

Build the frontend:
```
npm run build
```

Start the server:
```
npm run server
```

## Deployment

### Environment Variables

When deploying to production, make sure to update your environment variables:

1. For the backend:
   - Set `NODE_ENV=production`
   - Update `MONGODB_URI` to your production MongoDB connection string
   - Use a strong, unique `JWT_SECRET`
   - Set `FRONTEND_URL` to your frontend's deployed URL for CORS
   - Example: `FRONTEND_URL=https://your-frontend-domain.com`

2. For the frontend:
   - Update `VITE_API_URL` to point to your deployed backend URL
   - Example: `VITE_API_URL=https://your-api-domain.com`

### Deployment Options

#### Backend Deployment

##### Vercel Deployment for Backend
1. The project includes a `backend-vercel.json` file that you should rename to `vercel.json` when deploying the backend separately:
   ```json
   {
     "version": 2,
     "builds": [
       { "src": "server.js", "use": "@vercel/node" }
     ],
     "routes": [
       { "src": "/(.*)", "dest": "/server.js" }
     ]
   }
   ```
2. Make sure your server.js file properly handles the Vercel environment:
   - Use `process.env.PORT || 5000` for port configuration
   - Configure CORS to accept requests from your frontend domain
3. Deploy using the Vercel CLI: `vercel`
4. Set up environment variables in the Vercel dashboard:
   - `MONGODB_URI`
   - `JWT_SECRET`
   - `JWT_EXPIRE`
   - `NODE_ENV=production`
   - `FRONTEND_URL` (your frontend Vercel URL)

##### Other Hosting Options
- You can also deploy your Node.js backend to platforms like Heroku, Render, Railway, or DigitalOcean
- Make sure to set up all required environment variables in your hosting platform

#### Frontend Deployment
- Build your React app using `npm run build`
- Deploy the contents of the `dist` folder to platforms like Netlify, Vercel, or GitHub Pages

##### Vercel Deployment (Recommended)
1. Create an account on [Vercel](https://vercel.com) if you don't have one
2. Install Vercel CLI: `npm i -g vercel`
3. Run `vercel login` and follow the instructions
4. The project includes a `vercel.json` configuration file for proper SPA routing
5. In your project root, run `vercel` to deploy
6. Configure environment variables in the Vercel dashboard:
   - Add `VITE_API_URL` pointing to your backend URL
7. For production deployment, run `vercel --prod`

##### GitHub Pages
- You'll need to configure your build settings appropriately

### Deploying Both Frontend and Backend to Vercel

For a complete Vercel deployment of both frontend and backend:

1. **Deploy Backend First**:
   - Follow the backend deployment instructions above
   - Note the deployed URL (e.g., `https://your-api.vercel.app`)

2. **Deploy Frontend**:
   - Follow the frontend deployment instructions
   - Set the `VITE_API_URL` environment variable to your backend URL

3. **Connect Your Projects**:
   - In your backend Vercel project, set `FRONTEND_URL` to your frontend Vercel URL
   - In your frontend Vercel project, set `VITE_API_URL` to your backend Vercel URL

### Important Security Considerations

1. **Never commit your `.env` file to version control**
2. **Always use environment variables for sensitive information**
3. **Configure CORS on your backend to only allow requests from your frontend domain**
4. **Ensure your MongoDB instance is properly secured**
5. **Use Vercel's environment variables feature instead of .env files for deployment**

## API Endpoints

### Authentication
- `POST /api/auth/register` - Register a new user
- `POST /api/auth/login` - Login a user
- `GET /api/auth/me` - Get current user
- `PUT /api/auth/updatedetails` - Update user details
- `PUT /api/auth/updatepassword` - Update user password

### Users
- `GET /api/users` - Get all users (admin only)
- `GET /api/users/:id` - Get single user (admin only)
- `POST /api/users` - Create user (admin only)
- `PUT /api/users/:id` - Update user (admin only)
- `DELETE /api/users/:id` - Delete user (admin only)
- `GET /api/users/profile/:id` - Get user profile

### Courses
- `GET /api/courses` - Get all courses
- `GET /api/courses/:id` - Get single course
- `POST /api/courses` - Create new course (instructor/admin only)
- `PUT /api/courses/:id` - Update course (instructor/admin only)
- `DELETE /api/courses/:id` - Delete course (instructor/admin only)
- `POST /api/courses/:id/enroll` - Enroll in a course
- `POST /api/courses/:id/ratings` - Rate a course

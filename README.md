Code Snippet Manager

This is a full-stack, "server-first" code snippet management application. It features a custom authentication system, collaborative "Spaces," nested folders, and a full-featured code editor.

The frontend is built with React (Vite) and the backend is a Node.js/Express server that uses Firestore as its database.

🚀 Tech Stack

Frontend:

Next JS

Backend:

Node.js

Express

MongoAtlas

Authentication:

100% Custom (No Firebase Auth)

bcrypt for password hashing.

jsonwebtoken (JWTs) for session management.

✨ Key Features

Custom Auth: Full user registration (POST /api/auth/register) and login (POST /api/auth/login). Passwords are hashed and stored in a users collection in Firestore.

Spaces (Workspaces): Users' work is organized into "Spaces." A "My Personal Space" is automatically created on sign-up.

Collaboration: Users can create new "Team Spaces" and invite collaborators by their email address.

File & Folder System: Full support for creating nested folders and files (code snippets) within any space.

Code Editor: A rich code editor (CodeMirror) that allows for real-time edits.

"Save" Functionality: File content is saved back to the database by calling the PUT /api/files/:id route.

Secure API: All data routes (/api/spaces, /api/files, etc.) are protected by a custom JWT authentication middleware.


⚡ How to Run

You must run two separate servers in two separate terminals.

1. Backend Server

Navigate to the backend:

cd backend

Install dependencies:

npm install


Run the server:

node server.js


Your backend is now running on http://localhost:8000.

2. Frontend Server

Open a new terminal.

Navigate to the frontend:

cd client


Install dependencies:

npm install


Run the server:

npm run dev


Your frontend is now running on http://localhost:3000.

🛠 API Endpoints (Postman)

These are the routes your backend server provides.

Auth (Public)

POST /api/auth/register

Body: { "email": "...", "password": "..." }

Action: Creates a user in the users collection (hashed pass) and creates their "My Personal Space."

POST /api/auth/login

Body: { "email": "...", "password": "..." }

Action: Checks password hash, returns a { "token": "..." }.

Users (Protected)

GET /api/users/me

Action: Uses your token to return your user data ({ uid, email }).

GET /api/users/search?email=...

Action: Finds a user by their email to get their UID.

Spaces (Protected)

GET /api/spaces

Action: Gets all spaces where your uid is in the members array.

POST /api/spaces

Body: { "name": "..." }

Action: Creates a new team space.

POST /api/spaces/:id/members

Body: { "newMemberUid": "..." }

Action: Adds a collaborator to a space.

Folders (Protected)

GET /api/folders?spaceId=...&parentId=...

Action: Gets all folders for a space (and parent folder).

POST /api/folders

Body: { "name": "...", "spaceId": "...", "parentId": "..." }

Action: Creates a new folder.

Files (Protected)

GET /api/files?spaceId=...&parentId=...

Action: Gets all files for a space (and parent folder).

POST /api/files

Body: { "title": "...", "content": "...", "spaceId": "..." }

Action: Creates a new file.

PUT /api/files/:id

Body: { "content": "..." }

Action: Saves your code by updating the file's content.

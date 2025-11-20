Spotify-Clone-Project

A Spotify Clone application made using the MERN Stack (MongoDB, Express.js, React.js, Node.js).

This project includes key features for music streaming, playlist creation, and secure user authentication.

Front-End Features
User Authentication

Sign-Up and Login: Users can create accounts and log in securely using passport-jwt for authentication and bcrypt for password hashing.

User Dashboard

Home Page: A simple and clean home page displayed after login.

Music Management

Upload Songs: Users can upload their favorite songs.

Create Playlist: Create personalized playlists.

Add to Playlist: Add uploaded songs to any playlist.

Music Discovery

Search Songs: Search for songs uploaded by other users.

Play Songs: Play music directly inside the browser.

Back-End Features
Authentication and Security

passport-jwt: Provides secure token-based authentication.

bcrypt: Safely hashes passwords before saving them.

Data Storage

Uses MongoDB Atlas for storing user accounts, songs, and playlists.

API Endpoints

User Management: Registration, login, and profile data.

Song Management: Song upload, storage, and retrieval.

Playlist Management: Create and modify playlists.

Getting Started
Prerequisites

Ensure the following is installed on your system:

Node.js v20.10.0

You can verify your Node and npm versions using:

node -v
npm -v

Installation

Follow the steps below:

Clone the Repository
git clone Spotify-Clone-using-MERN-Stack.git

Install Dependencies
cd SPOTIFY-CLONE-USING-MERN-STACK

cd spotify_clone_frontend
npm install

cd ..
cd spotify_clone_backend
npm install

Starting the Application
Start the Frontend
cd spotify_clone_frontend
npm run start

Start the Backend
cd spotify_clone_backend
node index.js

Configuration Setup

Before running the backend server, create a .env file inside the backend folder.

Steps:

Go to the backend folder.

Create a new file named .env.

Add the following content:

MONGO_PASSWORD=Your_Mongo_Password_Here
secretOrKey=Your_Secret_Key_Here
cloudinary_cloudName=Your_Cloudinary_CloudName_Here
cloudinary_upload_preset=Your_Cloudinary_Upload_Preset_Here
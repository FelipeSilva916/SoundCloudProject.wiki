SoundCloud gives the user the ability to:

 - [x] Create a free account.
 - [x] Log in as user or log in as 'demo' user.
 - [x] Successfully log out.
 - [x] Upload music files and image files.
 - [x] Create, read, upload, delete Songs (CRUD).
 - [x] Create, read, upload, delete Albums (CRUD).
 - [x] Use the search bar to search for Songs.
 
 ## Database Schema
 ![enter image description here](https://felipesoundcloudclone.s3.us-west-1.amazonaws.com/Screen+Shot+2022-07-15+at+5.46.56+PM.png)

 ## Implementation Timeline
**Phase 1: Database Schema & Sequelize Setup (1 Day)**
In this phase, I create possible database schemas for my associations. Once completed, I create models and migrations and seed my data for the base data of the application.

**Phase 2: Backend - Setup for User Authorization and API Routes (3 days)**
I create GET, POST, PUT, and DELETE routes for my application. Some routes require the user to be authorized, which will contain a middleware that checks for this. Specific routes will also contain custom validations to check for various errors.

**Phase 3: Front End - Authentication & Set-up (2 days)**
Create base routes for the application, that will be connected to the backend API routes

 1. Landing Page: login, Sign-up, Demo-user login.
 2. Home screen: Read all songs and albums, create songs, and log out the user.
 3. Songs page: Create, Read, Update and Delete Songs.
 4. Albums page: Create, Read, Update, and Delete Albums.
 5. If the session user id is the creator of the song and/or the album, the user has access to update or delete the song/album.


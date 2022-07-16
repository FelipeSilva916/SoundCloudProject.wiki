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

**Phase 4: Components (4 days)**
Created components to keep the navigation page organized and free of clutter. Each action of the site, for example, creating a song or deleting an album, has its own component in the src folder. 
The application uses [React H5 Audio Player](https://www.npmjs.com/package/react-h5-audio-player)  to play music. 

**Phase 5: Clean up**
Request that friends and classmates visit the application and try 'breaking it' to look for any mistakes or bugs. Spend time cleaning up spacing, changing pixels to em, and rem. Move divs around so that it makes more sense and is more user-friendly and intuitive. Add validations to fix uploading bugs.

**Phase 6: Deployment**
Deploy the application to Heroku, and repeat phase 5.
Once the website is free of bugs, reset the database to have a clean application running without any test songs or albums.

## Bonus Features (TBD):

 - [ ] Optimize search bar to search for albums and/or artists.
 - [ ] Comments (CRUD).
 - [ ] Playlists (CRUD).
 - [ ] User profile page.
 - [ ] Like songs/albums/playlists.
 - [ ] Follow other users.
 - [ ] Count of song plays.
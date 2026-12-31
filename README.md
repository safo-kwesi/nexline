# nexline
nexline a website built for people to know about the brand and  for reporting bugs and requesting softwares from the nexline team

## what it does
1. lets users report bugs in  any nexline owned software to the team
2. lets users request free softwares from the team
3. also counts the number of users that have visited the site since it was launched

## screenshots
<img width="1280" height="960" alt="WhatsApp Image 2026-11-22 at 03 18 01" src="https://github.com/user-attachments/assets/34ddb3b7-1523-428b-b4f5-90dd3c451fe8" />


<img width="540" height="1170" alt="WhatsApp Image 2026-11-22 at 03 28 23" src="https://github.com/user-attachments/assets/3e276e56-d08a-4794-9582-0c9c5317e237" />




## How to run it locally
## BACKEND
1. clone the  backend repo and install the dependencies
     `git clone https://github.com/safo-kwesi/nexline-backend.git`
     `cd nexline-backend`
     `npm install`
2. copy the .env.example and fill in the values
3. start the server with `npm start`
    the backend will be running on port 3000 default

## FRONTEND
1. clone the frontend repo
    `git clone https://github.com/safo-kwesi/nexline.git`
    `cd nexline`
2. Create a config.js file in the root with your local values:
    `const CONFIG = {API:'http://localhost:3000'}`
3. Open index.html in your browser 
         
         NOTE

The backend allows requests from localhost, 127.0.0.1, any *.vercel.app, any*.onrender.com, and the URL set in FROENTEND_ORIGIN in the backends's .env. When running locally, run your own backend instance so the site has an API to talk to.

## BUILT WITH
* HTML,CSS,JAVASCRIPT
* Express for backend and NeDB database

##  KNOWN LIMITATIONS
* Render free tier sleeps after some minutes of inactivity;
  for the backend to stay alive  a browser tab *has to be open
 * Admin login: the password is sent to /api/admin/login. The server checks it and returns a JWT, which the page keeps in memory and sends as "Authorization: Bearer <token>". It expires after 8 hours and is lost on refresh.
## STATUS
* Live - reports and requests are all being passed properly

## Repos
   * Backend Repo - https://github.com/safo-kwesi/nexline-backend
   * Frontend Repo - https://github.com/safo-kwesi/nexline

## Live Site
   https://nexline-ten.vercel.app

## Author
   Kwesi - https://github.com/safo-kwesi

## Contributing
See [CONTRIBUTING.md](CONTRIBUTING.md)for how to work on this project
# Directories : 
## ./api : 
* **`src/:`** This is where the application's source code resides. 
* **`src/config :`** This is where the application's configuration resides.
* **`src/helpers :`** This is where the application's helpers reside (functions that can be used in different components)
* **`src/middlewares :`** This is where the application's security middleware resides.
* **`src/validations :`** This is where the application's inputs validations reside.
* **`src/tests :`** This is where the application's tests resides.
* **`src/controllers/:`** Controllers handle the logic for your routes.  
* **`src/models/:`** Define your database schema and models.  
* **`src/routes/:`** Define your Express.js routes here.  
* **`server.js:`** Start your Express server here.  
* **`public/:`** Public assets like stylesheets, JavaScript files, images, and fonts.
* **`public/uploads:`** Images uploaded from the user.
* **`node_modules/:`** Node.js modules installed via npm.  
* **`package.json and package-lock.json:`** Manage your project's dependencies.  
* **`.gitignore:`** Ignore files and directories for version control.  
* **`Dockerfile :`** This is the file containing the blueprint for creating the images.
* **`.dockerignore :`** This is where you specify what folders or files should ignore when building images.
* **`.envExamples :`** This is the blueprint for creating .env file

## ./client :
* **`node_modules/:`** Node.js modules installed via npm.  
* **`public/:`** Contain main index.html file and public assets like stylesheets, JavaScript files, images, and fonts.
* **`src/:`** This is where your application's source code resides.
* **`src/components:`** Contain reusable components between pages.
* **`src/contexts:`** Contain contexts using react context API.
* **`src/guards:`** Contain guards for application security.
* **`src/pages:`** Contain main application component pages.
* **`src/utils:`** Contain reusable utilities.
* **`src/App.css:`** Contain components styling.
* **`src/App.js :`** The main component where the routes management resides.
* **`src/index.js :`** This file insert components on the html, and it's the file where you specify the REACT configuration.
* **`src/index.css :`** This is index.js styling file
* **`Dockerfile :`** This is the file containing the blueprint for creating the images.
* **`.dockerignore :`** This is where you specify what folders or files should ignore when building images.
* **`package.json and package-lock.json:`** Manage your project's dependencies.  

## ./
* **`conception/:`** This folder contain UML conception of the project.
* **`docker-composer.yml:`** This is the script for building images and running the containers.
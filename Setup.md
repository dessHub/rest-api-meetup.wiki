# Getting Started.

## Project structure.
 We will stick to **MVC** structure in order to make our code presentable and readable .
  
    -config/        -> Holds database configurations 
    -controllers/   -> App logic / methods
    -models/        -> Holds Database models
    -public/        -> Holds assets e.g css, images
    -views/         -> Templates
    -package.json   -> App dependencies 
    -server.js      -> Entry point of our app

So lets start by creating a project folder , lets called it **usermanager** . Inside the project folder lets initialize our app , run `npm init`. This command will prompt you to fill some details about the project , fill and press `enter` to continue. A file `package.json` will be generated. 

    `$ mkdir usermanager`
    `$ cd usermanager`
    `$ npm init`

Now lets create our `server.js` file inside our project root directory.
   
    `touch server.js`

Lets go ahead and fill update the our `server.js` file with the following code. **NB:** I will explain what the code does in a moment 

    `const express = require('express');
     const bodyParser = require('body-parser');
     const morgan  = require('morgan');
     const app = express();
     // const mongoose = require('mongoose');
     const router = require('./controllers/userController');
     
     // log every request to the console 
     app.use(morgan('dev'));
     
     //  parse application/json
     app.use(bodyParser.urlencoded({ extended: true }));
     app.use(bodyParser.json());
     const port = process.env.PORT || 8000;

     // all other code will go here 
     app.use(router);

    app.listen(port);
    console.log('REST API is runnning at ' + port);
`

 In our `package.json` file where specified that our main file (`"main": "server.js",`) is `server.js`. Therefore, node server will look for `server.js` to initialize or fire up the server. So lets look into serve.js

At the top we require/import the dependecies required by the app.

    `const express = require('express');
     const bodyParser = require('body-parser');
     const morgan    = require('morgan');
     const app = express();
     // const mongoose = require('mongoose'); // We commenting out this for now.
    `
Lets install the above packages with following command:

    `$ npm install express body-parser morgan ejs --save` 
 
After importing all the required packages , we now use morgan to log all our server activities on the console , assign `http port` and use `body-parser` to parse incoming  **JSON** data.  

     `// log every request to the console` 
     `app.use(morgan('dev'));`

     `app.use(bodyParser.urlencoded({ extended: true }));`
     `app.use(bodyParser.json());`
     `const port = process.env.PORT || 8000;`

Finally we start the server  

     `app.listen(port);`

### Next we look at **Controllers**

## User Controller

Our server now is ready to execute requests. We need methods to handle our api functionalities, which includes: 
1. Add user => `/adduser`
2. Retrieve users => `/users`
3. Retrieve one user => `/user:_id` 
4. Edit User  => `/edit:_id`
5. Delete User => `/delete:_id`

Create folder **controllers/** inside project root directory. Inside folder **controllers** add file `userController.js`.
If you are a lazy guy like me you can do this on the terminal:

    `$ mkdir controllers`
    `$ touch controllers/userController.js`


As usual we start by importing the necessary packages . Add the following at the top of `userController.js`.


 
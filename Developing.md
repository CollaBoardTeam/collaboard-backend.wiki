# Start developing
#### Project Structure
```
collaboard/
├── node_modules -> Contains all modules
├── coverage -> Contains code coverage reports
├── test -> Contains unit tests
├── src -> Contains source code
    ├── app 
        ├── html -> Contains html pages for test purposes
            └── index.html
        └── routes -> Contains API endpoints
            └── index.js
    ├── database -> Contains database configuration
        └── config.js
    ├── server.js -> Contains server configuration/implementation
    └── socket.js -> Contains socket configuration/implementation
├── .gitignore
├── .jshintignore
├── .jshintrc
├── .isntabul.yml
├── README.md
└── package.json
```

#### 1. Branch off from develop.
```
$ git checkout -b "myBranch" develop -> Create a new branch and branch of from develop
```
#### 2. Do your work
```
$ git commit "your commit message"
```
#### 3. When you're done, merge back into develop.
```
$ git checkout develop -> Switch to branch develop
$ git merge --no-ff "myBranch" -> Merge your branch to develop w/o fast forward
$ git branch -d "myBranch" -> Delete "myBranch" branch
```
#### 4. Now push your changes
```
$ git push origin develop
```

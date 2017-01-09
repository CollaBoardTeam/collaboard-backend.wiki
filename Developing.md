# Start developing
#### Project Structure
Collaboard is structured in two projects, one for the back-end and other for the front-end. The communication between these two layers is made through a REST API.

##### Back-End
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
            └── routesController -> endpoints logic
            └── routerSetup -> endpoints configuration
            └── routerAuth -> determines whether endpoints needs auth or not
    ├── authentication -> Contains auth logic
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

##### Front-End
```
collaboard/
├── node_modules -> Contains all modules
├── e2e-> Protactor end to end testing
├── src -> Contains source code
    ├── app 
        ├── app -> Application main component
        ├── home -> Home component
        ├── login -> Authentication component
        ├── register -> Registration component
        ├── toolbar -> Toolbar component
        ├── whiteboard -> Whiteboard component
        ├── api.config.ts -> API endpoints configuration
        ├── app.module.ts -> Application main module
        ├── index.ts -> Barrel to rollup exports from several ES2015 modules into a single convenient ES2015 module
        ├── rxjs-extensions.ts -> RxJS extensions import
        └── socket.service.ts -> Socket.io client API
    ├── assets-> Contains assets
    ├── environments -> Contains dev/prod environment configuration
    ├── favicon.ico -> Collaboard Icon
    ├── index.html -> Main application html page
    ├── main.ts-> Application bootstrap
    ├── polyfills.ts -> Angular 2 dependencies loaded before the app
    ├── styles.css -> Main css styles
    ├── test.ts -> Karma test runner
    ├── tsconfig.json -> Karma configuration
    └── typings.d.ts -> Global typings
├── .editorconfig
├── .gitignore
├── README.md
├── angular-cli.json
├── karma.conf.js
├── package.json
├── protractor.conf.js
├── tsd.json
└── tslint.json
```

## Setting up environment
1. Install NodeJS (https://nodejs.org/en/)
2. Install Angular CLI (https://cli.angular.io/)
3. Install MySQL (https://www.mysql.com/)
4. Install your most preferred IDE/Text Editor. We used Visual Studio Code (https://code.visualstudio.com/)
5. Install your most preferred SQL Editor. We used MySQL Workbench (http://www.mysql.com/products/workbench/)
6. After cloning the github project, don't forget to configure your SQL configurations into ```database/config.js```
7. Move on to [commands](https://github.com/CollaBoardTeam/collaboard-backend/wiki/Commands)

## Gitflow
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

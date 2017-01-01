As the developers of monPlan, we would like to welcome you and thank you as you take your time visiting this Wiki.

# Introduction
This is the API Server built on of Node.js used by monPlanR for server side logic. It is built on a `Node.js` stack for a modern and robust system. It has various packages such as `Express`. 

The API is not backwards-compatible, any application that uses the API must upgrade request and response handling must upgrade their code upon every MINOR (v0.x.0) release. 

# How our API works
The API is designed to be robust, broken down into smaller packages allowing it so that if it breaks, only the packages break. Heres how the directory layer looks like (as of v0.3.15-rc2)
```
|
|-- app
    |-- courses	
    |-- units
    |-- v0.2
    |-- specialisations
|-- auth	
|-- .gitignore
|-- LICENSE
|-- README.md
|-- package.json
|-- server.js
```


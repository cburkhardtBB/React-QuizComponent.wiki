## Configuration

### .env files
Files of type .env are simple configuration text files that are used to define variables you want to pass into your application's environment. This file needs something similar to a parser to make it work. The parser reads the variable definitions one-by-one and parses them to the environment. The primary use case for environment variables is to limit the need to modify and re-release an application due to changes in configuration data. 

### Overview
The current .env files have multiple values listed and only the necessary values should be uncommented. Environment variables, depending on how they are set, allow access control to different environments in the configuration such as UAT and PROD.

### Where to get the .env files you need
Request the .env file from one of the Project Leads.

### Project Quick Links
* [CGS Community Platform](#CGS-Community-Platform)
* [CGS Caulfield API Service](#Caulfield-API-Service)
* [CGS Frontend](#CGS-Frontend)

***

### CGS-Community-Platform
Repository Name: [**_cgs-community-platform_**](https://github.com/x-team/cgs-community-platform)

***

### Caulfield-API-Service
Repository Name: [**_cgs-caulfield-api_**](https://github.com/x-team/cgs-caulfield-api)

***

### CGS-Frontend
Repository Name: [**_cgs-caulfield-one-web_**](https://github.com/x-team/cgs-caulfield-one-web)

##### How to run `dev` environment locally:
Make sure that the following environment variables are uncommented. The .env file may also contain values for the UAT or other environments. The person who sends you the file may be working in a different environment than `dev` at the time you receive the .env, so make sure that the items below are uncommented (remove the # in the .env), and any similar property names are commented out.
```
REACT_APP_ENV=dev
REACT_APP_API_URI=http://localhost:4000
REACT_APP_API_HTTP_URI=http://localhost:4000
REACT_APP_API_WS_URI=ws://localhost:4000/subscriptions
```

##### How to run `UAT` environment:
Make sure that the following environment variables are uncommented AND that you comment out the localhost:4000 variables with the same name as shown above in the `dev` section. 
```
REACT_APP_ENV=dev
REACT_APP_API_HTTP_URI=https://life-api.cgs-uat.com
REACT_APP_API_WS_URI=ws://life-api.cgs-uat.com/subscriptions
```

There are more environmental variables listed in the .env you will receive from the project lead. One more important value you should ask about is the REACT_APP_API_TOKEN. This token changes when you are using `localhost` or when you are using `UAT` (life-api.cgs-uat.com). If this value is incorrect, you will run into errors when attempting to load the site.
```
REACT_APP_API_TOKEN
```

These last 2 environment variables should also be included in the .env you receive. If they are not shown, then add them:
```
CHOKIDAR_USEPOLLING=true
REACT_APP_MAINTENANCE_MODE=false
```

***

## Troubleshooting

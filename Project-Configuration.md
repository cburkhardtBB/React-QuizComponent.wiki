## Table of Contents
* [Project Configuration](#Project-Configuration)
* [Project Quick Links](#Project-Quick-Links)
    * [CGS Community Platform](#CGS-Community-Platform)
    * [CGS Caulfield API Service](#Caulfield-API-Service)
    * [CGS Frontend](#CGS-Frontend)
* [Project Start Order](#Start-Order)
* [User List](#User-List)
* [Troubleshooting](#Troubleshooting)

## Project Configuration

### .env files
Files of type .env are simple configuration text files that are used to define variables you want to pass into your application's environment. This file needs something similar to a parser to make it work. The parser reads the variable definitions one-by-one and parses them to the environment. The primary use case for environment variables is to limit the need to modify and re-release an application due to changes in configuration data. 

### Overview
The current .env files have multiple values listed and only the necessary values should be uncommented. Environment variables, depending on how they are set, allow access control to different environments in the configuration such as UAT and PROD.

### Where to get the .env files you need
You can start by creating an .env in each project from the root directory:

```bash
cp .env.example .env
```

Or, request the .env file from one of the Project Leads.

## Project Quick Links
* [CGS Community Platform](#CGS-Community-Platform)
* [CGS Caulfield API Service](#Caulfield-API-Service)
* [CGS Frontend](#CGS-Frontend)


### CGS-Community-Platform
Repository Name: [**_cgs-community-platform_**](https://github.com/x-team/cgs-community-platform)

Git Branch: `test`

_NOTE: Make sure you use `test` branch regardless of what the README says. The `dev` branch has been decommissioned on 03/30/2020 and will no longer work._  

**Important: An instance of this project needs to be running first before any other project is launched. The other projects listed here use CGS-Community-Platform (a.k.a Community API) to reach Sentral's API.**

#### Getting started
For the most part, you do not need to touch the .env file that you will get from the project lead. However, there are a couple things to check to make sure that this is configured correctly.

1. Make sure you have generated the `privateKey.pem` key as instructed in the README
```bash
yarn # install all dependencies
yarn pem:generate # run it once to generete the required privateKey.pem
```

2. `CGS_ACCESS_KEY` and `CGS_SECRET_KEY` need to be uncommented 
3. For local testing, make sure `PRISMA_ENDPOINT=http://localhost:4466` is uncommented 
4. The following values must match or redirects will not work when you login to the website:
```
REDIRECT_URL=http://localhost:3000/login
SKIP_REDIRECT=false
```
5. Sentral variables also need to be uncommented as follows:
```
SENTRAL_TENANT=******
SENTRAL_ENDPOINT=https://staging-sentral.caulfieldlife.com.au/restapi
SENTRAL_KEY=******************************** (get key from project lead)
```
***

### Caulfield-API-Service
Repository Name: [**_cgs-caulfield-api_**](https://github.com/x-team/cgs-caulfield-api)

Git Branch: `test`

_NOTE: Make sure you use `test` branch regardless of what the README says. The `dev` branch has been decommissioned on 03/30/2020 and will no longer work._ 

#### About this Service
The **_cgs-caulfield-api_** is an Integration Service that orchestrates information between providers. The providers are as follows:
- Sentral's API
- Webhook Queue: management for Sentral's webhook updates
- Cache
- Azure Graph API Client

The Services that use the information from Sentral are:
- CGS Community Platform: cgs-community-platform
- Links and Session Crawler

##### How to run `dev` environment locally:
1. Make sure that the SENTRAL_* staging values are not commented out. For example:
```
# STAGING
SENTRAL_KEY=******************************** (get key from project lead)
SENTRAL_ENDPOINT=https://staging-sentral.caulfieldlife.com.au/restapi
```

2. Make sure all other SENTRAL_* variables are commented out that are not being used
3. Make sure that XHQ DEVELOPMENT tokens are not commented out
```
XHQ_API_ACCESS_TOKEN=******************************** (get key from project lead)
XHQ_API_URL=https://dev.xhq-platform.com/graphql
```


***

### CGS-Frontend
Repository Name: [**_cgs-caulfield-one-web_**](https://github.com/x-team/cgs-caulfield-one-web)

Git Branch: `production`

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
#REACT_APP_API_URI=http://localhost:4000
#REACT_APP_API_HTTP_URI=http://localhost:4000
#REACT_APP_API_WS_URI=ws://localhost:4000/subscriptions

REACT_APP_ENV=dev
REACT_APP_API_HTTP_URI=https://life-api.cgs-uat.com
REACT_APP_API_WS_URI=ws://life-api.cgs-uat.com/subscriptions
```

There are more environmental variables listed in the .env you will receive from the project lead. One more important value you should ask about is the REACT_APP_API_TOKEN. This token changes when you are using `localhost` or when you are using `UAT` (life-api.cgs-uat.com). If this value is incorrect, you will run into errors when attempting to load the site.
```
REACT_APP_API_TOKEN
```

_NOTE: The REACT_APP_API_TOKEN that is currently shown in the .env for **cgs-caulfield-one-web** will not work. Reach out to a project lead for an updated token._

These last 2 environment variables should also be included in the .env you receive. If they are not shown, then add them:
```
CHOKIDAR_USEPOLLING=true
REACT_APP_MAINTENANCE_MODE=false
```

***

## Project Start Order 
Projects have to be started in specific order to work properly. The order is as follows:
1. CGS Community Platform: command: `yarn dev`
2. CGS Caulfield API Service: command: `yarn dev`
3. CGS Frontend (one-web): command: `npm run start`

Prior to running the projects above, make sure to go through the README's of each project and properly configure them. For example, you need to run `yarn` in the BE projects to install all dependencies. And you also need to update the schema from Sentral by running `yarn sentral:postman`, etc. Each project has its own dependencies that need to be met prior to launching or something will go wrong when you attempt to use the site. 

_**The start order is important because of the update process:**_
For example, CGS Caulfield API Service needs to pull the updated schema from CGS Community Platform. In order for that to happen, CGS Community Platform has to be running. 


## User List
In order to login to the Caulfield website after launching **cgs-caulfield-one-web**, you will need to use one of the users in the user list. This list contains usernames and passwords you can use to login to the website.

The User List can be found at the following location:
https://docs.google.com/spreadsheets/d/1ENrVyw3D9WP83NcKjVL_RSoupN4K-k-hxFSBQ9t0kXE/edit#gid=902357870

### User Emails
The list of test users has email addresses in the following format:
vqzw8gxd@caulfieldgs.vic.edu.au

The above address starts with **vqzw8gxd**. This combination of letters and numbers is Sentral's Contact Code ("externalId" internally) that is needed to access users information. This `externalId` is used on most requests to Sentral to find the member.

_Sentral is Australia's cloud-based school management platform used by more than 3,000 schools._


## Troubleshooting

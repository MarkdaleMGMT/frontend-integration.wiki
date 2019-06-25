# Introduction

The dashboard is a React app which can be accessed through server_ip_address/dashboard. Node.js acts as a web server to serve the React app. The entry point to the dashboard is through the node.js file "react_server.js". This file serves 3 routes from .\src\app\index.js which contains:

1. "/" - serves the React app's index.html file from the build folder and uses client side routing
2. "/frontend: - contains the APIs used in the React app and uses server side routing
3. "*" - catches all other requests if it does not match /frontend APIs and redirects back to the React app

Contents of the React app are optimized for production using **npm run build** by creating a **build** directory with all resources inside ./build/static directory. These files are served inside index.html as described by **1.** Therefore, if the user tries to access a path by directly entering the URL without first loading the static resources from **index.html** they will receive a "404" type response as the path does not yet exist. **3.** solves this problem by redirecting the request to serve index.html which enables client side routing again. 

Currently, client requests from the browser are first handled through NGINX and redirected according to the URI provided. The dashboard must be accessed [See NGINX configuration for more details.]

The back-end core server has to be set up before the front-end server can connect to it. [See the backend guide.](https://github.com/MarkdaleMGMT/transaction-methods/wiki)

# Project Architecture
![image](https://user-images.githubusercontent.com/8964380/52172435-f7c64d00-273c-11e9-8337-a92495ad6b07.png)


The application will have a single web-based interface which is connected to two back-end servers \(NodeJS\):

1. Front-end Server

* this contains all APIs required by the user interface \(e.g. authentication, signing up, etc ...\)
* running on port 3001

2. Core back-end server: 

* this contains all transaction related APIs \(transaction methods, getting trial balance,etc \)
* running on port 3000

These two servers will communicate with a single MySQL database 


# Setup Guide

This section contains the step-by-step guide to add the frontend server and dashboard to your previously installed Linux distribution.

1. [Set Up Dashboard](https://github.com/MarkdaleMGMT/frontend-integration/wiki/Set-Up-Dashboard)
2. **(only for live server)** [Setting Up a Mail Server](https://github.com/MarkdaleMGMT/transaction-methods/wiki/Setting-up-a-Mail-Server)



# Technical Documentation

Below are quick links for developers to refer to:

1. [Project Development & Git Workflow](https://github.com/MarkdaleMGMT/transaction-methods/wiki/Project-Development-&-Git-Workflow) **(must read)**
2. [API Documentation](https://documenter.getpostman.com/view/1176933/S17qR95n#d6326c1f-f061-4f1f-9930-e48228b26dba)
3. [Updating Project Code](https://github.com/MarkdaleMGMT/transaction-methods/wiki/Updating-Project-Code)
4. [Restore database from backups](https://github.com/MarkdaleMGMT/transaction-methods/wiki/Restoring-Database-from-Backups)
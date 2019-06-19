# Introduction
The backend core server has to be set up before the frontend server can connect to it. [See the backend guide.](https://github.com/MarkdaleMGMT/transaction-methods/wiki)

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
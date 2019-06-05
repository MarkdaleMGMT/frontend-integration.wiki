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
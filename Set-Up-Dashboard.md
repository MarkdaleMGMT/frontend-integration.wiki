### Installation

1. Connect via ssh into the remote instance by using your server credentials.

2. Change folder.
```
cd /var/www
```

Output:
```
root@your-server-instance:~# cd /var/www
root@your-server-instance:/var/www# 
```

3. Clone the repo.
```
git clone https://github.com/MarkdaleMGMT/frontend-integration.git
```

4. Check out the stable branch
```
git checkout feature-server
```

5. Change folder into the dashboard repo and install dependancies.
```
cd /var/www/frontend-integration
npm install
```

5. Run configuration scripts for nginx and databse.
```
npm run prep
```

Output:
```
root@your-server-instance:/var/www/frontend-integration# npm run prep

> login@0.1.0 prep /var/www/frontend-integration
> chmod u+x preproc.sh && chmod u+x nginx_react_config.sh && ./nginx_react_config.sh && chmod u+x mysql_config.sh && ./mysql_config.sh

Enter ip address: 
Enter server ip address: 
Enter password for mysql user 'app': 
```

6. Check if your updates have the correct syntax.
```
sudo nginx -t
```

Output:
```
root@your-server-instance:~# sudo nginx -t
nginx: [warn] server name "http://165.227.35.11/" has suspicious symbols in /etc/nginx/sites-enabled/default:46
nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
nginx: configuration file /etc/nginx/nginx.conf test is successful
root@your-server-instance:~# 
```

7. Restart NGINX.
```
sudo systemctl restart nginx
```

Output:
```
root@your-server-instance:~# sudo systemctl restart nginx
root@your-server-instance:~# 
```

8. Ensure that the server is configured to run on port 3001, this can be verified by looking at the port variable in react_server.js file

```
nano react_server.js
```

Look for:
```
//react_server.js
const port = 3001 // port
```

9. Start the node server using pm2.

```text
pm2 start react_server.js
```

10. View the logs for the front-end server.

```text
pm2 log react_server.js
```

Sample output. The front-end server is running on port 3001

![image](https://user-images.githubusercontent.com/8964380/52172049-a5356280-2735-11e9-86e6-8db89b814537.png)

To view the status of the running servers type the following command 

```text
pm2 status
```
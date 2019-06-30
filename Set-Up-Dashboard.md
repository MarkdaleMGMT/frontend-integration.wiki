### Installation

1. Connect via ssh into the remote instance by using your server credentials.

2. Upgrade memory in Ubuntu. Enter the commands one at a time:
```
sudo fallocate -l 1G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
sudo swapon --show
sudo cp /etc/fstab /etc/fstab.bak
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
sudo sysctl vm.swappiness=10
echo 'vm.swappiness=10' | sudo tee -a /etc/sysctl.conf
sudo sysctl vm.vfs_cache_pressure=50
echo 'vm.vfs_cache_pressure=50' | sudo tee -a /etc/sysctl.conf
```

3. Change folder.
```
cd /var/www
```

Output:
```
root@your-server-instance:~# cd /var/www
root@your-server-instance:/var/www# 
```

4. Clone the repo.
```
git clone https://github.com/MarkdaleMGMT/frontend-integration.git
```

5. Change directory to the repo and checkout the stable branch:
```
cd frontend-integration
git checkout feature-dashboard
```

Output:
```
root@your-server-instance:/var/www# cd frontend-integration
root@your-server-instance:/var/www/frontend-integration#
root@your-server-instance:/var/www/frontend-integration# git checkout feature-dashboard
Switched to branch 'feature-dashboard'
Your branch is up to date with 'origin/feature-dashboard'.
```

6. Update npm to the latest version and Install dependencies.
```
sudo npm install npm@latest --save
npm install
```

7. Run configuration scripts for nginx and database.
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

8. Optimize production build:
```
npm run build
```

9. Check if your updates have the correct syntax.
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

10. Restart NGINX.
```
sudo systemctl restart nginx
```

Output:
```
root@your-server-instance:~# sudo systemctl restart nginx
root@your-server-instance:~# 
```
11. Ensure that the server is configured to run on port 3001, this can be verified by looking at the port variable in react_server.js file

```
nano react_server.js
```

Look for:
```
//react_server.js
const port = 3001 // port
```

12. Start the node server using pm2.

```text
pm2 start react_server.js
```

13. View the logs for the front-end server.

```text
pm2 log react_server.js
```

Sample output. The front-end server is running on port 3001

![image](https://user-images.githubusercontent.com/8964380/52172049-a5356280-2735-11e9-86e6-8db89b814537.png)

To view the status of the running servers type the following command 

```text
pm2 status
```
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

6. Clear npm cache to install the latest version required for react. This ensures that new npm version does not conflict with the older version that was previously installed.
```
npm cache clear
```

Output:
```
root@your-server:/var/www/frontend-integration# npm cache clear
root@your-server:/var/www/frontend-integration#
```

7. Update npm to the latest version. This will take awhile.
```
sudo npm install npm@latest --save
```

Sample Output:
```
...
...
...
+ npm@6.9.2
added 1918 packages from 1524 contributors and audited 901495 packages in 69.634s
found 12 high severity vulnerabilities
  run `npm audit fix` to fix them, or `npm audit` for details
root@your-server:/var/www/frontend-integration#
```

8. Install node_modules and remove vulnerabilities from older versions.
```
npm install
```

Sample Output:
```
...
...
...
npm WARN In npm@6.9.2 replacing bundled version of fs-write-stream-atomic with fs-write-stream-atomic@1.0.10
npm WARN In npm@6.9.2 replacing bundled version of parallel-transform with parallel-transform@1.1.0
npm WARN In npm@6.9.2 replacing bundled version of stream-iterate with stream-iterate@1.2.0
npm WARN In npm@6.9.2 replacing bundled version of through2 with through2@2.0.3
npm WARN In npm@6.9.2 replacing bundled version of normalize-package-data with normalize-package-data@2.5.0
root@your-server:/var/www/frontend-integration#
```

9. Run configuration scripts for nginx and database.
```
npm run prep
```

Output:
```
root@your-server:/var/www/frontend-integration# npm run prep

> login@0.1.0 prep /var/www/frontend-integration
> chmod u+x preproc.sh && ./preproc.sh

Enter server ip address with format eg. xxx.xxx.xxx.xx: 
Enter password for mysql user 'app':
Your ip_address and password entered:                   and                       Is this corrrect? Enter 'y' or 'n': y
root@your-server:/var/www/frontend-integration#
```

10. Optimize production build:
```
npm run build
```

Output:
```
Creating an optimized production build...
Compiled successfully.

File sizes after gzip:

  49.83 KB  build/static/js/2.1603608d.chunk.js
  3.24 KB   build/static/js/main.e6075e23.chunk.js
  959 B     build/static/css/main.beed97e8.chunk.css
  762 B     build/static/js/runtime~main.a8a9905a.js

The project was built assuming it is hosted at the server root.
You can control this with the homepage field in your package.json.
For example, add this to build it for GitHub Pages:

  "homepage" : "http://myname.github.io/myapp",

The build folder is ready to be deployed.
You may serve it with a static server:

  npm install -g serve
  serve -s build

Find out more about deployment here:

  https://bit.ly/CRA-deploy

root@your-server-instance:/var/www/frontend-integration#
```

11. Check if your updates have the correct syntax.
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

12. Restart NGINX.
```
sudo systemctl restart nginx
```

Output:
```
root@your-server-instance:~# sudo systemctl restart nginx
root@your-server-instance:~# 
```
13. Ensure that the server is configured to run on port 3001, this can be verified by looking at the port variable in react_server.js file

```
nano react_server.js
```

Look for:
```
//react_server.js
const port = 3001 // port
```

14. Start the node server using pm2.

```text
pm2 start react_server.js
```

You can now view the dashboard by entering your **ip_address/dashboard** in your browser.
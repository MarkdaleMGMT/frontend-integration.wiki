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

5. Run script to configure NGINX.
```

```

Output:

![image](https://user-images.githubusercontent.com/41525363/59767030-7563a300-926f-11e9-8ee3-c1b9005402fb.png)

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

### Installing the dashboard

1. Change folder into the dashboard repo and install dependancies.
```
cd /var/www/frontend-integration
npm install
```

2. Connect the dashboard server to the database.
```
sudo nano mysql.js
```
Then in the text editor replace the host field with your **server ip**, replace the user field with the mySQL username you created (normally **app**), replace the password field with your mySQL password, and replace the database field with the database name (normally **live**). 
> Note: For _all fields_ mentioned above **besides** the host field, ensure there are quotations marks around the value you input. i.e the username looks like username: 'app'

Then press **control + x** to save and leave the text editor.


3. Ensure that the server is configured to run on port 3001, this can be verified by looking at the port variable in react_server.js file

```
nano react_server.js
```

Look for:
```
//react_server.js
const port = 3001 // port
```

4. Start the node server using pm2.

```text
pm2 start react_server.js
```

5. View the logs for the front-end server.

```text
pm2 log react_server.js
```

Sample output. The front-end server is running on port 3001

![image](https://user-images.githubusercontent.com/8964380/52172049-a5356280-2735-11e9-86e6-8db89b814537.png)

To view the status of the running servers type the following command 

```text
pm2 status
```
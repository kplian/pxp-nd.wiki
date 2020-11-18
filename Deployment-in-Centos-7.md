These are the steps you need to follow to deploy a pxp-nd application in a centos 7 server:

### * Install node

`sudo su`

`sudo yum clean all`

`sudo yum makecache fast`

`sudo yum install -y gcc-c++ make`

`curl -sL https://rpm.nodesource.com/setup_12.x | sudo -E bash -`

`sudo yum install -y nodejs`

`node -v `

### * Install pm2

`sudo npm install pm2@latest -g`

### * Install Nginx

`sudo yum -y install epel-release`

`sudo yum install -y nginx`

`sudo systemctl start nginx`

`sudo systemctl enable nginx`

### * Extra commands Nginx

for review if all setup is ok!

`sudo nginx -t` 

restart Nginx

`sudo systemctl restart nginx`

another way for restart Nginx

`service nginx restart` 

### * Clone Repository pxp-nd

You need to have already installed Git

`git clone https://github.com/kplian/pxp-nd.git`

### * Selinux
now you need to give permission for selinux

`chcon -Rv --type=httpd_sys_rw_content_t /your_path/pxp-nd`

`setsebool -P httpd_can_network_connect_db=1`

`setsebool -P httpd_can_network_connect 1`

### * nginx Server Blocks (virtual host)

this example is for public a pxp-ui project

`vim /etc/nginx/conf.d/example.kplian.com.conf`

```javascript
server {
        listen 80;
        root /your_path/favio_example;
        index index.html;
        server_name example.kplian.com;

        location / {
                try_files $uri $uri/ /index.html?$args;
        }
}         
```

this example is for public a pxp-nd with load balancing

```javascript
upstream pxp-backend {
        server localhost:3200;
}
server {
        listen 80;
        server_name pxp-nd.kplian.com;
        location / {
                proxy_pass http://pxp-backend;
proxy_buffering off;
        }
}
```

for better performance add this part into your config of http {} in nginx.conf

`vim /etc/nginx/nginx.conf`

```javascript
    gzip on;
    gzip_http_version 1.1;
    gzip_vary on;
    gzip_comp_level 6;
    gzip_proxied any;
    gzip_types text/plain text/css application/json application/x-javascript text/xml application/xml application/xml+rss text/javascript application/javascript text/x-js;
    gzip_buffers 16 8k;
    gzip_disable "MSIE [1-6].(?!.*SV1)";
```









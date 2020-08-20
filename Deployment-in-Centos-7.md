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
`sudo nginx -t` for review if all setup is ok!

`sudo systemctl restart nginx` //restart Nginx

`service nginx restart` //another way for restart Nginx

### * Clone Repository pxp-nd

You need to have already installed Git

`git clone https://github.com/kplian/pxp-nd.git`

now you need to give permission for selinux

`chcon -Rv --type=httpd_sys_rw_content_t /your_path/pxp-nd`

`setsebool -P httpd_can_network_connect_db=1`

`setsebool -P httpd_can_network_connect 1`






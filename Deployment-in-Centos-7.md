These are the steps you need to follow to deploy a pxp-nd application in a centos 7 server:

### * Install node

`sudo su`

`sudo yum clean all`

`sudo yum makecache fast`

`sudo yum install -y gcc-c++ make`

`curl -sL https://rpm.nodesource.com/setup_12.x | sudo -E bash -`

`sudo yum install -y nodejs`

`node -v `


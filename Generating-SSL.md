# Assumptions
* Using [letsencrypt](https://letsencrypt.org/)
* Assuming you have assigned elastic IP on aws

# Steps
* Create a new instance in aws and assign elastic Ip to new instance , we want to use this to generate the ssl certs

* SSH onto machine and change to root: sudo su
* install git : apt-get install git 
* git clone letsencrypt : git clone https://github.com/letsencrypt/letsencrypt
* You should have a letsencrypt folder, cd into folder
* then run : user@webserver:~$ ./letsencrypt-auto certonly --standalone --email admin@msgmatch.com -d msgmatch.com -d www.msgmatch.com
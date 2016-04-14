# Steps
* Fire up instance / server on ec2
* Add ec2 instance 
* SSH onto machine (if you've used ubuntu , default user is ubuntu). You should have the PEM key.
* Install git inside machine
* Git clone repo into /var/www , this is default place to host website
* Install web server (nginx) `apt-get update` before installing then `apt-get install nginx`
* Update security group for instance in aws to allow traffic
    * Inbound : http , https, icmp, ssh (anywhere)
    * Outbound: all
* Check it works by going to public IP and viewing the nginx default page
* Edit nginx config file to point to your website
* Try vim /etc/nginx/nginx.conf , read the code
* For Ubuntu you will need to update the sites-enabled (you can see this from the nginx.conf file)
`/etc/nginx/sites-enabled (for ubuntu)`
* Update file default file root /etc/nginx/sites-enabled/default 
* vim default 
* Look for root variable and change to var/www
* save in vim 
* restart nginix , in ubuntu it is `sudo service restart nginx`

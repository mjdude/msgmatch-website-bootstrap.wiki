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
* Agree to the terms and you should see the following output : 

> IMPORTANT NOTES:
>  - Congratulations! Your certificate and chain have been saved at
>    /etc/letsencrypt/live/msgmatch.com/fullchain.pem. Your cert will
>    expire on 2016-07-18. To obtain a new version of the certificate in
>    the future, simply run Let's Encrypt again.
>  - If you lose your account credentials, you can recover through
>    e-mails sent to admin@msgmatch.com.
>  - Your account credentials have been saved in your Let's Encrypt
>    configuration directory at /etc/letsencrypt. You should make a
>    secure backup of this folder now. This configuration directory will
>    also contain certificates and private keys obtained by Let's
>    Encrypt so making regular backups of this folder is ideal.
>  - If you like Let's Encrypt, please consider supporting our work by:

>    Donating to ISRG / Let's Encrypt:   https://letsencrypt.org/donate
>    Donating to EFF:                    https://eff.org/donate-le

* Move to folder with certs : cd /etc/letsencrypt/live/msgmatch.com/
* Copy privkey.pem and fullchain.pem , you can do this by "cat fullchain" and copying contents into text editor
* Add the ssl certs to your repo 
* Rename fullchain to server.cert (this is optional)
* Rename privkey.pem to server.key (this is optional)
* Re-assign the ip to the main instance
* Update the repo 
* Update nginx in cd /etc/nginx/ . You have multiple options.
    * you can put all the updates in nginx.conf
    * or you can follow the guide below and put the changes in /etc/nginx/sites-avaliable/default
* Use this guide to update: [LetsEncrypt & Nginx ](https://www.digitalocean.com/community/tutorials/how-to-secure-nginx-with-let-s-encrypt-on-ubuntu-14-04)
* Testart nginx with `$service nginx reload` , if there are any problems you can debug nginx with `$nginx -t`
* Test that it works in chrome
* Now destroy the temp instance in aws if it does work
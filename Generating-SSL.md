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

* move to folder with certs : cd /etc/letsencrypt/live/msgmatch.com/
* copy privkey.pem and fullchain.pem , you can do this by "cat fullchain" and copying contents into text editor
* Add the ssl certs to your repo 
* rename fullchain to server.cert
* rename privkey.pem to server.key
* re assign the ip to the main instance
* Update the repo 
* update nginx in cd /etc/nginx/ 
* use this guide to update: [LetsEncrypt & Nginx ](https://www.digitalocean.com/community/tutorials/how-to-secure-nginx-with-let-s-encrypt-on-ubuntu-14-04)
* restart nginx
* test that it works in chrome
* then destroy the temp instance in aws if it does work
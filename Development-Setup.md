Currently only Linux and Mac are supported!
# Tools Setup
* Install Maven
* Install Eclipse
* Install [PTI](http://www.phpsrc.org/projects/pti/wiki/Installation) for Eclipse
* Install MySQL and commandline tools
* Install Apache 

# Environment Setup
* Setup MySQL schema 'oc_testing' with user 'oc_testing' and password as password
* Apache root is /var/www
* Checkout project
* Change to dev folder and run setupDevEnv.sh:

```martins-mbp:owncloud mreinhardt$ ./environment/setupDevEnv.sh```

After a while you should see a sudo password prompt:

```Setting up apache and db ....
Using OwnCloud 6 and Roundcube 1.0 as default
Password:```

The output should be something like this:
```
  ==> Preparing OwnCloud DB
  ==> Preparing MySQL DB
Warning: Using a password on the command line interface can be insecure.
  ==> Setting up MySQL DB
  	owncloud:  
Warning: Using a password on the command line interface can be insecure.
Warning: Using a password on the command line interface can be insecure.
  	roundcube:  
Warning: Using a password on the command line interface can be insecure.
  ==> Done with setup of test environment
 ============================================== 

Setting up apache and db done.

Martins-MacBook-Pro:owncloud mreinhardt$```
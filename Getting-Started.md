This is a list of steps to take to get started on the project:

1. Clone the repository
2. Install [nodejs](https://nodejs.org/en/) for your platform
3. Install [mongodb](https://www.mongodb.com/download-center/community)
4. run `npm install` to download all the dependancies
5. stop git from tracking the config file changes `git update-index --assume-unchanged config.ini`
6. generate RSA keys for running the tests

Mac or Linux or windows from `git-bash` or the linux sub system:

`openssl genrsa -out test/private.rsa 4096` 

`openssl rsa -in test/private.rsa -pubout > test/public.pem`

7. Create the mongo database user

Mac or Linux: `mongo`

Windows: `c:\Program\ Files/MongoDB/Server/4.0/bin/mongo.exe`

Then:

```
use socis;
 db.createUser({
   user: "socisUser",
   pwd: "socisPassword",
   roles: [{
     role: "readWrite",
     db: "socis"
   }]
 });

// the testing db account
use mocha_test;
 db.createUser({
   user: "testUser",
   pwd: "testPassword",
   roles: [{
     role: "readWrite",
     db: "mocha_test"
   }]
 });
```

8. Set the `aud` value in the `config.ini` file to the google client id


voila now you can run the website!


# Heroku

## Pushing And Deployment

## Environment Variables
The following outlines some environment variables that are used. The default is what is the default when running locally using docker. However, the current production site variables will already be set. This section should give an outline of what each variable is. One can check the variables by going to Settings -> Reveal Config Vars on the Heroku Dashboard.

### MLSB Platform Environment Variables
**ADMIN(default=admin)**: the admin username that is used to log into the admin site. The admin site is used to updates to the league.

**PASSWORD(default=password)**: the admin password that is used to log into the admin site

**DATABASE_URL(default=postgresql://$ADMIN:$PASSWORD@postgres:5432/mlsb)**: the database URL to connect to.

**KIK(default=kik)**: the Kik username that is used to access the Kik APIs. Currently, the Facebook bot uses some of these APIs.

**KIKPW(default=password)**: the Kik password that is used to access the Kik APIs.

**SECRET_KEY(default=secret)**: a secret key that is used by Flask

**REDIS_URL(default=redis://redis:6379/1)**: the redis URL to connect to. The redis database is used for caching.

### MLSB-Bot Environment Variables
The following are the Environemtn variables used for the Facebook bot.

**PAGE_ACCESS_TOKEN(set by Facebook)**: the page access token.

**VERIFY_TOKEN(set by Facebook)**: the verify token.

Both of the above tokens are used by Facebook to confirm it is communicating with the bot and that your bot is communicating with Facebook.

**ADMIN(default=admin)**: the admin username that is used to access certain APIs.

**PASSWORD(default=password)**: the admin password that is used to access certain APIs.

**LOCAL(default=TRUE)**: whether the facebook bot is running locally or not.

**DBNAME(default=mongo)**: the name of the mongo database.

**DBPW(default=password)**: the database password.

**DBUSER(default=user)**: the username of a user on the database.

**MONGODB_URL(default=mongodb://mongodb:27017/rest)**: the URI of the mongodb database to connect to.

**PLATFORM(default=http://localhost:8080)**: the MLSB platform to connect to.

**URI(default=mongodb://$DBUSER:$DBPW@mongodb:27017/$DBNAME)**: the URI of the mongodb database to connect to.

## Accessing the Database

# Initial Setup with No Docker

***
## Things to Install
**[Python 3](https://www.python.org/downloads/)**

**[Redis](https://redis.io/topics/quickstart)**

**[Postgres](http://www.postgresqltutorial.com/install-postgresql/)**

**Flask and Dependencies**
`pip install -r requirements.txt`

**[Memcache](https://www.digitalocean.com/community/tutorials/how-to-install-and-secure-memcached-on-ubuntu-16-04)**: this is tough to figure out on windows and is only needed if not using redis. Pylibmc is not needed if just using redis and can be removed from requirements.txt.

***
## Launching the application
1. Initialize the postgres service and create a database.
2. Initialize the redis service.
3. Set the appropriate [environment variables](Heroku) to their specific values.
4. Create the database tables by `python initDB.py`
5. Launch the app by `python runserver.py`



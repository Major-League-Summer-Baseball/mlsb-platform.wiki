# Initial Setup with No Docker

***
## Things to Install
**[Python 3](https://www.python.org/downloads/)**

**Flask and Dependencies**
`pip install -r requirements.txt`

### Optional
**[Redis](https://redis.io/topics/quickstart)**

**[Postgres](http://www.postgresqltutorial.com/install-postgresql/)**

Redis is optional since can just use a simple cache when running the app locally. Additionally, Postgres is optional since for the DATABASE_URL can just specify 
***
## Launching the application
### optional Steps
1. Initialize the postgres service and create a database.
2. Initialize the redis service.

### Mandatory Steps
1. Set the appropriate [environment variables](Heroku) to their specific values.
2. Create the database tables by `python initDB.py`
3. Launch the app by `python runserver.py`



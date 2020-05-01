# Foreword
The following guide presents how to set up your own Exeris server. The actual game server is set up on Debian and this manual assumes you use Debian/Ubuntu. It's also necessary to have some basic knowledge about system administration and have the root access.


# Things you need
Exeris requires quite new versions of the software. It will most likely work on versions newer than the one specified:
 - python 3.4
 - pip for python3
 - virtualenv for python 3
 - PostgreSQL 9.4 (JSONB support needed)
 - PostGIS 2.1
 - Redis (tested on 3.0)
 - Yarn


# Prepare the code
First of all you need to get the repo:
```
git clone https://github.com/alchrabas/exeris.git
```
Then enter the directory exeris/ to be in the project's root. It's not necessary to use a virtual environment, but I strongly encourage to do it to avoid problems with dependencies.
```
cd exeris
virtualenv3 VENV_NAME
. ./VENV_NAME/bin/activate
```
Now install the dependencies. Sometimes the process fails and it's necessary to try again ;)
```
python3 setup.py install
```


## Create a Postgres database
We'll assume that PostgreSQL user for Exeris is "exeris_user", while password is "ala123" and the database for exeris is called "exeris_test".

Login to to the Postgres with an user having privileges to create users and databases. Most likely it's called postgres and that's what I'll assume there.
```
postgres=# CREATE USER exeris_user PASSWORD 'ala123';
postgres=# CREATE DATABASE exeris_test;
postgres=# GRANT ALL PRIVILEGES ON DATABASE exeris_test TO exeris_user;
postgres=# \c exeris_test
exeris_test=# CREATE EXTENSION postgis;
```


## Configuration
Then enter the directory and set up your own config file. The default configuration is located in `exeris/config/default_config.py`. Most of default options will suffice, but you still need to create an own file at least to specify the correct database path.
Create the new python file in exeris/config/, In this manual I'll use name `my_config.py`.
Open this file in your favourite text editor (e.g. vim) and paste the following code:
```
SQLALCHEMY_DATABASE_URI_BASE = "postgresql://exeris_user:ala123@localhost/"
SQLALCHEMY_DATABASE_NAME = "exeris_test"
SQLALCHEMY_DATABASE_URI = SQLALCHEMY_DATABASE_URI_BASE + SQLALCHEMY_DATABASE_NAME
SOCKETIO_REDIS_DATABASE_URI = "redis://localhost:6379/1"
REDIS_URL = "redis://localhost:6379/1"
DEBUG = True
```
Only values you want to overwrite need to be specified in your config, so there's no need to copy something from default_config.py in order to keep it unchanged.
`DEBUG = True` makes it easier to find errors when anything breaks, but **IT'S EXTREMELY DANGEROUS** to have it enabled when the game server is accessible from the web. Keep it enabled only for local tests.
If you have some other services using Redis then make sure to select the database number which is not used by anything else.

Now set up the environment variable to point to the new config. It can be absolute or relative to exeris/exeris/ directory.
```
export EXERIS_CONFIG_PATH=config/my_config.py
```

You should now be able to run the server:
```
python3 run.py
```
The game should now be available in your browser on address 127.0.0.1:5000

It's enough to have the game working, but there are still a few additional things that can be changed.


# Logging configuration
The default logging configuration will save logs in exeris/exeris.log, which may not be what you want. To change it, you need to copy the default config file located in: *exeris/exeris/config/default_logging_config.json*
For example it can be copied to */home/someuser/my_logging_config.json*
So you need to add the following line to the server configuration:
```
LOGGER_CONFIG_PATH = "/home/someuser/my_logging_config.json"
```

Now you can alter the logging configuration. The used format is the default for Python logging module represented in JSON.
Let's say we want to put logs into file */var/log/exeris.log* and set logging level of modules `sqlalchemy_json_mutable` and `exeris.core.general` to `INFO`. You just need to change 'filename' for file handler and add a few lines to key "loggers":
```
{
  "version": 1,
  ...
  "handlers": {
  ...
    "log_file_handler": {
      "class": "logging.handlers.WatchedFileHandler",
      "formatter": "standard",
      "filename": "/var/log/exeris.log",
      "mode": "a",
      "encoding": "utf-8",
      "level": "INFO"
    }
  },
  "root": {
    ...
  },
  "loggers": {
    "sqlalchemy_json_mutable": {
      "level": "INFO"
    },
    "exeris.core.general": {
      "level": "INFO"
    }
  }
}
```
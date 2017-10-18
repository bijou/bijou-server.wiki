Configuration is done via a YAML file and/or command line arguments.

## Config file
By default, bijou-server will look for **config.yaml** in the same directory that it is run from. Otherwise, using the **--config** argument to specify a file will also work.

### log
* **level**
  * off - no logging whatsoever
  * debug - log _everything_
  * info - log most things, recommended
  * warn - only log warnings and errors
  * error - only log errors
* **file** - path to the log file, note that no rotation is done and this file can fill up quite quickly

### db
* **url** - Connection string containing all relevant info for connecting to a database, for more information see [SQLAlchemy's Documentation on Database URLs](http://docs.sqlalchemy.org/en/latest/core/engines.html#database-urls)

### jobs
* **broker** - Broker URL to RabbitMQ server. This will typically take the form of "amqp://localhost"

### plugins
Plugins are defined as an array and are formatted to support a number of different options. All plugins (aside from local directories) are considered git repositories, therefore regardless of where they are hosted the rules for branches, tags, and commits are all the same.

> Plugins hosted on GitHub do not need the full url to their, just the repository owner and name separated by a "/".


## Command Line Arguments
The arguments will override any values defined in a config file. They all follow the rule of "--[group]-[property]" and correspond to the matching property. For the sake of convenience they are all listed below.

* --log-level
* --log-file
* --db-url
* --db-host
* --db-port
* --db-user
* --db-pass
* --jobs-broker

## Example
```yaml
log:
    level: debug

db:
    url: "sqlite://:memory:"
```

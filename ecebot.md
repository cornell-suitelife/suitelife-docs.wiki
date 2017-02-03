Ecebot
====

Ecebot is a modular slack bot written in ruby using the `slack-ruby-client` gem. Its GitHub page can be found [here](https://github.com/slack-ruby/slack-ruby-client).

Setting up Postgres
----
The bot utilizes a postgres database. You will need to download and install postgres:

    sudo apt-get update
    sudo apt-get install postgresql postgresql-contrib

Next, run the `psql` command, this will allow you to execute queries directly:

    sudo su - postgres
    psql

Now create a user, the desired database, and give the user access to that database (ideally, this user corresponds to an already existing unix user):

    CREATE USER <user> WITH PASSWORD '<password>';
    CREATE DATABASE <db_name>;
    GRANT ALL PRIVILEGES ON DATABASE <db_name> to <user>;

To leave psql, type `\q`
    
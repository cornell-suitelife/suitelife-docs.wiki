# Ecebot

Ecebot is a modular slack bot written in ruby using the `slack-ruby-client` gem. Its GitHub page can be found [here](https://github.com/slack-ruby/slack-ruby-client).

## Setting up Postgres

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
    
## Setting up the bot

Install ruby if you haven't already: `\curl -sSL https://get.rvm.io | bash -s stable --ruby`

Once ruby is installed, install the bundler gem: `gem install bundler`

Then, run `bundle install` to install the necessary gems

Setting up environment variables:
The bot uses DATABASE_USER, DATABASE_PASS, and DATABASE_NAME to connect to the postgres database. It might be best to set these variables in a script that also launches the bot. The bot will connect to slack through the SLACK_API_KEY environment variable.

Initializing the database: run `rake db:schema:load` to initialize the necessary tables. (Make sure the environment variables are set!)

Running the bot: `foreman start`

Quick boot script:

    export SLACK_API_KEY=<API_KEY>
    export DATABASE_USER=<USERNAME>
    export DATABASE_PASS=<PASSWORD>
    export DATABASE_NAME=<DB_NAME>
    foreman start


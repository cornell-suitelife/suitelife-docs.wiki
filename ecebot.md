Ecebot
====

Ecebot is a modular slack bot written in ruby using the `slack-ruby-client` gem. Its GitHub page can be found [here](https://github.com/slack-ruby/slack-ruby-client).

Setting up the Environment
----
The bot utilizes a postgres database. You will need to download and install postgres:

    sudo apt-get update
    sudo apt-get install postgresql postgresql-contrib

Next, run the `psql` command, this will allow you to execute queries directly:

    sudo su - postgres
    psql


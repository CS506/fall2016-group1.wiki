On this page:

* [Blueprint.js installation](#blueprintjs-installation)
* [Mocha](#mocha)
* [Installing Node.js dependencies](#installing-nodejs-dependencies)
* [Other notes](#other-notes)

---

# Blueprint.js installation

These steps will get you up and running with the Blueprint.js project.

1. Install `nodejs` and `npm` (https://www.digitalocean.com/community/tutorials/how-to-install-node-js-on-an-ubuntu-14-04-server):

        sudo apt-get update
        sudo apt-get install nodejs
        sudo apt-get install npm

2.  Update `npm` to the most recent version:

        npm install npm@latest -g

3. Exit the current terminal process and start a new one.

5. (At this point, the `npm` command will probably not be found.) Create soft link:

        sudo ln -s /usr/bin/nodejs /usr/bin/node

6. Update `nodejs` (http://askubuntu.com/questions/695155/node-nodejs-have-different-version):

        sudo npm cache clean -f
        sudo npm install -g n
        sudo n stable

7. Install Blueprint.js CLI (https://github.com/onehilltech/blueprint-cli). **This step is unnecessary if you are using an existing project (e.g. if you downloaded our most recent repo).**

        npm install -g @onehilltech/blueprint-cli

8. Use Blueprint.js to create a project (https://github.com/onehilltech/blueprint-cli):

        blueprint new -n buckchat

1. Skip down to **"MongoDB installation and startup"** to install MongoDB. Starting the application won't work unless a database instance is running.

9. Start the application (from within the `buckchat` directory):

        node ./app

1. View the application at [http://localhost:5000/helloworld](http://localhost:5000/helloworld).


## MongoDB installation and startup

1. Install MongoDB Community Edition for Ubuntu: https://docs.mongodb.com/manual/tutorial/install-mongodb-on-ubuntu/

1. If the directory doesn't exist yet, create the `dbPath` for MongoDB: `/data/db`. Set permissions so that you can write to the directory without `sudo` (see `chown` command for this).

1. Run the following command to to start a MongoDB instance:

        mongod --smallfiles --fork --logpath /var/log/mongodb.log

    If you get an error, check the log file for the error message. Be sure you have enough space on your machine.

    For permissions errors, be sure your user account has write access to the log directory (`/var/log`) and default data directory (`/data/db`).

# Mocha

Install [Mocha](https://mochajs.org/) for running tests:

    npm install mocha -g

# Installing Node.js dependencies

As we build the project, we will continue to add dependencies. These are stored in the `node_modules` directory. These are *not* pushed to the GitHub repo, so new dependencies must be continually installed with the following command (from within the `buckchat` directory):

    npm install


# Other notes

This stuff is optional.

Install most recent version of `git` (http://unix.stackexchange.com/a/170831):

    sudo add-apt-repository ppa:git-core/ppa -y
    sudo apt-get update
    sudo apt-get install git -y
    git --version
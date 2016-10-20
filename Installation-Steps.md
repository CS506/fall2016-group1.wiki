## Core steps

These steps will get you up and running with the Blueprint.js project.

1. Install `nodejs` and `npm` (https://www.digitalocean.com/community/tutorials/how-to-install-node-js-on-an-ubuntu-14-04-server):

        sudo apt-get update
        sudo apt-get install nodejs
        sudo apt-get install npm

2.  Update `npm` to the most recent version:

        npm install npm@latest -g

3. Logout
4. Login
5. (At this point, the `npm` command will probably not be found.) Create soft link:

        sudo ln -s /usr/bin/nodejs /usr/bin/node

6. Update `nodejs` (http://askubuntu.com/questions/695155/node-nodejs-have-different-version):

        sudo npm cache clean -f
        sudo npm install -g n
        sudo n stable

7. Install Blueprint.js CLI (https://github.com/onehilltech/blueprint-cli):

        npm install -g @onehilltech/blueprint-cli

8. Use Blueprint.js to create a project (https://github.com/onehilltech/blueprint-cli):

        blueprint new -n buckchat

## Other stuff

This stuff is optional.

1. Install most recent version of `git` (http://unix.stackexchange.com/a/170831):

        sudo add-apt-repository ppa:git-core/ppa -y
        sudo apt-get update
        sudo apt-get install git -y
        git --version
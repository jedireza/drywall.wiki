## Setup dev machine

> Tested on Mac OSX 10.9

* Create Heroku account
* Install Heroku toolbelt https://toolbelt.heroku.com/

## Install DryWall on Heroku

* __open terminal__
  * git clone https://github.com/jedireza/drywall.git
  * cd drywall
  * rm .gitignore
  * heroku login
  * heroku create
  * heroku addons:add mongolab
  * echo 'web: node app.js' > Procfile
  * npm install
  * npm install grunt-cli -g
  * npm install bower -g
  * bower install
  * mv config.example.js config.js
  * git add . -A
  * git commit -am "init"
  * grunt
    * Ctr-C the grunt run after it tries to start node.js (so we have all files generated for heroku)
  * git push heroku master
  * heroku open
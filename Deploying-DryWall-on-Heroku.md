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
 * heroku addons:add mongolab
 * vi Procfile

Procfile content:
`web: node app.js`

 * npm install
 * npm install grunt-cli -g
 * npm install bower -g
 * bower install
 * grunt
 * mv config.example.js config.js
 * git add .
 * git commit -am "init"
 * heroku create
 * git push heroku master
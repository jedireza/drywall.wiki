> The following guide has been tested on Mac OS 10.9

### 1. Create an account at [Nodejitsu](https://www.nodejitsu.com)

---

### 2. Install nodejitsu
Run the following command in your shell ( More detailed instructions [here](https://www.nodejitsu.com/getting-started/) )
``` bash
sudo npm install jitsu -g
```

---

### 3. Install and prime for deployment
In your shell type the following commands.
``` bash
git clone https://github.com/jedireza/drywall.git
cd drywall
mv ./config.example.js ./config.js
touch .npmignore
jitsu login
```
Enter user credentials to authenticate your terminal. Then open up the package.json file in your text editor, and add the properties after devDependencies. The `'domains` property is optional. Use it if you want to transfer a domain you already own over to nodejitsu. Your subdomain will be used by nodejitsu to host your project (ex: http://yourjitsudomain.jit.su). The `'name'` and `'version'` properties will be used by nodejitsu to name and version your site/application

``` js
  "subdomain": "yourjitsudomain",
  "domains": [
    "www.yoursitedomain.org",
    "yourdomain.org"
  ],
  "engines": {
    "node": "0.10.x",
    "npm": "*"
  }
}
```

Nodejitsu uses NPM and the package.json file to install the dependencies on their servers. Drywall has a few custom node modules inside the node_modules folder, which will not install this way. So, run the following commands in your shell to move the custom dependencies from the 'node_modules' folder into a newly created 'modules' folder.

``` bash
mkdir modules
mv node_modules/drywall-sendmail ./modules/
mv node_modules/drywall-slugify ./modules/
mv node_modules/drywall-workflow ./modules/
```

Now indicate these changes in the app.js file approximately around line 117. They should now look like this.

```js
app.utility.sendmail = require('./modules/drywall-sendmail');
app.utility.slugify = require('./modules/drywall-slugify');
app.utility.workflow = require('./modules/drywall-workflow');
```

---

### 4. Configure a remote database

* Create an account at MongoHQ or Mongolab (or another MongoDB provider)
* Create a database
* Create a user with write access
* Open the config.js file in your drywall directory
* On line 5, change `'localhost/drywall'` to the URI of your remote mongodb. It should look something like this:

``` js
uri: process.env.MONGOLAB_URI || process.env.MONGOHQ_URL || 'mongodb://<dbuser>:<dbpassword>@<database>.<mongohost.com>:<port>/drywall'
```

---

### 5. Deploy

Now your project is ready to deploy. In your shell, type:

```
jitsu deploy
```

To set up root access to your database, use instructions provided by your database host to access your database remotely, and run the same commands given in the drywall `readme.md`.
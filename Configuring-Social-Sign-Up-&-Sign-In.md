The goal of this page is to explain how to setup and configure your Twitter, GitHub and Facebook applications to use the social sign up and sign in with Drywall.

### Heads Up

__Callback URLs__: Each provider allows you to specify a `Callback URL`. You should only provide the root URL of your application (ex: `http://<domain>/`) since Drywall is setup to pass the path part of the URL during oauth calls. Be aware that `http://` and `https://` are considered different, so make sure that the url your making requests from match exactly to your social application settings.

__Multiple Environments__: You may need to setup separate social apps for each environment you want to test your app in (ex: dev, production, staging). When you're building and testing your app locally, we found that `http://localhost:3000/` isn't considered a valid URL... but you can use your local IP address `http://127.0.0.1:3000/` instead.

### Twitter

 1. Go to `https://dev.twitter.com/` and sign in to your account and navigate to `My applications`.
 2. Click the `Create a new application` button
 3. Fill out the `Name`, `Description`, `Website` and `Callback URL`
 4. Got to the `Settings` tab and find and check the option for ` Allow this application to be used to Sign in with Twitter`

Once your app is created you can get your `Consumer key` and `Consumer secret` which you'll need to copy to your `/config.js` file.

```js
...
exports.oauth = {
  twitter: {
    key: process.env.TWITTER_OAUTH_KEY || 'XXXXXXXXXXXXXXXXXXXXX',
    secret: process.env.TWITTER_OAUTH_SECRET || 'XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX'
  },
...
};
```

### GitHub

 1. Go to `https://github.com/` and login to your account.
 2. Navigate to `Account settings` then click on `Applications` in the left menu.
 3. Click the `Register new application` button
 4. Fill out the `Application name`, `Homepage URL`, `Authorization callback URL` and `Application description`

Once your app is created you can get your `Client ID` and `Client Secret` which you'll need to copy to your `/config.js` file.

```js
...
exports.oauth = {
...
  github: {
    key: process.env.GITHUB_OAUTH_KEY || 'XXXXXXXXXXXXXXXXXXXX',
    secret: process.env.GITHUB_OAUTH_SECRET || 'XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX'
  }
};
```

### Facebook

 1. Go to `https://developers.facebook.com/` and login to your account
 2. Navigate to `Manage Apps` or `Apps`
 3. Click the `Create New App` button
 4. Fill out the `App Name`, optional `App Namespace` and `App Category`
 5. Click on the `Edit Settings` link
 6. Choose the `Website with Facebook Login` option

Once your app is created you can get your `App ID` and `App Secret` which you'll need to copy to your `/config.js` file.

```js
...
exports.oauth = {
...
  facebook: {
    key: process.env.FACEBOOK_OAUTH_KEY || 'XXXXXXXXXXXXXXX',
    secret: process.env.FACEBOOK_OAUTH_SECRET || 'XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX'
  },
...
};
```

### Use the Force

I hope this was helpful. If you have questions or think this page should be expanded please contribute by opening an issue or updating this page.
ApiCenter is configured for deployment to [heroku](https://dashboard.heroku.com/). A sample deploy is [here](https://enigmatic-sea.herokuapp.com/).

To create your own heroku deploy of ApiCenter: Clone the repository, create a heroku account, and download the heroku CLI [here](https://devcenter.heroku.com/articles/heroku-cli#download-and-install).

Then in a terminal window (in your IDE, for example), log in to your heroku account with `heroku login`, and create an app with `heroku create`.

A small amount of configuration is done through the heroku web interface / dashboard.
 - Under the "Resources" tab, add a PostgreSQL database to your app.
![Heroku addons page](https://user-images.githubusercontent.com/6897716/58003186-87bbb700-7ae0-11e9-8324-e242bb29f92b.PNG)
 - Under the "Settings" tab, choose a [JWT](https://jwt.io/) secret in the "Config Vars" table.
![Heroku config vars](https://user-images.githubusercontent.com/6897716/58003193-8ab6a780-7ae0-11e9-9aaf-ffcfaaf6a696.PNG)

Deploy your repository to heroku. This just requires pushing to the master branch of the new git remote, `heroku`. (Heroku will only build its master branch. Any other branch can be renamed like so: `git push heroku my-local-branch:master`)

Any changes you make, once pushed to `heroku`, will be visible on the public website.
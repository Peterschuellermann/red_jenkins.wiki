### Requirements for the installation
- Ruby 2.0.0
- Rails 4.2.0
- Redmine 3.0.0

Additionally the gems ... have to be installed.

### How to install the RedJenkins Plugin
First you have to search the place in your system, where redmine is installed.
There should be a path `.../redmine/htdocs/plugins`.
Then you can pull the plugin from github executing this command:

`git clone https://github.com/Pepperrs/red_jenkins.git`

Use bundle to install all required gems:

`bundle install --no-deployment`

Migrate the database:

`rake redmine:plugins:migrate RAILS_ENV=production`


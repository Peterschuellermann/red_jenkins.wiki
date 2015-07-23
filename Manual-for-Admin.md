### Requirements for the installation
- Ruby 2.0.0
- Rails 4.2.0
- Redmine 3.0.x(not yet tested with 3.1.x - feel free to do so)

### How to install the RedJenkins Plugin

First you have to search the place in your system, where redmine is installed.
There should be a path `.../redmine/htdocs/plugins`.
Then you can pull the plugin from github executing this command:

`git clone https://github.com/Pepperrs/red_jenkins.git`

Use bundle to install all required gems:

`bundle install --no-deployment`

Migrate the database:

`rake redmine:plugins:migrate RAILS_ENV=production`

At last you have to restart the server to use the plugin.

### Configuration

After restarting the server open your Redmine. Go to the administration menu clicking the word "administration" on the top of the site. Choose "Plugins" and then click on "Configure" next to the Red-Jenkins-Plugin. There you fill in the configuration for Jenkins. When you click on "Apply", the plugin can be used, restarting the server is not needed.

### Add the tracker "Storycard"

To add a new tacker, return to the administration menu. There you click on "Trackers" and then on "new Tracker". Set "Storycard" as name and "New" as default status. Don't forget to choose all projects in which you want to use the tracker. After you've clicked on "create", storycard can be created and testcases be assigned to them.

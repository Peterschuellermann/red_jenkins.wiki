## 1. Installation manuals and Downloads

### Download Bitnami Redmine Stack

Bitnami offers a server to run redmine. This can be downloaded here:

https://bitnami.com/stack/redmine/installer#linux

Download and install it. The GUI provides a button to open http://localhost:8080/, this is where you can find your installation if the servers are running.

### How to install the RedJenkins plugin

**NOTE**: If using Windows, please use the console which opens when executing the `use_redmine.bat` that can be found in the redmine-folder.

After installing the bitnami redmine stack, you should find the redmine sources somewhere, for example here (depends on your installation):

`cd /opt/bitnami/redmine/apps/redmine/`

Now go into the subdirectory for redmine plugins:

`cd htdocs/plugins`

Donwload the sources of the RedJenkins plugin using GIT:

git clone https://github.com/Pepperrs/red_jenkins.git

Go one folder up to `htdocs` using `cd ..` and install the complete bundle: 

`bundle install`

(probably with the option `--no-deployment`)

**ATTENTION**: Be very careful to use the correct ruby interpreter! The Bitnami version of Redmine is called a stack because it comes with a lot of build in technologies. For example: Bitnami provides a ruby interpreter. This is different from what you usually have in your PATH variable! Either change your path variable to Bitnamis ruby interpreter or use the complete path to run the correct executables. This is important for `ruby`, but much more for `gem` (for installing gems) and `bundle` (for installing the bundles on the web server), which you can all find in `/opt/bitnami/redmine/ruby/bin` (depending on your installation)!

In directory `plugins/red_jenkins` run

`rake db:migrate`

If this command does not work, try to set the RAILS_ENV variable:

`export RAILS_ENV="production"`

(On Windows: `set RAILS_ENV=production` )

And run `bundle install` again.

TODO: Describe how and why to do this exactly!

### How to migrate RedJenkins

$ cd installdir

$ ./use_redmine

$ cd apps/redmine/htdocs

$ bundle install --without development test postgresql sqlite

$ ruby bin/rake redmine:plugins RAILS_ENV=production


### Download jenkins_api_client

_Version: 1.3.0_

Jenkins-API-Wrapper written in Ruby. Allows a simple authentication/communication with Jenkins and the obtaining of the results of the tests.

https://rubygems.org/gems/jenkins_api_client


### Install Guard

Step 1: Add the following to your Gemfile (of red_jenkins):

`group :development do`

  `gem 'guard'`

`end`

(Probably you have to add the gem outside of the development group)

Step 2: Install it by running Bundler:

`bundle`

Step 3: Generate an empty Guardfile in the red_jenkins directory:

`bundle exec guard init`

Step 4: Run Guard through Bundler:

`bundle exec guard`

Because no plugins are added yet, the Error message `ERROR - No plugins found in Guardfile, please add at least one.` could appear. To avoid this, install the rspec plugin for guard:

Step 5: Add the gem to your Gemfile:

` gem 'guard-rspec', require: false`

Step 6: Add guard definition to your Guardfile by running this command:

`guard init rspec`

Step 7: Repeat step 4


_Installation manual for guard and guard-rspec can be found here:_

_**Guard:** https://github.com/guard/guard_

_**Guard-rspec:** https://github.com/guard/guard-rspec_

## 2. Problem solving


**2.1 Install Rails on Ubuntu 14.10:**

https://gorails.com/setup/ubuntu/14.10

Use this tutorial to get the current Ruby-version. During the installation path-variables are set so that ruby, rails, etc. can be used in the terminal.


**2.2 Display the welcome index correctly** (regarding the <a href="http://guides.rubyonrails.org/getting_started.html">Ruby on Rails Guide</a>):

In "app/views/layouts/application.html.erb" line 5 and 6: substitute "application" by "default"

  <%= stylesheet_link_tag    '**default**', media: 'all', 'data-turbolinks-track' => true %>

  <%= javascript_include_tag '**default**', 'data-turbolinks-track' => true %>

_Source: http://stackoverflow.com/questions/28421547/rails-execjsprogramerror-in-pageshome_


**2.3 Ruby doesn't allow installation of gems because the link is not trusted**

https://gist.github.com/luislavena/f064211759ee0f806c88


**2.4 Resolving TZInfo::DataSourceNotFound Errors on Windows**

_**Wiki:**_

https://github.com/tzinfo/tzinfo/wiki/Resolving-TZInfo::DataSourceNotFound-Errors

_**Forum:**_

http://stackoverflow.com/questions/23022258/tzinfodatasourcenotfound-error-starting-rails-v4-1-0-server-on-windows


**2.5 Change keyboard layout to german on Ubuntu**

sudo dpkg-reconfigure keyboard-configuration

**2.6 Ruby Installer Troubleshooting**

https://github.com/oneclick/rubyinstaller/wiki/Troubleshooting



## 3. Tutorials


### Getting started with Rails:

http://guides.rubyonrails.org/getting_started.html


### Plugin Tutorial Redmine:

http://www.redmine.org/projects/redmine/wiki/Plugin_Tutorial


### RSpec:

Step-by-step introduction of RSpec

http://kerryb.github.io/iprug-rspec-presentation/#1


### HowTo rspec:

https://github.com/rspec/rspec-rails#request-specs


### Guard commands:

https://github.com/guard/guard/wiki/Interacting-with-Guard
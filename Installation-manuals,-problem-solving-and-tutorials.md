## 1. Installation manuals and Downloads

### Download Bitnami Redmine Stack

Bitnami offers a server to run redmine. This can be downloaded here:

https://bitnami.com/stack/redmine/installer#linux

Download and install it.


### Install RedJenkins

**Step 1:**

cd /opt/bitnami/redmine/apps/redmine/htdocs/plugins

**Step 2:**

git clone https://github.com/Pepperrs/red_jenkins.git

**Step 3:** in htdocs

`bundle install`

(in some circumstances execute installations until it compiles)
(probably with the option `--no-deployment`)

Step 4: in plugins/red_jenkins

`rake db:migrate`

(probably install mysql using: sudo apt-get install mysql-client libmysqlclient-dev
and run `bundle install` again in htdocs directory)

run `bundle-install --without rmagick`

Profit

(...)

### Download jenkins_api_client

_Version: 1.3.0_

Jenkins-API-Wrapper written in Ruby. Allows a simple authentication/communication with Jenkins and the obtaining of the results of the tests.

https://rubygems.org/gems/jenkins_api_client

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
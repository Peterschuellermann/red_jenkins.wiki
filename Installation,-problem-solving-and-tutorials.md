# Installation

**Step 1:**

cd /opt/bitnami/redmine/apps/redmine/htdocs/plugins

**Step 2:**

git clone https://github.com/Pepperrs/red_jenkins.git

**Step 3:** in htdocs

bundle install 

(unter Umständen vorhandene Installationen durchführen. solange brute force bis das kompiliert)

Step 4: in plugins/red_jenkins

rake db:migrate

??

Profit

# Problem solving

### Rails auf Ubuntu 14.10 installieren:

https://gorails.com/setup/ubuntu/14.10

Wenn man sich an dieses Tutorial hält, dann bekommt man eine "aktuelle" Version von Ruby und bei der Installation werden auch Pfad-Variablen gesetzt, um ruby, rails und co im Terminal zu haben.

### Welcome index richtig anzeigen lassen:

http://stackoverflow.com/questions/28421547/rails-execjsprogramerror-in-pageshome

In "app/views/layouts/application.html.erb" in Zeile 5 und 6 jeweils "application" durch "default" ersetzen:

  <%= stylesheet_link_tag    '**default**', media: 'all', 'data-turbolinks-track' => true %>
  <%= javascript_include_tag '**default**', 'data-turbolinks-track' => true %>

### ruby erlaubt keine installation von Gems, da der Verbindung nicht vertraut wird:

https://gist.github.com/luislavena/f064211759ee0f806c88

### Resolving TZInfo::DataSourceNotFound Errors on Windows

https://github.com/tzinfo/tzinfo/wiki/Resolving-TZInfo::DataSourceNotFound-Errors

http://stackoverflow.com/questions/23022258/tzinfodatasourcenotfound-error-starting-rails-v4-1-0-server-on-windows


### Tastaturbelegung auf einem server ins Deutsche ändern
sudo dpkg-reconfigure keyboard-configuration

# Tutorials

### RSpec:

Gute, kleinschrittige Einleitung zu RSpec

http://kerryb.github.io/iprug-rspec-presentation/#1

### HowTo rspec

https://github.com/rspec/rspec-rails#request-specs
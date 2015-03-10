#Install
cd /opt/bitnami/redmine/apps/redmine/htdocs/plugins

git clone https://github.com/Pepperrs/red_jenkins.git

danach in htdocs 

bundle install (unter Umständen vorhandene Installationen durchführen. solange brute force bis das kompiliert)

dann in plugins/red_jenkins

rake db:migrate

??

Profit
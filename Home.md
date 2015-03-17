### In this Wiki you find all Information about RedJenkins

<a href="https://sprint.ly/product/29270/dashboard/?statuses=backlog,current,complete&order=priority">Sprintly</a> 

http://www.redmine.org/projects/redmine/wiki/Plugin_Tutorial#Testing-your-plugin


$ cd installdir

$ ./use_redmine

$ cd apps/redmine/htdocs

$ bundle install --without development test postgresql sqlite

$ ruby bin/rake redmine:plugins RAILS_ENV=production




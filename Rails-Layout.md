Where can I find what I'm looking for?

## Overview

Path               | Description
------------------ | ------------
`app/`             | The rails application
`app/assets/`      | Common assets (CSS stylesheets, JS, images, fonts)
`app/controllers/` | Page controllers (MVC logic)
`app/helpers/`     | Various scripts
`app/mailers/`     | Uh emails I guess
`app/models/`      | Database models (MVC data)
`app/views/`       | Page views (MVC presentation)
`config/`          | Routing, deploy, solr (search) config
`db/`              | Database schema, seed data, and migrations
`lib/`             | Various utility files
`private/`         | (Mostly) empty folders for holding private content (resumes)
`public/`          | Common pages (e.g. 404 page)
`script/`          | Ruby scripts for one-shot tasks
`solr/`            | Solr (search) stuff
`spec/`            | Ruby specification tests
`vagrant/`         | Vagrant (VM) setup config

## Config files

File            | Description
--------------- | ------------
Capfile 	| Capistrano task definition (mostly in other files tho)
Gemfile 	| Gem (Ruby package) dependencies
Gemfile.lock 	| Gem dependencies, pinned to a specific version
LICENSE 	| Make sure we don't get sued
README.md 	| (Try to) introduce people
Rakefile 	| Ruby task definitions (run with Rake)
Vagrantfile 	| Vagrant (VM) main config
config.ru 	| Unicorn (Ruby web server) config
run             | Systemd run script

## Rails MVC

TODO
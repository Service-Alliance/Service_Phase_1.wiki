Currently application only work for root user. Using rails user would end with issues while installing gems.

Load ENV Variables: 

    . /etc/default/unicorn


If migrations needed:

    RAILS_ENV=production rake db:migrate


If assets folder updated:

    RAILS_ENV=production rake assets:precompile

Launch data migrations:

    RAILS_ENV=production rake seed:migrate
Reset Unicorn:

    service unicorn restart
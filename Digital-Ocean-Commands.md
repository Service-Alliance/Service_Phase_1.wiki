Load ENV Variables: 

    . /etc/default/unicorn


If migrations needed:

    RAILS_ENV=production rake db:migrate


If assets folder updated:

    RAILS_ENV=production rake assets:precompile


Reset Unicorn:

    service unicorn restart
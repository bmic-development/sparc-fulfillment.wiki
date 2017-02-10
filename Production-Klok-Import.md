* scp tmp/klok.xml pml200@sparc-fulfillment.musc.edu:/home/pml200
* ssh pml200@sparc-fulfillment.musc.edu
* sudo mv klok.xml /var/www/rails/fulfillment/current/tmp/
* sudo su capistrano
* cd /var/www/rails/fulfillment/current/
* RAILS_ENV=production bundle exec rake import_klok
* exit
* sudo mv /var/www/rails/fulfillment/current/tmp/klok_import_02102017.csv /home/pml200/
* exit
* scp pml200@sparc-fulfillment.musc.edu:klok_import_02102017.csv .
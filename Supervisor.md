```bash

sudo adduser supervisor
sudo usermod -aG sudo supervisor
su - supervisor

sudo apt-get install supervisor
sudo nano  /etc/supervisor/conf.d/laravel-worker.conf

[program:laravel-worker]
process_name=%(program_name)s_%(process_num)02d
command=php /var/www/html/mypj/artisan queue:work  --queue=default,other-queue-name --sleep=3 --tries=3 --max-time=3600
autostart=true
autorestart=true
stopasgroup=true
killasgroup=true
user=supervisor
numprocs=8
redirect_stderr=true
stdout_logfile=/var/www/html/mypj/storage/logs/worker.log
stopwaitsecs=3600


# 2. Reload the daemon's configuration files
sudo supervisorctl reread
> laravel-worker: available

# 3. Reload config and add/remove as necessary
sudo supervisorctl update
> laravel-worker: added process group

# 4. Start all processes of the group "laravel-worker"
sudo supervisorctl start laravel-worker:*

# 5. Get status for all processes of the group "laravel-worker"
sudo supervisorctl status laravel-worker:*
> laravel-worker:laravel-worker_00   RUNNING   pid 23758, uptime 0:00:16
> laravel-worker:laravel-worker_01   RUNNING   pid 23759, uptime 0:00:16

# 6. After a change in php sources you have to restart the queue, since queue:work does run as daemon
php artisan queue:restart
> Broadcasting queue restart signal.


cd /etc/supervisor/conf.d
sudo nano websocket-server.conf


[program:websocket-server]
process_name=%(program_name)s
directory=/var/www/html/mypj
command=laravel-echo-server start
autostart=true
autorestart=true
user=www-data
numprocs=1
redirect_stderr=true
stdout_logfile=/var/www/html/mypj/websocket-server.log






```
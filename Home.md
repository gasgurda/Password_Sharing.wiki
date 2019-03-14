# Установка

OS - debian 7

1 - Установка доп софта. \
`apt-get install nginx git ruby1.9.1-dev make libsqlite3-dev build-essential`

2 - Установка софта для Ruby \
`gem install bundler -v 1.13.6`

3 - Установка софта для Ruby \
`gem install rake -v '12.0.0'`

4 - Создаем директорию для web \
`mkdir /var/www`

5 - Переходим в директорию для web \
`cd /var/www`

6 - Клонируем на наш сервер репозиторий web приложения \
`git clone https://github.com/gasgurda/password_sharing.git `

7 - Переходим в папку с web приложением \
`cd /var/www/password_sharing/`

8 - Установка web приложения \
`bundle install`

9 - Если установщик просит дополнительную установку то ставим \
`gem install rdoc-data; /usr/local/bin/rdoc-data --install`

10 - Сборка Ruby \
`RAILS_ENV=production bundle exec rake assets:precompile:all`

11 - Сборка Ruby \
`RAILS_ENV=production bundle exec rake db:migrate`

12 - Добавляется в crontab правило которое будет запускать очистку базы от записей старше 30 дней. \
`whenever –update-crontab`

13 - Если требуется то включаем или отправку паролей через e-mail (line 3) , меняем e-mail отправителя (line 4) в конфиге 
  
 `/var/www/password_sharing/config/config.yml`

14 - Создаем папку /etc/unicorn и копируем в неё  файл /var/www/password_sharing/etc/unicorn/password_sharing.conf\

`mkdir /etc/unicorn` 

`cp /var/www/password_sharing/etc/unicorn/password_sharing.conf /etc/unicorn/password_sharing.conf`

15 - Копируем  файл /var/www/password_sharing/etc/init.d/unicorn на сервер в тоже месторасположение \
`cp /var/www/password_sharing/etc/init.d/unicorn /etc/init.d/unicorn`

16 - Делаем скрипт исполняемым и добавляем а автозагрузку \
`chmod +x /etc/init.d/unicorn && update-rc.d unicorn defaults`

17 - Копируем nginx конфиг из архива на сервер в /etc/nginx/sites-available/ и редактируем под свои нужны (ssl files, ip , domain name, permited ip, security file)\
`cp /var/www/password_sharing/etc/nginx/sites-enabled/password_sharing /etc/nginx/sites-available/password_sharing`

18 - Включаем сайт \
`ln -s /etc/nginx/sites-available/password_sharing /etc/nginx/sites-enabled/`

19 - Устанавливаем postfix, выбор - по умолчанию. \
`apt-get install postfix`

20 - Настроить postfix relay (/etc/postfix/main.cf) , без авторизации: \
`relayhost=mail.example.com`

21 - Перезапускаем postfix \
`service postfix restart`

22 - Делаем владельцем папки для web учетную запись apache2 \
`chown -R www-data:www-data /var/www/`

23 - Создаем логин для авторизации nginx \
`sh -c "echo -n 'admin:'>> /etc/nginx/sharing.passwd"`

24 - Создаем пароль для авторизации nginx \
`sh -c "openssl passwd -apr1 >> /etc/nginx/sharing.passwd"`

25 - Перезапускаем NGINX \
`service nginx restart`

26 - Запускаем Password_sharing \
`/etc/init.d/unicorn start`

27 - Добавляем логирование демона Password_sharing \
`echo "@reboot /bin/bash -l -c 'service unicorn start>> /root/unicorn_cron.log 2>&1'" >> /var/spool/cron/crontabs/root`
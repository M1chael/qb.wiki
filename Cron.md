# Настройка запуска ruby-скриптов в RVM с помощью Cron

`crontab -e`:
```
PATH=/home/bq/.rvm/gems/ruby-2.4.0/bin:/home/bq/.rvm/gems/ruby-2.4.0@global/bin:/usr/share/rvm/rubies/ruby-2.4.0/bin:/usr/share/rvm/bin:/home/bq/bin:/home/bq/.local/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/games:/usr/local/games:/snap/bin
GEM_HOME=/home/bq/.rvm/gems/ruby-2.4.0
GEM_PATH=/home/bq/.rvm/gems/ruby-2.4.0:/home/bq/.rvm/gems/ruby-2.4.0@global
MY_RUBY_HOME=/usr/share/rvm/rubies/ruby-2.4.0
IRBRC=/usr/share/rvm/rubies/ruby-2.4.0/.irbrc

0 11 * * 1-5 /home/user/bots/bot/bin/poster.rb --parameter
```
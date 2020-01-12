# Запуск и поддержание фоновой работы ruby-скриптов в Linux с помощью monit

`/etc/monit/conf.d/localhost`:
```
check process listener.rb
matching "listener.rb"
start program = "/bin/bash -c '/home/user/path/script.sh'" as uid user and gid group
stop program = "/bin/bash -c 'killall listener.rb'"
```

`/home/user/path/script.sh`:
```
#!/bin/bash

. /home/user/path/export.sh
/home/user/path/to/bin/listener.rb &
```

`/home/user/path/export.sh`:
```
export PATH=/home/bq/.rvm/gems/ruby-2.4.0/bin:/home/bq/.rvm/gems/ruby-2.4.0@global/bin:/usr/share/rvm/rubies/ruby-2.4.0/bin:/usr/share/rvm/bin:/home/bq/bin:/home/bq/.local/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/games:/usr/local/games:/snap/bin
export GEM_HOME=/home/bq/.rvm/gems/ruby-2.4.0
export GEM_PATH=/home/bq/.rvm/gems/ruby-2.4.0:/home/bq/.rvm/gems/ruby-2.4.0@global
export MY_RUBY_HOME=/usr/share/rvm/rubies/ruby-2.4.0
export IRBRC=/usr/share/rvm/rubies/ruby-2.4.0/.irbrc
```
необходимо настроить скрипт для автозапуска   
добавить следующую команду в файл `/etc/rc.local`
```sh
systemctl start mongodb && /home/ant/work/trafficlight/start.sh || exit 1
```
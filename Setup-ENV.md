необходимо настроить скрипт для автозапуска   
добавить следующую команду в файл `/etc/rc.local`
```sh
systemctl start mongodb && /home/ant/work/trafficlight/startup.sh || exit 1
```
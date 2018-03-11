необходимо настроить скрипт для автозапуска   
добавить следующую команду в файл `/etc/rc.local`
```sh
$path_to_start_mongo_script/mongo_start.sh & $path_to_server_root/startup.sh &
```

файл `mongo_start.sh` скорее всего с таким содержимым:
```sh
systemctl start mongodb
```
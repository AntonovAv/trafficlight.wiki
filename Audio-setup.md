TODO implement   

Для воспроизведения mp3 используется пакет [player](https://www.npmjs.com/package/player)  

Пакет нативный, поэтому надо его скомпилить (делается автоматически, но...)
 - на windows  
Возможно, надо будет установить тулзы [инструкция](https://github.com/nodejs/node-gyp)   
 - unix  
Устанавливать модули следующей командой `sudo npm install --unsafe-perm`


Для избежания щелчков при воспроизведении надо заменить политику выставления частоты CPU   
`nano /etc/default/cpufrequtils`   
изменить на:
```
ENABLE=true
MIN_SPEED=240000
MAX_SPEED=1200000
GOVERNOR=ondemand 
```
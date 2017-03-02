TODO implement   

Для избежания щелчков при воспроизведении надо заменить политику выставления частоты CPU   
`nano /etc/default/cpufrequtils`   
изменить на:
```
ENABLE=true
MIN_SPEED=240000
MAX_SPEED=1200000
GOVERNOR=ondemand 
```
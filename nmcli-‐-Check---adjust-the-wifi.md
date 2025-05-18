Чтобы проверить, к какому Wi-Fi подключен Raspberry Pi или другой Linux-девайс с помощью nmcli, используй следующую команду:

nmcli -t -f active,ssid dev wifi | egrep '^yes'

Если не можешь набрать |, то можно временно обойтись без него. Например:
nmcli -t -f active,ssid dev wifi

sudo nmcli dev wifi rescan

nmcli dev wifi list

Чтобы проверить температуру процессора на Raspberry Pi в консоли, выполни следующую команду:

vcgencmd measure_temp

Проверим IP-адрес Raspberry Pi
`hostname -I`
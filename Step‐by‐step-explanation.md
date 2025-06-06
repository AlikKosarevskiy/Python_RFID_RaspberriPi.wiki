You can install SQLite on a Raspberry Pi using this command:

pi@raspberry:~ $ sudo apt-get install sqlite3

mosquitto -v
sudo apt update
sudo apt install mosquitto mosquitto-clients -y
systemctl status mosquitto
sudo systemctl start mosquitto

Чтобы Mosquitto автоматически запускался при загрузке системы, выполни:
sudo systemctl enable mosquitto

Проверить статус сервиса:
sudo systemctl status mosquitto

Отредактируй файл конфигурации (если нужно):
sudo nano /etc/mosquitto/mosquitto.conf

Перезапусти сервис:
sudo systemctl restart mosquitto

Test
mosquitto_sub -h localhost -t "test/topic"
mosquitto_pub -h localhost -t "test/topic" -m "Hello, MQTT!"

sudo nano /etc/mosquitto/mosquitto.conf
listener 1883
allow_anonymous true

listener 8083
protocol websockets

sudo systemctl restart mosquitto

mosquitto_sub -h 0.0.0.0 -t "test/topic"
mosquitto_pub -h 192.168.X.X -t "test/topic" -m "Hello, Network MQTT!"

Проверь лог Mosquitto
`sudo journalctl -u mosquitto -n 50`

Теперь Mosquitto на RaspberryPi работает. Pico w отвечает и передает статус.
Нужно запускать Python script on RasPI + Flask.
sudo apt update && sudo apt install python3-pip -y
🔹 1. Установи pip

Попробуй выполнить:

sudo apt update && sudo apt install python3-pip -y

После установки проверь, работает ли pip:

pip3 --version

🔹 2. Установи Flask

После успешной установки pip, установи Flask:

pip3 install flask

Теперь снова запусти свой скрипт:

nano 1.py
sudo apt update && sudo apt install python3-pip -y

sudo apt install python3-flask

sudo apt install python3-flask-socketio

sudo apt install python3-paho-mqtt -y

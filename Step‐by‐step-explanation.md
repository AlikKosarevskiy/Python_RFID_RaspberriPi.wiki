You can install SQLite on a Raspberry Pi using this command:

pi@raspberry:~ $ sudo apt-get install sqlite3

mosquitto -v
sudo apt update
sudo apt install mosquitto mosquitto-clients -y
systemctl status mosquitto
sudo systemctl start mosquitto

Чтобы Mosquitto автоматически запускался при загрузке системы, выполни:
sudo systemctl enable mosquitto

Test
mosquitto_sub -h localhost -t "test/topic"
mosquitto_pub -h localhost -t "test/topic" -m "Hello, MQTT!"

sudo nano /etc/mosquitto/mosquitto.conf
listener 1883
allow_anonymous true
sudo systemctl restart mosquitto

mosquitto_sub -h 0.0.0.0 -t "test/topic"
mosquitto_pub -h 192.168.X.X -t "test/topic" -m "Hello, Network MQTT!"

Теперь Mosquitto на RaspberryPi работает. Pico w отвечает и передает статус.
Нужно запускать Python script on RasPI + Flask.
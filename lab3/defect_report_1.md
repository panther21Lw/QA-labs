
|Defect Report ID|D-1|
|:---|:---|
|Summary|DHCP-сервер не видає динамічні IP-адреси клієнтам у підмережі 192.168.69.0/24.|
|Impact|Severity: Середній рівень.<br>Priority: Високий рівень.|
|Date and time|02.01.2027 14:30|
|Status|Відкритий|
|Tester|IO-31 Faryha|
|Hardware and Software configuration|Схема підключення:<br>PC1[Ethernet port] ←---- Ethernet cable -------→ [Ethernet port]PC2<br><br>PC1:<br>Профіль dhcpd запущено у режимі complain для apparmor.<br>На інтерфейсі enp0s3 налаштовано статичну IP-адресу 192.168.69.70/24.<br>Сервер DHCP зупинено.<br>Відкрито Wireshark.<br><br>PC2:<br>Встановлено dhclient.<br>Відкрито консоль.|
|Steps to reproduce|1. На PC1 відкрити файл конфігурації dhcpd.conf у текстовому редакторі:<br>$ sudo vim /etc/dhcp/dhcpd.conf<br>2. На PC1 прибрати директиву range із блоку subnet для підмережі 192.168.69.0/24. Після змін блок має вміст:<br>subnet 192.168.69.0 netmask 255.255.255.0 {<br>option subnet-mask 255.255.255.0;<br>	option routers 192.168.69.1;<br>	option broadcast-address 192.168.69.255;<br>}<br>3. На PC1 зберегти зміни у файлі конфігурації та вийти з текстового редактора.<br>4. На PC1 запустити DHCP-сервер на інтерфейсі enp0s3:<br>$ sudo dhcpd enp0s3<br>5. На PC1 почати захоплення пакетів у Wireshark.<br>6. На PC2 запустити запит на оновлення адреси через DHCP:<br>$ sudo dhclient enp2s0<br>7. На PC1 зупинити захоплення пакетів у Wireshark.<br>8. На PC2 виконати ifconfig enp2s0.|
|Expected results|PC2 отримує вільну динамічну IP-адресу із пулу 192.168.69.2-192.168.69.68. Ця адреса з’являється у рядку inet у виводі кроку #8.<br>На PC1 у записі Wireshark видно повідомлення DHCP Offer, Request та Ack.|
|Actual result|PC2 не отримує IP-адресу на інтерфейс enp2s0.<br>На PC1 у записі немає відповідей на DHCP Discover (див. Attachments/d1_dhcp.png).|

**Attachmetns:**
![d1_dhcp.png](./attachments/d1_dhcp.png)

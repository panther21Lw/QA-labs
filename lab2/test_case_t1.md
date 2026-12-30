
|Test case ID|Т-1|
|:---|:---|
|Summary|Ping із конкретним статичним ARP-записом|
|Created by|IO-31 Faryha|
|Дата|30.12.2026|
|Setup description|PC1[Ethernet port] ←---- Ethernet cable -------→ [Ethernet port]PC2|
|Preconditions|PC1:<br> Запущено віртуальну машину із Ubuntu 24. <br> Відкрито Wireshark. <br> Відкрито консоль.<br>Порт enp0s3 ввімкнено (state UP).<br>На порту enp0s3 налаштовано IP-адресу 192.168.69.15/24.<br><br>PC2:<br>Порт enp0s2 ввімкнено (state UP).<br>На порту enp0s2 налаштовано IP-адресу 192.168.69.55/24.|

|Step|Expected results|
|:---|:---|
|На PC1 додати статичний запис у ARP-таблицю: $ sudo ip neigh replace 192.168.69.55 lladdr d0:17:c2:08:09:15 nud permanent dev enp0s3|Відсутні помилки у консолі: команда не дає виводу|
|На PC1 перевірити ARP-таблицю: arp -a|У ARP-таблиці з’явився запис, що має IP 192.168.69.55, MAC d0:17:c2:08:09:15 та позначку PERM.<br>Див. Attachments/arp_table_check.png для прикладу виводу|
|На PC1 почати запис трафіку на порту enp0s3 за допомогою Wireshark: обрати інтерфейс enp0s3, натиснути кнопку «Start capturing packets».|Wireshark почала записувати пакети.|
|На PC1 пропінгувати PC2:<br>ping -c 4 192.168.69.55|Вивід повинен мати вигляд:<br>$ ping -c 4 192.168.69.55<br>PING 192.168.69.55 (192.168.69.55) 56(84) bytes of data.<br>64 bytes from 192.168.69.55: icmp_seq=1 ttl=64 time=2.93 ms<br>64 bytes from 192.168.69.55: icmp_seq=2 ttl=64 time=1.38 ms<br>64 bytes from 192.168.69.55: icmp_seq=3 ttl=64 time=1.39 ms<br>64 bytes from 192.168.69.55: icmp_seq=4 ttl=64 time=1.06 ms<br><br>--- 192.168.69.55 ping statistics ---<br>4 packets transmitted, 4 received, 0% packet loss, time 3026ms<br>rtt min/avg/max/mdev = 1.061/1.691/2.928/0.726 ms|
|На PC1 зупинити запис трафіку:<br>у Wireshark натиснути кнопку “Stop capturing packets”|У вікні перегляду захоплених пакетів Wireshark перестали з’являтися нові пакети.|
|На PC1 перевірити захоплені пакети у Wireshark.|У Wireshark відсутній ARP-Request на пошук 192.168.69.55 перед першим пакетом ICMP.<br>У Wireshark зафіксовано ICMP Echo request та Echo reply.|

Attachments: arp_table_check.png
![ARP table in console](Attachments/arp_table_check.png)

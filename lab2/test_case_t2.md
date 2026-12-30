
|Test case ID|Т-2|
|:---|:---|
|Summary|Перевірка байтів Opcode та Target MAC у ARP Request та ARP Reply|
|Created by|IO-31 Faryha|
|Дата|30.12.2026|
|Setup description|PC1[Ethernet port] ←---- Ethernet cable -------→ [Ethernet port]PC2|
|Preconditions|PC1:<br> Запущено віртуальну машину із Ubuntu 24. <br> Відкрито Wireshark. <br> Відкрито консоль.<br>Порт enp0s3 ввімкнено (state UP).<br>На порту enp0s3 налаштовано IP-адресу 192.168.69.15/24.<br><br>PC2:<br>Порт enp0s2 ввімкнено (state UP).<br>На порту enp0s2 налаштовано IP-адресу 192.168.69.55/24.|

|Step|Expected results|
|:---|:---|
|На PC1 додати статичний запис у ARP-таблицю: $ sudo ip neigh replace 192.168.69.55 lladdr d0:17:c2:08:09:15 nud permanent dev enp0s3|Відсутні помилки у консолі: команда не дає виводу|
|На PC1 перевірити ARP-таблицю: arp -a|У ARP-таблиці з’явився запис, що має IP 192.168.69.55, MAC d0:17:c2:08:09:15 та позначку PERM.<br>Див. Attachments/arp_table_check.png для прикладу виводу|
|На PC1 почати запис трафіку на порту enp0s3 за допомогою Wireshark: обрати інтерфейс enp0s3, натиснути кнопку «Start capturing packets».|Wireshark почала записувати пакети.|
|На PC1 пропінгувати PC2:<br>ping -c 4 192.168.69.55|Див. Attachments/ping_log.txt для прикладу виводу.|
|На PC1 зупинити запис трафіку:<br>у Wireshark натиснути кнопку “Stop capturing packets”|У вікні перегляду захоплених пакетів Wireshark перестали з’являтися нові пакети.|
|На PC1 у Wireshark клікнути по пакету ARP-протоколу, де Info починається на „Who has”. У байтовому представленні пакета перевірити байти з адресами 0x20 до 0x25.|Байти мають значення 0:<br>0x20: 00<br>0x21: 00<br>0x22: 00<br>0x23: 00<br>0x24: 00<br>0x25: 00<br>Див. Attachments/arp-request.png|
|На PC1 у Wireshark клікнути по пакету ARP-протоколу, де Info починається на „192.168.69.15 is at”. У байтовому представленні пакета перевірити байти з адресами 0x20 до 0x25.|Байти мають значення:<br>0x20: d0<br>0x21: 17<br>0x22: c2<br>0x23: 08<br>0x24: 09<br>0x25: 15<br>Див. Attachments/arp-reply.png|


Attachments:
<br> arp_table_check.png
![ARP table in console](attachments/arp_table_check.png)

<br> ping_log.txt
<br>
$ ping -c 4 192.168.69.55 <br>
PING 192.168.69.55 (192.168.69.55) 56(84) bytes of data.<br>
64 bytes from 192.168.69.55: icmp_seq=1 ttl=64 time=2.93 ms<br>
64 bytes from 192.168.69.55: icmp_seq=2 ttl=64 time=1.38 ms<br>
64 bytes from 192.168.69.55: icmp_seq=3 ttl=64 time=1.39 ms<br>
64 bytes from 192.168.69.55: icmp_seq=4 ttl=64 time=1.06 ms<br>
<br>
--- 192.168.69.55 ping statistics ---<br>
4 packets transmitted, 4 received, 0% packet loss, time 3026ms<br>
rtt min/avg/max/mdev = 1.061/1.691/2.928/0.726 ms<br>
<br>

arp-request.png
![ARP Request selected](attachments/arp_request.png)
<br>

arp-reply.png
![ARP Reply selected](attachments/arp_reply.png)

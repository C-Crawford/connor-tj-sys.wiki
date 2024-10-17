How to configure a new DHCP server:
1. Set up linux box
2. sudo dnf install dhcp-server -y 
3. sudo dnf install vim -y
4. vi /etc/dhcp/dhcpd.conf
5. Add following text (Not exactly, change addresses as necessary):

![image](https://github.com/user-attachments/assets/a1af24a0-26fa-4c76-a95a-404a5591f4e8)

6. ZZ to save and quit
7. systemctl start dhcpd
8. Configure firewall as follows:

![image](https://github.com/user-attachments/assets/588e8720-6e76-4c9f-891e-8799cc2620ce)

9. Go to client, configure IP to "Obtain IP address automatically" and "Obtain DNS server address automatically"
10. Wahoo
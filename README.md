# rootme-tryhackme
This is my documentation of the rootme room writeup
<h2>Starting the lab</h2>

## 1. Environment & Target Setup

I  started the lab first

<img width="1706" height="823" alt="Screenshot From 2026-12-14 18-10-08" src="https://github.com/user-attachments/assets/11d23054-7c9f-44b2-a423-4d3569d2c69e" />

<h1>Start the Attacker machine</h1>
For the attacher machine there are two options: </br>
  1. The attacker machine provided bt tryhackme </br>
  2. Use your own machine connectd by a VPN </br>
I will be using a VPN
</br>
<img width="1470" height="910" alt="image" src="https://github.com/user-attachments/assets/87afdfa6-b5c5-498c-b099-bca1452d9e19" />

Target ip: 10.48.133.169 </br>
Attacker ip: 192.168.199.143/18

## 2. Reconnaissance
<h2>Host discovery and Port scanning</h2>
First I used the ping command to make sure the machine was up and nmap to find out which ports were open.

<img width="1427" height="913" alt="image" src="https://github.com/user-attachments/assets/9ddc3a61-e57e-4c35-b806-6923b1831c69" />

ports 22(ssh) and 80(http) were open

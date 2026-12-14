# rootme-tryhackme
This is my documentation of the rootme room writeup
<h2>Starting the lab</h2>

## 1. Environment & Target Setup

I  started the lab first

<img width="1706" height="823" alt="Screenshot From 2026-12-14 18-10-08" src="https://github.com/user-attachments/assets/11d23054-7c9f-44b2-a423-4d3569d2c69e" />

<h1>Start the Attacker machine</h1>
For the attacker machine there are two options: </br>
  1. The attacker machine provided by tryhackme </br>
  2. Use your own machine connected by a VPN </br>
I will be using a VPN
</br>
<img width="1470" height="910" alt="image" src="https://github.com/user-attachments/assets/87afdfa6-b5c5-498c-b099-bca1452d9e19" />

Target ip: 10.48.133.169 </br>
Attacker ip: 192.168.199.143/18

## 2. Reconnaissance
<h2>Host discovery and Port scanning</h2>
First I used the ping command to make sure the machine was up and nmap to find out which ports were open.

<img width="1427" height="913" alt="image" src="https://github.com/user-attachments/assets/9ddc3a61-e57e-4c35-b806-6923b1831c69" />

ports 22(ssh) and 80(http) were open </br>

<h2>Directory Enumeration</h2>
I found two directories worth checking </br>
  1. panel
  2. uploads
<img width="1410" height="913" alt="image" src="https://github.com/user-attachments/assets/a5580000-1691-47a3-bd0b-259e59f86b86" />

The panel directories allowed me to upload files
<img width="1919" height="1054" alt="image" src="https://github.com/user-attachments/assets/69bf28dd-c519-46eb-ba4e-78b1700427ae" />

And the uploads showed the uploaded files
<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/11cfbaea-e181-4afc-9d6b-174227ad7583" />

## 3. Initial Access (Getting a Shell)

I used a reverse-shell script shipped with kali </br>
<img width="1661" height="883" alt="image" src="https://github.com/user-attachments/assets/6dea62d3-5f68-4c1b-acf6-37e8a5380447" />

Before we upload it we had to add the LHOST and the LPORT </br>
<img width="1425" height="876" alt="image" src="https://github.com/user-attachments/assets/5e4dd9fe-5d64-403b-b494-938feb45a786" />
I also had to change the file format to phtml so the site could accept it </br>

<h2>Getting shell</h2>

I used netcat to listn for any connection<br>
<img width="1732" height="971" alt="image" src="https://github.com/user-attachments/assets/8c5448d1-92b8-46cc-85b4-4132c761c0af" />

After running the script, netcat caugt the conneciton <br>
<img width="1405" height="925" alt="image" src="https://github.com/user-attachments/assets/8873b92b-cd6b-4f52-9fc5-8abe55fb52df" />

## 4. Privilege Escalation
</br>



Before doing the privilege escalation, I upgraded to a TTY shell </br>

<b>Command: </b> python3 -c 'import pty; pty.spawn("/bin/bash")'
</br>

I used the find command to find the misconfigured SUID bits

<img width="1432" height="829" alt="image" src="https://github.com/user-attachments/assets/f448ebeb-9654-4279-9d3a-2a6743df2f2e" />

<h2>The Flag</h2>

The final flag was located in the root directory in a file named root.txt

</br>

<img width="1313" height="833" alt="image" src="https://github.com/user-attachments/assets/f6fb3c01-21a7-4410-8d20-1197a77322b4" />




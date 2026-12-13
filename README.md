# ARP-Attack-and-Network-Sniffing
# Explore Network Sniffing and ARP Attacks

# AIM:

To explore network sniffing and ARP Attacks

## STEPS:

### Step 1:

Install kali linux either in partition or virtual box or in live mode

### Step 2:

Investigate on the various categories of tools as follows:


### Step 3:
Open terminal and try execute some kali linux commands

## ARP Attacks:  
ARP spoofing: A hacker sends fake ARP packets that link an attacker's MAC address with an IP of a computer already on the LAN. 
Boot kali and Windows7 virtual machines.
In windows 7 give the command arp -a
## OUTPUT:
<img width="825" height="627" alt="WhatsApp Image 2026-12-13 at 11 27 56 AM" src="https://github.com/user-attachments/assets/5782c70e-ded4-45a1-b41b-60be8dd9f4aa" />


From kali linux issue the command :
```
sudo arpspoof -i eth0 -t <target system> <gateway>
```
## OUTPUT:
<img width="843" height="471" alt="arpspoof" src="https://github.com/user-attachments/assets/e27d3479-8ad5-4ada-b3d7-fff948655588" />

 dsniff:






In Metasploit open the ftp console as below. Also you can try other ftp websites ftp.vim.org
## OUTPUT:
<img width="1088" height="911" alt="Gemini_Generated_Image_m0q9kjm0q9kjm0q9 (1)" src="https://github.com/user-attachments/assets/6caee0f4-43c7-4910-8827-fc35f0f57429" />





In Kali issue the following commands:
```
sudo dsnifff
```
## OUTPUT:
<img width="1297" height="768" alt="Gemini_Generated_Image_m0q9kjm0q9kjm0q9" src="https://github.com/user-attachments/assets/84ef6643-2834-4b9c-ae39-c3d415bce9e6" />



Invoke the wireshark and examine the various menus  and controls of the tool:

<img width="840" height="582" alt="wireshark" src="https://github.com/user-attachments/assets/084ce4f7-73f3-420a-a045-c8ef5003e854" />

## RESULT:
The kali linux tools for ARP Attack and Network Sniffing were identified successfully

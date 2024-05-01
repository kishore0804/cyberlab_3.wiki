Welcome to the cyberlab_3 wiki!

### LAN based Insider Attack

### ICMP Redirect

ICMP redirect messages serve as notifications from routers to hosts, indicating improved routes for reaching specific destinations. Whenever a router identifies a more efficient path for a packet compared to the current one in use, it dispatches an ICMP redirect message to the source host. This message advises the host to forward subsequent packets directly to the superior next-hop router.

### DNS Spoofing

ICMP redirect DNS spoofing occurs when an adversary transmits fraudulent ICMP redirect messages to the target's system. This fraudulent action prompts the victim's routing table to be altered, directing DNS traffic through the attacker's infrastructure. Consequently, the attacker gains the ability to intercept and alter DNS queries and responses, enabling potential redirection of the victim to harmful websites or the extraction of confidential data.


![image](https://github.com/kishore0804/cyberlab_3/assets/109405629/51e92fda-be40-47b8-815a-dcfc446348f3)


![image](https://github.com/kishore0804/cyberlab_3/assets/109405629/1b52160f-0683-4f06-84d5-42fdd005a546)

![image](https://github.com/kishore0804/cyberlab_3/assets/109405629/30eae3a7-cce8-48b2-939e-3d7610ca6bf7)

![image](https://github.com/kishore0804/cyberlab_3/assets/109405629/65fcd9db-6045-4948-bd62-f3781d75cb5d)


### DOS Attack

An ICMP redirect Denial of Service (DoS) attack involves an adversary flooding a target network or system with forged ICMP redirect messages. These messages are crafted to deceive the victim's devices into updating their routing tables excessively, leading to network congestion or service disruption. By overwhelming the victim's routing infrastructure with false redirection information, legitimate network traffic may be misrouted or dropped, causing a denial of service to legitimate users or services.

### DOS Attack

An ICMP redirect Denial of Service (DoS) attack involves an adversary flooding a target network or system with forged ICMP redirect messages. These messages are crafted to deceive the victim's devices into updating their routing tables excessively, leading to network congestion or service disruption. By overwhelming the victim's rou
![305684365-7590d22d-4e57-4b12-b713-6ba32cb0b56a](https://github.com/kishore0804/cyberlab_3/assets/109405629/59880461-70b5-4386-8bb0-b3e5d4b25e89)
ting infrastructure with false redirection information, legitimate network traffic may be misrouted or dropped, causing a denial of service to legitimate users or services.

![image](https://github.com/kishore0804/cyberlab_3/assets/109405629/30c17d72-4042-4f43-bf65-47bbb217d6f5)


![image](https://github.com/kishore0804/cyberlab_3/assets/109405629/94f04a5f-4081-4775-8dbb-8528dc189bbf)

### ARP Poisoning

ARP poisoning is a cyber attack where an attacker sends false Address Resolution Protocol (ARP) messages over a local area network (LAN). These messages are designed to associate the attacker's MAC address with the IP address of a legitimate device on the network, such as the default gateway or another host. The purpose of ARP poisoning is usually to intercept or modify data packets passing between two networked devices.

### DNS Spoofing

ARP poisoning DNS spoofing is a cyber attack method wherein an assailant merges Address Resolution Protocol (ARP) poisoning with Domain Name System (DNS) spoofing techniques to tamper with DNS queries and responses within a local network.



![image](https://github.com/kishore0804/cyberlab_3/assets/109405629/84857b9a-370f-4ef8-8fbc-ab71d1762aac)


### DOS Attack

An ARP poisoning Denial of Service (DoS) attack is a malicious tactic where an attacker floods a network with forged Address Resolution Protocol (ARP) messages. These messages are designed to corrupt the ARP caches of devices within the network, causing confusion and disruption in communication. As a result, legitimate devices may be unable to communicate effectively, leading to network congestion or even complete network downtime.

![image](https://github.com/kishore0804/cyberlab_3/assets/109405629/ec1c16e9-d2f7-4281-947b-796cf10d60a7)

![image](https://github.com/kishore0804/cyberlab_3/assets/109405629/70c1e620-4db3-4f80-83fa-5d52d8c1a4eb)

# HawkEye Lab - Network Forensics Investigation Writeup

## Scenario Overview
An accountant at our organization received a phishing email containing a malicious download link. Shortly after the email was opened, suspicious network traffic was observed. As a SOC analyst, I was tasked with investigating the network packet capture to analyze the attack vector, identify the malware, and uncover data exfiltration attempts. This investigation follows standard digital forensics and incident response methodologies, focusing on network traffic analysis using Wireshark and supporting tools.

---

### Q1: How many packets does the capture have?

**Forensic Concept**: Packet capture metadata analysis  
**Methodology**: The total number of packets in a capture file provides immediate context about the scope of the investigation. This basic metric helps analysts understand the volume of traffic they're dealing with and serves as a foundation for deeper analysis. In Wireshark, this information is readily available in the status bar, requiring no advanced filtering or processing.  

**Investigation**:  
Upon opening the packet capture file in Wireshark, I immediately checked the status bar at the bottom of the interface, which displays the total number of packets captured. This initial assessment helps determine the scale of the investigation and guides subsequent analysis steps.

**Answer**: The capture contains **4003 packets**, indicating a substantial amount of network traffic to analyze for this incident.

![Q1 output](images/HEq1.png)

---

### Q2: At what time was the first packet captured?

**Forensic Concept**: Timeline establishment  
**Methodology**: Establishing an accurate timeline is crucial in digital forensics. The first packet timestamp helps determine when the suspicious activity began and serves as a reference point for subsequent events. For consistency in multi-timezone investigations, displaying time in UTC format is considered best practice. Wireshark provides flexible time display options to facilitate this analysis.

**Investigation**:  
I navigated to *View > Time Display Format > UTC Time of Day* to ensure consistent time formatting across the analysis. Sorting the packets chronologically, I identified the first packet in the capture and recorded its timestamp. This timestamp represents the beginning of the monitored network activity related to the incident.

**Answer**: The first packet was captured at **2019-04-10 20:37:07 UTC**, establishing the start time of the observed network activity.

![Q2 output](images/HEq2.png)

---

### Q3: What is the duration of the capture?

**Forensic Concept**: Timeframe analysis  
**Methodology**: Understanding the total duration of a packet capture helps contextualize the incident timeline and assess whether the capture contains the complete attack sequence or only a portion of it. This information is particularly valuable for determining if critical evidence might be missing or if the capture spans the entire incident lifecycle.

**Investigation**:  
I accessed the capture file properties through *Statistics > Capture File Properties* in Wireshark. This window provides metadata about the capture, including the start time, end time, and total duration. The duration calculation helps understand the time span covered by the investigation and assists in correlating network events with other logs and evidence sources.

**Answer**: The capture spans **01:03:41** (1 hour, 3 minutes, and 41 seconds), indicating a substantial monitoring period that likely captured the complete attack sequence.

![Q3 output](images/HEq3.png)

---

### Q4: What is the most active computer at the link level?

**Forensic Concept**: MAC address analysis  
**Methodology**: Identifying the most active device at the data link layer (Layer 2) helps pinpoint potentially compromised systems or network infrastructure components. MAC address activity analysis can reveal which device is generating or receiving the most traffic, which is particularly valuable in identifying command and control systems or exfiltration points in a network compromise.

**Investigation**:  
Using Wireshark's conversation analysis feature, I navigated to *Statistics > Conversations* and selected the Ethernet tab. This view displays all MAC addresses observed in the capture along with their packet counts. By sorting the list in descending order based on packet count, I identified the most active network interface at the link level. The MAC address with the highest packet count represents the device that was most actively communicating during the capture period.

**Answer**: The most active device at the link level has MAC address **00:08:02:1c:47:ae**, indicating this system was heavily involved in the observed network communications.

![Q4 output](images/HEq4.png)

---

### Q5: Manufacturer of the NIC of the most active system at the link level?

**Forensic Concept**: Hardware fingerprinting  
**Methodology**: Each Network Interface Card (NIC) has a unique MAC address where the first three octets (Organizationally Unique Identifier - OUI) identify the manufacturer. This information can help attribute network activity to specific hardware types, potentially identifying corporate assets versus personal devices, or in some cases, identifying spoofed addresses if the OUI doesn't match expected hardware profiles.

**Investigation**:  
Using the MAC address identified in Q4 (00:08:02:1c:47:ae), I extracted the OUI portion (00:08:02) and queried it against the IEEE OUI database using an online MAC vendor lookup service. The OUI is assigned by the IEEE Registration Authority and provides reliable manufacturer information for registered network devices. This step helps build a profile of the involved systems and can assist in identifying corporate assets.

**Answer**: The NIC manufacturer is **Hewlett-Packard**, indicating the active system likely uses HP networking hardware.

![Q5 output](images/HEq5.png)

---

### Q6: Where is the headquarter of the company that manufactured the NIC of the most active computer at the link level?

**Forensic Concept**: Organizational intelligence  
**Methodology**: Understanding the geographic and corporate context of hardware manufacturers can assist in asset management, supply chain risk assessment, and in some advanced threat scenarios, help identify potentially compromised hardware from specific vendors or regions. While typically less critical in immediate incident response, this information contributes to overall threat intelligence.

**Investigation**:  
Based on the manufacturer identification from Q5, I researched Hewlett-Packard's corporate headquarters location through public business records and the company's official information. HP, now operating as HP Inc. after splitting from Hewlett Packard Enterprise, maintains its headquarters at a well-known location that has remained consistent through the company's history.

**Answer**: The headquarters is located in **Palo Alto**, California, United States.

![Q6 output](images/HEq6.png)

---

### Q7: The organization works with private addressing and netmask /24. How many computers in the organization are involved in the capture?

**Forensic Concept**: Network enumeration  
**Methodology**: Identifying all internal hosts involved in network activity helps determine the scope of potential compromise. In incidents involving malware or unauthorized access, understanding how many systems are communicating can reveal the extent of lateral movement or multiple infected systems. Private IP addresses (RFC 1918) typically represent internal organizational assets.

**Investigation**:  
I used Wireshark's endpoint analysis feature by navigating to *Statistics > Endpoints* and focusing on the IPv4 tab. Filtering for private IP addresses within the 10.4.10.0/24 subnet (as specified by the /24 netmask), I counted unique IP addresses that showed network activity. Each unique IP within this range likely represents a distinct computer on the organization's network.

**Answer**: **3 computers** within the organization's private network are involved in the capture, indicating a limited initial scope of compromise.

![Q7 output](images/HEq7.png)

---

### Q8: What is the name of the most active computer at the network level?

**Forensic Concept**: Host identification  
**Methodology**: DHCP traffic often contains hostname information that can help attribute IP addresses to specific systems. When systems request or renew IP addresses through DHCP, they may include a hostname option that identifies the computer. This information is valuable for mapping network activity to specific assets and users.

**Investigation**:  
I filtered for DHCP traffic using the `bootp` filter in Wireshark, focusing specifically on DHCP Inform messages which often contain hostname information. Examining the packet details, I looked for the "Hostname" option (option 12) in the DHCP protocol details. The hostname revealed in these packets helps identify which computer is associated with specific IP addresses observed in the traffic.

**Answer**: The most active computer is named **BEIJING-5CD1-PC**, suggesting a potentially geographic-based naming convention for organizational assets.

![Q8 output](images/HEq8.png)

---

### Q9: What is the IP of the organization's DNS server?

**Forensic Concept**: Network infrastructure mapping  
**Methodology**: DNS servers are critical network infrastructure components that handle domain name resolution. Identifying the organization's DNS server helps understand normal network operations and can reveal if attackers are manipulating DNS settings or using unauthorized DNS servers for command and control communications.

**Investigation**:  
I applied a DNS filter (`dns`) combined with a response flag filter (`dns.flags.response == 0`) to show only DNS queries, not responses. By examining multiple DNS transactions, I identified which IP address consistently responds to DNS queries, indicating the organization's legitimate DNS server. This server would typically be an internal IP address in a properly configured network.

**Answer**: The organization's DNS server is **10.4.10.4**, an internal IP address within the private network range.

![Q9 output](images/HEq9.png)

---

### Q10: What domain is the victim asking about in packet 204?

**Forensic Concept**: DNS analysis  
**Methodology**: DNS queries can reveal suspicious or malicious domains that systems are attempting to contact. In phishing and malware incidents, attackers often use domain names that resemble legitimate services but contain slight variations or unusual TLDs. Examining DNS queries helps identify potential command and control servers or malware distribution sites.

**Investigation**:  
Using Wireshark's jump-to-packet feature, I navigated directly to packet 204 by entering the frame number in the Go dialog. Applying a DNS filter, I examined the DNS query section of this packet, specifically looking at the QNAME field which contains the domain name being queried. The domain in question was likely queried shortly after the user interacted with the malicious email.

**Answer**: The victim is querying **proforma-invoices.com**, a domain that appears related to invoice processing but shows characteristics of a malicious domain.

![Q10 output](images/HEq10.png)

---

### Q11: What is the IP of the domain in the previous question?

**Forensic Concept**: IOC extraction  
**Methodology**: Mapping malicious domains to their corresponding IP addresses creates actionable indicators of compromise (IOCs) that can be used for blocking and monitoring. This process helps identify the infrastructure supporting the attack and may reveal connections to known malicious networks or hosting providers.

**Investigation**:  
To find the IP address associated with the suspicious domain, I followed the DNS conversation stream by right-clicking on the DNS query packet and selecting *Follow > UDP Stream*. This showed both the query and response in context. Alternatively, I examined the DNS response packet (number 206) that contains the answer section with the resolved IP address for the domain.

![Q11 output](images/HEq11.png)

**Answer**: The domain **proforma-invoices.com** resolves to **217.182.138.150**, which becomes a critical IOC for blocking and monitoring.

![Q11 output](images/HEq11b.png)

---

### Q12: Indicate the country to which the IP in the previous section belongs.

**Forensic Concept**: Threat intelligence  
**Methodology**: Geographic attribution of malicious IP addresses helps understand the origin of attacks and may reveal patterns in threat actor infrastructure. Many attacks originate from specific countries known for cybercriminal activity, and this information can inform defensive strategies and threat intelligence sharing.

**Investigation**:  
Using the IP address obtained from Q11 (217.182.138.150), I queried multiple geolocation databases including AbuseIPDB and MaxMind. These services map IP addresses to geographic locations based on registration information and network routing data. Consistent results across multiple sources provide reliable geographic attribution.

**Answer**: The IP address **217.182.138.150** is located in **France**, which may indicate foreign-based threat actors or compromised infrastructure.

![Q12 output](images/HEq12.png)

---

### Q13: What operating system does the victim's computer run?

**Forensic Concept**: User-agent analysis  
**Methodology**: HTTP user-agent strings contain information about the client's operating system, browser, and sometimes installed applications. This information helps profile the victim system and understand its vulnerability profile. Attackers may also use this information to tailor their attacks to specific system configurations.

**Investigation**:  
I filtered for HTTP traffic from the victim's IP address (`ip.src == 10.4.10.132 && http.request`) to isolate web requests originating from the compromised system. Examining the HTTP headers, I focused on the User-Agent field which contains system information. The User-Agent string typically includes details about the operating system version and browser type.

**Answer**: The victim computer runs **Windows NT 6.1**, which corresponds to **Windows 7**, an older operating system that may have known vulnerabilities.

![Q13 output](images/HEq13.png)

---

### Q14: What is the name of the malicious file downloaded by the accountant?

**Forensic Concept**: File extraction  
**Methodology**: Malware often arrives through downloaded files, and identifying the specific malicious file helps create hash-based indicators for detection and blocking. Wireshark's export objects feature allows analysts to extract files transferred over HTTP, which is common in drive-by downloads or malicious email attachments.

**Investigation**:  
I used Wireshark's file export capability by navigating to *File > Export Objects > HTTP*. This presented a list of all files transferred via HTTP during the capture. I looked for executable files (.exe) with suspicious names, particularly those that might mimic legitimate files or use obfuscation techniques. The file name often gives clues about its purpose or the social engineering tactic used.

**Answer**: The malicious file is named **tkraw_Protected99.exe**, suggesting it may be disguised as a protected document or tool.

![Q14 output](images/HEq14.png)

---

### Q15: What is the MD5 hash of the downloaded file?

**Forensic Concept**: Indicator of compromise  
**Methodology**: File hashing creates unique identifiers for malicious files that can be used for detection across systems and networks. MD5 hashes, while cryptographically broken for security purposes, remain widely used in cybersecurity for file identification and blacklisting. Calculating the hash of a malicious file allows for IOC sharing and implementation in security tools.

**Investigation**:  
After exporting the malicious file through Wireshark's HTTP object export feature, I used the MD5 hashing algorithm to generate a unique fingerprint for the file. On Windows systems, this can be done using CertUtil (`certutil -hashfile filename.exe MD5`), while Linux systems can use the `md5sum` command. The resulting hash provides a consistent identifier for the malware.

**Answer**: The MD5 hash is **71826ba081e303866ce2a2534491a2f7**, which can be used to detect this specific malware variant across the network.

![Q15 output](images/HEq15.png)

---

### Q16: What software runs the webserver that hosts the malware?

**Forensic Concept**: Server fingerprinting  
**Methodology**: Identifying web server software helps understand the attack infrastructure and may reveal vulnerabilities being exploited. HTTP response headers often contain server version information that attackers forget to remove or obfuscate. This information can help attribute attacks to specific threat actors who favor certain server technologies.

**Investigation**:  
I located the HTTP response packets associated with the malicious file download by filtering for HTTP traffic containing the file transfer. Examining the HTTP headers in the server response, I looked for the "Server" header which typically identifies the web server software and version. This header is optional but commonly included by default in many server configurations.

**Answer**: The web server runs **LiteSpeed**, a high-performance web server software sometimes used by hosting providers.

![Q16 output](images/HEq16.png)

---

### Q17: What is the public IP of the victim's computer?

**Forensic Concept**: NAT traversal analysis  
**Methodology**: Malware often detects and reports the external IP address of compromised systems to bypass network address translation (NAT). This information helps threat actors establish direct connections to infected systems or tailor their attacks based on geographic location. Identifying the public IP helps understand how the victim appears to external systems.

**Investigation**:  
I searched for traffic where the victim's computer might be revealing its public IP address, often through web requests to services that return the client IP or through malware beaconing. In packet 3166, I found evidence of the system identifying its public IP address in communication with external servers. Examining the packet payload revealed this critical information.

**Answer**: The victim's public IP address is **173.66.146.112**, which represents how the compromised system appears on the public internet.

![Q17 output](images/HEq17.png)

---

### Q18: In which country is the email server to which the stolen information is sent?

**Forensic Concept**: Exfiltration endpoint analysis  
**Methodology**: Data exfiltration often involves sending stolen information to external email servers controlled by threat actors. Identifying the geographic location of these servers helps understand the threat actor's infrastructure and may reveal connections to specific regions or hosting providers known for malicious activity.

**Investigation**:  
I identified SMTP traffic in the capture that represented data exfiltration attempts. By examining the destination IP addresses of these SMTP connections, I found the primary email server used for exfiltration (23.229.162.69). Using geolocation databases like AbuseIPDB or MaxMind, I determined the country where this server is located based on IP registration information.

![Q18 output](images/HEq18.png)
**Answer**: The email server is located in the **United States**, which may indicate use of commercial hosting services by the threat actors.

![Q18 output](images/HEq18b.png)

---

### Q19: Analyzing the first extraction of information. What software runs the email server to which the stolen data is sent?

**Forensic Concept**: Service fingerprinting  
**Methodology**: SMTP banners often reveal the email server software and version, which can help identify vulnerable services or attribute attacks to specific threat actors who favor certain technologies. This information is exchanged during the initial SMTP handshake and is often overlooked by attackers when setting up malicious infrastructure.

**Investigation**:  
I examined the SMTP conversation where the first exfiltration occurred by filtering for SMTP traffic (`smtp`) and looking for the initial connection and greeting message. SMTP servers typically identify themselves in the banner message sent after connection establishment. This banner often includes the server software name and version number.

**Answer**: The email server runs **Exim 4.91**, a common mail transfer agent on Unix-like systems.

![Q19 output](images/HEq19.png)

---

### Q20: To which email account is the stolen information sent?

**Forensic Concept**: Data destination  
**Methodology**: Stolen data is typically sent to email accounts controlled by threat actors. Identifying these accounts helps understand the exfiltration process and provides indicators for monitoring. SMTP protocols include specific commands (RCPT TO) that specify the recipient email address, which can be found in the network traffic.

**Investigation**:  
I analyzed the SMTP conversation streams by following TCP streams or using Wireshark's SMTP filter capabilities. Looking for the RCPT TO command in the SMTP dialogue revealed the destination email address for the exfiltrated data. This command is used to specify the recipient of an email message in the SMTP protocol.

**Answer**: The stolen information is sent to **sales.del@macwinlogistics.in**, an email address likely controlled by the threat actors.

![Q20 output](images/HEq20.png)

---

### Q21: What is the password used by the malware to send the email?

**Forensic Concept**: Credential extraction  
**Methodology**: Malware often uses hardcoded credentials or stolen authentication details to send emails through SMTP servers. SMTP AUTH commands typically use base64 encoding for credentials, which can be decoded to reveal usernames and passwords. This information helps understand the authentication mechanisms used by the malware.

**Investigation**:  
I located the SMTP AUTH commands in the exfiltration traffic and extracted the base64-encoded authentication strings. Using a base64 decoder (either through Wireshark's functionality or external tools like CyberChef), I decoded these strings to reveal the plaintext credentials. The authentication process typically includes both username and password in sequential base64-encoded commands.

![Q21 output](images/HEq21.png)

**Answer**: The malware uses the password **Sales@23** to authenticate with the SMTP server, suggesting use of a compromised or purchased email account.

![Q21 output](images/HEq21b.png)

---

### Q22: Which malware variant exfiltrated the data?

**Forensic Concept**: Threat identification  
**Methodology**: Different malware variants have characteristic behaviors, communication patterns, and artifacts that can help identify them. By comparing the observed techniques (exfiltration method, C2 communication, etc.) with known malware characteristics, analysts can determine the specific variant involved in an incident.

**Investigation**:  
I analyzed the malware's behavior patterns, including its exfiltration method (SMTP), data formatting, and communication patterns. Comparing these characteristics with known malware families, I identified signatures consistent with a specific variant of HawkEye, a common information-stealing malware. The variant identification often comes from artifacts in the communication or specific data formats used.

**Answer**: The malware variant is **Reborn v9**, a specific version of the HawkEye information stealer.

![Q22 output](images/HEq22.png)

---

### Q23: What are the bankofamerica access credentials? (username:password)

**Forensic Concept**: Data reconstruction  
**Methodology**: Information stealers like HawkEye often capture credentials from various sources and exfiltrate them in structured formats. By reconstructing the exfiltrated data from network traffic, analysts can identify specific credentials stolen by the malware. This helps assess the impact of the compromise and initiate credential resets.

**Investigation**:  
I followed the SMTP TCP stream containing exfiltrated data and extracted the email content. The stolen credentials were typically encoded or formatted in a specific way within the email body or attachments. After extracting and decoding this information, I identified credentials for Bank of America among the stolen data, formatted as username:password.

**Answer**: The compromised credentials are **roman.mcguire:P@ssw0rd$**, representing a username and password for Bank of America access.

![Q23 output](images/HEq23.png)

---

### Q24: Every how many minutes does the collected data get exfiltrated?

**Forensic Concept**: Temporal analysis  
**Methodology**: Malware often operates on predictable schedules for data exfiltration. Understanding these patterns helps identify the malware's persistence mechanism and provides opportunities for detection. By analyzing the timing between exfiltration attempts, analysts can determine the malware's operational tempo.

**Investigation**:  
I filtered for SMTP EHLO commands (`smtp.req.command == "EHLO"`) which represent the initiation of SMTP sessions for exfiltration. By examining the time differences between these commands in Wireshark's time column, I calculated the consistent interval between exfiltration attempts. This regular pattern is characteristic of malware with scheduled exfiltration capabilities.

**Answer**: Data exfiltration occurs every **10 minutes**, indicating a regularly scheduled theft operation.

![Q24 output](images/HEq24.png)

---

## Investigation Summary

This investigation revealed a comprehensive cyber attack beginning with a phishing email and culminating in persistent data exfiltration. The attack chain unfolded as follows:

1. **Initial Compromise**: An accountant received a phishing email containing a link to proforma-invoices.com, which hosted malicious software disguised as a protected document (tkraw_Protected99.exe).

2. **Malware Installation**: The downloaded file, identified as HawkEye Reborn v9, installed itself on the victim's Windows 7 system (BEIJING-5CD1-PC).

3. **Data Theft**: The malware collected sensitive information, including banking credentials (roman.mcguire:P@ssw0rd$ for Bank of America), from the compromised system.

4. **Exfiltration**: Every 10 minutes, the malware connected to an SMTP server (Exim 4.91) in the United States and transmitted stolen data to sales.del@macwinlogistics.in using the credentials Sales@23.

**Key Indicators of Compromise**:
- Malicious Domain: proforma-invoices.com (217.182.138.150, France)
- Malware Hash: 71826ba081e303866ce2a2534491a2f7
- Exfiltration IP: 23.229.162.69 (United States)
- Exfiltration Email: sales.del@macwinlogistics.in

**Recommendations**:
1. Immediately reset all credentials found in the exfiltrated data
2. Block the identified IOCs at network perimeter controls
3. Perform endpoint scanning on all systems, particularly checking for the malware hash
4. Implement email filtering rules to block similar phishing attempts
5. Consider upgrading from Windows 7 due to its end-of-life status
6. Monitor for further communication with the identified malicious infrastructure

This investigation demonstrates the importance of comprehensive network monitoring and rapid analysis of packet captures to understand and mitigate cyber threats.

*Note: This investigation was performed following standard digital forensics procedures using Wireshark and supporting tools. Always verify findings with multiple data sources and tools to ensure accuracy.*
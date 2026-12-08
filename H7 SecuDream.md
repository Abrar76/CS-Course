# SecuDream: My Dream Cyber Security Course
Name : Abrar Ahmed     Date: 7.12.2026

# 1. The idea
For this task I designed my own cyber security course and called it SecuDream. I picked defensive security (the Blue Team side), digital forensics and incident response. I find these the most interesting because you get to work out what really happened during an attack and then help the organization get back to normal. I also think this field is very important right now, and I explain why in the rationale.

The course is for beginners. My main belief is that you can’t defend a system if you don’t know how it normally works, so the first month is IT basics (networking, Linux and Windows). The second month adds cloud, scripting and the threat landscape. After that we move to monitoring and threat detection, and in the last month to forensics and incident response. 

| Course name | From IT Foundations to Blue Team Operations: Defensive Security, Digital Forensics and Incident Response |
| --- | --- |
| Length | 4 months (16 weeks), about one normal semester |
| Level | Beginner to intermediate |
| Balance | About 30% theory and 70% hands-on |
| Methods | Short lectures, labs, individual assignments, group projects, simulations and guest lectures |

# 2. Goals
After the course, the student:

1.	understands how a normal IT environment works (networking, Windows, Linux, cloud) and can read and write small scripts in Python, Bash or PowerShell.
2.	can recognize common threats such as phishing, malware, ransomware and credential theft, and can spot suspicious activity in logs and alerts.
3.	can do a basic forensic investigation: collect and preserve evidence, analyze logs, disk images and memory dumps, and keep a chain of custody.
4.	knows the steps of incident response and can take part in an exercise and write an incident timeline and report.
5.	can use common defensive tools (SIEM, Wireshark, Autopsy, Volatility) and suggest improvements to an organization’s security.

The goal is not to make anyone an expert in four months. It is to give a solid base so the student can continue towards a junior Blue Team, SOC analyst or digital forensics path.

# 3. Outline and agenda
The course has four phases and every month builds on the previous one.

## Month 1: IT foundations

| Weeks | Theme | Topics|
| --- | --- | --- |
| 1 | Intro to IT and cyber security | Hardware, software, operating systems, CIA triad, what Blue Team means |
| 2 | Networking basics |	IP, DNS, DHCP, TCP/UDP, ports, HTTP/HTTPS, firewalls, VPN |
| 3	| Linux	| Terminal, file systems, users and permissions, processes, Linux logs |
| 4	| Windows |	Windows basics, users and groups, services, Event Viewer and Windows logs |

## Month 2: Cloud, scripting and threats

| Weeks | Theme | Topics|
| --- | --- | --- |
| 5	| Cloud computing	| Cloud concepts, Microsoft Azure basics, virtual machines, storage, identity and access management |
| 6	| Scripting for defenders |	Python, Bash and PowerShell basics, reading and filtering log files, simple automation |
| 7	| Threats and attack techniques |	Phishing, malware, ransomware, social engineering, credential theft, vulnerabilities |
| 8	| Threat landscape and midpoint investigation |	Who attacks and why (criminals, hacktivists, state-linked groups), real cases, a small midpoint investigation |

## Month 3: Defensive security and monitoring

| Weeks | Theme | Topics|
| --- | --- | --- |
| 9 | Security monitoring and SIEM |	SOC work, logs and alerts, SIEM, Microsoft Sentinel, Kusto Query Language (KQL) |
| 10 | Network and endpoint detection |	Suspicious traffic, Windows security logs, Sysmon, EDR |
| 11 | Threat intelligence |	MITRE ATT&CK, indicators of compromise (IOCs), log correlation |
| 12 | Threat hunting and detection practice |	Threat hunting basics, putting it together with longer investigations |

## Month 4: Digital forensics and incident response

| Weeks | Theme | Topics|
| --- | --- | --- |
| 13 | Intro to digital forensics |	Digital evidence, forensic imaging, file systems, metadata, evidence preservation, chain of custody |
| 14 | Windows and Linux forensics |	Event logs, registry artifacts, Linux logs, browser artifacts, disk and memory forensics |
| 15 | Incident response and recovery |	Detection, containment, eradication, recovery, documentation, lessons learned |
| 16 | Final incident simulation |	A full simulated incident: detection, investigation, forensics, response and reporting |

# 4. Exercises

Most of the course is practical. I would mix hands-on labs, individual investigations, group work and a few role-play exercises. Here are examples for each month.

## Month 1
•	Install a Linux virtual machine and explore it.
•	Play the first levels of OverTheWire Bandit (required).
•	Capture and read some traffic in Wireshark.
•	Look through Windows Event Viewer to see what normal activity looks like.
## Month 2
•	Explore Microsoft Azure and its identity and access settings.
•	Write a small Python script that reads a log file and filters lines.
•	Check a simulated phishing email and list what makes it suspicious.
•	Do a short midpoint investigation of a small simulated incident, using what was learned so far.
## Month 3
•	Go through sample logs and find unusual logins.
•	Investigate simulated alerts in Microsoft Sentinel and write simple KQL queries.
•	Complete beginner investigations in KC7.
•	Do a first set of easy Blue Team challenges on CyberDefenders.
## Month 4
•	Investigate a prepared disk image with Autopsy.
•	Rebuild suspicious activity from Windows event logs.
•	Explore a prepared memory image with Volatility.
•	Build an incident timeline from the evidence.
•	In groups, investigate a simulated ransomware incident and write a forensic report and an incident response report.

## Platforms and tools

| Platform | How I would use it |
| --- | --- |
| OverTheWire Bandit |	A free Linux command-line wargame that is made for absolute beginners. Used in week 3 to practice terminal commands, permissions and SSH. |
| KC7	| Free, self-paced cyber detective game where you investigate with logs and KQL. It has beginner modules such as “How to play KC7”, Decoding101 and KQL101. Used from week 7 to week 12 and as homework. |
| Microsoft Sentinel and Microsoft Learn | Cloud SIEM for the monitoring month. Microsoft is moving Sentinel from the Azure portal to the Microsoft Defender portal (the Azure portal version is planned to be retired on 31 March 2027), so the labs would be done in the Defender portal. |
| CyberDefenders | Blue team challenges based on realistic cases. There are free labs and paid ones, so I would only use the free labs. Easy ones in month 3, harder ones in month 4. |
| LetsDefend | Simulated SOC where you handle alerts. It was bought by Hack The Box and its content is moving there (new content only on Hack The Box from 15 October 2026). The free plan still exists, so I would use it for weeks 9 and 10. |
| Wireshark | Free network protocol analyzer. Used in week 2 and again in week 10 for network monitoring. |
| Autopsy |	Free open source forensic platform for disk images (files, metadata, deleted files). Used in weeks 13 and 14. |
| Volatility |	Free memory forensics framework. I would use Volatility 3 in week 14 as a short introduction. |

## Lab safety:
everything with suspicious files, malware samples, traffic or evidence is done in isolated virtual machines or prepared training environments. Students never investigate real systems without permission.

## Final project: the ultimate cyber incident investigation
The final project runs in weeks 15 and 16. I would create a fictional company with a security incident: suspicious employee activity, a possible phishing mail, unusual account access and strange files on a computer. The class is split into teams:

•	SOC team: watches alerts and finds suspicious activity.
•	Network team: looks at traffic and suspicious connections.
•	Forensics team: examines the evidence and rebuilds what happened.
•	Incident response team: plans containment, eradication and recovery.
•	Reporting team: documents the findings and communicates the incident.
Each team hands in a timeline, a forensic report, an incident response plan and recommendations, and the class gives a group presentation.

# 5. Frameworks and models I like

•	CIA triad: confidentiality, integrity and availability. Introduced in week 1 and used all course long.
•	NIST Cybersecurity Framework 2.0: six functions: Govern, Identify, Protect, Detect, Respond and Recover. It shows how an organization organizes its security work.
•	NIST SP 800-61 Rev. 3: the current NIST guide for incident response, published in April 2025. It replaced the older Rev. 2 and ties incident response to the CSF 2.0 functions. Govern, Identify and Protect are the preparation, and Detect, Respond and Recover are the incident response itself.

# 6. Visiting lecturers, excursions and special events

•	SOC visit: students visit a real Security Operations Centre and see how analysts monitor and handle alerts.

•	Digital forensics guest lecture: a forensic investigator explains how evidence is collected and shows a demo with a prepared disk image.

•	Tabletop incident response exercise: teams get a fictional ransomware case, decide what to do and explain their choices.

•	Blue Team capture the flag: a team competition where students answer questions by investigating logs and evidence.

•	Industry panel: SOC analysts, incident responders, forensic investigators, cloud security engineers and architects talk about their work and career paths.

•	Cyber security escape room: puzzles about phishing, suspicious files and logs, for teamwork and creative thinking.

# 7. Assessment

I would use practical assessment instead of a traditional exam, because the aim is real skills.

| Assessment | Weight |
| --- | --- |
| Weekly hands-on labs | 25% |
| Individual investigation assignments |	20% |
| Group incident response simulation | 20% |
| Digital forensic investigation report |	15% |
| Final cyber incident project and presentation | 20% |
| Total | 100% |

# 8. Rationale

The main reason I chose this field is that the world is in the middle of what I would call a global cyber war. Governments, criminal groups and hacktivists attack each other and ordinary organizations every day, and the lines between them are getting blurry. This is not just my opinion, the numbers show it:

•	The EU’s cyber security agency ENISA looked at 4,875 incidents between July 2024 and June 2025. Public administration was the most targeted sector (38.2%), hit by hacktivists and state-linked espionage groups. ENISA also says that crime, hacktivist and state-linked activity now use similar tools and methods, so it is harder to tell who is behind an attack.

•	Microsoft’s Digital Defense Report 2025 found that over half of the attacks with a known motive were about extortion or ransomware, while nation-state groups keep expanding their operations. It mentions Russian state-linked actors targeting small businesses in countries that support Ukraine. It also says AI is making phishing and influence operations stronger.

•	It is close to home as well: the 2021 breach of the Finnish Parliament was later linked to the APT31 group, and ENISA lists it as a notable incident.

At the same time there are not enough people with the right skills to defend against all this. The ISC2 2025 workforce study asked 16,029 cyber security professionals, and 88% had experienced at least one significant security problem because of a skills shortage. The study also says that missing skills are now a bigger problem than missing headcount alone. So practical defensive training, especially for beginners who can grow into junior SOC analysts, is more important than ever. This is why my course is hands-on and focused on the Blue Team.

# 9. Conclusion

SecuDream takes a student from basic IT knowledge to intermediate defensive security in four months. The first month builds the IT foundation, the second adds cloud, scripting and an understanding of the threats, the third teaches monitoring and detection, and the fourth teaches forensics and incident response. The most important thing is the practical approach: students don’t only learn what cyber security is, they experience how defenders investigate and respond, which is exactly what is needed now.


### My motto for the course: understand the system, recognize the threat, find the evidence, defend the organization.

# 10. References

All links were checked on 7 December 2026.

•	ENISA Threat Landscape 2025 – https://www.enisa.europa.eu/publications/enisa-threat-landscape-2025

•	Microsoft Digital Defense Report 2025 – https://www.microsoft.com/security/security-insider/threat-landscape/microsoft-digital-defense-report-2025

•	ISC2 2025 Cybersecurity Workforce Study – https://www.isc2.org/Insights/2025/12/2025-ISC2-Cybersecurity-Workforce-Study

•	NIST Cybersecurity Framework 2.0 – https://www.nist.gov/cyberframework

•	NIST SP 800-61 Rev. 3, Incident Response Recommendations and Considerations – https://csrc.nist.gov/pubs/sp/800/61/r3/final

•	MITRE ATT&CK – https://attack.mitre.org/

•	OverTheWire Bandit – https://overthewire.org/wargames/bandit/

•	KC7 Cyber Detective Game – https://kc7cyber.com/

•	CyberDefenders Blue Team Labs – https://cyberdefenders.org/blue-team-labs/

•	LetsDefend moving to Hack The Box – https://www.hackthebox.com/letsdefend-to-hackthebox

•	Wireshark – https://www.wireshark.org/

•	Autopsy – https://autopsy.com/

•	Microsoft Sentinel documentation – https://learn.microsoft.com/azure/sentinel/overview

•	Volatility Foundation – https://volatilityfoundation.org/













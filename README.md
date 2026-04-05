# Hello, I'm Mohit Wagh 👋

Welcome to my portfolio! I am currently expanding my knowledge in Fundamentals of Cyber Security and working on technical projects like Application and real world based problem solving AI and Also learning about Cyber-security Basics and python, Java, Javascript, MYSQL and Generic Writing. 

Below is my latest article on modern cybersecurity architecture.

# Demystifying Zero Trust Architecture: The New Standard in Cyber Security

## Introduction: The Fall of the Castle-and-Moat
For decades, the foundational strategy of cybersecurity was built upon the "castle-and-moat" architecture. In this traditional model, organizations focused almost entirely on defending their perimeters. They built massive digital walls—firewalls, intrusion detection systems, and secure gateways—assuming that any entity located outside the network was inherently dangerous, while everything inside the network was safe and trusted.

While this approach was effective when all employees worked in a single physical office and accessed data stored on local servers, the modern digital landscape has drastically changed. The widespread adoption of cloud computing, the explosion of mobile devices, and the transition to decentralized, remote workforces have fundamentally dissolved the traditional network perimeter. Today, an organization’s data is just as likely to reside in a public cloud as it is on a local server, and employees are accessing this data from coffee shops, home networks, and mobile networks worldwide.

In the castle-and-moat model, if a malicious actor successfully breaches the outer perimeter—perhaps through a phishing email or a compromised VPN credential—they are granted nearly unrestricted access to roam freely inside the network. This ability to move laterally allows attackers to quietly escalate privileges and exfiltrate sensitive data with little to no resistance. To combat this critical vulnerability, a revolutionary paradigm has taken center stage in the cybersecurity world: Zero Trust Architecture (ZTA).

## Understanding the Zero Trust Philosophy
Zero Trust is not a single piece of software, a specific tool, or a product you can simply purchase and install. Instead, it is a comprehensive strategic framework and a fundamental shift in security philosophy. The concept was initially popularized by John Kindervag, an analyst at Forrester Research, and its core operational motto is remarkably straightforward: "Never trust, always verify."

In a Zero Trust framework, absolutely no user, device, application, or system is trusted by default, regardless of whether they are originating from outside or inside the corporate network. Every single request to access system resources must be strictly authenticated, authorized, and continuously encrypted before access is granted. Trust is never assumed; it must be continuously proven.

## The Foundational Principles of Zero Trust
To fully grasp how Zero Trust operates in a real-world environment, it is essential to explore its core guiding principles:

1) Continuous Verification: In traditional systems, logging in once grants a user a "session" of uninterrupted trust. Zero Trust discards this concept. Instead, systems constantly monitor and verify the identity of the user, the security posture and health of their device, and the context of their request. This context includes factors like the user's geographic location, the time of day, and the specific data being requested. If any anomalous behavior is detected mid-session, access can be instantly revoked or stepped up to require additional multifactor authentication (MFA).

2) The Principle of Least Privilege (PoLP): This principle dictates that users are only given the absolute minimum level of access and permissions required to perform their specific job functions, and only for the exact duration they need it (known as Just-In-Time access). By strictly limiting permissions, organizations drastically reduce the potential "blast radius"—the amount of damage an attacker can cause if an individual account is compromised.

3) Micro-Segmentation: Rather than maintaining one large, flat corporate network, Zero Trust divides the network into much smaller, logically isolated segments. This granular approach ensures that even if a hacker successfully compromises one specific segment, they cannot easily traverse the network to access other servers or databases. It is analogous to a submarine utilizing watertight compartments; if one compartment breaches, the entire vessel does not sink.

4) Assume Breach Mentality: Security teams operating under Zero Trust assume that the network is already hostile and that a breach is either imminent or has already occurred. This proactive, somewhat pessimistic mindset forces organizations to continuously monitor for malicious activity, encrypt all data both at rest and in transit, and deploy automated threat detection and response systems.

## The Five Pillars of Zero Trust
The Cybersecurity and Infrastructure Security Agency (CISA) provides a highly regarded maturity model for Zero Trust that categorizes the architecture into five distinct pillars:

1) Identity: Ensuring the user is exactly who they claim to be through robust MFA and continuous behavioral analytics.

2) Devices: Verifying that the hardware (laptops, phones) used to access the network is compliant, patched, and free of malware.

3) Networks: Encrypting all traffic and implementing micro-segmentation to control traffic flow.

4) Applications and Workloads: Securing the application layer and ensuring that APIs and software interact securely.

5) Data: The ultimate prize for attackers. Data must be categorized, encrypted, and tightly monitored to prevent unauthorized exfiltration.

## Why the Shift to Zero Trust is Imperative Today
The transition to Zero Trust is no longer optional; it is driven by absolute necessity. The global shift to remote work has dramatically expanded the attack surface, with employees regularly accessing highly critical corporate systems from unsecured, shared home Wi-Fi networks. Furthermore, the rise of devastating supply chain attacks and highly targeted ransomware campaigns has proven that exploiting human psychology through social engineering is often much easier than brute-forcing a firewall.

Zero Trust effectively mitigates these modern risks by shifting the primary focus of security from the network perimeter directly to the data and the users themselves. It provides organizations with granular, unprecedented visibility into exactly who is accessing what data, creating a robust, real-time audit trail that is invaluable for regulatory compliance and rapid incident response.

## Conclusion
As cyber threats continue to evolve in both volume and sophistication, relying on outdated, perimeter-centric security models is a recipe for disaster. Zero Trust Architecture offers a highly resilient, scalable, and modern approach to safeguarding digital assets. By rigorously enforcing continuous verification, strictly minimizing access privileges, and assuming a constant state of internal and external threat, organizations can successfully protect their most valuable data in a complex, borderless digital world. Embracing Zero Trust is not just a routine technical upgrade; it is an essential evolution in the very fundamentals of cybersecurity.


---

## 🎥 My Cybersecurity Video Presentation
**Topic: Zero Trust Architecture: Transitioning from Perimeter Security to Micro-segmentation**

Click the image below to watch my full video presentation for the Cisco Cybersecurity Essentials course:

[![Zero Trust Architecture Video](https://img.youtube.com/vi/35i9XA4-4NE?si=luLgZTB4FbtiajDx/maxresdefault.jpg)](https://www.youtube.com/watch?v=35i9XA4-4NE?si=luLgZTB4FbtiajDx)

---

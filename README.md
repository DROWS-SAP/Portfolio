# 🚨 Cybersecurity Incident Report: NIST SP 800-61 Blueprint

## 📊 Incident Metadata
```yaml
Incident ID:      INC-2026-0519-01
Severity Level:   P1 - Critical (Total Outage)
Handler/Lead:     Security Analyst
Date/Time Local:  2026-05-19 14:22 UTC
Impacted Assets:  Prod-Web-Srv01 (Internal Sales & External E-Commerce)
Classification:   Denial of Service (DoS) / Resource Exhaustion
```

---

## 🛠️ Phase 1: Preparation
To defend the e-commerce environment, the agency maintains active network monitoring telemetry and perimeter security controls:
* **Monitoring Systems:** Automated threshold alerts configured for web server resource utilization and socket response times.
* **Tooling Deployment:** Packet analysis software (`Wireshark`/`tcpdump`) pre-staged on the analyst workstation for rapid deployment.
* **Infrastructure Baseline:** Perimeter firewall deployed upstream of the web server to manage ingress access control lists (ACLs).

---

## 🔍 Phase 2: Detection and Analysis

### 1. Initial Alerting & Symptoms
The incident began in the afternoon when the SOC received an automated system alert indicating severe web server performance degradation. 
* **Internal Impact:** Internal travel agents reported immediate work stoppage, receiving connection timeout errors when attempting to access the packages interface.
* **External Impact:** Direct verification confirmed a total connection timeout via external web browsers.

### 2. Technical Evidence Gathering & Analysis
An analyst initiated a live packet capture to inspect inbound transit traffic to the web server. 

```text
[Malicious IP] ----(Massive SYN Flood)----> [Web Server] (Resources Exhausted)
     ❌ Handshake abandoned before ACK; half-open connections pool filled.
```

The packet analysis logs yielded the following indicators of compromise (IoCs):
* **​Traffic Vector:** An overwhelming volume of TCP SYN requests focused tightly within a window of a few seconds.
* **Source Attribution:** A single, unfamiliar external IP address was identified as the exclusive origin of the flood.
* **Protocol Exploitation:** Legitimate user handshakes were actively denied. The attacker systematically abandoned the TCP three-way handshake after step 1 (SYN), intentionally withholding the final ACK packet.

### 3. Incident Classification
​The server became completely overloaded trying to track incomplete, half-open socket connections. This exhausted the system's connection queue and blocked legitimate employee and customer requests. The attack was officially classified as a Denial of Service (DoS) via SYN Flood.

---

## 🛑 Phase 3: Containment, Eradication, and Recovery
​
### 1. Short-Term Containment
​To isolate the asset and stabilize critical enterprise resources, the web server was temporarily taken offline. This purged the corrupted connection queues from the kernel memory and allowed the operating system to return to a normal operational state.
​
### 2. Eradication & Remediation
* **​Firewall Null-Route:** The perimeter firewall was reconfigured to include an explicit deny rule blocking all incoming traffic from the offending source IP address.
* **Limitations Assessment:** It was noted during eradication that a single-IP block provides highly fragile containment, as malicious actors can easily spoof alternating IP structures to bypass static ACLs.
​
### 3. Recovery & Service Restoration
​Once the firewall rule successfully dropped the hostile traffic, the web server was safely re-introduced to the production network. System responsiveness metrics returned to baseline, and internal travel staff successfully resumed client operations.

---

## 📈 Phase 4: Post-Incident Activity (Lessons Learned)
​While immediate containment was successful, relying strictly on reactive firewall blocking introduces a critical single point of failure against sophisticated or distributed (DDoS) vectors.
​
### 🛡️ Hardening Recommendations for Management:
​To scale defensive capabilities and prevent future server exhaustion, the security team recommends the immediate implementation of three key controls:
* **Enable Kernel-Level TCP Syncookies:** Protects the origin server from resource starvation by shifting connection tracking off the host memory until the final ACK handshake is verified.
* **Deploy Edge Rate-Limiting:** Configure threshold limits on the perimeter firewalls to throttle concurrent SYN connections originating from any single external source IP.
* **Transition to a Cloud-Based WAF/CDN Provider:** Route traffic through a cloud network to absorb such floods before they reach our localized network infrastructure.

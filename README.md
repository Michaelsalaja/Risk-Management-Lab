# CYBERSECURITY RISK MANAGEMENT FRAMEWORK

Design for a high-level cybersecurity risk management framework

![image alt](https://github.com/Michaelsalaja/Risk-Management-Lab/blob/a1eb294d1c70cb224356900d52254b57cca5e999/Slide%201.png)

# RISK MANAGEMENT FRAMEWORK

* **Risk management**: Identifying and managing any potential risks. The threat to an organization may come from the inside or from the outside and the risks management allows organizations to qualify those risks

![image alt](https://github.com/Michaelsalaja/Risk-Management-Lab/blob/a1eb294d1c70cb224356900d52254b57cca5e999/Slide%202.png)

# RISK IDENTIFICATION

* Defacement of uncertainty
* Risk management helps to understand potential and emerging risks
* A threat hunt for weaknesses before it gets out of control
* Growth of the organization = Bigger risks
* Refusal to succumb to risks
* Internal threats vs. External threats

![image alt](https://github.com/Michaelsalaja/Risk-Management-Lab/blob/a1eb294d1c70cb224356900d52254b57cca5e999/Slide%203.png)

# APPROACH 1: THREAT MODELING

* **Description:** A proactive process for identifying potential threats, examine their potential attack vectors, and determining how they could impact a system before an attack occurs.
* **Thoroughness:** This method is highly profound in understanding what could go wrong, who might attack, and how to defend against the threat actor.
* **Practicality:** Practically, it is used during the phase of design or early in the system lifecycle
* **Key steps:**
    * ❖ Asset identification > (Systems, data, processes)
    * ❖ Threat Identification > (Insiders, hackers, malwares)
    * ❖ Attack Surface recognition > (APIs, entry points, network exposure)
    * ❖ Threat prioritization > (Risk)

![image alt](https://github.com/Michaelsalaja/Risk-Management-Lab/blob/a1eb294d1c70cb224356900d52254b57cca5e999/Slide%204.png)

# APPROACH 2: VULNERABILITY ASSESSMENT

* **2<sup>nd</sup> Approach Vulnerability Assessment**
* **Description:** Vulnerability assessments are a reactive and operational process that scans and evaluates systems for known weaknesses that could be exploited by threats.
* **Goal >** Vulnerability exposure and Attack surface Reduction. It used after deployment or an ongoing basis
* Scan system > Nessus or OPenVAS
* Vulnerabilities Identification (Outdated software, misconfigurations)
* Severity assignment through CVSS > Common Vulnerable Scoring System or risk rating
* Remediation recommendation (Patch, harden, reconfigure)

![image alt](https://github.com/Michaelsalaja/Risk-Management-Lab/blob/a1eb294d1c70cb224356900d52254b57cca5e999/Slide%205.png)

# COMPARISON: THREAT MODELING VS. VULNERABILITY ASSESSMENTS

<table>
  <thead>
    <tr>
        <th>Aspect</th>
        <th>Threat Modeling</th>
        <th>Vulnerability Assessments</th>
    </tr>
  </thead>
  <tbody>
    <tr>
        <td>**Thoroughness**</td>
        <td>Excellent for design and logical<br/>flaws.</td>
        <td>Excellent for known technical flaws.</td>
    </tr>
    <tr>
        <td>**Proactiveness**</td>
        <td>Proactive; done during design and<br/>development.</td>
        <td>Reactive; finds existing<br/>vulnerabilities.</td>
    </tr>
    <tr>
        <td>**Risk Vectors**</td>
        <td>Covers a wide range (insider,<br/>external, human error).</td>
        <td>Primarily covers technical, known<br/>threats.</td>
    </tr>
    <tr>
        <td>**Resource**</td>
        <td>Requires deep technical and<br/>architectural expertise.</td>
        <td>Primarily requires automated tools<br/>and analysis.</td>
    </tr>
    <tr>
        <td></td>
        <td></td>
        <td></td>
    </tr>
  </tbody>
</table>

![image alt](https://github.com/Michaelsalaja/Risk-Management-Lab/blob/a1eb294d1c70cb224356900d52254b57cca5e999/Slide%206.png)

# RISK ASSESSMENT CRITERIA AND PRIORITIZATION

![image alt](https://github.com/Michaelsalaja/Risk-Management-Lab/blob/a1eb294d1c70cb224356900d52254b57cca5e999/Slide%207.png)

# RISK ASSESSMENT CRITERIA

* **Description**: Risk assessment is all about determining which risks matter most and how to deal with them.
* **Assessment Criteria**
    * Likelihood (Probability)
    * Scales often used:
        * Qualitative: Low / Medium / High
        * Quantitative: 0-1 or 1-5 scale (e.g. 1= rare, 5 = almost certain)
* **Financial Impact**: Potential monetary loss.
* **Reputational Damage**: Damage to the company's reputation and customer trust.
* **Operational Disruption**: Impact on business continuity and service delivery

![image alt](https://github.com/Michaelsalaja/Risk-Management-Lab/blob/a1eb294d1c70cb224356900d52254b57cca5e999/Slide%208.png)

# PRIORITIZATION METHOD 1: RISK MATRIX (QUALITATIVE ANALYSIS)


*   **Description:** This is a visual tool that plots risks on a matrix with Likelihood on one axis and Impact on the other. This creates zones of high, medium, and low risk, providing a simple way to prioritize.
*   **Effectiveness:** Highly effective for quick, high-level prioritization and communication. It visually highlights the most critical risks, making it easy for both technical and non-technical stakeholders to understand.
*   **Usability:** It's intuitive and easy to use. Decision-making is simplified because risks in the "High-High" zone are clearly the top priority for treatment.

![image alt](https://github.com/Michaelsalaja/Risk-Management-Lab/blob/a1eb294d1c70cb224356900d52254b57cca5e999/Slide%209.png)

# RISK MATRIX

<table>
  <thead>
    <tr>
        <th>LIKELIHOOD</th>
        <th>IMPACT (Low)</th>
        <th>IMPACT (Med)</th>
        <th>IMPACT (High)</th>
    </tr>
  </thead>
  <tbody>
    <tr>
        <td>High</td>
        <td>Med</td>
        <td>High</td>
        <td>Critical</td>
    </tr>
    <tr>
        <td>Med</td>
        <td>Low</td>
        <td>Med</td>
        <td>High</td>
    </tr>
    <tr>
        <td>Low</td>
        <td>Low</td>
        <td>Low</td>
        <td>Med</td>
    </tr>
  </tbody>
</table>

![image alt](https://github.com/Michaelsalaja/Risk-Management-Lab/blob/a1eb294d1c70cb224356900d52254b57cca5e999/Slide%2010.png)

# RISK TREATMENT OPTIONS

* After risks are assessed and prioritized, a treatment strategy must be chosen.

  ![image alt](https://github.com/Michaelsalaja/Risk-Management-Lab/blob/a1eb294d1c70cb224356900d52254b57cca5e999/Slide%2011.png)

# RISK OPTION 1: RISK TRANSFER

* Core function
    * Shift the risk under the raider of another Party
    * Purchase Cybersecurity insurance
* **Cost & Practicality**
    * Of course, the purchase does not come without cost
* Effectiveness:
    * Financial Recovery leverage
    * Safety net
* Side Effect?
    * False Sense of Security
 
![image alt](https://github.com/Michaelsalaja/Risk-Management-Lab/blob/a1eb294d1c70cb224356900d52254b57cca5e999/Slide%2012.png)

# RISK OPTION 2: RISK MITIGATION

* **Core function**
    * **Risk level Reduction**: This involves the implementation of security controls, or you invest in security system
    * **Example**:
        * Firewall Deployment for tight security purpose > (NGFW) & UTM to block a malicious network traffic
* **Cost & Practicality**
    * The cost varies widely depending on the control (e.g., purchasing a new firewall vs. enabling MFA).

![image alt](https://github.com/Michaelsalaja/Risk-Management-Lab/blob/a1eb294d1c70cb224356900d52254b57cca5e999/Slide%2013.png)

# RISK OPTION 2: RISK MITIGATION

![image alt](https://github.com/Michaelsalaja/Risk-Management-Lab/blob/a1eb294d1c70cb224356900d52254b57cca5e999/Slide%2014.png)

## CONTINUE

![image alt](https://github.com/Michaelsalaja/Risk-Management-Lab/blob/a1eb294d1c70cb224356900d52254b57cca5e999/Slide%2015.png)

* **Long-Term Effectiveness:**
    * Highly effective
    * Mitigative controls address the root cause of the risk and provide a long-term solution by hardening the environment against threats.
* **Potential Side Effects**
    * Impact on operational efficiency (e.g., a strict firewall rule might block a legitimate service) OR
    * User inconvenience (e.g., MFA adds a step to the login process)
    * At the end of the day, authentication matters.

# COMPARISON: THREAT MODELING VS. VULNERABILITY ASSESSMENTS

<table>
  <tbody>
    <tr>
        <td>Aspect</td>
        <td>Risk Mitigation</td>
        <td>Risk Transfer</td>
    </tr>
    <tr>
        <th>Purpose</th>
        <th>Reduces the likelihood or impact of a risk.</th>
        <th>Shifts the financial consequence of a risk.</th>
    </tr>
    <tr>
        <th>Cost</th>
        <th>Varies; can be high or low depending on the control.</th>
        <th>Insurance premium.</th>
    </tr>
    <tr>
        <th>Long-term</th>
        <th>Proactive and provides a long-term security solution.</th>
        <th>Reactive; provides financial recovery but no prevention.</th>
    </tr>
    <tr>
        <th>Side Effects</th>
        <th>Can impact operations or user experience.</th>
        <th>Can lead to a false sense of security.</th>
    </tr>
    <tr>
        <th>Aspect</th>
        <th>Risk Mitigation</th>
        <th>Risk Transfer</th>
    </tr>
  </tbody>
</table>

![image alt](https://github.com/Michaelsalaja/Risk-Management-Lab/blob/a1eb294d1c70cb224356900d52254b57cca5e999/Slide%2016.png)

# RISK ACCEPTANCE CRITERIA

* **Risk Acceptance**
    * A business decision: Accept the risks that are detected
* **Acceptance Criteria:**
* **Residual Risk:** The remaining risk after mitigation efforts have been implemented
    * Accept with Exemptions:
        * A security policy or regulation cannot be followed
        * Exemptions may need an approval

![image alt](https://github.com/Michaelsalaja/Risk-Management-Lab/blob/a1eb294d1c70cb224356900d52254b57cca5e999/Slide%2017.png)

# RISK ACCEPTANCE CRITERIA: CONTINUITY

![image alt](https://github.com/Michaelsalaja/Risk-Management-Lab/blob/a1eb294d1c70cb224356900d52254b57cca5e999/Slide%2018.png)

* **Cost-Benefit Analysis:** The cost of further mitigation efforts is greater than the potential impact of the risk.
* **Business Impact:**
    ❖ The risk with minimal impact on operations, reputation, or finances, and
    ❖ The organization is prepared for a potential loss.

# DOCUMENTATION AND MONITORING PROCESS

* **Documentation:**
* A central risk register or database for documentation all accepted risks.
    * A unique risk ID
    * Description of the risk.
    * Original Likelihood and Impact scores.
    * Justification for accepting the risk (referencing the criteria above).
    * Sign-off from the risk owner and relevant management.

![image alt](https://github.com/Michaelsalaja/Risk-Management-Lab/blob/a1eb294d1c70cb224356900d52254b57cca5e999/Slide%2019.png)

# MONITORING

* Periodic review (e.g., quarterly or annually) to ensure that the initial assumptions are still valid.
* Changes in threat landscape, new vulnerabilities, or changes in the business environment may require re-evaluation.

![image alt](https://github.com/Michaelsalaja/Risk-Management-Lab/blob/a1eb294d1c70cb224356900d52254b57cca5e999/Slide%2020.png)

# ONGOING MONITORING AND RISK MANAGEMENT

* Cybersecurity risk management is an ongoing process, not a one-time event.
❖ Two key approaches that ensure continuous monitoring can be adopted:

![image alt](https://github.com/Michaelsalaja/Risk-Management-Lab/blob/a1eb294d1c70cb224356900d52254b57cca5e999/Slide%2021.png)

# APPROACH 1: AUTOMATED MONITORING TOOLS

* Technology for continuous scanning of the network and systems
* **SIEM (Security Information and Event Management):** Aggregation and analysis of logs from various sources
* **IDS (Intrusion Detection System):** Monitoring of network traffic and alert
* **IPS (Intrusion Prevention System):** Monitoring of network traffic and response to potential suspicious activities on the network

![image alt](https://github.com/Michaelsalaja/Risk-Management-Lab/blob/a1eb294d1c70cb224356900d52254b57cca5e999/Slide%2022.png)

# APPROACH 1: AUTOMATED MONITORING
## TOOLS: CONTINUITY

* **Effectiveness:**
    * Provision of **real-time detection** of threats, vulnerabilities, and policy violations to mitigate emerging risks.
* **Resource Requirements:**
    * A significant upfront investment in technology is required
    * skilled personnel to configure, manage, and respond to alerts.

![image alt](

# APPROACH 2: PERIODIC ASSESSMENTS AND AUDITS

* **Description:** This involves a scheduled and orchestrated in-depth reviews of the organization's security posture.
* **Example:** Penetration testing, internal policy reviews or third-party security audits
* **Effectiveness:** Highly effective for in-depth analysis of the security posture.
* Discovery of complex vulnerabilities and control weaknesses that automated tools might miss.
* Compliance with regulations and internal policies.

![image alt](https://github.com/Michaelsalaja/Risk-Management-Lab/blob/a1eb294d1c70cb224356900d52254b57cca5e999/Slide%2023.png)

# PERIODIC ASSESSMENTS AND AUDITS: CONTINUITY

* Resource Requirements
* Manual usage
* Costly and disruptive resource-intensive efforts
* No continuity and only provide a snapshot in time.

![image alt](https://github.com/Michaelsalaja/Risk-Management-Lab/blob/a1eb294d1c70cb224356900d52254b57cca5e999/Slide%2024.png)

# COMPARISON: THREAT MODELING VS. VULNERABILITY ASSESSMENTS

<table>
  <tbody>
    <tr>
        <td>Aspect</td>
        <td>Automated Monitoring</td>
        <td>Periodic Assessments</td>
    </tr>
    <tr>
        <td>Effectiveness</td>
        <td>Real-time threat detection and<br/>continuous visibility.</td>
        <td>In-depth analysis and validation of<br/>controls.</td>
    </tr>
    <tr>
        <td>Resource</td>
        <td>High initial cost, but efficient for<br/>ongoing use.</td>
        <td>High cost and manual effort for<br/>each engagement.</td>
    </tr>
    <tr>
        <td>Nature</td>
        <td>Continuous and passive.</td>
        <td>Scheduled and active (point-in-<br/>time).</td>
    </tr>
    <tr>
        <td>Aspect</td>
        <td>Automated Monitoring</td>
        <td>Periodic Assessments</td>
    </tr>
    <tr>
        <td>Effectiveness</td>
        <td>Real-time threat detection and<br/>continuous visibility.</td>
        <td>In-depth analysis and validation of<br/>controls.</td>
    </tr>
  </tbody>
</table>

![image alt](https://github.com/Michaelsalaja/Risk-Management-Lab/blob/a1eb294d1c70cb224356900d52254b57cca5e999/Slide%2025.png)

# CONCLUSION

* Mid-Size company should use both approaches. Why?
❖ Automated monitoring provides the continuous, day-to-day vigilance
❖ Periodic assessments and audits offer a crucial "reality check" to validate controls

![image alt](https://github.com/Michaelsalaja/Risk-Management-Lab/blob/a1eb294d1c70cb224356900d52254b57cca5e999/Slide%2026.png)

# THANKS FOR LISTENING

* Any question?

![image alt](https://github.com/Michaelsalaja/Risk-Management-Lab/blob/a1eb294d1c70cb224356900d52254b57cca5e999/Slide%2027.png)

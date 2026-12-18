# Quarrion Logistics Inc. – End-to-End Cybersecurity Risk Assessment

A comprehensive cybersecurity risk assessment project conducted for **Quarrion Logistics Inc.**, a logistics company operating across freight, warehousing, and delivery services. The project identifies cybersecurity and operational risks, evaluates threats and vulnerabilities, calculates financial exposure, and recommends security controls to reduce organizational risk. It also includes quantitative risk analysis, a risk dashboard, Key Risk Indicators (KRIs), and an executive report to support management decision-making.

## Table of Contents

- Project Overview
- Network Topology
- Tools and Technologies
- Configuration Steps
- Results and Findings
- Author

## Project Overview

The purpose of this project was to conduct an end-to-end cybersecurity risk assessment for **Quarrion Logistics Inc.** to identify, evaluate, prioritize, and manage risks affecting its business operations, information assets, and financial stability.

The assessment focused on five critical business assets:

- **Warehouse Management System (WMS):** Supports warehouse and delivery operations.
- **ERP System:** Manages finance and payroll.
- **Customer Portal:** Supports shipment tracking and invoicing.
- **Fleet Telematics:** Provides fleet tracking through a third-party vendor.
- **Customer and Pricing Data Exports:** Contains sensitive customer and business information.

The project aimed to:

- Establish the organization's risk context, appetite, and tolerance.
- Develop an asset register and classify critical information assets.
- Apply the **STRIDE threat modelling framework** to identify security threats.
- Develop an attack tree for the highest-priority ransomware risk.
- Create a qualitative risk register with likelihood, impact, owners, and treatments.
- Perform quantitative risk analysis using **Annual Loss Expectancy (ALE)** and **Single Loss Expectancy (SLE)**.
- Evaluate security investments using **Return on Security Investment (ROSI)**.
- Develop Key Risk Indicators (KRIs) and a cybersecurity risk dashboard.
- Prepare an executive risk report with recommendations for senior management.

## Network Topology

The assessment focused on Quarrion Logistics' business systems, information assets, and third-party services.

The environment included the following systems and components:

- **Warehouse Management System (WMS):** Critical system supporting warehouse activities and delivery operations.
- **ERP for Finance and Payroll:** Supports financial transactions, payroll, and payment processing.
- **Customer Portal:** Enables customers to track deliveries and access invoices.
- **Fleet Telematics:** A third-party service supporting fleet tracking and delivery operations.
- **Customer and Pricing Data Exports:** Business information containing customer and pricing records.

**Network and security considerations:**

- Firewall protection for network traffic.
- Antivirus protection against malware.
- Multi-factor authentication (MFA), initially limited to executive email accounts.
- Nightly backups, with restoration tests identified as a gap.
- Third-party vendor dependencies and service availability.
- Remote-access credentials and network devices identified as potential ransomware attack paths.

**Note:** The source assessment did not specify network diagrams, IP addresses, subnets, VLANs, router configurations, or individual hardware specifications. The topology is therefore described at the business-system and security-asset level.

## Tools and Technologies

The following frameworks, methodologies, and technologies were used or referenced in the assessment:

- **STRIDE:** Threat modelling framework covering Spoofing, Tampering, Repudiation, Information Disclosure, Denial of Service, and Elevation of Privilege.
- **Attack Tree Analysis:** Used to break down ransomware attack paths and identify weaknesses.
- **Risk Assessment Matrix:** Used to evaluate likelihood and impact.
- **Asset Register:** Used to identify, classify, assign ownership, and determine asset values.
- **Microsoft Excel:** Used for risk calculations, quantitative analysis, and dashboard development.
- **Annual Loss Expectancy (ALE):** Used to estimate expected annual financial losses.
- **Single Loss Expectancy (SLE):** Used to estimate financial losses from individual incidents.
- **Annual Rate of Occurrence (ARO):** Used to estimate the expected frequency of risk events.
- **Exposure Factor (EF):** Used to calculate the proportion of asset value lost during an incident.
- **Return on Security Investment (ROSI):** Used to evaluate the financial value of security investments.
- **Key Risk Indicators (KRIs):** Used to monitor changes in risk exposure.
- **Firewall and Antivirus:** Existing security controls.
- **Multi-Factor Authentication (MFA):** Recommended to strengthen access security.
- **Endpoint Detection and Response (EDR):** Recommended to improve endpoint threat detection.
- **Security Information and Event Management (SIEM):** Recommended for security monitoring and event analysis.
- **Vulnerability Assessment and Penetration Testing:** Recommended to identify and address security weaknesses.
- **Cyber Insurance:** Evaluated as a risk transfer option.

## Configuration Steps

1. **Established the Risk Context and Appetite**
   - Defined Quarrion Logistics' business scope and critical operations.
   - Established likelihood and impact scoring scales from 1 to 5.
   - Identified the Board's risk appetite and tolerance.
   - Established that critical risks must not remain untreated and high risks require treatment plans within 90 days.

2. **Developed the Asset Register**
   - Identified five critical business assets.
   - Assigned asset owners and information classifications.
   - Applied Confidentiality, Integrity, and Availability (CIA) ratings.
   - Estimated Asset Values (AV) based on potential business losses.

3. **Performed STRIDE Threat Modelling**
   - Assessed the customer portal against six STRIDE threat categories.
   - Identified threats such as stolen customer credentials, invoice manipulation, unauthorized data access, and denial-of-service attacks.
   - Reviewed existing security controls.
   - Documented control gaps and recommended remediation measures.

4. **Developed an Attack Tree**
   - Selected ransomware as the highest-priority threat.
   - Identified possible attack paths, including phishing, unpatched network devices, and stolen remote-access credentials.
   - Identified weaknesses such as missing EDR, insufficient MFA, and inadequate backup recovery testing.

5. **Created the Qualitative Risk Register**
   - Identified and documented five major risks.
   - Assigned likelihood and impact scores.
   - Calculated risk ratings using likelihood multiplied by impact.
   - Assigned risk owners and recommended treatments.
   - Calculated residual risk following proposed controls.

6. **Performed Quantitative Risk Analysis**
   - Calculated SLE using Asset Value multiplied by Exposure Factor.
   - Calculated ALE using Annual Rate of Occurrence multiplied by SLE.
   - Estimated the organization's expected annual financial exposure before treatment.

7. **Evaluated Controls and ROSI**
   - Recommended security controls for each identified risk.
   - Estimated annual control implementation costs.
   - Calculated expected losses after treatment.
   - Evaluated the financial value of each proposed investment using ROSI.
   - Prioritized investments based on financial benefits, legal obligations, and organizational risk appetite.

8. **Evaluated the Cyber Insurance Transfer Option**
   - Assessed a proposed cyber insurance policy costing $45,000 annually.
   - Calculated the expected insurance payout and annual recovery.
   - Compared the financial benefits against the insurance premium.

9. **Developed the Key Risk Indicators Dashboard**
   - Established KRIs for backup restoration, privileged accounts without MFA, phishing-test click rates, overdue vendor reviews, disaster recovery testing, and overdue critical patches.
   - Defined Green, Amber, and Red thresholds.
   - Identified areas requiring immediate management attention.

10. **Prepared the Risk Dashboard and Executive Report**
    - Developed a visual dashboard showing risk exposure, expected annual losses, recommended security spending, ROSI, and KRI status.
    - Prepared an executive report highlighting key findings, recommended investments, and management decisions.

## Results and Findings

The assessment identified five major cybersecurity and operational risks:

| Risk | Inherent Score | Risk Rating |
|---|---:|---|
| Ransomware attack | 15 | Critical |
| Invoice fraud | 16 | Critical |
| Customer data portal breach | 10 | High |
| Telematics vendor outage | 9 | Medium |
| Insiders' data theft | 6 | Medium |

**Key quantitative findings:**

- **Expected annual loss before treatment:** $740,000.
- **Recommended security investment:** $275,000 annually.
- **Expected annual loss after treatment:** $139,000.
- **Overall ROSI:** 119%.
- **Available security budget:** $350,000.
- **Remaining budget:** $75,000.

**Recommended security controls included:**

- Enforcing MFA across WMS and ERP users.
- Implementing EDR and network segmentation.
- Maintaining tested backups on a separate network.
- Introducing supplier verification and segregation of duties.
- Implementing encryption, secure coding, SIEM, and vulnerability management.
- Strengthening third-party vendor monitoring and contingency planning.
- Improving audit logging and conducting periodic user access reviews.

**Key Risk Indicator findings:**

The dashboard identified several areas requiring attention:

- Backup restoration tests passed: 85%.
- Privileged accounts without MFA: 6.
- Phishing-test click rate: 9%.
- Overdue vendor reviews: 1.
- Days since last disaster recovery test: 400.
- Critical patches older than 30 days: 18%.

**Cyber Insurance Evaluation:**

The proposed cyber insurance policy had an annual premium of $45,000 and an expected annual payout of $21,000 based on the assessed ransomware loss scenario. The policy was therefore not considered cost-effective based on expected financial returns alone.

**Overall Project Outcome:**

The assessment demonstrated how structured risk management, quantitative analysis, and appropriate security controls can help an organization reduce financial exposure, strengthen cybersecurity, and improve operational resilience.

The recommendation was to fund security treatments for R1–R4 within the allocated budget and address insider access risks through cost-effective offboarding improvements and ongoing monitoring.

## Author

**Bolarinwa Olufunwa**

Junior Risk Analyst

**Project:** End-to-End Risk Assessment, Quantitative Analysis, Dashboard and Executive Report

**Organization:** Quarrion Logistics Inc.

**Programme/Student ID:** GRC-C26-09-NA-009

**Date:** December 17, 2026

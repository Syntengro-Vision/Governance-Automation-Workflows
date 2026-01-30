# CMMC-Compliant Log Verification Engine

## Overview
A production-ready Power Automate solution designed to automate the periodic review of security logs. This workflow eliminates "compliance drift" by forcing a documented interaction between the system and the responsible technician.

## Engineering Highlights
* **Zero-App Interface:** Utilizes Adaptive Card JSON payloads to deliver a high-frictionless UI directly within Microsoft Teams.
* **Audit-Ready Schema:** Maps multi-select choice data from Teams back to SharePoint Online, creating a defensible evidence trail.
* **Timeout Handling:** Implements "Configure Run After" logic to handle 7-day expiration events, ensuring administrative oversight of missed reviews.

## Skills Demonstrated
* Power Automate Logic (Conditionals, Scopes, Parallel Branches)
* Adaptive Card Design (JSON)
* Compliance Alignment (CMMC / NIST 800-171)
* SharePoint Architecture

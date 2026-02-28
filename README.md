# Logistics Orchestration Agent (Transportation Planning)

## Overview

Logistics Orchestration Agent (Transportation Planning) is an autonomous, workflow-driven system designed to automate shipment intake, route computation, and customer confirmation within supply chain operations.

The system leverages the **Gemini model** for structured data extraction and agent reasoning, orchestrated using **n8n** for enterprise-grade workflow automation. It converts unstructured shipment request emails into structured transportation plans, computes heavy-vehicle routes, and generates professional confirmations with minimal human intervention.

This project demonstrates how large language models can operate as practical logistics agents inside real-world transportation planning environments.

---

## Architecture

![Logistics Orchestration Agent Architecture](assets/architecture.png)

---

## Problem Statement

In many logistics operations, shipment requests arrive via unstructured emails. Transportation planners must manually:

- Extract shipment information  
- Enter data into internal systems  
- Convert addresses into GPS coordinates  
- Compute route distance and transit time  
- Send confirmation emails to customers  

This process is repetitive, time-consuming, and prone to human error.

The Logistics Orchestration Agent automates this pipeline end-to-end.

---

## System Architecture

The agent is built using:

- **n8n** for workflow orchestration  
- **Gemini model** for intelligent parsing and response generation  
- **OpenRouteService API** for geocoding and heavy-vehicle routing  
- **Google Sheets** as a lightweight transportation planning database  

### Workflow Stages

1. **Email Trigger**  
   The system monitors a dedicated mailbox for incoming shipment requests.

2. **AI-Based Shipment Parsing**  
   Gemini extracts structured logistics fields such as:
   - Shipment number  
   - Pickup and delivery addresses  
   - Time windows  
   - Temperature requirements  
   - Sender details  

3. **Data Recording**  
   Extracted information is stored in Google Sheets for operational visibility and traceability.

4. **Geocoding**  
   Pickup and delivery addresses are converted into latitude and longitude coordinates using OpenRouteService.

5. **Route Planning**  
   The system computes:
   - Driving distance (km)  
   - Estimated transit time (minutes)  
   using heavy-goods vehicle routing.

6. **Automated Confirmation**  
   The agent generates and sends a professional HTML confirmation email summarizing the transportation plan.


---

## Key Capabilities

- Autonomous shipment email understanding  
- Structured logistics data extraction  
- API-driven geocoding and route planning  
- Automated KPI computation (distance and transit time)  
- Intelligent customer confirmation generation  
- Reduced manual transportation planning effort  

---

## Technical Highlights

- Multi-step agent reasoning with structured output validation  
- Integration of LLM-based understanding with deterministic routing APIs  
- Heavy-goods vehicle routing support  
- Enterprise-ready automation using workflow orchestration  

---

## Use Cases

- Retail distribution logistics  
- Third-party logistics providers (3PL)  
- Fleet operations teams  
- Transportation Management System (TMS) augmentation  
- AI-enabled supply chain automation  

---

## Conclusion

Logistics Orchestration Agent (Transportation Planning) illustrates how AI agents powered by large language models can be embedded into logistics workflows to automate transportation planning tasks traditionally handled manually.

By combining intelligent parsing, routing computation, and workflow orchestration, the system functions as a lightweight AI-driven transportation management layer suitable for modern supply chain environments.

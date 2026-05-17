# The-Value-Chain-Architect-Diligence-to-Delivery---MK-Learn-Play-Company
This repository contains the comprehensive solution for the 72H-Hackathon Case in Round 2.1 of The Vanguard SCMission 2026 competition. The project focuses on an Integrated End-to-End Supply Chain Planning strategy for MK Learn &amp; Play for the year 2026, optimizing Production, Materials, and Logistic
---
## 🎯 Project Context & Objectives
* **Context:** MK Learn & Play is a Vietnam-based premium toy manufacturer exporting to demanding markets such as the United States, the United Kingdom, and Australia. The company operates under a Make-to-Order (MTO) model with strict inventory optimization goals.
* **Primary Objective:** Build an executable end-to-end supply chain plan that achieves at least a 98% customer order fulfillment rate.
* **Operational Rule:** Finished goods must be completed 1 to 2 weeks prior to the requested ship week to ensure shipment readiness and stable delivery performance.
* **Market Priority:** The US is the dominating market in both volume and value, making it the primary driver for production rhythms, followed by the UK. Australia represents a marginal flex load.

---

## 📂 Report Structure

### 1. Overview
* Outlines the company context, planning objectives, scope, and the overall planning approach.

### 2. Production Planning
* Converts weekly demand into a feasible master production plan and a detailed schedule.
* Utilizes Mathematical Optimization via Microsoft Excel Solver to allocate resources under strict Time Window and Capacity constraints.
* Includes an Agile Planning contingency playbook for an unexpected supply chain disruption involving a critical PCBA component with a 140-day lead time.

### 3. Materials and Inventory Planning
* Translates the production plan into specific material requirements through Bill of Materials (BOM) explosion.
* Classifies materials into Group O (overseas sourcing, long lead times >14 days) and Group L (local sourcing, short lead times) to set targeted safety stocks and reorder points based on replenishment behavior.

### 4. Logistics Planning
* Converts shipment volumes into carton and container loads, selecting optimal methods between FCL 20ft, FCL 40ft, and LCL.
* Employs a Market-Hub Consolidation strategy to group SKUs by destination (US, UK, AU) to transform fragmented shipments into full 40ft Container Loads during peak weeks.

---

## 🏆 Key Results & Achievements
* **Agile Risk Management:** Successfully protected 100% of the flagship Product A's volume, securing a $2.1 million revenue stream despite the severe PCBA component disruption.
* **Production Optimization:** Resolved the capacity bottleneck at Fixture 123AB using Heijunka (production leveling) techniques, driving the overall customer order fulfillment rate to meet the >98% target.
* **Logistics Financial Efficiency:** Identified a non-linear "freight rate trap" and used Market-Hub Consolidation to generate $15,600 in direct savings in May alone. This financial buffer effectively offset 37% of the emergency airfreight penalty incurred during the disruption.

---

## 🚀 Recommendations for Future Development
1. **Control Tower System:** Invest in a Control Tower or integrated cloud platforms for real-time tracking and end-to-end visibility from suppliers to the final customer warehouse.
2. **Dual-Sourcing Strategy:** Develop domestic or near-shore suppliers for core components with extremely long lead times (like the 140-day PCBA) to mitigate disruption risks and ease working capital pressure.
3. **AI Forecasting:** Leverage Artificial Intelligence and Machine Learning for accurate peak demand forecasting instead of relying on static models to facilitate smoother production leveling.
4. **Sustainability (ESG):** Research sustainable packaging solutions and optimize transportation routes (e.g., empty mile reduction) to comply with tightening carbon footprint regulations in the UK and Australia.

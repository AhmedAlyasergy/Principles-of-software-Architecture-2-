# Nexus Logistics System — Milestone 2: Software Architecture Document

This folder holds the **Milestone 2** deliverables for **Nexus Logistics System**, developed for the **CSE4203: Principles of Software Architecture** course at the College of Computing and Information Technology, AAST.

Milestone 2 turns the requirements from Milestone 1 into a documented architecture: the chosen style, the architectural views, the interfaces, the architecture decision records (ADRs), the traceability of every quality scenario, and the known risks.

---

## 👥 Team Members & Contribution Summary

| Member Name | Student ID | Responsibilities (Milestone 2) |
| :--- | :---: | :--- |
| **Jana Mohamed Samir** | `231006613` | Task 1: Updated Requirements Summary · Task 5: Component View (C4 Level 3) · Task 14: ADR-004 Authentication & Session · Task 17: Risks & Open Issues |
| **Ahmed Fawzy Alyasergy** | `231005915` | Task 2: Architectural Style Comparison · Task 4: Container View (C4 Level 2) · Task 8: Deployment View · Task 11: ADR-001 Architectural Style · Task 18: Final Assembly |
| **Nour Ahmed Maatouk** | `231014666` | Task 3: Pattern & Tactic → Quality Attribute Mapping · Task 7: Dynamic View #2 (Firestore Timeout) · Task 13: ADR-003 Availability Tactic · Task 16: Traceability Matrix |
| **Reem Hussien** | `231004206` | Task 6: Dynamic View #1 (Create → Price → Checkout) · Task 9: Data View · Task 10: Interfaces (REST / OpenAPI) · Task 12: ADR-002 Firestore · Task 15: ADR-005 REST/JSON & Error Handling |

The full task-by-task contribution table is on the last page of `ANRJ_Nexus Milestone 2.pdf`.

---

## 📂 Folder Structure & Key Deliverables

* 📄 **`ANRJ_Nexus Milestone 2.pdf`** *(Main Milestone 2 Deliverable)*
  * The complete Software Architecture Document: Cover Page, Table of Contents, Tasks 1–17, References (IEEE style), and Task 18 – the Contribution Table on the last page.

* 📁 **`/Milestone2 Diagrams`** *(Diagram Sources & Exports)*

| Diagram | View | Owner | Source file |
| :--- | :--- | :---: | :--- |
| Layered architecture (chosen style) | Architectural style (Section 2) | Ahmed | `fig1_layered_style.drawio` |
| Container Diagram | C4 Level 2 – Container View (Section 3) | Ahmed | `fig2_container_view.drawio` |
| Deployment Diagram | Deployment View (Section 3) | Ahmed | `fig3_deployment_view.drawio` |
| Firestore Timeout Sequence | Dynamic View #2 – quality-attribute scenario (Section 3) | Nour | `fig4_dynamic_view_firestore_timeout.drawio` |
| Backend Component Diagram | C4 Level 3 – Component View (Section 3) | Jana | `component_view.drawio` |
| Create → Price → Checkout Sequence | Dynamic View #1 (Section 3) | Reem | `dynamic_view_order_checkout.drawio` |

  * *Note: Every diagram has a legend (notation key) and an element catalog in `ANRJ_Nexus Milestone 2.pdf`. Diagrams were created with draw.io (diagrams.net). Open any `.drawio` file at [app.diagrams.net](https://app.diagrams.net) to view or edit it.*

---

## 📑 What the Document Contains

| SAD Section | Content | Tasks |
| :--- | :--- | :---: |
| **1. Updated Requirements Summary** | Milestone 1 quality attribute targets and their current status | 1 |
| **2. Architectural Style & Patterns** | Layered + MVC compared with Event-driven; every pattern and tactic mapped to the quality attribute it supports | 2, 3 |
| **3. Architectural Views** | Container (C4 L2), Component (C4 L3), two Dynamic views, Deployment and Data views — each with an element catalog | 4–9 |
| **4. Interfaces** | REST endpoints and OpenAPI-style specifications with error responses | 10 |
| **5. Architecture Decision Records** | ADR-001 to ADR-005 using the course ADR template | 11–15 |
| **6. Requirements Traceability** | Each quality attribute scenario mapped to elements, tactics and ADRs | 16 |
| **7. Risks & Open Issues** | Risks with mitigation plans, assumptions and open issues | 17 |

---

## 🏛️ Architecture at a Glance

* **Style:** Layered architecture with closed layers — Presentation → Business → Persistence → Database — and **MVC** in the Presentation layer. The in-process **Observer** pattern is kept for stock alerts and restock notifications.
* **Containers:** Web Frontend (HTML/CSS/JS) · Backend API (Java 17, Spring Boot) · Firebase Cloud Firestore · Restock audit log · Legacy Supplier System (through an Adapter).

**Key decisions (ADRs):**

| ADR | Decision |
| :--- | :--- |
| ADR-001 | Use a layered architecture with MVC |
| ADR-002 | Use Firebase Cloud Firestore as the data store |
| ADR-003 | Handle Firestore failures with a timeout, one retry and transactions |
| ADR-004 | Authentication and session management approach |
| ADR-005 | REST/JSON communication and consistent error handling |

---

## 🚀 Project Overview

**Nexus** is an enterprise-grade logistics and fulfillment engine designed to synchronize global retail operations. Built using **Spring Boot REST APIs** and **Firebase Cloud (Firestore)**, the system connects branch inventory hubs, dynamic pricing strategies, order lifecycle workflows, and legacy supplier integrations into a single synchronized operational engine.

---

## 🛠️ Course & Submission Info

* **Course:** CSE4203: Principles of Software Architecture
* **Instructor:** Dr. Nada Mahmoud Hassan
* **Teaching Assistant:** Eng. Mohamed Fareh
* **Milestone:** Milestone 2 — Software Architecture Document
* **Due date:** 9 December 2026

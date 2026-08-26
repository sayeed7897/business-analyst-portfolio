# Business Analyst Portfolio

**Associate Business Analyst**  
🔗 [GitHub Profile](https://github.com/sayeed7897) | 📍 Bengaluru, India  

---

## Professional Summary
Business Analyst with hands-on experience in business requirements elicitation, Business Requirements Document (BRD) authoring, Agile user stories (INVEST framework & Gherkin acceptance criteria), BPMN 2.0 process mapping, and data-driven customer retention modeling.

---

## Core Competencies & Toolkit
* **Core BA Artifacts:** BRD / FRD, Stakeholder RACI Matrix, Gap Analysis, Use Cases
* **Agile Requirements Engineering:** User Stories, Gherkin Syntax (Given-When-Then), Jira Backlog Grooming
* **Process Engineering:** As-Is vs. To-Be Workflows, BPMN 2.0, Flowcharts (Draw.io / Lucidchart)
* **Data & Analytics:** SQL, Customer Segmentation, Data Visualization, Python/Pandas

---

## Featured Project

### E-Commerce Customer Retention & Loyalty Tier Optimization Platform
* **Domain:** E-Commerce / Customer Lifecycle Management & Retention
* **Tools & Techniques:** Data Analytics (Python/Pandas), BPMN 2.0 Process Modeling, Jira Agile Backlog, BRD Documentation
* **Primary Deliverables:** 
  * 📄 [Download Formal BRD (PDF)](./BRD_Customer_Retention_Optimization.pdf)
  * 📊 [Raw Customer Dataset (CSV)](./E-commerce%20Customer%20Behavior%20-%20Sheet1.csv)
  * 🗺️ [Process Workflow Diagram (PNG)](./process_workflow_diagram.png)
  * 📈 [Analytics Dashboard (PNG)](./dashboard_visual.png)

---

#### 1. Executive Summary & Problem Context
An extensive behavioral audit of 350 active customer accounts revealed severe customer churn and revenue leakage in the entry and mid-tier cohorts:
* **Gold Tier:** $1,311.14 average spend | 17.6 items | 17.9 days inactivity | 100% Satisfied.
* **Silver Tier:** $748.43 average spend | 11.7 items | 30.3 days inactivity | Moderate churn risk.
* **Bronze Tier:** $473.39 average spend | 8.5 items | 31.6 days inactivity | Accounts for 100% of reported customer dissatisfaction (116 Unsatisfied, 107 Neutral accounts).

---

#### 2. Analytics Dashboard & Business Metrics
![Analytics Dashboard](./dashboard_visual.png)

---

#### 3. Process Workflows (As-Is vs. To-Be BPMN Map)
![Process Workflow Diagram](./process_workflow_diagram.png)

* **As-Is Process (Current Inefficiency):** `Customer Purchases` ➔ `No Automated Activity Audit` ➔ `Inactivity Exceeds 30 Days` ➔ `High Churn & Dissatisfaction`
* **To-Be Process (Automated Solution):** `Daily System Audit` ➔ `Inactivity >= 30 Days?` ➔ **[Yes]** `Trigger 15% Dynamic Voucher & Cart Tier Progress Bar` ➔ `Customer Returns & Upgrades Tier`

---

#### 4. Stakeholder RACI Matrix
| Stakeholder Role | Elicitation & BRD | System Architecture | Feature Build & QA | Deployment & CSAT |
| :--- | :---: | :---: | :---: | :---: |
| **Product Manager** | Accountable (A) | Consulted (C) | Accountable (A) | Accountable (A) |
| **Business Analyst** | Responsible (R) | Consulted (C) | Consulted (C) | Informed (I) |
| **Engineering Lead** | Consulted (C) | Responsible (R) | Responsible (R) | Informed (I) |
| **QA Team** | Informed (I) | Informed (I) | Responsible (R) | Informed (I) |
| **Customer Success** | Consulted (C) | Informed (I) | Informed (I) | Responsible (R) |

---

#### 5. Agile User Stories & Acceptance Criteria (Gherkin Syntax)

##### User Story 1: Automated Inactivity Discount Voucher
* **Story:** *As a churn-risk customer (inactivity ≥ 30 days), I want to receive an automated personalized discount code so that I am financially incentivized to make a repeat purchase.*
* **Acceptance Criteria:**
  * **Given** a customer account has `Days_Since_Last_Purchase >= 30`
  * **And** the account status is marked as "Active"
  * **When** the automated re-engagement engine runs its daily batch audit
  * **Then** generate a unique 15% discount code valid for 14 calendar days
  * **And** send an email and push notification containing the voucher code.

##### User Story 2: Cart Loyalty Tier Upgrade Progress Bar
* **Story:** *As a Bronze-tier buyer, I want to see my spending progress toward Silver-tier perks during checkout so that I can add more items to qualify for savings.*
* **Acceptance Criteria:**
  * **Given** a Bronze-tier customer is reviewing their active cart
  * **And** cumulative lifetime spend plus cart total is less than $700.00
  * **When** the cart order summary component mounts
  * **Then** render a visual progress bar showing the remaining spend needed to unlock Silver tier
  * **And** display a tooltip detailing upcoming benefits (e.g., free shipping).

##### User Story 3: Automated Low-CSAT Support Escalation
* **Story:** *As a Customer Support Manager, I want any negative customer rating (≤ 3.5) automatically converted into an urgent ticket so that our care team can resolve friction points before churn occurs.*
* **Acceptance Criteria:**
  * **Given** a customer submits an order review
  * **When** the submitted "Average Rating" is <= 3.5 or satisfaction level is "Unsatisfied"
  * **Then** generate a high-priority ticket in the support queue within 60 minutes
  * **And** populate the ticket with customer order history and tier details.

---

#### 6. Formal Specification Download
The complete, multi-page enterprise Business Requirements Document is available here:  
👉 **[Download Formal BRD (PDF)](./BRD_Customer_Retention_Optimization.pdf)**

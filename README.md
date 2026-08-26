# Business Analyst Portfolio

**Associate Business Analyst**  
🔗 [GitHub Profile](https://github.com/sayeed7897) | 📍 Bengaluru, India  

---

## Professional Summary
Business Analyst with hands-on experience in requirements elicitation, Business Requirements Document (BRD) authoring, Agile user stories (INVEST framework & Gherkin acceptance criteria), BPMN process mapping, and data-driven customer retention analytics.

---

## Core Skills & Tools
* **BA Deliverables:** BRD / FRD, Stakeholder RACI Matrix, Gap Analysis, Use Cases
* **Agile & Requirements:** User Stories, Gherkin Syntax (Given-When-Then), Jira, Backlog Grooming
* **Process Modeling:** As-Is vs. To-Be Workflows, BPMN 2.0, Flowcharts (Draw.io / Lucidchart)
* **Data & Analytics:** SQL, Data Visualization, Customer Segmentation, Python/Pandas

---

## Featured Projects

### Project 1: E-Commerce Customer Retention & Loyalty Tier Optimization
* **Domain:** E-Commerce / Customer Lifecycle Management
* **Tools:** Draw.io, Data Analytics, Jira Format, BRD Documentation
* **Data Source:** [E-Commerce Customer Behavior Dataset](./E-commerce%20Customer%20Behavior%20-%20Sheet1.csv)

#### 1. Executive Summary & Problem Statement
Analysis of 350 customer accounts identified significant revenue risk and user drop-off concentrated within lower membership tiers:
* **Gold Tier:** $1,311.14 average spend | 17.6 items | 17.9 days inactivity | 100% Satisfaction.
* **Silver Tier:** $748.43 average spend | 11.7 items | 30.3 days inactivity | Moderate churn risk.
* **Bronze Tier:** $473.39 average spend | 8.5 items | 31.6 days inactivity | Accounts for 100% of reported customer dissatisfaction (116 Unsatisfied, 107 Neutral).

#### 2. Business Objectives
* Reduce 30+ day purchase inactivity by 20% across Bronze and Silver cohorts.
* Increase tier upgrade conversions from Bronze to Silver by 15% through personalized threshold incentives.
* Decrease customer dissatisfaction rates by 25% within two business quarters.

#### 3. Stakeholder RACI Matrix
* **Product Manager:** Accountable (A) — Final feature sign-off and release roadmap.
* **Business Analyst:** Responsible (R) — Elicitation, BRD authoring, user stories, and acceptance validation.
* **Engineering / Dev Team:** Consulted (C) — Technical feasibility, API integrations, and database triggers.
* **Customer Success / Support:** Informed (I) — Workflow updates and customer escalation protocols.

#### 4. Agile User Stories & Acceptance Criteria (Gherkin Syntax)

* **Story 1: Automated Inactivity Discount Trigger**
  * **User Story:** *As a churn-risk customer (inactivity ≥ 30 days), I want to receive an automated personalized discount code so that I am incentivized to make a repeat purchase.*
  * **Acceptance Criteria:**
    ```gherkin
    Given a customer account has Days_Since_Last_Purchase >= 30
    When the weekly re-engagement engine runs
    Then generate a 15% discount code and display it on their account portal and email notification.
    ```

* **Story 2: Cart Loyalty Tier Progress Visualizer**
  * **User Story:** *As a Bronze-tier buyer, I want to see my spending progress toward Silver-tier perks during checkout so that I add more items to qualify.*
  * **Acceptance Criteria:**
    ```gherkin
    Given a Bronze-tier user is on the cart page with total spend < $700
    When they review the order summary
    Then display a progress bar showing remaining spend needed to unlock Silver perks.
    ```

* **Story 3: Low-Satisfaction Escalation Queue**
  * **User Story:** *As a Customer Support Lead, I want low satisfaction ratings flagged immediately so that our team can resolve issues before customer churn occurs.*
  * **Acceptance Criteria:**
    ```gherkin
    Given a customer submits an "Unsatisfied" rating (Average Rating <= 3.5 / 5.0)
    When the record is updated in the database
    Then trigger an escalation ticket in the support queue within 1 hour.
    ```

#### 5. Process Workflows
* **As-Is Process:** `Customer Completes Purchase` ➔ `No Automated Inactivity Check` ➔ `Inactivity Exceeds 30 Days` ➔ `Customer Churns / Unsatisfied`
* **To-Be Process:** `Daily System Audit` ➔ `Check: Days Since Last Purchase > 30?`
  * **[Yes]** ➔ `Trigger 15% Re-engagement Discount` ➔ `Display Tier Upgrade Visualizer on Cart` ➔ `Repeat Order Placed`
  * **[No]** ➔ `Maintain Standard Marketing Cadence`

# Digital Payment Fraud Detection & Risk Mitigation System

## 📌 Executive Summary
An end-to-end Business Analysis case study for an Automated Payment Fraud Detection and Real-Time Alert Engine. The system evaluates transaction parameters in real time to mitigate unauthorized card activity, eliminate manual review bottlenecks, and streamline fraud dispute workflows.

---

## 🎯 Business Problem & Objectives
* **Business Problem:** High volumes of unauthorized digital card transactions lead to chargeback penalties, operational backlogs, and customer churn.
* **Objective:** Design an automated rule-based triage system that evaluates transactions in real time, auto-blocks high-risk activity, and triggers multi-channel alerts.
* **Key Success Metrics:**
  * Reduce manual investigation turnaround time from 24 hours to < 30 minutes.
  * Decrease false-positive customer card blocks by 15%.
  * Achieve a 98% capture rate on compromised merchant terminal attempts.

---

## 📋 Business Requirements & Specifications

### 1. Functional Requirements (FR)
* **FR-01:** The system shall evaluate transaction parameters (`Transaction Amount`, `Merchant ID`, `Transaction Hour`) against risk scoring rules.
* **FR-02:** Flagged transactions (`Fraudulent Flag = 1`) must instantly generate a two-way SMS/App push notification to the cardholder.
* **FR-03:** Transactions exceeding a risk score threshold of 75 must be placed on temporary hold and routed to the Fraud Queue.

### 2. Agile User Stories & Acceptance Criteria (Gherkin Format)

#### User Story 1: Real-Time Fraud Notification
* **As a** Cardholder,
* **I want** an instant SMS alert when an anomalous transaction occurs on my card,
* **So that** I can verify or block unauthorized transactions immediately.
* **Acceptance Criteria:**
  * **Given** a transaction triggers a risk flag (`Fraudulent Flag = 1`),
  * **When** the transaction is processed through the payment gateway,
  * **Then** send an SMS verification prompt within 5 seconds with options to approve or decline.

#### User Story 2: Fraud Analyst Investigation Dashboard
* **As a** Fraud Risk Analyst,
* **I want** a dedicated dashboard displaying aggregated transactions by `Merchant ID` and risk score,
* **So that** I can identify merchant-level compromise patterns and update blacklists.
* **Acceptance Criteria:**
  * **Given** a merchant ID logs $\ge 3$ fraudulent attempts within 24 hours,
  * **When** the daily summary refresh runs,
  * **Then** flag the merchant ID as "High Risk - Pending Audit" in the portal.

---

## 🔄 Business Process Mapping (As-Is vs. To-Be)

* **As-Is Process:** Customer initiates transaction ➔ Transaction auto-approved ➔ Customer identifies fraud days later ➔ Manual dispute logged ➔ Bank initiates manual investigation ➔ Financial loss / Chargeback.
* **To-Be Process:** Customer initiates transaction ➔ Automated Rule Engine assesses risk parameters in real time ➔ If Low Risk ➔ Auto-approve; If High Risk ➔ Auto-hold + Instant 2FA alert ➔ Cardholder verifies or Analyst investigates.

---

## 📊 Data Insights & SQL Queries

### 📈 Risk Surveillance & Analytics Dashboard
![Fraud Detection Dashboard](fraud_detection_dashboard.png)

```sql
-- 1. Identify high-risk transaction distribution by hour of day
SELECT 
    `Transaction Hour`,
    COUNT(*) AS total_transactions,
    SUM(`Fraudulent Flag`) AS fraud_count,
    ROUND(SUM(`Fraudulent Flag`) * 100.0 / COUNT(*), 2) AS fraud_rate_percentage
FROM credit_card_fraud_dataset
GROUP BY `Transaction Hour`
ORDER BY fraud_rate_percentage DESC;

-- 2. Detect high-frequency merchant terminals with fraudulent records
SELECT 
    `Merchant ID`,
    COUNT(*) AS total_attempts,
    SUM(`Fraudulent Flag`) AS confirmed_fraud,
    AVG(`Transaction Amount`) AS avg_ticket_size
FROM credit_card_fraud_dataset
GROUP BY `Merchant ID`
HAVING confirmed_fraud >= 2
ORDER BY confirmed_fraud DESC;

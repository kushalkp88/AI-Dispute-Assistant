# **AI Dispute Assistant**

A hybrid rule-based and machine-learning system designed to classify payment disputes, recommend appropriate resolutions, and enable natural-language operational insights. The project also includes optional bonus functionality such as fuzzy duplicate detection and dispute trend visualization.

---

## **1. Overview**

Fintech platforms frequently encounter payment disputes such as:

* Duplicate charges
* Failed or declined transactions
* Fraud or unauthorized activity
* Refund delays
* Other miscellaneous issues

This project implements an AI assistant that automates the core decision-making steps involved in dispute investigation, while remaining explainable and operationally realistic.

The solution supports:

1. **Dispute classification**
2. **Resolution recommendation**
3. **Prompt-based analytics**
4. **Fuzzy duplicate transaction detection (bonus)**
5. **Trend visualizations and case-history tracking (bonus)**

---

## **2. Dispute Classification (Task 1)**

The classification system uses a **hybrid model**:

* A **rule-based layer** that identifies deterministic keywords.
* A **TF-IDF + Logistic Regression** model trained using weak supervision.
* An **arbitration layer** that selects the final category, confidence, and explanation.

Output columns:

* `dispute_id`
* `predicted_category`
* `confidence`
* `explanation`

Categories include:

* DUPLICATE_CHARGE
* FAILED_TRANSACTION
* FRAUD
* REFUND_PENDING
* OTHERS

---

## **3. Resolution Recommendation (Task 2)**

Each predicted category is mapped to an operational action:

| Category           | Suggested Action         |
| ------------------ | ------------------------ |
| DUPLICATE_CHARGE   | Auto-refund              |
| FAILED_TRANSACTION | Escalate to bank         |
| FRAUD              | Mark as potential fraud  |
| REFUND_PENDING     | Manual review            |
| OTHERS             | Ask for more information |

Output columns:

* `dispute_id`
* `suggested_action`
* `justification`

---

## **4. Prompt-Based Querying (Task 3)**

A lightweight query interface supports natural-language questions such as:

* “How many duplicate charges today?”
* “List unresolved fraud disputes.”
* “Break down disputes by type.”

In addition, an **LLM-powered analytics layer (Bot)** converts human queries into pandas code and executes it safely to return results.

This demonstrates extensibility toward an internal AI copilot for operations.

---

## **5. Bonus Features**

### **Fuzzy Duplicate Detection**

Using **rapidfuzz**, the bonus notebook identifies likely duplicate transactions based on:

* Text similarity
* Amount proximity
* Timestamp closeness

### **Trend Visualizations**

Using **matplotlib** and **seaborn**, the notebook visualizes:

* Dispute volume over time
* Category distribution patterns
* Potential anomalies

### **Case History Tracking**

A simple workflow simulates:

* Open → Investigating → Resolved states

These additional tasks reflect real-world reconciliation and dispute-management needs.

---

## **6. Installation**

Install all dependencies:

```
pip install -r requirements.txt
```

Python 3.10 or 3.11 is recommended.

---

## **7. Running the Notebooks**

1. Launch JupyterLab:

```
jupyter lab
```

2. Open and execute:

* `AI_Dispute_Assistant.ipynb` for the main tasks
* `bonus.ipynb` for optional enhancements

---

## **8. Key Highlights for Reviewers**

* The hybrid classifier maintains **interpretability**, critical for regulated financial workflows.
* Confidence scores and explanations accompany every prediction.
* The architecture balances **rule precision** with **ML flexibility**.
* The bonus notebook demonstrates deeper analytical capability and data quality checks.
* The Bot shows how this system can scale into an internal AI operations assistant.


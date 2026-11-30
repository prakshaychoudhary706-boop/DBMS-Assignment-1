# DBMS Assignment 1 – CampusBites ERD

**Student:** Prakshay Choudhary  
**Institution:** REVA Academy for Corporate Excellence  
**Course / Module:** DBMS and SQL Laboratory – Data Modelling (Conceptual Design)

---

## About the Project

This project focuses on designing an Entity-Relationship Diagram (ERD) for **CampusBites**, a campus-based food delivery system. The database design is developed using 15 business requirements that describe the system's entities, attributes, relationships, and constraints.

The ER diagram follows **Chen Notation** and was created using [draw.io](https://app.diagrams.net/).

## Project Files

| File Name | Description |
|---|---|
| `prakshay_choudhary_dbms.pdf` | Final assignment report (5 pages) |
| `prakshay_choudhary_dbms.drawio` | Editable source file of the ER diagram |

## Report Overview

The submission is organized into four sections:

### Step 1 – Business Requirements Analysis
- Identifies nouns and verbs from all 15 business rules.
- Explains the entities, attributes, and relationships derived from each rule.
- Highlights unclear requirements that need clarification from the business owner.

### Step 2 – ER Diagram Design
- Presents the ER diagram using Chen Notation.
- Explains how the 10 required ERD features are represented.
- Documents the assumptions made during the database design process.

### Step 3 – Validation Matrix
- Maps each business rule to its corresponding ERD representation.
- Verifies relationships, cardinality, and participation constraints.
- Highlights limitations of the conceptual ER model.

### Step 4 – Questions and Reflection
- Lists questions that require clarification from the business owner.
- Reflects on the challenges faced during ER diagram development and requirement analysis.

## ER Diagram – Design Summary

**Entities (10):**
1. Restaurant
2. MenuItem
3. Customer
4. Address
5. Order
6. OrderItem
7. Rider
8. Payment
9. Rating
10. PromoCode

**Key ERD Components:**

- **Weak Entity:** OrderItem, identified using the partial key `line_no`.
- **Identifying Relationship:** Order – contains – OrderItem.
- **Many-to-Many (M:N) Relationship:** Order – includes – MenuItem, represented through OrderItem.
- **Unary Relationship:** Rider – referred by – Rider, with the roles `referrer` and `referee`.
- **Relationship Attributes:** `quantity` and `price_at_time`.
- **Cardinality and Participation:** Specified for every relationship.

The diagram uses Chen notation with entity rectangles, relationship diamonds, key attributes, and participation indicators. Foreign keys are not shown, as the design focuses on the conceptual ER model.

## How to View the Files

### View the PDF Report
Open `prakshay_choudhary_dbms.pdf` directly from the repository to review the complete assignment.

### Open the Editable ER Diagram
1. Visit [draw.io](https://app.diagrams.net/).
2. Select **File → Open From → Device**.
3. Choose `prakshay_choudhary_dbms.drawio`.
4. View or edit the ER diagram.

## Repository Structure

```text
DBMS-Assignment-1/
│
├── README.md
├── prakshay_choudhary_dbms.pdf
└── prakshay_choudhary_dbms.drawio
```

---

**Project:** CampusBites – Database Modelling  
**Assignment:** DBMS Assignment 1  
**Institution:** REVA Academy for Corporate Excellence

DBMS Assignment 1 - CampusBites ERD

Student: Prakshay Choudhary
Institution: REVA Academy for Corporate Excellence
Course / Module: DBMS and SQL Laboratory - Data Modelling (Conceptual Design)

About

This assignment builds an Entity-Relationship Diagram (ERD) for CampusBites, a campus food-delivery system, starting from 15 written business rules. The diagram uses Chen notation and was drawn in draw.io.

Files
File	Description
prakshay_choudhary_dbms.pdf	Final submission report (5 pages)
prakshay_choudhary_dbms.drawio	Editable ER diagram source (open in draw.io)



Contents of the report
Step 1 - Read and mark the rules: nouns, verbs and what each of the 15 rules implies, plus unclear rules.
Step 2 - ER diagram: how the 10 required features appear in the diagram, and the assumptions made.
Step 3 - Validation matrix: each rule mapped to what was drawn, with the limits of an ERD.
Step 4 - Questions and reflection: questions for the business owner and a short reflection.
ERD summary


Entities (10): Restaurant, MenuItem, Customer, Address, Order, OrderItem, Rider, Payment, Rating, PromoCode
Weak entity: OrderItem (partial key line_no)
Identifying relationship: Order - contains - OrderItem
M:N relationship: Order - includes - MenuItem (realised through OrderItem)
Unary relationship: Rider - referred by - Rider (roles: referrer, referee)
Relationship attributes: quantity, price_at_time
Cardinality and participation are shown on every relationship; no foreign keys are drawn.


How to view
PDF: open prakshay_choudhary_dbms.pdf directly on GitHub.

draw.io file: go to app.diagrams.net -> File -> Open from -> Device and select prakshay_choudhary_dbms.drawio.
Repository structure


DBMS-Assignment-1/
├── README.md
├── prakshay_choudhary_dbms.pdf
└── prakshay_choudhary_dbms.drawio

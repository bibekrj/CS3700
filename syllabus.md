# CS 3700 - Intro to Databases & Modeling

---

## Instructor Information  
- **Instructor:** Bibek Raj Joshi 
- **Email:** <bibek.joshi@wright.edu>
- **Office Hours:** Mondays, Tuesdays, Wednesdays, & Thursday 11:30 AM – 12:30 PM  
- **Location:** Russ Engineering Center RC 331

---

## Schedule Information  
- **Class Schedule:** Monday, Wednesday & Friday, 10:10 AM - 11:05 AM
- **Exam Schedule:** TBD
- **Location:** Russ 150

---

## Course Description  
This course introduces the fundamental concepts of database systems with an emphasis on data modeling and relational design. Topics include the role and historical development of database management systems and logical data models, conceptual modeling using Entity-Relationship (ER) diagrams, relational schema design, SQL programming, normalization, transactions, integrity constraints, indexing, security, basic database administration, stored procedures and triggers, enterprise database systems, and an introduction to non-relational databases. Students will design, implement, administer, and query relational databases in the context of real-world and enterprise applications.

---

## Prerequisite  
Undergraduate level CS 1180 Minimum Grade of D or Undergraduate level CS 1160 Minimum Grade of D or Undergraduate level CEG 2170 Minimum Grade of D

---

## Resources  
Students will be provided with online reference material throughout the course. Textbook(s) can be purchased at the student’s discretion and may better support different learning styles.

- Database Design for Mere Mortals: A Hands-on Guide to Relational Database Design - Michael J. Hernandez
- MySQL Crash Course: A Hands-on Introduction to Database Development - Rick Silva

### Other Online Resources 
- [W3Schools](https://www.w3schools.com/sql/)  
- [Geeksforgeeks](https://www.geeksforgeeks.org/sql/sql-tutorial/)  

---

## Software  
- **[MariaDB/Mysql](https://mariadb.org/)**

- **[DBeaver](https://dbeaver.io/)**

- **[Visual Studio Code](https://code.visualstudio.com/)**  

- **Terminal Emulator Options:**  
  - WSL2 (Windows)  
  - Git Bash (Windows)  
  - Terminal (Mac/Linux)  


- **Git & GitHub Account**  
  - [Install Git](https://git-scm.com/downloads)  
  - [Create a GitHub account](https://github.com/)  
    - Use your `wright.edu` email address to access the [GitHub Student Developer Pack](https://education.github.com/pack).  

---

## Communication  
- **Pilot** for assignment submissions, course materials, and grades.  
  - [Pilot](https://pilot.wright.edu/)  

- **Discord** will be the primary platform for class communication, questions, and troubleshooting.  
  - Wright State CSE Discord Server: https://discord.gg/pMUMzTt  
  - Course channels: `#cs-class-selection` . You will need to click on the selection before you can access the discord channel.  
  - Verified accounts appear in green or gold, depending on role.  

**Note:** It is the student’s responsibility to check Pilot, Wright State email, and the course Discord server regularly (at least once daily) for announcements, resources, and clarifications.  

---

## Evaluation & Grading  
Labs / Homework: 30%     
Midterm: 20%     
Final Exam: 20%     
Project: 25%     
Participation: 5%     


**Grading Scale**  
- 90–100: A  
- 80–89: B  
- 70–79: C  
- 60–69: D  
- 0–59: F  

*Final grades are at the discretion of the instructor.*  

If you have personal concerns about grading, course progress, or extension requests, please email the course instructor directly.  

---

## Attendance Policy  
Attendance is mandatory and will be recorded periodically. This is an in-person course, you are expected to attend all sessions. If you miss class due to illness or personal reasons, you are responsible for catching up on material and practice activities and providing early notice when possible.

---

## Assignment, Quiz, & Exam Policy  
- **Assignments** must be submitted via Pilot Dropbox. Ensure you upload and click *Submit*; you should receive an email confirmation. Failure to receive confirmation means the assignment was not submitted.  
- No late work will be accepted without prior approval. Extension requests must be made in advance due to personal circumstances.  
- Computer issues, data loss, or insufficient upload time are not valid excuses for late submissions.  
- **Quizzes** will be completed online and may be taken outside of class.  
- **Exams** will be administered in person. Dates for both will be announced in advance.  
- Students needing adjustments must notify the instructor promptly.  

---

## Students with Disabilities  
Any student with a disability (physical or mental) must register with the **Office of Disability Services (ODS)** to determine accommodations. Students are responsible for informing the instructor of approved accommodations as early as possible and scheduling extended-time exams with the ODS Proctoring Center.  

---

## Technology Requirements  
Students must have regular access to a computer and the internet. If your personal system becomes unavailable, the following resources are available:  

- **CECS Computer Labs** – Rooms 152B & 152D (open 24/7)  
- **Campus Computer Labs** – Library & Library Annex ([full list here](https://www.wright.edu/information-technology/computer-labs))  
- **Laptops2Go** – Short-term laptop checkout ([Laptops2Go Service](https://www.wright.edu/information-technology/laptops2golaptop-check-out-service))  

If none of these options resolve your issue, email the instructor immediately.  

---

## Academic Misconduct  
Students must adhere to Wright State University’s academic integrity standards. Academic dishonesty includes (but is not limited to):  

- Cheating  
- Plagiarism  
- Misrepresentation of work  
- Use of **generative AI tools** to create or edit assignments  

All work submitted must be original. Any external sources must be properly cited. Unauthorized collaboration or resubmission of prior work without explicit permission will be treated as plagiarism.  

**Sanctions may include:**  
- A zero on the assignment  
- Reduction of the final grade  
- Failure of the course  

---

## Learning Objectives  
Upon successful completion of this course, students will be able to:

- Explain the role of database systems in modern software applications.
- Describe the historical development of database management systems and logical data models.
- Develop conceptual data models using Entity-Relationship (ER) diagrams to capture the information requirements of an enterprise.
- Translate conceptual data models into relational schemas.
- Design normalized database schemas using formal normalization techniques.
- Create, modify, and query relational databases using SQL.
- Apply integrity constraints and transactions to ensure data correctness.
- Analyze basic performance and security considerations
- Demonstrate the use of stored procedures and triggers in a client/server database environment.
- Evaluate when relational vs NoSQL databases should be used

---

## Course Topics & Roadmap  

> The following schedule outlines the planned sequence of topics for the semester. The instructor reserves the right to adjust the schedule as necessary to meet instructional objectives.

---

### **Week 1 — Introduction to Databases and DBMS Concepts**
- Data versus information
- Motivation for database systems
- Database versus DBMS
- File systems versus database systems
- Historical development of database management systems
- Evolution of logical data models, including hierarchical, network, relational, and modern non-relational models
- Overview of DBMS architecture and users
- Introduction to the database design process

### **Week 2 — Conceptual Data Modeling I: ER Fundamentals**
- Entities, attributes, and relationships
- Keys
- Cardinality and participation constraints
- ER diagram notation and conventions

### **Week 3 — Conceptual Data Modeling II: Advanced ER Design**
- Weak entities
- Composite and multivalued attributes
- Generalization and specialization (if time permits)
- Design guidelines and common modeling errors
- Comprehensive ER modeling case study

### **Week 4 — The Relational Data Model and ER-to-Relational Mapping**
- Relations, tuples, attributes, and domains
- Schema versus instance
- Conceptual integrity constraints
- Mapping entities and relationships to relational schemas
- Resolving many-to-many relationships

### **Week 5 — Schema Quality, Anomalies, and Functional Dependencies**
- Redundancy and update anomalies (insertion, deletion, modification)
- Motivation for schema refinement
- Functional dependencies and their role in design

### **Week 6 — Normalization and Schema Refinement**
- First, Second, and Third Normal Forms (1NF, 2NF, 3NF)
- Boyce–Codd Normal Form (BCNF), if time permits
- Lossless decomposition and dependency preservation
- Design tradeoffs and controlled denormalization

### **Week 7 — Midterm Examination and Design Integration**
- In-class midterm examination
- Review of the complete database design process:
  - Requirements analysis → ER modeling → relational schema → normalized design

### **Week 8 — SQL Data Definition Language (DDL): Schema Implementation**
- `CREATE TABLE` and data types
- `PRIMARY KEY` and `FOREIGN KEY` constraints
- `NOT NULL`, `UNIQUE`, and `CHECK` constraints
- `ALTER TABLE` and `DROP TABLE`
- Implementing normalized schemas in SQL

### **Week 9 — SQL Data Manipulation Language (DML): Data Management**
- `INSERT`, `UPDATE`, and `DELETE` statements
- Data loading and modification
- Constraint enforcement in practice

### **Week 10 — SQL Queries I: Basic Retrieval**
- `SELECT` and `FROM`
- `WHERE` clause and conditional expressions
- `ORDER BY`, `DISTINCT`, `LIMIT`
- Pattern matching and set membership (`LIKE`, `IN`, `BETWEEN`)

### **Week 11 — SQL Queries II: Joins and Aggregation**
- `INNER`, `LEFT`, and `RIGHT` joins
- Queries over many-to-many relationships
- Aggregate functions: `COUNT`, `SUM`, `AVG`, `MIN`, `MAX`
- `GROUP BY` and `HAVING`

### **Week 12 — SQL Queries III: Subqueries and Advanced Queries**
- Nested subqueries
- `IN` and `EXISTS`
- Correlated subqueries
- Query formulation strategies
- Introduction to stored procedures
- Introduction to database triggers
- Creating and using stored procedures and triggers in MySQL
- Role of stored procedures and triggers in client/server database applications

### **Week 13 — Transactions, Performance, and Security**
- Transactions and ACID properties
- `COMMIT` and `ROLLBACK`
- Indexing and performance considerations (conceptual)
- Users, roles, and privileges
- SQL injection and basic security concepts
- Backup and recovery (conceptual overview)

### **Week 14 — Modern Database Systems and NoSQL**
- Motivation for non-relational databases
- Overview of document, key-value, and column-store systems
- Tradeoffs between relational and NoSQL systems (conceptual)
- Role of relational and non-relational database systems in enterprise applications
- Database systems supporting enterprise information needs and applications

### **Week 15 — Final Exam and Review**
- Comprehensive course review and final exam preparation
- Review and integration of database design, SQL, transactions, administration, security, and enterprise database concepts

---

## Final Project  
Release and Submission timeline: TBD

The final project will require students to apply the database design and implementation process in the context of a real-world or enterprise application. Project work may include requirements analysis, ER modeling, relational schema design, normalization, SQL implementation and querying, integrity constraints, transactions, and appropriate security and administration considerations.
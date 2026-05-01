# Chapter 3: DBMS Architecture and ANSI-SPARC

**By Ayen Geoffrey Alexander**  
📧 ayengeoffreyalexander5@gmail.com | 📱 +256767765070

---

## 🎯 Learning Objectives

- Understand the three-schema architecture (ANSI-SPARC)
- Learn about external, conceptual, and internal levels
- Understand data independence (logical and physical)
- Identify DBMS architecture components
- Learn about data mapping between levels

---

## 3.1 Introduction to Database Architecture

The **ANSI-SPARC architecture** (1975) is the most influential framework for database design, separating the database system into three abstraction levels.

---

## 3.2 The Three-Schema Architecture

### 3.2.1 External Level (View Level)

Describes how individual users view the database.

**Characteristics:**
- Multiple external views possible
- Shows only relevant data to specific users
- Provides security by restricting access

**Example: University Database Views**

| User | Sees | Hidden |
|------|------|--------|
| Student | Own grades, courses | Other students' data, fees |
| Professor | Teaching courses, grades | Financial data |
| Fee Clerk | Payments, dues | Grades, courses |
| Admin | Everything | Nothing |

### 3.2.2 Conceptual Level (Logical Level)

Describes **what** data is stored and relationships.

**Characteristics:**
- Single conceptual schema for entire database
- Entities, attributes, relationships
- Constraints and business rules
- Hides physical storage details

**Example: University Schema**
```
Entities:
- Student (StudentID, Name, DOB, Address, Program)
- Course (CourseID, Title, Credits, Department)
- Enrollment (StudentID, CourseID, Grade, Semester)
- Professor (ProfID, Name, Department, Rank)

Relationships:
- Student enrolls in Course (M:N)
- Professor teaches Course (1:N)
```

### 3.2.3 Internal Level (Physical Level)

Describes **how** data is physically stored.

**Characteristics:**
- Actual storage structures
- File organization methods
- Indexing strategies
- Compression and encryption

**Example:**
```
- Student table: B+ tree index on StudentID
- Records in 8KB blocks
- Hash index on CourseID
- AES-256 encryption for sensitive data
- RAID 5 for fault tolerance
```

---

## 3.3 Data Independence

### 3.3.1 Logical Data Independence

**Ability to change conceptual schema without changing external schemas.**

**What Can Change:**
- Add new entities, attributes, relationships
- Modify constraints
- Restructure tables

**Example:**
```sql
ALTER TABLE Student ADD PhoneNumber VARCHAR(15);
-- Existing apps continue working
```

### 3.3.2 Physical Data Independence

**Ability to change internal schema without changing conceptual schema.**

**What Can Change:**
- Storage devices (HDD → SSD)
- File organization
- Indexing strategies
- Compression algorithms

**Example:**
```
Change: HDD → SSD
Impact: None on higher levels
Benefit: Faster performance
```

---

## 3.4 Mapping Between Levels

### External/Conceptual Mapping
Translates user requests from external view to conceptual schema.

### Conceptual/Internal Mapping
Translates conceptual requests to physical storage operations.

---

## 3.5 DBMS Architecture Components

### Query Processor
1. **DDL Interpreter:** Processes schema definitions
2. **DML Compiler:** Translates queries to low-level instructions
3. **Query Optimizer:** Finds efficient execution plan

### Storage Manager
1. **Authorization Manager:** Checks permissions
2. **Integrity Manager:** Enforces constraints
3. **Transaction Manager:** Ensures ACID properties
4. **File Manager:** Manages disk space
5. **Buffer Manager:** Handles memory caching

---

## 📝 Scenario Questions and Answers

### Question 1: Three-Schema Architecture

**Scenario:** A bank where tellers see balances, loan officers see credit scores, managers see analytics. How does three-schema architecture support this?

**Answer:**

**External Level:** Three different views (Teller, Loan Officer, Manager)

**Conceptual Level:** Single schema with Customer, Account, Transaction, Loan entities

**Internal Level:** Indexed by AccountNumber, encrypted SSNs, replicated backups

**Benefits:** Security, abstraction, flexibility

---

### Question 2: Data Independence

**Scenario:** University changes address from single field to (Street, City, State, ZIP). Which independence?

**Answer:**

**Type:** Logical Data Independence

**Solution:**
```sql
ALTER TABLE Student DROP COLUMN Address;
ALTER TABLE Student ADD Street VARCHAR(100);
ALTER TABLE Student ADD City VARCHAR(50);
ALTER TABLE Student ADD State VARCHAR(50);
ALTER TABLE Student ADD ZIP VARCHAR(10);

-- Backward compatibility
CREATE VIEW Student_OldFormat AS
SELECT StudentID, Name, 
       CONCAT(Street, ', ', City, ', ', State, ' ', ZIP) AS Address
FROM Student;
```

---

### Question 3: Cloud Migration

**Scenario:** E-commerce migrates from on-premise to AWS Cloud. Which independence?

**Answer:**

**Type:** Physical Data Independence

**What Changed:** Storage location, medium, backup method

**What Stayed Same:** Schema, views, queries, applications

---

## 📚 Summary

- ANSI-SPARC: External, Conceptual, Internal levels
- Logical independence: Conceptual changes don't affect views
- Physical independence: Storage changes don't affect schema
- DBMS components: Query processor, storage manager
- Mapping between levels enables abstraction

---

## 📖 Key Takeaways

1. Three-schema architecture provides abstraction
2. Data independence is crucial for evolution
3. Different users interact at different levels
4. DBMS components work together efficiently

---

## 🔍 References

- Fundamentals of Database Systems by Elmasri and Navathe
- Database System Concepts by Silberschatz, Korth, Sudarshan
- ANSI-SPARC Report, 1975

---

**[← Previous: Database Environment](../02_Database_Environment/README.md)** | **[← Back to Home](../README.md)** | **[Next: Functions of DBMS →](../04_Functions_of_DBMS/README.md)**

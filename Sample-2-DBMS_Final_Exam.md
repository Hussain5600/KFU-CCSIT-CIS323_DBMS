# IS323: Final Exam
**King Faisal University - College of Computer Sciences & Information Technology**
**Department of CIS**

* **Total Marks:** 40
* **Time:** 60 Minutes
* **Date:** 21/05/2025

---

## Question 1: Query Processing & Optimization (12 marks)

**1. Transform the following expression into an equivalent rule [1 mark]:**
`σθ(E1 × E2)`

* **Answer:** `(σθ(E1)) × E2` (if `θ` includes only attributes from `E1`).

**2. Cost-based optimization [7 marks]:**
Optimize the following query by showing the evaluation of at least two alternative plans (different algorithms if possible) and determining which is the least costly.

* **Assumptions:**
    * Worst case: only one block per relation available in memory.
    * Uniform distribution of values per attribute.
    * Neglect seek and transfer times.
    * Materialized approach is used.
    * Grades are equally distributed (A, B, C, D, F).
* **Facts:**
    * Records of Section (`n_section`): 5,000
    * Blocks of Section (`b_section`): 100
    * Records of Enrollment (`n_enrollment`): 100,000
    * Blocks of Enrollment (`b_enrollment`): 4,000
    * Index on `grades`: Height of B+ tree = 4.

**Query:**
```sql
SELECT Sec.CRN, C.CourseID
FROM SECTION SEC, ENROLLMENT E
WHERE SEC.CRN = E.CRN
AND C.CourseID = SEC.CourseID
AND E.grade = 'C';
```

**Answer / Evaluation:**

**Plan A (Selection first):**

**a) Selection with linear search:**
- Cost = `b_enrollment` = 4,000 blocks
- Output: 20,000 tuples (Calculated as 100,000 records / 5 distinct grades)

**b) Selection with index-based scan:**
- Cost = `h + 1 + n` (where n is blocks of retrieved records)
- Selection selectivity = 100,000 / 5 = 20,000 tuples
- Total Cost = 4 + 1 + 20,000 = 20,005 blocks
- **Conclusion:** Linear search is cheaper

**Then Join:** (Since there is no index on join attributes, use Nested-Loop Join)

**a) Section is outer relation:**
- Cost = `Ns × br + br` = 20,000 × 100 + 100 = 2,000,100 blocks

**b) Enrollment is outer relation:**
- Cost = `Ns × br + br` = 5,000 × 4,000 + 100 = 20,000,100 blocks
- **Conclusion:** Method (a) is cheaper

**Total Least Cost:** 4,000 (selection) + 2,000,100 (join) = **2,004,100 blocks**

---

## Question 2: Transactions Management (10 marks)

**1. Explain briefly what is atomicity of a transaction and mainly how DBMS can achieve it? [2 marks]**

**Answer:**  
Atomicity means a transaction should be a single, indivisible unit of work. It is achieved by **undoing** the effect of partial changes in the database using a log file that keeps track of changes in the form of `<Tno, database-item, oldVal, newVal>`.

**2. Draw the precedence graph and decide whether a schedule is conflict serializable or not and Why? Show the equivalent serial schedule? [6 marks]**

**Schedule 1:**

| T1       | T2       |
|----------|----------|
| read(A)  |          |
|          | read(B)  |
| read(B)  |          |
|          | read(A)  |
| write(B) |          |
|          | write(B) |

**a) Precedence Graph:**

![Precedence Graph for Schedule 1](images/precedence_graph_sample2_schedule1.png)

**Cycle exists between T1 and T2**

**b) Is Schedule 1 serializable?**
- **No**, it is not conflict-serializable because the precedence graph has a cycle
- T1 → T2 (due to read(A) in T1 before write(A) in T2)
- T2 → T1 (due to write(B) conflicts)

**c) Equivalent serial schedule:**
- T2 → T1
---
| T1       | T2       |
|----------|----------|
|          | read(B)  |
|          | read(A)  |
|          | write(A) |
| read(A)  |          |
| read(B)  |          |
| write(B) |          |
---

## Question 3: Recovery System (8 marks)

**1. What is the difference between redo log and undo log? [2 marks]**

- **Undo(Ti):** Restores the value of all data items updated by Ti to their old values, going backwards from the last log record
- **Redo(Ti):** Sets the value of all data items updated by Ti to the new values, going forward from the first log record

**2. What is checkpointing and why is it needed? [2 marks]**

**Answer:**  
It is a mechanism used to make recovery efficient after a failure. It involves periodically performing a snapshot of the database state (flushing dirty pages) to reduce the amount of work needed during recovery.

**3. Compare between Steal/no-steal techniques? Which is preferable and why? [2 marks]**

- **Steal:** Blocks containing updates of uncommitted transactions can be written to disk
- **No-Steal:** Does not allow uncommitted updates to be written to disk
- **Preferable:** The Steal policy is preferable because it achieves better memory utilization and faster commits

**4. Recovery Scenario: [2 marks]**

Transaction T3 updates record X (30 to 40). T3 is not committed before a crash.

**Log found:**
```
<T2 start>
<T2, Y, 100, 60>
<T2 commit>
<T3 START>
<T3, X, 30, 40>
<CRASH>
```

**a) Explain what will happen during recovery:**

- **UNDO T3:** Because it is uncommitted, atomicity must be maintained. The value of X is reverted to 30. A log record `<T3, X, 30>` is added
- **REDO T2:** Because it is committed, its changes are reapplied

---

## Question 4: Distributed DB and NoSQL (10 marks)

**c) Identify two main types of NoSQL databases and provide one application example for each. [3 marks]**

1. **Document-based:** MongoDB, CouchDB
2. **Key-value stores:** DynamoDB (Amazon)

*(Other types: Column-based like BigTable, Graph-based like Neo4j)*

**d) What factors have contributed to the rise of NoSQL databases in modern technologies? [3 marks]**

**Answer:**  
To handle large volumes of unstructured and semi-structured data (common in social media, IoT). Traditional relational databases struggle with scalability and flexible schema requirements in distributed environments.
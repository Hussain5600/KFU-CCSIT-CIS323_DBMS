# IS310: Database Management Systems - Final Exam
**Trimester 3, 2022-2023**

## Question 1: Multiple Choice [10 marks]
*Select the correct answer for the following:*

1. **In .... update, all modified data items in the cache are written either after a transaction ends its execution or after a fixed number of transactions have completed their execution.**
    - A. Immediate
    - B. Shadow
    - C. Deferred
    - D. In-place update

2. **Data items to be modified are first stored in the database cache by the Cache Manager and after modification, they are ............to the disk.**
    - A. Flushed
    - B. Read
    - C. Marked
    - D. Cashed

3. **The Probability that the system is running (not down) at a certain time point:**
    - A. Reliability
    - B. Availability
    - C. Atomicity
    - D. Redundancy

4. **Determines the extent to which individual nodes can operate independently:**
    - A. Heterogeneity
    - B. Homogeneity
    - C. Autonomy
    - D. Redundancy

5. **Most database systems to store the number of values for an attribute within several ranges uses:**
    - A. Histogram
    - B. Gantt chart
    - C. Pie-chart
    - D. Bar-graph

6. **In query execution Secondary storage access costs:**
    - A. Searching for data blocks on disk
    - B. Reading data blocks from disk
    - C. Writing data block to disk
    - D. All of the above

7. **Organizing relationships whose sizes are larger than the memory because they do not fit is known as -**
    - A. Internal Sorting
    - B. External Sorting
    - C. Organization Sorting
    - D. Memory Sorting

8. **Which of the following makes the transaction permanent in the database?**
    - A. View
    - B. Commit
    - C. Rollback
    - D. Flashback

9. **Consider the following action:**
    ```text
    TRANSACTION..
    Commit;
    ROLLBACK;
    ```
    **What does Rollback do?**
    - A. Undoes the transactions before commit
    - B. Clears all transactions
    - C. Redoes the transactions before commit
    - D. No action

10. **Consider a simple checkpointing protocol and the following set of operations in the log.**
    ```
    (start,T4); (write T4,y,2,3);
    (start,T1); (commit,T4);
    (write, T1,z,5,7);
    (checkpoint);
    (start,T2); (write T2,x,1,9);
    (commit, T2);
    (start,T3); (write, T3,z,7,2);
    ```
    **If a crash happens now and the system tries to recover using both undo and redo operations, what are the contents of the undo list and redo list?**
    - A. Undo: T3,T1; Redo: T2
    - B. Undo: T3,T1; Redo: T2,T4,T3,T1
    - C. Undo: none; Redo: T2,T4,T3,T1
    - D. Undo: T3,T1;T4 Redo: T2

### Answers
Q1: C  
Q2: A  
Q3: B  
Q4: C  
Q5: A  
Q6: D  
Q7: B  
Q8: B  
Q9: D  
Q10: A

## Question 2: Problem Solving [14 Marks]

# Question 2: Problem Solving - Q1: Query Optimization

**Total Marks:** 7
### Q1: Query Optimization [7 Marks]

**Topic:** Query Processing and Optimization

#### 1. Database Schema
(P.K = Primary Key, F.K = Foreign Key)

* **Instructor** (`IID` (P.K), `I_name`, `Rank`, `IDNO` (F.K))
* **Section** (`SectionNo` (P.K), `SIID` (F.K), `sem`, `Year`, `sec_size`)
* **Department** (`DNO` (P.K), `Dcode`)

---

#### 2. Statistical Data

**Table 1: Column Statistics**

| Table | Column | Distinct Values | Low | High |
|:---|:---|:---|:---|:---|
| **Section** | Section No | 100 | 1 | 100 |
| | Sec Size | 5 | 1 | 5 |
| **Instructor** | Instre Name | 1000 | 1 | 1000 |
| | IID | 1000 | 1 | 70 |
| **Department** | DNO | 20 | 1 | 20 |
| | Dcode | 20 | 1 | 20 |

**Table 2: Table Size Statistics**

| Table | Num Rows | Blocks |
|:---|:---|:---|
| **Section** | 20,000 | 1,000 |
| **Instructor** | 1,000 | 120 |
| **Department** | 100 | 4 |

**Table 3: Index Statistics**

| Index Name | Uniqueness | Tree Height |
|:---|:---|:---|
| **Index Sec Size** | Nonunique | 2 |
| **Index-InstID** | Unique | 3 |

---

#### 3. The Query

**Query:** `σ(Sec_size = 25) (Section ⋈ Instructor)`

*(Note: This implies a Join between Section and Instructor, filtered by Sec_size)*

**Questions:**

**a) Use Query tree to show two alternative plans for execution of this query.** *(Marks: 2)*

**b) Make cost-based estimation for the following subquery only and show the steps with justification:** *(Marks: 3)*

    **Subquery:** `σ(Sec_size = 25) (Section)`

**c) Why will the optimizer choose to do the selection operation first before join? Justify?** *(Marks: 2)*

---

#### 4. Important Notes for Calculation

1. Use the statistics tables provided above to answer question (b).
2. Assume the **worst-case model**; there is only **one buffer block available** for each file.
3. Ignore CPU time, writing back data to files, and latency plus seek time.

---

### Solution

**a) Query tree for two alternative plans:**

**Plan 1: Selection after Join**
```
       σ(Sec_size = 25)
              |
         Section ⋈ Instructor
```

**Plan 2: Selection before Join**
```
    σ(Sec_size = 25)(Section) ⋈ Instructor
```

**b) Cost-based estimation for σ(Sec_size = 25)(Section):**

**Linear Search (no index):**
- Cost = b_section = 1,000 blocks
- Output tuples = 20,000 / 5 = 4,000 tuples (assuming uniform distribution)

**Index-based Search (using Index Sec Size):**
- Cost = h + 1 + n (where h = tree height, n = blocks of retrieved records)
- h = 2 (from Index Statistics)
- Selectivity = 20,000 / 5 = 4,000 tuples
- Assuming 20 tuples per block: n = 4,000 / 20 = 200 blocks
- Total Cost = 2 + 1 + 200 = 203 blocks

**Conclusion:** Index-based search is cheaper (203 blocks vs 1,000 blocks)

**c) Why optimizer chooses selection first before join:**

Performing selection before join significantly reduces the input size to the join operation. Selecting Sec_size = 25 first reduces Section from 20,000 tuples to 4,000 tuples. Joining the smaller result (4,000 tuples) with Instructor (1,000 tuples) is much cheaper than joining the full Section table (20,000 tuples) with Instructor. This minimizes the cost of the expensive join operation.

---

### Q2: Transaction Scheduling [7 Marks]

**Given Schedule S1:**
```
| T1   | T2   | T3   |
|------|------|------|
|      |      | R(X) |
|      | R(X) |      |
|      |      | W(X) |
| R(X) |      |      |
|      |      |      |
| W(X) |      |      |
```
**Questions:**
A. Draw the Precedence Graph for the Transaction Schedule S1.  
B. Is it serializable? Why or why not?  
C. Suggest and draw an equivalent serializable schedule.

---

### Solution

**A. Precedence Graph:**

**Step 1: Identify conflicting operations**
- T3 read(X) and T2 read(X): No conflict (both reads)
- T3 read(X) and T1 read(X): No conflict (both reads)
- T3 write(X) and T2 read(X): Conflict → Edge T2 → T3 (T2's read before T3's write)
- T3 write(X) and T1 read(X): Conflict → Edge T1 → T3 (T1's read before T3's write)
- T1 write(X) and T3 write(X): Conflict → Edge T3 → T1 (T3's write before T1's write)

**Step 2: Precedence Graph**

![Precedence Graph for Schedule S1](images/precedence_graph_sample1_S1.png)

**Cycle exists:** T1 → T3 → T1

**B. Is it serializable?**

**No**, the schedule is **not conflict-serializable** because the precedence graph contains a cycle (T1 → T3 → T1). A cycle indicates conflicting dependencies that cannot be satisfied in any serial order.

**C. Equivalent serial schedule:**

**No equivalent serial schedule exists** because the schedule is not conflict-serializable due to the cycle in the precedence graph.

---

## Question 3: Short Questions [16 Marks]

1. **Explain with example how performance will be improved for Distributed Database?**

**Answer:** Performance improves by placing data closer to where it's needed most, reducing network traffic. For example, a company with offices in different cities can store employee data for each city at the local site. Local queries about regional employees are processed locally without remote data transfer, significantly reducing response time and network load.

---

2. **One challenge for federated database management systems is differences in data models. Explain briefly, what does it mean?**

**Answer:** Different sites in a federated system may use different data models such as relational, object-oriented, hierarchical, or network models. Each model has different structures and capabilities, making integration difficult. The system must translate between models, which may lose some semantics or require complex mappings to maintain consistency across heterogeneous databases.

---

3. **What is the Purpose of Database Recovery? Explain with the help of an example.**

**Answer:** The purpose is to ensure atomicity and durability despite failures by restoring the database to a consistent state. For example, if a bank transfer transaction debits account A but crashes before crediting account B, recovery uses the log to either undo the debit (if uncommitted) or complete the credit (if committed), ensuring money isn't lost or duplicated.

---

4. **What transaction-related information is generally kept in a transaction Log? Explain how the Recovery Manager of a DBMS may use the information to facilitate recovery from system failures.**

**Answer:** The log records transaction start `<Ti start>`, update records `<Ti, X, V1, V2>` containing old and new values, and commit/abort records `<Ti commit/abort>`. During recovery, the Recovery Manager scans the log to identify committed transactions (which need redo to ensure durability) and uncommitted transactions (which need undo to ensure atomicity), using old values for undo and new values for redo.

---

5. **List three causes of transaction failures and explain them.**

**Answer:** 
1. **Logical errors:** Transaction cannot complete due to internal error conditions such as constraint violations or invalid data, requiring the transaction to abort.
2. **System errors:** The database must terminate an active transaction due to deadlock detection, where two transactions wait indefinitely for each other's locks.
3. **Concurrency control enforcement:** Transaction must be rolled back to resolve conflicts or maintain serializability in the schedule.

---

6. **Transaction properties are summarized in a short term called ACID. What do we mean by ACID? Explain it and give an example of each of the properties.**

**Answer:** 
- **Atomicity:** Transaction executes completely or not at all. Example: In a fund transfer, both debit and credit must succeed together or both fail.
- **Consistency:** Transaction transforms database from one consistent state to another. Example: Account balances remain non-negative after any transaction.
- **Isolation:** Concurrent transactions don't interfere. Example: Two simultaneous transfers don't see each other's intermediate states.
- **Durability:** Committed changes persist despite failures. Example: Once a deposit commits, the money remains even if the system crashes immediately after.
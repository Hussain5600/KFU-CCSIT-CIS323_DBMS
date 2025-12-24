# Practice Questions – Transaction Management (With Solutions)

## Section A: Multiple Choice Questions (MCQs)

1. **Which of the following makes the transaction permanent in the database?**
    - A. View
    - B. Commit
    - C. Rollback
    - D. Abort

2. **Which ACID property ensures that a transaction is treated as a single, indivisible unit of work?**
    - A. Consistency
    - B. Isolation
    - C. Atomicity
    - D. Durability

3. **After a transaction commits successfully, its changes persist even if the system fails. This describes which ACID property?**
    - A. Atomicity
    - B. Consistency
    - C. Isolation
    - D. Durability

4. **A schedule is conflict-serializable if and only if its precedence graph is:**
    - A. Connected
    - B. Acyclic
    - C. Cyclic
    - D. Complete

5. **Which of the following correctly describes a serial schedule?**
    - A. Instructions from different transactions are interleaved
    - B. Instructions of different transactions are not interleaved
    - C. Only one transaction executes
    - D. All transactions execute simultaneously

6. **In Two-Phase Locking (2PL), which of the following is NOT allowed?**
    - A. Acquiring locks in the growing phase
    - B. Releasing locks in the shrinking phase
    - C. Acquiring locks after releasing any lock
    - D. Holding locks during execution

7. **A cascadeless schedule ensures that:**
    - A. No transaction fails
    - B. Every transaction reads only committed data
    - C. All transactions execute serially
    - D. Deadlocks never occur

8. **Two operations conflict if they:**
    - A. Belong to the same transaction
    - B. Access different data items
    - C. Belong to different transactions, access the same item, and at least one is a write
    - D. Both are read operations

9. **Which isolation level allows dirty reads?**
    - A. Serializable
    - B. Repeatable Read
    - C. Read Committed
    - D. Read Uncommitted

10. **A transaction is in the "partially committed" state when:**
    - A. It has started execution
    - B. The final statement has been executed but not yet committed
    - C. All changes are permanently recorded
    - D. It has been aborted

### Answers
Q1: B  
Q2: C  
Q3: D  
Q4: B  
Q5: B  
Q6: C  
Q7: B  
Q8: C  
Q9: D  
Q10: B

--------------------------------------------------

## Section B: Problem-Solving Questions

### Problem 1: Conflict Serializability and Precedence Graph

**Given Schedule S1:**

| T1      | T2      | T3      |
|---------|---------|---------|
| read(A) |         |         |
|         | read(B) |         |
|         |         | read(C) |
| write(B)|         |         |
|         | write(A)|         |
|         |         | write(A)|

**Questions:**
A. Draw the Precedence Graph for the Transaction Schedule S1.  
B. Is it conflict-serializable? Why or why not?  
C. Suggest an equivalent serial schedule if it exists.

---

### Solution

**A. Precedence Graph:**

**Step 1: Identify all conflicting operations**

Conflicts occur when two operations from different transactions access the same data item and at least one is a write.

- **T1 read(A)** and **T2 write(A)**: Conflict → Edge T1 → T2
- **T1 read(A)** and **T3 write(A)**: Conflict → Edge T1 → T3
- **T2 read(B)** and **T1 write(B)**: Conflict → Edge T2 → T1
- **T2 write(A)** and **T3 write(A)**: Conflict → Edge T2 → T3

**Step 2: Draw the graph**

```
T1 → T2 → T3
↑     ↓
└─────┘
```

![Precedence Graph for Schedule S1](../images/precedence_graph_S1.png)

**B. Is it conflict-serializable?**

**No**, the schedule is **not conflict-serializable** because the precedence graph contains a cycle: T1 → T2 → T1.

The presence of a cycle indicates that there is no equivalent serial order that can satisfy all the conflict dependencies.

**C. Equivalent serial schedule:**

**No equivalent serial schedule exists** because the schedule is not conflict-serializable.

---

### Problem 2: Serializability Analysis

**Given Schedule S2:**

| T1      | T2      |
|---------|---------|
| read(X) |         |
|         | read(X) |
| write(X)|         |
|         | write(Y)|
| read(Y) |         |
|         | read(Z) |

**Questions:**
A. Construct the precedence graph.  
B. Is the schedule conflict-serializable?  
C. If yes, provide an equivalent serial schedule.

---

### Solution

**A. Precedence Graph:**

**Step 1: Identify conflicting operations**

- **T1 read(X)** and **T1 write(X)**: Same transaction, no conflict
- **T2 read(X)** and **T1 write(X)**: Conflict → Edge T2 → T1 (T2's read comes before T1's write)
- **T1 read(Y)** and **T2 write(Y)**: Conflict → Edge T1 → T2 (T1's read comes before T2's write)

**Step 2: Draw the graph**

```
T1 → T2
↑     ↓
└─────┘
```

![Precedence Graph for Schedule S2](../images/precedence_graph_S2.png)

There is a **cycle**: T1 → T2 → T1.

**B. Is it conflict-serializable?**

**No**, the schedule is **not conflict-serializable** because the precedence graph contains a cycle.

**C. Equivalent serial schedule:**

**No equivalent serial schedule exists** due to the cycle in the precedence graph.



--------------------------------------------------

## Section C: Short Answer Questions

1. **Explain briefly what atomicity of a transaction means and how DBMS can achieve it.**

### Solution

Atomicity means a transaction is a single, indivisible unit of work—either all operations complete successfully, or none take effect. The DBMS achieves atomicity by maintaining a log file that records all changes. If a transaction aborts, the system uses the log to undo all partial changes, restoring the database to its state before the transaction started.

---

2. **Differentiate between serial and concurrent schedules.**

### Solution

A serial schedule executes transactions one after another without interleaving their operations. A concurrent schedule interleaves operations from multiple transactions, allowing them to execute simultaneously. Serial schedules are always correct but may be slow. Concurrent schedules improve performance but require control mechanisms to ensure correctness.

---

3. **What is conflict serializability and why is it important?**

### Solution

Conflict serializability means a concurrent schedule is equivalent to some serial schedule based on the order of conflicting operations. It's important because it provides a practical test for correctness—if a schedule is conflict-serializable, it guarantees database consistency while allowing concurrent execution for better performance.

---

4. **Explain the purpose of the precedence graph in transaction management.**

### Solution

The precedence graph is used to test conflict serializability. Each transaction is a node, and edges represent conflicts where one transaction must precede another. If the graph is acyclic, the schedule is conflict-serializable. If it contains a cycle, the schedule is not serializable and could lead to inconsistency.

---

5. **What is the difference between recoverable and cascadeless schedules?**

### Solution

A recoverable schedule ensures that if transaction Tj reads from Ti, then Ti commits before Tj commits. A cascadeless schedule is stricter—it prevents transactions from reading uncommitted data entirely. All cascadeless schedules are recoverable, but not all recoverable schedules are cascadeless. Cascadeless schedules prevent cascading rollbacks.

---

6. **Briefly explain the Two-Phase Locking (2PL) protocol.**

### Solution

Two-Phase Locking requires transactions to acquire and release locks in two distinct phases: a growing phase where locks are acquired but not released, and a shrinking phase where locks are released but none are acquired. This protocol guarantees conflict serializability by preventing cycles in the precedence graph.

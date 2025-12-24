# Practice Questions – Recovery System (With Solutions)

## Section A: Multiple Choice Questions (MCQs)

1. **Which type of storage does NOT survive system crashes?**
    - A. Volatile storage
    - B. Nonvolatile storage
    - C. Stable storage
    - D. Disk storage

2. **The Write-Ahead Logging (WAL) rule requires that:**
    - A. Database changes are written before log records
    - B. Log records are written before database changes
    - C. Log records and database changes are written simultaneously
    - D. Database changes are never written to disk

3. **What is the primary purpose of the recovery system in a DBMS?**
    - A. To improve query performance
    - B. To ensure atomicity and durability despite failures
    - C. To manage concurrent transactions
    - D. To optimize disk space usage

4. **Which operation restores data items to their old values?**
    - A. Redo
    - B. Commit
    - C. Undo
    - D. Checkpoint

5. **A transaction Ti should be UNDONE during recovery if:**
    - A. The log contains `<Ti start>` but NOT `<Ti commit>` or `<Ti abort>`
    - B. The log contains both `<Ti start>` and `<Ti commit>`
    - C. The log contains only `<Ti commit>`
    - D. The log does not contain `<Ti start>`

6. **What is the main purpose of checkpointing in database recovery?**
    - A. To increase transaction throughput
    - B. To reduce recovery time by limiting log scanning
    - C. To prevent all types of failures
    - D. To enforce serializability

7. **In a log record `<Ti, X, V1, V2>`, what does V1 represent?**
    - A. The new value of X after the write
    - B. The old value of X before the write
    - C. The transaction identifier
    - D. The data item identifier

8. **Which buffer management policy allows uncommitted updates to be written to disk?**
    - A. No-steal
    - B. Force
    - C. Steal
    - D. No-force

9. **Consider a simple checkpointing protocol and the following log:**
    ```
    <start, T1>; <T1, X, 10, 20>;
    <start, T2>; <T2, Y, 30, 40>;
    <commit, T1>;
    <checkpoint>;
    <start, T3>; <T3, Z, 50, 60>;
    <CRASH>
    ```
    **What are the contents of the undo and redo lists?**
    - A. Undo: T3, T2; Redo: T1
    - B. Undo: T3; Redo: T1
    - C. Undo: T3, T2; Redo: none
    - D. Undo: T3; Redo: none

10. **Which type of failure destroys all or part of disk storage?**
    - A. Transaction failure
    - B. System crash
    - C. Disk failure
    - D. Network failure

### Answers
Q1: A  
Q2: B  
Q3: B  
Q4: C  
Q5: A  
Q6: B  
Q7: B  
Q8: C  
Q9: A  
Q10: C

--------------------------------------------------

## Section B: Short Answer Questions

1. **What is the difference between redo and undo operations in database recovery?**

### Solution

Undo restores the value of all data items updated by a transaction to their old values (V1), going backwards from the last log record. Redo sets the value of all data items to their new values (V2), going forward from the first log record. Undo is used for uncommitted transactions to ensure atomicity, while redo is used for committed transactions to ensure durability.

---

2. **Explain briefly the Write-Ahead Logging (WAL) rule and why it is important.**

### Solution

The WAL rule requires that log records describing a change must reach stable storage before the actual database change is written to disk. This is crucial because if the system crashes after writing data but before logging, there would be no record of the change for recovery purposes. WAL ensures that the recovery system always has the information needed to undo or redo changes.

---

3. **What is checkpointing and why is it needed in database recovery?**

### Solution

Checkpointing is a mechanism that periodically flushes all log records and modified buffer blocks to stable storage and records the list of active transactions. It is needed to reduce recovery time by limiting how far back in the log the system needs to scan. Without checkpoints, the entire log would need to be processed during recovery, which can be extremely time-consuming for long-running systems.

---

4. **Differentiate between volatile storage and nonvolatile storage.**

### Solution

Volatile storage, such as main memory and cache, does not survive system crashes and loses all content when power fails. Nonvolatile storage, such as disks and flash memory, survives system crashes and retains data even without power. This distinction is critical for recovery because only data in nonvolatile storage can be relied upon after a crash.

---

5. **What information is typically recorded in a log for database recovery?**

### Solution

The log records transaction start events `<Ti start>`, update records `<Ti, X, V1, V2>` containing the old value (V1) and new value (V2) of data item X, and transaction termination events `<Ti commit>` or `<Ti abort>`. This information allows the recovery system to identify which transactions completed and provides the necessary data to undo incomplete transactions or redo committed ones.

---

6. **Compare between steal and no-steal buffer management policies.**

### Solution

The steal policy allows blocks containing updates of uncommitted transactions to be written to disk before commit, improving memory utilization but requiring undo during recovery. The no-steal policy does not allow uncommitted updates to be written to disk, simplifying recovery but potentially exhausting memory for long transactions. Most systems use steal for better performance despite increased recovery complexity.

---

7. **Why must a transaction enter the commit state only after its commit log record is written to stable storage?**

### Solution

This ensures durability of committed transactions. If the system crashes immediately after a transaction commits, the commit log record on stable storage serves as proof that the transaction completed. Without this record on disk, the recovery system cannot determine whether the transaction committed or was still active during the crash, potentially losing the transaction's effects.

---

8. **Consider the following log sequence:**
    ```
    <T1 start>
    <T1, A, 100, 200>
    <T2 start>
    <T2, B, 50, 75>
    <T1 commit>
    <CRASH>
    ```
    **Which transactions need to be undone and which need to be redone? Explain briefly.**

### Solution

T1 needs to be REDONE because it has both a start record and a commit record, indicating it completed before the crash. Its changes must be reapplied to ensure durability. T2 needs to be UNDONE because it has a start record but no commit record, meaning it was still active during the crash. Its partial changes must be reversed to ensure atomicity.

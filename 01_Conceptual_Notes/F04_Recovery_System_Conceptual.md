# Recovery System – Conceptual Understanding (L17–L18)

## Big Picture: Why Recovery Is Needed

![Recovery system overview](../images/recovery_overview.png)
*Figure: High-level view of normal database execution, system crash, and recovery restoring consistency.*
This diagram shows how the recovery system protects committed data after failures.

Databases hold critical information—bank accounts, medical records, business transactions. A system failure at the wrong moment could corrupt this data or lose committed changes forever. Imagine transferring money between accounts when the power suddenly fails. Without recovery mechanisms, money could vanish, appear in both accounts, or leave the database in an inconsistent state.

Recovery systems exist to enforce the durability property of ACID—ensuring that once a transaction commits, its changes survive any subsequent failure. They also handle atomicity during failures, ensuring that incomplete transactions don't leave partial changes in the database.

Without recovery, every system crash would risk data loss and corruption. Users would lose trust in the system. Recovery mechanisms are the insurance policy that keeps databases reliable even when hardware fails, power cuts out, or software crashes.

## Types of Failures

![Types of database failures](../images/failure_types.png)
*Figure: Conceptual classification of transaction failures, system crashes, and disk failures.*
Each failure type in the diagram affects a different part of the database system.

**Transaction failures** happen when a transaction must abort due to logical errors (constraint violations, deadlock detection) or explicit rollback requests. The transaction itself failed, but the system is still running. The DBMS just needs to undo this one transaction's changes.

**System crashes** are more serious—the entire system goes down. Power fails, the OS crashes, or the DBMS itself fails. Everything in main memory (including uncommitted changes and buffer contents) is lost instantly. When the system restarts, it must figure out which transactions were committed and which weren't, then restore consistency.

**Disk failures** are the worst case—physical storage fails, and data is permanently lost or corrupted. Recovery from disk failures requires redundancy: backups, replicated storage, or RAID arrays. The DBMS can't recover from disk failure alone; it needs copies of the data stored elsewhere.

The key difference: transaction failures affect one transaction, system crashes affect all active transactions, and disk failures affect stored data itself. Each requires different recovery strategies.

## Storage Types and Their Role in Recovery

**Volatile storage** (main memory, cache) loses all content when power fails. It's fast but unreliable for durability. Any data only in memory disappears during a crash. This is why we can't just keep everything in memory—we'd lose committed transactions.

**Nonvolatile storage** (disks, SSDs) survives power failures and system crashes. Data written to disk persists. However, individual disk blocks can still fail or become corrupted. Nonvolatile doesn't mean indestructible—it means power-independent.

**Stable storage** is an idealized concept: storage that never fails. In reality, we approximate stable storage through redundancy—writing data to multiple disks, using RAID, maintaining backups. If one copy fails, another survives. It's theoretically possible (though extremely unlikely) for all copies to fail simultaneously.

Recovery relies on this storage hierarchy. Volatile storage is fast but temporary. Nonvolatile storage preserves data across crashes. Stable storage (or its approximation) ensures long-term durability even against hardware failures.

## How Data Moves Between Memory and Disk

![Buffer and disk interaction](../images/buffer_disk_flow.png)
*Figure: Interaction between transactions, memory buffer pool, and disk storage.*
The diagram illustrates how delayed disk writes create the need for recovery mechanisms.

The database lives on disk but is processed in memory. The DBMS maintains a **buffer pool** in main memory—a cache of disk blocks currently being used. When you update a database item, you're actually modifying its copy in a memory buffer, not directly on disk.

**Input** means copying a disk block into the buffer pool. **Output** means writing a buffer block back to disk. These are I/O operations—relatively slow compared to memory access. For efficiency, the DBMS batches outputs, writing multiple modified blocks together rather than immediately flushing every change.

**Read** and **write** refer to transactions accessing data items within buffers. Reading a data item means examining its value in memory. Writing means modifying it in memory. These operations don't directly touch the disk—they work with buffer copies.

The critical point: when a transaction writes data, the change sits in memory initially. It only becomes durable when the buffer is later output to disk. If a crash happens before output, the change vanishes. This delay between write and output creates the need for recovery logging.

## Atomicity and Recovery

Atomicity requires that transactions are all-or-nothing: either all changes commit or none do. But failures can interrupt transactions midway through their work. A transaction might update five items, then the system crashes before updating the sixth. Without intervention, the database is left with partial changes—violating atomicity.

The challenge intensifies because some changes may have reached disk while others remained in memory. When the system restarts, it must somehow determine which transactions completed and which didn't, then undo any partial changes from incomplete transactions.

The core recovery idea is maintaining a **log**—a sequential record of all database modifications. Before making changes to the actual database, the DBMS writes log entries describing what will change. After a crash, the log tells the recovery system what happened: which transactions committed, what changes they made, and what needs to be undone or redone.

Think of the log as a detailed diary of database activity. After a crash, the recovery system reads this diary to reconstruct what was happening when the failure occurred, then takes corrective action to restore consistency.

## The Idea of Logging

The **log** is a sequential file recording every significant database event: transaction starts, data modifications, commits, and aborts. Each log entry captures what happened, when it happened, and what data changed. The log grows continuously as transactions execute, creating a complete history.

Log entries include enough information to undo or redo changes. For an update, the log records both the old value (for undo) and the new value (for redo). This dual information lets the recovery system reverse incomplete transactions or reapply committed ones.

**Why log before updating?** If you update the database first and then crash before logging, there's no record of what changed. You can't undo it because you don't know what the old value was. But if you log first, the log entry survives the crash (once written to disk), giving you the information needed for recovery.

The log is the source of truth after a crash. The database might be in an inconsistent state (partial updates, lost updates), but the log tells you exactly what should have happened. Recovery reads the log to bring the database back to consistency.

## Immediate vs Deferred Database Modification

**Immediate database modification** means changes can be written to the database (output to disk) before the transaction commits. As the transaction executes, its modifications gradually migrate from buffers to disk. If it later aborts or the system crashes, those changes must be undone using the log's old values.

**Deferred database modification** delays all database writes until after commit. Changes accumulate in memory, and only committed transactions' updates actually reach the database. If a transaction aborts, there's nothing to undo on disk—just discard the buffered changes. Recovery is simpler because uncommitted changes never touched the database.

Immediate modification is more common in practice because it manages memory better. Long transactions might accumulate huge changes—keeping them all in memory until commit could exhaust available buffers. Writing changes to disk as you go keeps memory usage reasonable.

The tradeoff: immediate modification requires more complex recovery (must undo uncommitted transactions) but uses memory efficiently. Deferred modification simplifies recovery but can overwhelm memory for long or large transactions. Most real systems use immediate modification with careful recovery protocols.

## Undo and Redo: The Core Recovery Actions

**Undo** means reversing a transaction's changes, restoring data items to their values before the transaction touched them. You undo transactions that were active but hadn't committed when the system crashed. The log's old values tell you what to restore. Think of undo as erasing: "This transaction never happened."

**Redo** means reapplying a transaction's changes, ensuring its modifications are present in the database. You redo transactions that committed but whose changes might not have reached disk before the crash (they were still in memory buffers). The log's new values tell you what to rewrite. Think of redo as replaying: "Make sure this definitely happened."

**When each is needed:** If a transaction committed before the crash but its buffer hadn't been output to disk, you redo it—the changes are lost and must be reapplied. If a transaction was active but uncommitted, you undo it—partial changes may be on disk and must be erased.

Recovery often involves both: redo committed transactions (ensuring durability) and undo uncommitted ones (ensuring atomicity). The log provides the information for both operations.

## What Happens After a Crash

When the system restarts after a crash, the recovery manager scans the log to understand what was happening when failure occurred. It identifies which transactions committed (they have commit log records) and which were still active (started but no commit record).

Committed transactions must be redone to ensure their changes are in the database—we promised durability, so those changes must persist even though the system crashed. Active transactions must be undone to preserve atomicity—they didn't complete, so their partial changes shouldn't remain.

The concept of **repeating history** means the recovery system literally replays logged operations in order, reconstructing what happened. It reapplies changes from the log, bringing the database to the state it was in just before the crash. Then it undoes any uncommitted transactions from that point.

This approach ensures consistency. Instead of trying to figure out exactly what state the database is in (which is hard after a crash), the recovery system rebuilds that state from the authoritative log, then cleans up uncommitted work. The log becomes the single source of truth.

## Checkpoints: Why They Exist

Logs grow continuously as transactions execute. After running for days or weeks, the log can be enormous—gigabytes of transaction history. Scanning the entire log during recovery would take forever, delaying system restart significantly.

A **checkpoint** is a snapshot moment when the DBMS pauses to flush all dirty buffers (modified pages) to disk and records which transactions are active. After a checkpoint, any transaction that committed before it is guaranteed to have its changes on disk—we don't need to redo those during recovery.

Checkpoints reduce recovery time by limiting how far back in the log you need to look. You only need to examine log records after the most recent checkpoint. Everything before that is already safely on disk. This can reduce recovery scanning from millions of log records to just thousands.

Periodically creating checkpoints is like bookmarking progress. When you restart, you don't need to reread the entire book—just jump to the bookmark and continue from there. Modern systems checkpoint frequently (every few minutes) to keep recovery fast.

## Recovery Phases (High-Level View)

Recovery typically proceeds in two main phases:

**Redo phase** moves forward through the log, reapplying all changes from committed transactions. This ensures that committed work is definitely in the database, even if buffers weren't flushed before the crash. The redo phase enforces durability—promises made to users ("your transaction committed") are kept.

**Undo phase** moves backward through the log, reversing changes from transactions that were active but hadn't committed. This ensures that incomplete work doesn't contaminate the database. The undo phase enforces atomicity—partial transactions are erased as if they never happened.

Some recovery algorithms add an analysis phase before redo/undo, scanning the log to determine which transactions need redoing and which need undoing. This preprocessing makes the actual recovery more efficient.

The overall flow: understand what happened (analysis), make sure committed work is there (redo), remove uncommitted work (undo). After these phases complete, the database is consistent and the system can resume normal operation.

## Write-Ahead Logging (WAL)

![Write-ahead logging and recovery actions](../images/wal_undo_redo.png)
*Figure: Write-Ahead Logging rule showing log-first updates and undo/redo during recovery.*
This image demonstrates how WAL guarantees that all changes can be recovered after a failure.

![Recovery phases](../images/recovery_phases.png)
*Figure: Recovery process showing forward redo and backward undo phases.*
The diagram shows how redo enforces durability and undo enforces atomicity during recovery.

The **Write-Ahead Logging (WAL) rule** is fundamental: log records describing a change must reach stable storage (disk) before the actual database change does. You must write the log entry before outputting the modified data page to disk.

Why this strict ordering? If you write the data page first and crash before logging, there's no record of what changed. You can't undo it because the log doesn't know the old value. But if you log first, even if you crash immediately after, the log entry is safely on disk. During recovery, you can use it to either redo or undo the change as needed.

WAL ensures you always have the information necessary for recovery. Before making any permanent change to the database, you ensure the log has a record of it. The log becomes the authoritative source of truth—if the log says something happened, you can make sure the database reflects it; if the log doesn't mention it, it didn't happen.

This is why transaction commits involve writing a commit log record and forcing it to disk. Until that commit record is safely on disk, the transaction isn't truly committed—the system could lose track of it during a crash.

## Buffer Management and Recovery Policies

Buffer management policies affect recovery complexity:

**Force policy** means when a transaction commits, all its modified buffers must be immediately flushed to disk. This guarantees durability (committed changes are on disk) but creates performance problems—forcing disk writes at commit time slows transactions down.

**No-force policy** allows committed transactions' changes to remain in buffers, written to disk later at the buffer manager's convenience. This improves performance (fewer forced I/O operations) but complicates recovery—committed transactions might need redoing if their changes hadn't reached disk before a crash.

**Steal policy** allows uncommitted transactions' modified buffers to be written to disk ("stolen" to make room for other data). This improves memory management but complicates recovery—uncommitted changes might be on disk and need undoing after a crash.

**No-steal policy** prevents writing uncommitted changes to disk. Simpler for recovery (no need to undo disk-resident changes) but constrains memory management—long transactions might exhaust buffers.

Most systems use **no-force** and **steal** for performance, accepting the resulting recovery complexity. This combination requires both redo (for committed changes still in buffers) and undo (for stolen uncommitted changes on disk).

## Shadow Paging (Alternative Approach)

![Shadow paging versus logging](../images/shadow_paging_vs_logging.png)
*Figure: Comparison between log-based recovery and shadow paging.*
This image explains why shadow paging simplifies recovery but can negatively impact performance.

**Shadow paging** is an alternative to logging. Instead of maintaining a log, the system keeps two versions of each modified page: the current page (being modified) and a shadow page (the committed version). Updates modify copies, not the originals. When a transaction commits, the system atomically switches to the new version; if it aborts, just discard the copies.

This simplifies recovery tremendously. After a crash, the database is automatically consistent—it points to the last committed version of each page. No redo or undo is needed. Uncommitted changes were in copies that vanish on crash. Committed changes are in the current version, which is what the database pointer references.

**Why rarely used?** Shadow paging fragments storage badly. Continuously creating new page versions scatters related data across the disk, hurting sequential read performance. It also complicates concurrent access—managing multiple versions when transactions overlap is tricky. Garbage collection of old shadow pages adds overhead.

Logging with careful recovery is more complex but offers better performance and concurrency. That's why virtually all modern databases use log-based recovery rather than shadow paging, despite shadow paging's elegant simplicity.

## Recovery in Main-Memory Databases

Main-memory databases keep the entire database in RAM for performance—disk is only used for persistence, not as working storage. This changes recovery considerations.

Since everything fits in memory, there are no buffer management issues. The whole database can be quickly written to disk at checkpoints. Recovery can reload the entire database from the last checkpoint, then replay the log from that point. This is often faster than traditional recovery because there's no complex buffer state to reconstruct.

However, durability becomes more challenging. Every committed transaction must force its log to disk (can't defer writes), which can create an I/O bottleneck. Modern main-memory databases use techniques like group commit (batching multiple transactions' log writes) and logging to fast SSDs or NVRAM to maintain high throughput.

Main-memory databases also must persist the in-memory state regularly. Without periodic snapshots to disk, recovery after a crash would require replaying potentially days of log—too slow. Frequent checkpointing and clever snapshot techniques keep restart times acceptable.

The fundamental principles remain the same (WAL, redo/undo), but the implementation details change to match the memory-centric architecture.

## How This File Helps You

This file builds your intuition about why recovery systems work the way they do. It explains the reasoning behind logging, the purpose of undo and redo, and how the pieces fit together to guarantee reliability.

Use this file first when learning recovery systems. Understanding the concepts—why we log before modifying, why we need both redo and undo, how checkpoints speed recovery—makes the technical details in the exam notes much easier to absorb.

For exam preparation, you'll also need the detailed F04_Recovery_System.md file with specific algorithms, log record formats, and step-by-step recovery procedures. That file is optimized for memorization and test-taking.

Study flow: Read this conceptual file to understand the big picture and the "why" behind each technique. Then study the exam file to memorize specific definitions, algorithms, and details you'll need for test questions. When you forget why something matters, return here to refresh your understanding.

Recovery can seem complex with all its phases, rules, and special cases. But at its core, it's about keeping a detailed diary (the log) and using it to fix problems when things go wrong. This conceptual foundation helps you see the forest, not just the trees.

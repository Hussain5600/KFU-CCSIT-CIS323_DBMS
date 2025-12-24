# Final – Recovery System (L17–L18)

## Purpose of Recovery System
- Recovery algorithms ensure **atomicity, consistency, and durability** despite failures
- Two components:
  - Actions during normal transaction processing to ensure sufficient recovery information
  - Actions after failure to recover database to consistent state
- **Problem without recovery**: modifying database without ensuring commit may leave inconsistent state
- **Problem without modification**: not modifying may lose committed updates if failure occurs after commit

## Types of Failures
**Transaction Failure:**
- Logical errors: transaction cannot complete due to internal error condition
- System errors: database must terminate active transaction (e.g., deadlock)

**System Crash:**
- Power failure or hardware/software failure causes system crash
- **Fail-stop assumption**: nonvolatile storage contents not corrupted by crash
- Database has integrity checks to prevent disk corruption

**Disk Failure:**
- Head crash or similar disk failure destroys all/part of disk storage
- Destruction is detectable using checksums

## Storage Types
**Volatile Storage:**
- Does not survive system crashes
- Examples: main memory, cache memory

**Nonvolatile Storage:**
- Survives system crashes
- Examples: disk, tape, flash memory, non-volatile RAM
- May still fail, losing data

**Stable Storage:**
- Mythical form of storage that survives all failures
- Approximated by maintaining multiple copies on distinct nonvolatile media
- Copies can be at remote sites to protect against disasters

## Data Access and Buffer Management
**Block Types:**
- **Physical blocks**: blocks residing on disk
- **Buffer blocks**: blocks residing temporarily in main memory

**Operations Between Disk and Memory:**
- **input(B)**: transfers physical block B to main memory
- **output(B)**: transfers buffer block B to disk, replaces appropriate physical block

**Transaction Private Work-Area:**
- Each transaction Ti has private work-area for local copies of accessed/updated items
- Ti's local copy of data item X is called **xi**

**Operations Between Buffer and Private Work-Area:**
- **read(X)**: assigns value of data item X to local variable xi
- **write(X)**: assigns value of local variable xi to data item X in buffer block
- **Note**: output(BX) need not immediately follow write(X)

**Transaction Requirements:**
- Must perform read(X) before accessing X for first time
- write(X) can be executed any time before transaction commits

## Atomicity and Durability
**Atomicity Challenge:**
- Failures can occur after some modifications made but before all modifications complete
- Transaction may have partial changes on disk when crash occurs
- Must ensure all-or-nothing: either all changes or none

**Durability Challenge:**
- Committed transaction's changes must persist despite subsequent failures
- Updates may still be in buffer when transaction commits
- Must ensure committed changes eventually reach stable storage

**Recovery Role:**
- Uses log to track all modifications
- Undo incomplete transactions (atomicity)
- Redo committed transactions whose changes may not be on disk (durability)

## Log-Based Recovery
**Definition:**
- **Log**: sequence of log records
- Records keep information about update activities on database
- **Log is kept on stable storage**

**Log Record Types:**
- **`<Ti start>`**: written when transaction Ti starts
- **`<Ti, X, V1, V2>`**: written before Ti executes write(X)
  - V1 = old value of X (before write)
  - V2 = new value of X (after write)
- **`<Ti commit>`**: written when Ti finishes last statement

**Concurrency Considerations:**
- All transactions share single disk buffer and single log
- Log records of different transactions may be interspersed in log
- **Assumption**: if Ti modified item, no other transaction can modify same item until Ti commits/aborts
- Ensured by **strict two-phase locking** (holding exclusive locks till end of transaction)

## Write-Ahead Logging (WAL)
**Log Record Buffering:**
- Log records buffered in main memory instead of output directly to stable storage
- Log records output to stable storage when:
  - Block of log records in buffer is full, OR
  - **Log force** operation is executed
- Log force performed to commit transaction by forcing all log records (including commit record) to stable storage
- Multiple log records output using single operation (reduces I/O cost)

**WAL Rules:**
1. **Log records output to stable storage in order they are created**
2. **Transaction Ti enters commit state only when `<Ti commit>` has been output to stable storage**
3. **Before data block output to database, all log records pertaining to that block must be output to stable storage** (WAL rule)
   - Strictly speaking, WAL only requires undo information to be output

## Immediate Database Modification
**Definition:**
- Allows updates of uncommitted transaction to be made to buffer or disk before transaction commits
- **Update log record must be written BEFORE database item is written**
- Output of updated blocks can occur any time before or after transaction commit
- Order of block output can differ from order they were written

**Advantages:**
- Better memory management for long transactions
- Avoids accumulating all changes in memory until commit
- More commonly used in practice

**Recovery Implications:**
- Requires both **undo** (for uncommitted transactions) and **redo** (for committed transactions)
- Must track which transactions committed vs. which were active during crash
- More complex recovery but better resource usage

## Deferred Database Modification
**Definition:**
- Performs updates to buffer/disk only at time of transaction commit
- Changes accumulate in memory during transaction execution
- Database writes delayed until commit point

**Advantages:**
- Simplifies recovery (no undo needed for uncommitted transactions)
- Uncommitted changes never reach disk
- If transaction aborts, just discard buffered changes

**Disadvantages:**
- Overhead of storing local copies
- Long/large transactions may exhaust memory
- Less commonly used in practice

## Undo and Redo Operations
**Undo Operation: undo(Ti)**
- Restores value of all data items updated by Ti to their **old values (V1)**
- Scans backwards from last log record for Ti
- For each restore, writes **compensation log record** `<Ti, X, V1>`
- When undo complete, writes log record `<Ti abort>`

**Redo Operation: redo(Ti)**
- Sets value of all data items updated by Ti to **new values (V2)**
- Scans forward from first log record for Ti
- **No logging done during redo**

**When Applied:**
- **UNDO** transaction if: log contains `<Ti start>` but NOT `<Ti commit>` or `<Ti abort>`
- **REDO** transaction if: log contains `<Ti start>` AND contains `<Ti commit>` or `<Ti abort>`

## Recovery After Crash
**Identifying Transactions:**
- Scan log to find which transactions committed (have commit record)
- Find which transactions were active (started but no commit/abort record)

**Recovery Actions:**
- **Redo** committed transactions to ensure durability
- **Undo** active/incomplete transactions to ensure atomicity

**Repeating History Concept:**
- If transaction Ti undone earlier and `<Ti abort>` written, then failure occurs
- On recovery, transaction Ti is redone
- Redo includes all original actions including undo steps that restored old values
- Seems wasteful but **simplifies recovery greatly**

## Checkpoints
**Purpose:**
- Redoing/undoing all transactions in log is very slow
- Processing entire log time-consuming for long-running systems
- Avoid unnecessarily redoing transactions that already output updates

**Checkpoint Procedure:**
1. Output all log records in main memory to stable storage
2. Output all modified buffer blocks to disk
3. Write log record `<checkpoint L>` to stable storage (L = list of active transactions)
4. **All updates stopped during checkpointing**

**Recovery with Checkpoints:**
- Scan backwards from end of log to find most recent `<checkpoint L>`
- Only transactions in L or started after checkpoint need redo/undo
- Transactions committed/aborted before checkpoint already have updates on stable storage
- Continue scanning backwards till `<Ti start>` found for every transaction in L
- Log parts before earliest `<Ti start>` can be erased

## Recovery Phases
**Phase 1: REDO (Forward Scan)**
1. Find last `<checkpoint L>` record, set **undo-list** to L
2. Scan forward from checkpoint:
   - For `<Ti, Xj, V1, V2>` or `<Ti, Xj, V2>`: **redo by writing V2 to Xj**
   - For `<Ti start>`: **add Ti to undo-list**
   - For `<Ti commit>` or `<Ti abort>`: **remove Ti from undo-list**

**Phase 2: UNDO (Backward Scan)**
1. Scan log backwards from end:
   - For `<Ti, Xj, V1, V2>` where Ti in undo-list:
     - Perform undo by writing V1 to Xj
     - Write **compensation log record** `<Ti, Xj, V1>`
   - For `<Ti start>` where Ti in undo-list:
     - Write log record `<Ti abort>`
     - Remove Ti from undo-list
2. Stop when **undo-list is empty**

**After undo phase completes, normal transaction processing can commence**

## Buffer Management Policies
**Force vs No-Force:**
- **Force policy**: updated blocks must be written to disk when transaction commits
  - Guarantees durability but expensive commit
- **No-force policy**: updated blocks need not be written when transaction commits
  - Blocks written later at buffer manager's convenience
  - Improves performance but requires redo during recovery

**Steal vs No-Steal:**
- **Steal policy**: blocks with uncommitted updates can be written to disk before commit
  - Improves memory management but requires undo during recovery
- **No-steal policy**: uncommitted changes cannot be written to disk
  - Simpler recovery but constrains memory (long transactions may exhaust buffers)

**Common Choice:**
- Most systems use **no-force + steal** for performance
- Accepts recovery complexity (both redo and undo needed)

## Shadow Paging
**Basic Idea:**
- Alternative to log-based recovery
- Useful if transactions execute serially
- Maintain two page tables: **current page table** and **shadow page table**
- Shadow page table stored on nonvolatile storage (never modified during execution)
- On first write to page: copy page to unused location, update current page table to point to copy

**Commit Process:**
1. Flush all modified pages to disk
2. Output current page table to disk
3. Update pointer (at fixed location) to make current page table the new shadow page table
- Once pointer updated, transaction is committed
- **No recovery needed after crash**

**Advantages:**
- No overhead of writing log records
- Recovery is trivial

**Disadvantages:**
1. Copying entire page table very expensive (even with B+-tree optimization)
2. High commit overhead (must flush every updated page and page table)
3. Data fragmentation (related pages separated on disk)
4. Garbage collection needed for old page versions
5. Hard to extend for concurrent transactions (easier with log-based schemes)

## Recovery in Main-Memory Databases
**Approach:**
- Normal recovery algorithms can be used
- But optimizations possible

**Optimizations:**
1. **No redo-logging for indices**: indices can be rebuilt quickly in-memory on recovery
2. **No undo logging**: if only committed data written to disk
3. **Parallel recovery important**: load large amounts of data in-memory and perform recovery with minimum delay

**Key Differences:**
- Entire database fits in RAM
- Disk only used for persistence, not working storage
- No complex buffer management issues
- Whole database can be quickly written at checkpoints
- Recovery reloads from last checkpoint, then replays log

## Exam Focus Points
**Critical Definitions:**
- Volatile storage (does not survive crashes: main memory, cache)
- Nonvolatile storage (survives crashes: disk, tape, flash)
- Stable storage (mythical: survives all failures)
- WAL rule (log before data)
- Compensation log record `<Ti, X, V1>`
- Repeating history (redoing undo operations)

**Key Rules to Memorize:**
1. Update log record written BEFORE database item (immediate modification)
2. Transaction commits only when `<Ti commit>` output to stable storage
3. Log records output in order created
4. No concurrent modification of same item by different transactions (strict 2PL)

**Recovery Decision Logic:**
- UNDO: has `<Ti start>`, no `<Ti commit>` or `<Ti abort>`
- REDO: has `<Ti start>` AND has `<Ti commit>` or `<Ti abort>`

**Two-Phase Recovery:**
- **REDO phase**: forward scan, redo all updates, build undo-list
- **UNDO phase**: backward scan, undo incomplete transactions, write compensations

**Comparisons:**
- Force vs no-force (commit time writes)
- Steal vs no-steal (uncommitted writes to disk)
- Immediate vs deferred modification
- Shadow paging vs log-based recovery

**High-Probability Topics:**
- WAL rule explanation
- Checkpoint recovery procedure
- Undo/redo determination from log
- Recovery phase algorithms
- Buffer management policy tradeoffs

## Quick Final Summary
**Recovery Purpose:**
- Ensure atomicity, consistency, durability despite failures
- Handle transaction failures, system crashes, disk failures

**Core Mechanism:**
- Log kept on stable storage records all updates
- Log contains: start records, update records `<Ti, X, V1, V2>`, commit/abort records
- **WAL rule**: log before data (log records output before database changes)

**Recovery Operations:**
- **Undo**: restore old values V1, write compensation logs, for uncommitted transactions
- **Redo**: apply new values V2, no logging, for committed transactions

**Checkpoints:**
- Periodic snapshots: flush logs, flush buffers, record active transactions
- Reduce recovery time by limiting log scan range
- Only need to examine log after most recent checkpoint

**Two-Phase Recovery:**
1. REDO phase (forward): replay all updates, build undo-list
2. UNDO phase (backward): reverse incomplete transactions, empty undo-list

**Buffer Policies:**
- No-force + steal = common choice (performance over simplicity)
- Requires both undo and redo capabilities

**Alternative: Shadow Paging:**
- Maintain current and shadow page tables
- Simple recovery but high overhead and fragmentation
- Rarely used in practice

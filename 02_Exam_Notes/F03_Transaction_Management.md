# Final – Transaction Management (L15–L16)

## What Is a Transaction
- **Definition**: A transaction is a unit of program execution that accesses and possibly updates various data items
- A transaction must execute in its entirety or not at all to maintain database consistency
- **Purpose**: Transactions ensure that database operations are performed reliably and maintain data integrity
- **Fund Transfer Example**: Transfer $50 from account A to account B
  - Must read balance of A
  - Subtract $50 from A
  - Write new balance to A
  - Read balance of B
  - Add $50 to B
  - Write new balance to B
  - All steps must complete successfully or none should take effect (to avoid inconsistency)

## ACID Properties
**Atomicity**
- Transaction is executed completely or not at all (all-or-nothing property)
- If transaction aborts, all changes must be undone (rolled back)
- Prevents partial execution that leaves database in inconsistent state
- Responsibility of transaction-management component

**Consistency**
- Execution of transaction in isolation preserves database consistency
- Database must satisfy all integrity constraints before and after transaction
- If transaction violates constraints, it must be aborted
- Programmer's responsibility to ensure transaction logic is correct

**Isolation**
- Multiple transactions can execute concurrently without interfering with each other
- Intermediate state of one transaction must be invisible to other transactions
- Appears as if transactions execute serially (one after another)
- Prevents problems like lost updates, dirty reads, and inconsistent retrievals
- Responsibility of concurrency-control component

**Durability**
- After transaction commits successfully, changes persist even if system fails
- Updates are recorded in stable storage (disk) that survives crashes
- Database recovery system ensures durability
- Responsibility of recovery-management component

## Transaction States
**Active**
- Initial state when transaction starts executing
- Transaction remains in active state while operations are being performed

**Partially Committed**
- State after final statement has been executed
- Transaction has completed its operations but not yet committed
- Changes are still in main memory buffers

**Failed**
- Transaction cannot proceed with normal execution
- Occurs when transaction encounters error or is aborted by system
- From active or partially committed state

**Aborted**
- Transaction has been rolled back
- All changes made by transaction have been undone
- Database restored to state before transaction started
- After abort, transaction can be either restarted or killed

**Committed**
- Transaction has completed successfully
- All changes are permanently recorded in database
- Changes cannot be undone (except by compensating transaction)

**State Transitions**:
- Active → Partially Committed (after last statement executed)
- Active → Failed (on error during execution)
- Partially Committed → Committed (after successful completion and writing to disk)
- Partially Committed → Failed (if failure occurs during commit)
- Failed → Aborted (after rollback completes)

## Concurrent Executions
**Why Concurrency is Needed**:
- Improved throughput: More transactions can complete in given time
- Reduced waiting time: Short transactions don't wait for long ones
- Better resource utilization: CPU can execute other transactions while one waits for I/O

**Benefits of Concurrent Execution**:
- Increased processor and disk utilization
- Reduced average response time
- Higher transaction throughput

**Risks Without Proper Control**:
- Lost update: One transaction overwrites another's changes
- Dirty read: Reading uncommitted data that may be rolled back
- Unrepeatable read: Different values read in same transaction
- Phantom read: Different sets of rows seen in same transaction
- Database inconsistency due to interleaved operations

## Schedules
- **Definition**: A schedule is a sequence specifying the chronological order of instructions from concurrent transactions
- Schedule must include all instructions from all transactions
- Order of instructions within each transaction must be preserved

**Serial Schedule**:
- Instructions of different transactions are not interleaved
- Transactions execute one after another completely
- Always produces consistent database (assuming each transaction is correct)
- Example: T1 executes completely, then T2 executes completely

**Concurrent (Non-Serial) Schedule**:
- Instructions from multiple transactions are interleaved
- Provides benefits of concurrency
- May or may not be equivalent to some serial schedule
- Goal: Find concurrent schedules equivalent to serial schedules

**Commit and Abort in Schedules**:
- Schedule must show commit or abort operation for each transaction
- Committed transaction's effects are permanent
- Aborted transaction's changes must be rolled back

## Serializability
- **Definition**: A schedule is serializable if it is equivalent to some serial schedule of the same transactions
- Serializable schedules guarantee database consistency
- Allows concurrency while maintaining correctness
- System ensures only serializable schedules are executed

**Importance**:
- Provides correctness criterion for concurrent schedules
- Ensures concurrent execution produces same result as some serial execution
- Allows maximum concurrency while preserving consistency

**Types of Serializability**:
- **Conflict Serializability**: Based on conflicting operations (most commonly used)
- **View Serializability**: Based on what each transaction reads and writes (broader concept)
- All conflict-serializable schedules are view-serializable
- View serializability is more permissive but harder to test

## Conflict Serializability
**Conflicting Instructions**:
- Two instructions conflict if:
  1. They belong to different transactions
  2. They access the same data item
  3. At least one of them is a write operation
- Three types of conflicts:
  - **Read-Write conflict**: One transaction reads, another writes same item
  - **Write-Read conflict**: One transaction writes, another reads same item
  - **Write-Write conflict**: Both transactions write same item

**Conflict Equivalence**:
- Two schedules are conflict equivalent if:
  1. They involve same transactions and same operations
  2. Every pair of conflicting operations is ordered the same way in both schedules

**Conflict-Serializable Schedule**:
- A schedule is conflict serializable if it is conflict equivalent to some serial schedule
- Can be tested efficiently using precedence graph
- Guarantees correctness of concurrent execution

## Precedence Graph
- **Definition**: Directed graph where vertices are transactions and edges represent conflicts
- Also called serialization graph or dependency graph

**Creating Edges**:
- Draw edge Ti → Tj if:
  - Ti and Tj have conflicting operations on data item Q
  - Ti's operation on Q appears before Tj's operation on Q in schedule
- Edge represents "must execute before" relationship

**Testing Conflict Serializability**:
- Schedule is conflict serializable if and only if precedence graph is acyclic
- If graph has cycle, schedule is not conflict serializable
- If graph is acyclic, any topological ordering gives equivalent serial schedule

**Topological Order**:
- Linear ordering of vertices where all directed edges point forward
- Represents valid serial execution order
- Multiple topological orders may exist for acyclic graph

## Recoverability
**Recoverable Schedules**:
- Schedule is recoverable if: whenever transaction Tj reads data item written by Ti, Ti commits before Tj commits
- Ensures that if Tj commits, it will never need to be rolled back due to Ti's abort
- All schedules should be recoverable to avoid cascading aborts after commit

**Cascading Rollback**:
- Occurs when failure of one transaction causes multiple other transactions to be rolled back
- Happens when transactions read uncommitted data from other transactions
- Example: T1 writes X, T2 reads X, T1 aborts → T2 must also abort
- Expensive and undesirable in practice

**Cascadeless Schedules**:
- Schedule is cascadeless if: every transaction reads only values written by committed transactions
- Stronger condition than recoverability
- Prevents cascading rollbacks
- More restrictive but safer

**Relationship**:
- All cascadeless schedules are recoverable
- Not all recoverable schedules are cascadeless
- Cascadeless is preferred in practice to avoid cascading rollbacks

## Levels of Consistency
**Weak Consistency Levels**:
- Some applications can tolerate weaker consistency to improve performance
- Tradeoff between consistency guarantees and concurrency

**SQL-92 Isolation Levels** (from weakest to strongest):
1. **Read Uncommitted**:
   - Transaction can read uncommitted changes (dirty reads allowed)
   - Lowest isolation, highest concurrency
   - Not recoverable

2. **Read Committed**:
   - Transaction reads only committed data
   - Prevents dirty reads
   - May have unrepeatable reads

3. **Repeatable Read**:
   - Ensures same data read multiple times has same value
   - Prevents dirty reads and unrepeatable reads
   - May have phantom reads (new rows appearing)

4. **Serializable**:
   - Highest isolation level
   - Guarantees serializable execution
   - Prevents all anomalies but may reduce concurrency

**Practical Note**: Default isolation level varies by DBMS; applications must choose appropriate level based on requirements

## Transaction Control in SQL
**Implicit Transaction Start**:
- Transaction begins automatically when SQL statement is executed
- No explicit BEGIN TRANSACTION needed in most systems

**COMMIT**:
- Makes all changes permanent
- Syntax: `COMMIT;` or `COMMIT WORK;`
- Once committed, changes cannot be undone

**ROLLBACK**:
- Undoes all changes made by current transaction
- Syntax: `ROLLBACK;` or `ROLLBACK WORK;`
- Database restored to state before transaction started

**Auto-Commit Behavior**:
- Many systems use auto-commit mode by default
- Each SQL statement is automatically committed after execution
- Can be disabled for multi-statement transactions
- Important to understand system's default behavior

## Concurrency Control Overview
**Purpose**:
- Ensure that concurrent execution of transactions maintains database consistency
- Prevent interference between concurrent transactions
- Maximize concurrency while ensuring correctness

**Goals**:
- **Serializability**: Ensure concurrent schedules are equivalent to serial schedules
- **Recoverability**: Ensure database can recover from failures without data loss

**Why Testing After Execution Is Not Enough**:
- Cannot allow transactions to execute and then check if schedule was serializable
- By that time, damage may be done (inconsistent state, committed transactions)
- Must use concurrency control protocols to ensure serializability during execution
- Prevention is better than detection after the fact

## Lock-Based Protocols
**Lock Modes**:
1. **Shared Lock (S)**:
   - Also called read lock
   - Multiple transactions can hold shared lock on same item simultaneously
   - Allows reading but not writing
   - Request: `lock-S(Q)`

2. **Exclusive Lock (X)**:
   - Also called write lock
   - Only one transaction can hold exclusive lock at a time
   - Allows both reading and writing
   - Request: `lock-X(Q)`

**Lock Compatibility Matrix**:
```
        S    X
    S   Yes  No
    X   No   No
```
- S and S: Compatible (both can be granted)
- S and X: Incompatible (one must wait)
- X and X: Incompatible (one must wait)

**Basic Locking Protocol**:
- Transaction must request appropriate lock before accessing data item
- Request is granted only if compatible with existing locks
- Transaction holds lock until no longer needed, then releases it
- Simple locking does not guarantee serializability

## Two-Phase Locking (2PL)
**Protocol Definition**:
- Transaction must follow two phases in acquiring and releasing locks:

**Growing Phase**:
- Transaction may obtain locks
- Transaction cannot release any locks
- Acquiring locks only

**Shrinking Phase**:
- Transaction may release locks
- Transaction cannot obtain new locks
- Releasing locks only
- Once first lock is released, transaction enters shrinking phase

**Guarantees**:
- 2PL ensures conflict serializability
- All schedules produced by 2PL are conflict serializable
- Prevents cycles in precedence graph

**Limitations**:
- May result in deadlocks (two transactions waiting for each other's locks)
- May allow cascading rollbacks (transaction releases locks before commit)
- Does not prevent starvation

## Variants of Two-Phase Locking
**Strict Two-Phase Locking (Strict 2PL)**:
- Transaction holds all exclusive locks until commit or abort
- Shared locks may be released earlier
- **Advantage**: Prevents cascading rollbacks
- **Reason**: No transaction reads uncommitted data
- Most commonly used in practice

**Rigorous Two-Phase Locking (Rigorous 2PL)**:
- Transaction holds all locks (both shared and exclusive) until commit or abort
- All locks released together at transaction end
- **Advantage**: Simplifies recovery process
- **Stronger than Strict 2PL**: Also holds shared locks until end

**Differences**:
- **Standard 2PL**: Allows lock release before commit (may cause cascading rollback)
- **Strict 2PL**: Holds X locks until commit (prevents cascading rollback)
- **Rigorous 2PL**: Holds all locks until commit (simplifies recovery)
- Strength: Rigorous > Strict > Standard

## Deadlocks and Starvation
**Deadlock**:
- Occurs when two or more transactions wait indefinitely for locks held by each other
- **Example Scenario**:
  - T1 holds lock on A, requests lock on B
  - T2 holds lock on B, requests lock on A
  - Neither can proceed (circular wait)
- System must detect and resolve deadlocks

**Deadlock Handling**:
- **Prevention**: Use protocols that prevent deadlocks (e.g., wait-die, wound-wait)
- **Detection**: Periodically check for cycles in wait-for graph
- **Recovery**: Abort one or more transactions to break cycle

**Starvation**:
- Transaction waits indefinitely because other transactions continuously get priority
- Can occur even without deadlock
- Example: Transaction repeatedly denied lock while others acquire and release it
- **Prevention**: Use fair lock-granting policies (e.g., first-come-first-served)

## Exam Focus Points
- **Definitions**: Transaction, ACID properties, schedule, serializability, recoverability
- **ACID Properties**: Know what each property means and what it prevents
- **Transaction States**: Understand state transitions (Active → Partially Committed → Committed/Failed → Aborted)
- **Schedule Types**: Serial, concurrent, serializable, recoverable, cascadeless
- **Conflict Serializability**: Identify conflicting operations, test using precedence graph
- **Precedence Graph**: How to construct and interpret (acyclic = conflict serializable)
- **Recoverability**: Difference between recoverable and cascadeless schedules
- **SQL Isolation Levels**: Four levels and problems they prevent
- **Lock Types**: Shared vs Exclusive locks, compatibility matrix
- **Two-Phase Locking**: Growing and shrinking phases, guarantees, variants (Strict, Rigorous)
- **Deadlock vs Starvation**: Definitions and example scenarios
- **Problem Recognition**: Given a schedule, determine if it's serializable, recoverable, or cascadeless

## Quick Final Summary
- Transactions are units of database operations that must maintain ACID properties (Atomicity, Consistency, Isolation, Durability)
- Concurrent execution improves performance but requires concurrency control to prevent interference
- Serializability ensures concurrent schedules produce same result as serial execution
- Conflict serializability is tested using precedence graph (acyclic = serializable)
- Recoverable schedules prevent commit before all dependencies commit; cascadeless schedules prevent dirty reads
- SQL provides four isolation levels trading consistency for performance
- Lock-based protocols use shared and exclusive locks to control concurrent access
- Two-Phase Locking (2PL) guarantees serializability through growing and shrinking phases
- Strict and Rigorous 2PL variants prevent cascading rollbacks and simplify recovery
- Deadlocks occur when transactions wait circularly; starvation occurs when transaction waits indefinitely without deadlock

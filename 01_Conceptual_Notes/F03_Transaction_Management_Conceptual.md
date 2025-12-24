# Transaction Management – Conceptual Understanding (L15–L16)

## Big Picture: Why Transactions Matter

![Transactions in multi-user system](../images/transactions_big_picture.png)
*Figure: Multiple users accessing a database concurrently, with transactions ensuring correctness and consistency.*
This diagram shows how transactions provide a safe execution boundary in multi-user environments.

Database systems aren't used by one person at a time. Multiple users and applications access the database simultaneously, reading and writing data. Without proper management, this could lead to chaos: data could be corrupted, updates could be lost, or users could see partially completed operations.

Transactions solve this problem by treating groups of operations as single logical units. They ensure that even when many things are happening at once, the database remains consistent and reliable. Think of transactions as the "rules of the road" that keep concurrent database access safe and orderly.

## What Is a Transaction?

![Transaction atomicity](../images/transaction_atomicity.png)
*Figure: A transaction as a single logical unit that either commits all operations or rolls them back.*
The image illustrates the all-or-nothing nature of transactions.

A transaction is a sequence of database operations that should be treated as one indivisible unit. Either all operations complete successfully, or none of them take effect. There's no middle ground.

Consider transferring money between bank accounts. You need to subtract from one account and add to another. If the system crashes after subtracting but before adding, money disappears! A transaction ensures this won't happen—both operations succeed together, or neither happens at all.

This "all-or-nothing" behavior is what makes transactions different from individual SQL statements. The DBMS treats the entire group as a single logical operation with specific guarantees.

## Why ACID Properties Exist

![ACID properties](../images/acid_properties.png)
*Figure: ACID properties as guarantees that protect database correctness during transaction execution.*
Each property in the diagram addresses a different class of database problems.

ACID isn't just a clever acronym—it's a contract between the DBMS and applications. Each property addresses a specific real-world problem that could corrupt your database.

**Atomicity** prevents partial execution. Without it, failures could leave operations half-done, creating inconsistent states. The database must either complete everything or undo everything.

**Consistency** ensures that transactions don't violate database rules. If your database requires account balances to be non-negative, a transaction that would create a negative balance must be rejected. This prevents invalid data from entering the system.

**Isolation** protects transactions from interfering with each other. Without isolation, one transaction could read another's incomplete changes, leading to incorrect decisions based on data that might be rolled back.

**Durability** guarantees that committed changes survive system crashes. Once the system confirms a transaction is complete, those changes are permanent, even if the power fails immediately afterward.

## How Transactions Progress (Transaction States)

![Transaction states](../images/transaction_states.png)
*Figure: Transaction life cycle showing normal execution, failure, and termination states.*
The diagram shows how the DBMS tracks transaction progress through various states.

A transaction goes through several states during its lifetime, like checkpoints in a journey. Understanding these states helps clarify what the DBMS is doing behind the scenes.

Every transaction starts in the **active** state, executing its operations. While active, it's reading and writing data, but nothing is permanent yet. This is the working phase where the transaction does its job.

When the last operation finishes, the transaction moves to **partially committed**. It's done with its work, but the DBMS hasn't written everything to permanent storage yet. The data is still in memory buffers, vulnerable to crashes.

From partially committed, two things can happen. If everything goes well and data is safely written to disk, the transaction becomes **committed**—its changes are now permanent. But if something goes wrong (disk error, constraint violation), it moves to the **failed** state instead.

Failed transactions must be **aborted**, meaning all their changes are undone. The database returns to how it looked before the transaction started. After aborting, the system might restart the transaction automatically, or it might report an error to the application.

## Why Concurrency Is Necessary

If transactions ran one at a time, databases would be incredibly slow. Imagine an ATM system where everyone had to wait in a perfect queue, with the next person unable to start until the previous person completely finished!

Concurrent execution means multiple transactions run simultaneously, sharing the CPU and disk. While one transaction waits for disk I/O, another can use the CPU. This dramatically improves throughput—the number of transactions completed per second—and reduces average waiting time.

But concurrency introduces risks. Transactions might interfere with each other, reading or writing the same data simultaneously. Without control, one transaction could overwrite another's changes, or read data that's in an inconsistent intermediate state. The DBMS must carefully manage concurrency to get the performance benefits without sacrificing correctness.

## Understanding Schedules

![Serial vs concurrent schedules](../images/serial_vs_concurrent.png)
*Figure: Comparison between serial and concurrent schedules involving the same transactions.*
This image demonstrates that concurrency interleaves operations while preserving correctness rules.

When transactions run concurrently, their operations interleave in various ways. A schedule is simply a timeline showing the order in which operations from different transactions actually executed. It's like a log of what happened, operation by operation.

A **serial schedule** means transactions ran completely one after another, with no interleaving. If T1 and T2 run serially, all of T1's operations finish before any of T2's operations begin (or vice versa). Serial schedules are always correct because transactions can't interfere when they don't overlap.

A **concurrent schedule** interleaves operations from multiple transactions. T1 might read something, then T2 writes, then T1 reads again. This provides performance benefits, but not all interleavings are safe. Some concurrent schedules produce incorrect results that would never happen in any serial execution.

The challenge is allowing concurrency while ensuring that the interleaved execution is equivalent to some serial order. This equivalence is what makes a concurrent schedule "correct."

## What Serializability Really Means

Serializability is the correctness criterion for concurrent schedules. A schedule is serializable if its outcome is identical to some serial execution of the same transactions.

Think of it this way: if users can't tell whether their transactions ran one-at-a-time or interleaved, then the concurrency was handled correctly. The concurrent schedule "looks serial" from the users' perspective, even though it ran faster by overlapping operations.

Not all concurrent schedules are serializable. Some interleavings produce results that couldn't happen in any serial order—these are incorrect and the DBMS must prevent them. Serializability gives us a precise definition of "correct concurrent execution" that the DBMS can check and enforce.

## Conflict Serializability in Simple Terms

Two operations conflict when they access the same data item and at least one is a write. Conflicts matter because their order affects the result—swap their order, and you get different outcomes.

For example, if T1 reads X and T2 writes X, it matters which happens first. T1 reading before T2 writes sees the old value; reading after sees the new value. These are different results, so the operations conflict.

A schedule is conflict-serializable if you can swap non-conflicting operations until you get a serial schedule. Non-conflicting operations don't interfere with each other, so their order doesn't matter. But conflicting operations must stay in the same relative order—you can't swap them without changing the result.

This swapping perspective helps us understand what the DBMS is checking: can we rearrange operations safely until transactions are fully separated? If yes, the schedule is correct. If not, some conflict creates a dependency that makes serialization impossible.

## Precedence Graph: The Intuition

![Precedence graph](../images/precedence_graph.png)
*Figure: Precedence graphs used to determine whether a schedule is conflict-serializable.*
The diagram shows how cycles in the graph indicate non-serializable schedules.

The precedence graph visualizes dependencies between transactions. Each transaction is a node, and an edge from T1 to T2 means "T1 must come before T2 in any equivalent serial order."

These edges come from conflicts. If T1 writes data that T2 later reads, there's an edge T1 → T2. The edge says: "In any serial equivalent, T1 must finish before T2 starts, because T2 depends on T1's result."

If the graph has a cycle (T1 → T2 → T3 → T1), we have a contradiction. The cycle says T1 must come before T2, T2 before T3, and T3 before T1—but nothing can come before itself! This impossibility means the schedule isn't conflict-serializable.

An acyclic graph means no contradictions exist. You can arrange transactions in an order (topological order) that respects all dependencies. This order represents an equivalent serial schedule, proving the concurrent schedule is correct.

## Recoverability and Cascading Effects

Reading uncommitted data creates a dangerous dependency. If T2 reads data written by T1, and then T1 aborts, what should happen? T2's actions are based on data that never actually existed in the database—the system rolled it back!

A **recoverable schedule** ensures that if T2 reads from T1, T1 commits before T2 does. This prevents committing transactions based on data that might be rolled back. If T1 aborts, T2 can also abort before committing, maintaining consistency.

But even recoverable schedules can have **cascading rollbacks**. If T1 aborts, any transaction that read from T1 must also abort. And any transaction that read from those must abort, creating a chain reaction. This is expensive and disruptive.

**Cascadeless schedules** prevent this problem by never allowing transactions to read uncommitted data. T2 can only read from T1 after T1 commits. This eliminates cascading rollbacks entirely—if T1 commits, its data is permanent, so T2 is safe. Cascadeless schedules are more restrictive but much safer in practice.

## Consistency Levels: Trading Accuracy for Speed

Strict serializability provides maximum correctness but can limit concurrency. Some applications can tolerate weaker guarantees in exchange for better performance.

SQL defines four isolation levels that progressively relax the serializability requirement. **Read Uncommitted** is weakest, allowing dirty reads of uncommitted data—fast but risky. **Read Committed** prevents dirty reads but allows other anomalies. **Repeatable Read** is stronger still. **Serializable** is the strictest, guaranteeing full serializability.

The idea is to let applications choose their own tradeoff. A banking system demands serializability—money must be accurate. But a social media feed might accept Read Committed—if you briefly see inconsistent like counts, it's not catastrophic. Understanding your application's needs helps choose the right level.

Different isolation levels change how locks are held and when data can be read, directly affecting how much concurrency is possible. Lower isolation allows more concurrency but risks seeing inconsistent data.

## How DBMS Controls Concurrency

Checking if a schedule was serializable after it executes is too late—the damage is done if it wasn't! The DBMS needs protocols that prevent non-serializable schedules from happening in the first place.

The key insight is controlling access to data. Before a transaction reads or writes something, it must ask permission. The DBMS grants or denies permission based on what other transactions are doing. This is where **locks** come in.

A **shared lock** allows reading but prevents writing. Multiple transactions can hold shared locks on the same item simultaneously—they're all just reading, not interfering. An **exclusive lock** allows reading and writing, but only one transaction can hold it—otherwise, transactions could overwrite each other.

By requiring transactions to request appropriate locks and making them wait when locks conflict, the DBMS controls the order of operations. This ensures that only serializable schedules actually execute.

## Two-Phase Locking: The Core Idea

![Two-phase locking and deadlock](../images/two_phase_locking_deadlock.png)
*Figure: Two-phase locking protocol showing growing and shrinking phases and a potential deadlock scenario.*
This image illustrates how strict lock ordering ensures serializability but may cause deadlocks.

Two-Phase Locking (2PL) is the classic protocol for ensuring serializability. It has one simple rule: transactions can't release locks and then acquire more locks. First you acquire all the locks you need (growing phase), then you release them (shrinking phase). No going back to acquire after releasing.

Why does this work? Releasing a lock makes data available to other transactions. If you acquire another lock afterward, you might see data that other transactions changed. This creates complex dependencies that can lead to non-serializable schedules. The two-phase rule prevents these problematic patterns.

The growing phase establishes the transaction's "footprint"—all the data it touches. The shrinking phase happens once it's done. By separating these phases, 2PL guarantees that the precedence graph will be acyclic, which means the schedule is conflict-serializable.

However, basic 2PL has issues. Releasing locks before committing means other transactions can read uncommitted data, risking cascading rollbacks. That's why practical systems use **Strict 2PL**, which holds all exclusive locks until commit.

## Strict vs Rigorous Locking (Conceptual)

Strict 2PL solves the cascading rollback problem by holding exclusive (write) locks until the transaction commits or aborts. No other transaction can read uncommitted data, because the locks prevent access until changes are finalized. This makes the system more robust.

Rigorous 2PL goes further: it holds *all* locks, both shared and exclusive, until the transaction ends. This is even more conservative but simplifies recovery. If a transaction aborts, no other transaction has seen any of its data at all, making rollback straightforward.

The tradeoff is concurrency. Holding locks longer means other transactions wait longer. Rigorous 2PL is most restrictive, Strict 2PL is a middle ground, and basic 2PL allows most concurrency but risks cascading rollbacks. Most real systems use Strict 2PL as a practical compromise between safety and performance.

## Deadlocks and Starvation (Intuition)

**Deadlock** happens when transactions wait for each other in a cycle. T1 holds lock A and waits for lock B. T2 holds lock B and waits for lock A. Neither can proceed—they're stuck forever. It's like two cars meeting in a narrow lane, each waiting for the other to back up.

Deadlocks are a direct consequence of locking protocols. To prevent them completely, you'd need to know all locks in advance and acquire them in a specific order—often impractical. So systems typically detect deadlocks (by finding cycles in a "wait-for" graph) and break them by aborting one transaction.

**Starvation** is different. A transaction might wait indefinitely not because of deadlock, but because other transactions keep getting priority. Every time it's about to get a lock, a newer transaction jumps ahead. There's no cycle—just unfair scheduling.

Preventing starvation requires fair lock-granting policies, like first-come-first-served queues. This ensures that waiting transactions eventually get their turn, rather than being perpetually bypassed.

## How to Use This File with Exam Notes

This conceptual file helps you understand *why* things work the way they do. It explains the reasoning and intuition behind transaction management concepts. Use it first to build mental models and see the big picture.

The exam review file (F03_Transaction_Management.md) provides precise definitions, detailed algorithms, and bullet-point facts optimized for memorization. Use it for exam preparation, when you need exact terminology and specific details.

Study flow: Read this file first to understand concepts deeply. Then use the exam file to memorize specific definitions and details you'll need for test questions. When you forget why something matters, come back here to refresh your intuition. The two files work together—understanding first, then memorization.

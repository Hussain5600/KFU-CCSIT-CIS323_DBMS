# CIS 323 – DBMS Final Exam Definitions

---

## Query Processing (L12–L13)

**Access Path**  
Method by which data is retrieved from a database; either sequential scan or index-based access.

**Block Transfer**  
Number of blocks read from or written to disk; primary component of query cost measurement.

**Buffer Block**  
Block residing temporarily in main memory as part of the buffer pool.

**Disk Seek**  
Moving disk head to different location; expensive operation due to physical movement.

**External Sort-Merge**  
Sorting algorithm for data that doesn't fit in memory; creates sorted runs then merges them.

**Hash Join**  
Join algorithm that partitions both tables using hash function so matching rows end up in same partition.

**Index Scan**  
Access path using index to jump directly to relevant data; faster for selective queries.

**Indexed Nested-Loop Join**  
Join algorithm using index on inner table to directly look up matching rows.

**Join Operation**  
Operation combining rows from two relations based on matching condition.

**Logical Query Plan**  
Abstract plan describing what operations need to happen using relational algebra without specifying how.

**Materialization**  
Query evaluation approach executing one operation at a time and saving intermediate results to disk.

**Merge Join**  
Join algorithm scanning two sorted tables simultaneously, picking off matches; requires sorted input.

**Nested-Loop Join**  
Join algorithm scanning inner relation for each tuple in outer relation.

**Physical Block**  
Block residing on disk storage.

**Physical Query Plan**  
Concrete plan specifying algorithms, indexes, memory allocation, and execution sequence.

**Pipelining**  
Query evaluation approach passing results directly to next operation without storing intermediate results.

**Primary Index**  
Index on primary key allowing direct retrieval of records.

**Query Evaluation Plan**  
Defines exactly what algorithm is used for each operation and how execution is coordinated.

**Query Processing**  
Range of activities translating SQL queries into low-level executable operations.

**Read (X) Operation**  
Assigns value of data item X to local variable in transaction's private work-area.

**Secondary Index**  
Index on non-primary attribute; may require one block read per matching record.

**Sequential Scan (Linear Search)**  
Access path scanning each file block sequentially; used when no index available.

**Sorted Run**  
Sorted chunk of data created during external sort-merge algorithm.

**Write (X) Operation**  
Assigns local variable value to data item X in buffer block.

---

## Query Optimization (L14)

**Cost-Based Optimization**  
Query optimization approach that estimates cost of each alternative plan using statistics and chooses the cheapest.

**Equivalent Expressions**  
Different relational algebra expressions that produce same result for any database instance.

**Heuristic Optimization**  
Query optimization using rules of thumb that generally improve performance; applied before cost-based optimization.

**Join Commutativity**  
Equivalence rule stating R ⋈ S = S ⋈ R; join order can be swapped.

**Optimization (Query)**  
Process of selecting most efficient execution plan from alternatives for a SQL query.

**Selection Commutativity**  
Equivalence rule stating order of selections doesn't matter: σθ1(σθ2(R)) = σθ2(σθ1(R)).

**Selection Decomposition**  
Equivalence rule stating conjunctive selections can be split: σθ1∧θ2(R) = σθ1(σθ2(R)).

---

## Transaction Management (L15–L16)

**ACID Properties**  
Four guarantees for reliable transaction processing: Atomicity, Consistency, Isolation, and Durability.

**Active State**  
Initial transaction state when execution begins; transaction remains active while operations are performed.

**Atomicity**  
Transaction property ensuring all-or-nothing execution; if transaction aborts, all changes are rolled back.

**Cascadeless Schedule**  
Schedule where every transaction reads only values written by committed transactions; prevents cascading rollbacks.

**Cascading Rollback**  
When failure of one transaction causes multiple other transactions to be rolled back due to reading uncommitted data.

**Commit**  
Operation that makes all transaction changes permanent; once committed, changes cannot be undone.

**Concurrent Schedule**  
Schedule where instructions from multiple transactions are interleaved.

**Conflict (Concurrency)**  
Two instructions conflict if they belong to different transactions, access the same data item, and at least one is a write.

**Conflict Equivalence**  
Two schedules are conflict equivalent if they involve same transactions and every pair of conflicting operations is ordered the same way.

**Conflict Serializability**  
A schedule is conflict serializable if it is conflict equivalent to some serial schedule; tested using precedence graph.

**Consistency (ACID)**  
Execution of transaction in isolation preserves database integrity constraints.

**Deadlock**  
Situation where two or more transactions wait indefinitely for locks held by each other in circular wait.

**Dirty Read**  
Reading uncommitted data that may be rolled back.

**Durability**  
Transaction property ensuring committed changes persist even if system fails afterward.

**Exclusive Lock (X Lock)**  
Write lock allowing only one transaction to hold it; permits both reading and writing.

**Failed State**  
Transaction state when transaction cannot proceed with normal execution due to error.

**Growing Phase (2PL)**  
First phase of two-phase locking where transaction acquires locks but cannot release any.

**Isolation**  
Transaction property ensuring concurrent transactions don't interfere; intermediate states invisible to others.

**Lock Compatibility**  
Rules determining which lock combinations can be granted simultaneously (S-S: compatible; S-X, X-X: incompatible).

**Lost Update**  
Concurrency problem where one transaction overwrites another's changes.

**Partially Committed State**  
Transaction state after final statement executed but before commit; changes still in memory buffers.

**Phantom Read**  
Concurrency problem where different sets of rows seen in same transaction.

**Precedence Graph**  
Directed graph where vertices are transactions and edges represent conflicts; used to test conflict serializability.

**Recoverability**  
Schedule property where if Tj reads data written by Ti, then Ti commits before Tj commits.

**Recoverable Schedule**  
Schedule ensuring committed transactions never need rollback due to other transactions' aborts.

**Rigorous Two-Phase Locking**  
2PL variant holding all locks (shared and exclusive) until commit or abort.

**Rollback**  
Undoes all changes made by transaction; database restored to state before transaction started.

**Schedule**  
Sequence specifying chronological order of instructions from concurrent transactions.

**Serial Schedule**  
Schedule where instructions of different transactions are not interleaved; executes completely one after another.

**Serializability**  
Schedule property indicating equivalence to some serial schedule; guarantees database consistency.

**Shared Lock (S Lock)**  
Read lock allowing multiple transactions to hold simultaneously; permits reading but not writing.

**Shrinking Phase (2PL)**  
Second phase of two-phase locking where transaction releases locks but cannot acquire new ones.

**Starvation**  
Transaction waits indefinitely because other transactions continuously get priority.

**Strict Two-Phase Locking**  
2PL variant holding all exclusive locks until commit or abort; prevents cascading rollbacks.

**Transaction**  
Unit of program execution that accesses and possibly updates data items; must execute entirely or not at all.

**Transaction Failure**  
Failure when transaction cannot complete due to logical errors or system termination (e.g., deadlock).

**Transaction State**  
Current status of transaction: active, partially committed, failed, aborted, or committed.

**Two-Phase Locking (2PL)**  
Concurrency control protocol with growing phase (acquire locks) and shrinking phase (release locks); ensures conflict serializability.

**Unrepeatable Read**  
Concurrency problem where different values read in same transaction.

**View Serializability**  
Broader serializability concept based on what each transaction reads and writes.

---

## Recovery System (L17–L18)

**Checkpoint**  
Periodic snapshot that flushes logs and buffers to disk and records active transactions; reduces recovery time.

**Compensation Log Record**  
Log record written during undo operation in format `<Ti, X, V1>` to record restoration of old value.

**Deferred Database Modification**  
Recovery approach where database updates occur only at transaction commit time.

**Disk Failure**  
Failure where head crash or similar event destroys all or part of disk storage.

**Force Policy**  
Buffer policy where updated blocks must be written to disk when transaction commits.

**Immediate Database Modification**  
Recovery approach allowing uncommitted transaction updates to buffer or disk before commit.

**Log**  
Sequence of log records on stable storage keeping information about database update activities.

**Log-Based Recovery**  
Recovery approach using log records to track modifications for undo and redo operations.

**No-Force Policy**  
Buffer policy where updated blocks need not be written when transaction commits; improves performance.

**No-Steal Policy**  
Buffer policy where uncommitted changes cannot be written to disk; simplifies recovery.

**Nonvolatile Storage**  
Storage surviving system crashes; examples: disk, tape, flash memory.

**Recovery System**  
Database component ensuring atomicity, consistency, and durability despite failures using logs and checkpoints.

**Redo Operation**  
Sets all data items updated by transaction to new values (V2); applied to committed transactions.

**Shadow Paging**  
Recovery alternative maintaining current and shadow page tables; no undo/redo needed but high overhead.

**Stable Storage**  
Idealized storage surviving all failures; approximated by multiple copies on distinct media.

**Steal Policy**  
Buffer policy where blocks with uncommitted updates can be written to disk before commit.

**System Crash**  
Power or hardware/software failure causing system crash; everything in main memory is lost.

**Undo Operation**  
Restores all data items updated by transaction to old values (V1); applied to uncommitted transactions.

**Volatile Storage**  
Storage not surviving system crashes; examples: main memory, cache memory.

**Write-Ahead Logging (WAL)**  
Rule requiring log records to be written to stable storage before corresponding database blocks are modified.

---

## Distributed Databases (L21–L22)

**Allocation (Data Allocation)**  
Also called data distribution; describes how fragments and replicas are placed at different sites in a distributed database.

**Consistency (CAP)**  
All nodes in distributed system see same data at same time.

**Data Fragmentation**  
Splitting a relation into logically related parts to improve performance, enable parallelism, and reduce network traffic.

**DDBMS (Distributed Database Management System)**  
Software system that manages a distributed database while making distribution transparent to users.

**Distributed Database (DDB)**  
Collection of multiple logically related databases distributed over a computer network with logical unity and physical distribution.

**Federated Database System**  
Heterogeneous distributed system with single conceptual global schema providing unified view.

**Fragmentation Transparency**  
Allows relations to be fragmented without users knowing; DDBMS automatically accesses relevant fragments.

**Full Replication**  
Entire database replicated to all sites in distributed database.

**Heterogeneous Distributed Database**  
Distributed database where sites run different database system software.

**Homogeneous Distributed Database**  
Distributed database where all sites run identical database system software.

**Horizontal Fragmentation**  
Subset of relation containing complete rows that satisfy selection conditions.

**Location Transparency**  
Freedom to issue commands from any location without affecting their working; no need to know where data resides.

**Mixed Fragmentation**  
Combination of vertical and horizontal fragmentation applying both selection and projection.

**Naming Transparency**  
Allows access to any named object from any location using unique global names.

**Partial Replication**  
Only selected data replicated to some sites in distributed database.

**Partition Tolerance**  
CAP property where system continues operating despite network failures that split nodes.

**Replication**  
Storing copies of data at multiple sites to minimize access time and increase availability.

**Replication Transparency**  
Users don't know about replicas; DDBMS automatically handles updates and read routing.

**Transparency (Distributed DB)**  
Hiding distribution details from users; physical data placement remains invisible.

**Vertical Fragmentation**  
Subset of relation containing selected columns for all rows; primary key must be included.

---

## NoSQL Databases (L23–L24)

**Arbiter Node**  
Node in MongoDB replica set that participates in primary election but holds no data.

**Availability**  
Probability that a system is continuously accessible during a time interval; in CAP theorem, every request receives a response.

**BSON**  
Binary JSON format used by MongoDB to store documents with rich data types including nested documents and arrays.

**CAP Theorem**  
States that distributed systems cannot simultaneously guarantee Consistency, Availability, and Partition tolerance; can only choose two of three.

**Cell (HBase)**  
Basic data item identified by row key, column family, column qualifier, and timestamp.

**Collection (MongoDB)**  
Group of documents similar to tables in relational databases but without enforced schemas.

**Column Family**  
Group of related columns stored together in wide-column databases like HBase.

**Cypher**  
Declarative graph pattern matching query language used by Neo4j.

**Denormalized Document**  
Document design with related data embedded within same document for fast single-query reads.

**Document Store (Document-Based NoSQL)**  
NoSQL database category that stores self-describing documents with flexible structure; examples: MongoDB, CouchDB.

**Embedded Document**  
Related data stored within same document; provides fast reads but may cause data duplication.

**Eventual Consistency**  
Weak consistency model where updates propagate asynchronously; replicas temporarily inconsistent but eventually converge.

**Graph Database**  
NoSQL database category representing data as vertices (nodes) and edges (relationships); example: Neo4j.

**Hash Partitioning**  
Sharding approach that distributes documents based on hash values of keys for even distribution.

**Key-Value Store**  
Simplest NoSQL data model storing values associated with unique keys; example: DynamoDB.

**Node (Neo4j)**  
Entity in graph database that can have labels and properties.

**Normalized Document**  
Document design storing ObjectIDs pointing to related documents in other collections.

**NoSQL**  
"Not Only SQL" – distributed database systems designed for scalability, availability, and flexible schemas.

**Primary Node (MongoDB)**  
Node in replica set handling all write operations.

**Range Partitioning**  
Sharding approach assigning documents to shards based on key value ranges.

**Referenced Document**  
Document design storing ObjectIDs that point to related documents; no data duplication.

**Relationship (Neo4j)**  
Edge in graph database with start node, end node, and relationship type.

**Replica Set (MongoDB)**  
Multiple copies of data on different nodes with primary, secondary, and optionally arbiter nodes.

**Row Key**  
Unique identifier for each row in HBase tables.

**Secondary Node (MongoDB)**  
Node in replica set replicating data from primary.

**Shard Key**  
Partitioning field determining which shard contains each document in MongoDB.

**Sharding**  
Horizontal partitioning dividing documents into disjoint partitions stored on different nodes.

**Strong Consistency**  
All reads see latest write immediately; requires coordination between nodes.

**Versioning (HBase)**  
Storing multiple versions of data items with timestamps; historical versions accessible.

**Wide Column Store**  
NoSQL database organizing data by columns with column families; examples: BigTable, HBase.

---

*End of Definitions*

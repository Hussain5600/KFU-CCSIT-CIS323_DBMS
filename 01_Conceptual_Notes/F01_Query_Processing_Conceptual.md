# Query Processing – Conceptual Understanding (L12–L13)

## Big Picture: What Happens After You Write an SQL Query

![Query processing pipeline](../images/query_processing_pipeline.png)

*Figure: Main stages of query processing from SQL input to final result.*

Before returning results, the DBMS transforms your high-level query into an executable plan that guides the entire process.

When you write a SQL query like `SELECT * FROM Students WHERE GPA > 3.5`, the database doesn't just magically retrieve the data. Behind the scenes, the DBMS translates your high-level request into a series of low-level operations that the system can actually execute.

Think of it like ordering food at a restaurant. You tell the waiter what you want (the SQL query), but the kitchen needs to know exactly how to prepare it—which ingredients, what order, which cooking techniques. The DBMS is like the kitchen staff figuring out the best way to fulfill your order efficiently.

## Why Query Processing Is Needed

SQL is a declarative language, meaning you tell the database *what* you want, not *how* to get it. You don't specify whether to use an index, which algorithm to apply, or in what order to process operations—you simply describe the result you need.

This simplicity is powerful for users but creates a challenge for the DBMS. The system must figure out the "how" part—translating your high-level description into concrete steps the database engine can execute. Without this translation, the database wouldn't know where to begin or which approach would be most efficient.

## The Main Phases of Query Processing

Query processing flows through three connected phases:

**Parsing and Translation:** The DBMS first checks if your query makes sense—verifying that table names exist, column names are correct, and SQL syntax is valid. Then it translates your SQL into relational algebra, a mathematical representation the system can work with more easily.

**Optimization:** Here's where the intelligence happens. The system realizes there are many different ways to execute your query. It generates alternative plans, estimates how expensive each would be (mainly in terms of disk access), and chooses the cheapest option.

**Evaluation:** Finally, the database executes the chosen plan and returns your results. This is where the actual work happens—reading data from disk, filtering rows, joining tables, and producing the output you requested.

## Logical vs Physical Query Plans

![Logical vs physical query plans](../images/logical_vs_physical_plan.png)

*Figure: Logical query plan describing what to compute and physical query plans describing how to execute it.*

Multiple physical plans can exist for the same logical query, each with different performance characteristics.

A **logical query plan** is abstract—it describes what operations need to happen (select these rows, join these tables) using relational algebra, but doesn't specify exactly how to perform them.

A **physical query plan** is concrete—it specifies precisely which algorithm to use for each operation, whether to use indexes, how much memory to allocate, and in what sequence to execute everything.

Multiple physical plans can achieve the same logical goal. For example, to join two tables, you could use a nested-loop join, merge join, or hash join. Each approach produces the same result but with different performance characteristics. The optimizer's job is exploring these alternatives and selecting the fastest one.

## Understanding Query Cost (Intuition)

![Query cost and disk I/O](../images/query_cost_disk_io.png)

*Figure: Disk I/O dominating query execution cost compared to in-memory processing.*

Minimizing disk access is a primary goal of query optimization in database systems.

When we talk about query "cost," we're primarily measuring time—specifically, time spent accessing the disk. Reading data from disk is thousands of times slower than accessing data already in memory, so disk I/O becomes the bottleneck.

The cost depends on two factors: how many blocks of data we need to transfer and how many times we need to move the disk head to different locations (seeks). Transferring data takes time, but seeking is especially expensive because it involves physical movement.

CPU costs are generally ignored because modern processors are so fast that computation rarely becomes the limiting factor. A query that reads 10,000 disk blocks will be slow even if the CPU work is trivial, while a query reading just 10 blocks will be fast even with complex calculations.

## Access Paths: How Data Is Found

![Sequential scan vs index scan](../images/sequential_vs_index_scan.png)

*Figure: Comparison between sequential scan and index-based access paths.*

The choice of access path depends on selectivity and how data is distributed in the table.

The database has two fundamental ways to locate data:

**Sequential Scan (Linear Search):** Read every block from start to finish, checking each row against your conditions. It's like searching for a book by looking at every shelf in the library—thorough but potentially slow.

**Index-Based Access:** Use an index to jump directly to relevant data. It's like using a library catalog to go straight to the right shelf—much faster when you're looking for specific items.

The choice depends on selectivity. If your query will retrieve most of the table anyway, scanning might be faster than repeatedly using an index. But if you're looking for a few specific rows, an index is almost always better. Of course, if no index exists, scanning is your only option.

## Selection Operations (Conceptual)

Selection is about filtering rows based on your WHERE clause conditions. The key principle: filter as early as possible. Reducing data volume early means all subsequent operations work with less data, making everything faster.

Imagine packing a suitcase. It's easier to decide what to bring before packing than to pack everything and remove items later. Similarly, eliminating unnecessary rows early saves work throughout the query.

When you have multiple conditions, the order of evaluation can matter. Applying the most selective filter first (the one that eliminates the most rows) reduces work for subsequent checks. For instance, if only 5% of students have GPA > 3.8 but 30% study Computer Science, checking GPA first eliminates more rows upfront.

## Sorting: Why and When It Is Needed

Sorting appears in several contexts: when you explicitly request ORDER BY, when performing merge joins (which require sorted input), when removing duplicates (DISTINCT), or when grouping data (GROUP BY).

If data fits in memory, sorting is straightforward using standard algorithms. But when data is too large for memory, we need external sorting—a clever two-phase approach.

First, sort manageable chunks that fit in memory and write them to disk as "sorted runs." Then merge these runs together, reading a bit from each and writing out the combined sorted result. It's like sorting a huge deck of cards by handling one handful at a time, then merging the sorted handfuls. You can't hold everything at once, but you still produce a fully sorted result.

## Join Operations: Combining Relations

![Join algorithms overview](../images/join_algorithms_overview.png)

*Figure: Conceptual overview of different join strategies used to combine relations.*

Each join strategy trades off computation, memory usage, and disk access in different ways.

Joins are often expensive because they involve comparing rows from two tables. In the worst case, you might compare every row in one table with every row in another—that's a lot of comparisons for large tables.

Different strategies handle this challenge differently:

**Nested-Loop Join:** For each row in the first table, scan the entire second table looking for matches. Simple but slow for large data—like checking every possible pairing when matching socks.

**Block Nested-Loop Join:** Instead of row-by-row, work block-by-block. Load a block from the first table, then scan the second table once for that entire block. This reduces disk seeks significantly by batching the work.

**Indexed Nested-Loop Join:** If the second table has an index on the join column, you can look up matches directly instead of scanning. For each row in the first table, use the index to jump straight to matching rows—like using a phone book instead of reading every name.

**Merge Join:** If both tables are sorted on the join column, scan them simultaneously, picking off matches as you go. Since both are sorted, you only read each table once. It's like merging two sorted lists—very efficient but requires sorted input.

**Hash Join:** Partition both tables using a hash function so that matching rows end up in the same partition. Then join corresponding partitions. It's like sorting mail by zip code, then only comparing addresses within each mailbox—you avoid unnecessary comparisons across partitions.

## Evaluating Query Expressions

![Materialization vs pipelining](../images/materialization_vs_pipelining.png)

*Figure: Comparison between materialized evaluation and pipelined evaluation of query operators.*

Pipelining reduces disk I/O by streaming results directly between operators instead of writing intermediate results to disk.

Most queries involve multiple operations—maybe a selection, then a join, then sorting. How should the system execute these multi-step queries?

**Materialization:** Execute one operation at a time. Save the intermediate result to disk. Use that result as input to the next operation. Continue until finished. The advantage is simplicity—handle one step at a time independently. The disadvantage is the overhead of writing and reading intermediate results.

**Pipelining:** Instead of saving intermediate results, pass them directly to the next operation. As soon as one operation produces a row, feed it to the next step. Think of an assembly line where parts move continuously without storage between stations.

Pipelining is faster because it avoids disk I/O for intermediate results. However, not all operations can be pipelined—sorting and hash joins need to see all input before producing output.

The tradeoff: Materialization uses less memory (one operation's data at a time) but is slower due to disk writes. Pipelining uses more memory (data from multiple operations simultaneously) but avoids disk overhead. Modern systems combine both approaches strategically.

## Why Optimization Matters

A poor query plan can make the difference between milliseconds and minutes. Consider joining two large tables—choosing the wrong algorithm or table order could mean reading millions of unnecessary disk blocks.

Without optimization, the database would execute whatever plan it encountered first, which might be terrible. Optimization ensures that among all equivalent ways to answer a query, the system chooses the most efficient path.

Optimization happens before execution because once you start running a plan, it's too late to change course. It's better to invest a little time planning than waste a lot of time executing a bad plan. For simple queries, optimization is quick. For complex queries with many joins, optimization becomes critical—the optimizer uses statistics about table sizes and data distribution to make informed choices.

## How This Conceptual File Helps You

This file focuses on understanding the "why" behind query processing, not memorizing algorithms or formulas. Use it to build intuition about how databases think and make decisions.

For exam preparation, you'll also need the detailed F01_Query_Processing.md file with specific algorithms, cost formulas, and technical details. But understanding the concepts here will make those details easier to learn and retain.

When you truly understand why something works, you can reason through problems even if you've forgotten specific details. This conceptual foundation helps you think like a database optimizer rather than just memorizing facts.

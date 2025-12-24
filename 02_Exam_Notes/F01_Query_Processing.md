# Final – Query Processing (L12–L13)

## What the Topic Is About
- Query processing refers to the range of activities involved in extracting data from a database
- The DBMS translates SQL queries (high-level declarative language) into low-level operations that can be executed
- Query processing involves translating queries into instructions that the database engine can understand and execute efficiently
- Focus is on how queries are parsed, optimized, and evaluated to retrieve results

## Basic Steps in Query Processing
1. **Parsing and Translation**
   - Parse and validate SQL query
   - Translate query into relational algebra expression
   - Check syntax and verify relations mentioned exist
   
2. **Optimization**
   - Generate multiple equivalent relational algebra expressions
   - Annotate expressions with implementation details to get query-evaluation plans
   - Choose the plan with lowest estimated cost
   - Use statistics about relations to estimate costs
   
3. **Evaluation**
   - Execute the chosen query-evaluation plan
   - Query execution engine takes plan and executes it
   - Return results to user

## Query Evaluation Plan
- **Definition**: A query-evaluation plan defines exactly what algorithm is used for each operation and how the execution of operations is coordinated
- **Multiple Equivalent Plans**: A given SQL query can be translated into multiple relational algebra expressions that are equivalent (produce same result)
- **Role of Annotations**: Each relational algebra expression can be annotated with instructions specifying how to evaluate operations
- **Cost Estimation**: Statistics about relations (e.g., number of tuples, number of blocks) are used to estimate cost of different evaluation plans
- **Goal**: Choose the evaluation plan with lowest cost to optimize query execution

## Measures of Query Cost
- **Primary Factor**: Number of disk accesses (block transfers and disk seeks)
- **Cost Model Components**:
  - **Block transfers**: Number of blocks read from or written to disk
  - **Disk seeks**: Number of disk seek operations
  - Cost formula: `b × tT + S × tS`
    - b = number of block transfers
    - tT = time for one block transfer
    - S = number of seeks
    - tS = time for one seek
- **CPU Cost Ignored**: The lecture model ignores CPU costs for simplicity, focusing only on disk I/O
- **Assumption**: All transfers of blocks have same cost (ignores sequential vs random reads)
- **Note**: Actual cost depends on buffer availability and whether blocks are already in memory

## Selection Operation
**A1: Linear Search (File Scan)**
- Scan each file block sequentially and test all records for selection condition
- Cost: `br` block transfers + 1 seek (where br = number of blocks containing records)
- Applicable regardless of selection condition or file ordering
- Used when no index is available

**A2: Primary Index, Equality on Key**
- Use primary index to retrieve single record matching equality condition on key
- Cost: `(hi + 1) × (tT + tS)` where hi = height of B+-tree index
- Applicable when selection is equality comparison on key attribute with primary index

**A3: Primary Index, Equality on Non-Key**
- Retrieve multiple records using primary index on non-key attribute
- Records are stored consecutively, so few block reads needed
- Cost depends on number of blocks containing matching records

**A4: Secondary Index**
- Use secondary index for equality or comparison conditions
- Cost varies based on whether index is on key or non-key attribute
- For non-key: may require one block read per matching record (expensive if many matches)

**A5: Comparison (A2/A3 with modifications)**
- For conditions like A ≥ v or A ≤ v
- Use ordered index to find first matching record, then scan sequentially

**A6: Complex Selections (Conjunctions/Disjunctions)**
- **Conjunction (AND)**: Use index on one attribute, test others in memory
- **Disjunction (OR)**: Use union of record pointers from multiple index lookups
- Choose algorithm that results in least cost

## Sorting
**In-Memory vs External Sorting**
- **In-memory sorting**: Used when entire relation fits in memory (quicksort, heapsort)
- **External sorting**: Required when relation does not fit in memory; uses external sort-merge

**External Sort-Merge Algorithm**
- Used for sorting large relations that don't fit in memory
- Assumes M memory buffer blocks are available

**Main Phases**:
1. **Create Sorted Runs**:
   - Read M blocks at a time into memory
   - Sort records in memory
   - Write sorted run back to disk
   - Produces ⌈br/M⌉ initial sorted runs (each of size M blocks)

2. **Merge Runs**:
   - Use N-way merge where N = M - 1 (one block for output, M-1 for input)
   - Read one block from each run, merge records, write to output
   - Continue merging until single sorted relation is produced
   - Number of merge passes: ⌈logM-1(br/M)⌉

**Cost**: Total block transfers = `br × (2⌈logM-1(br/M)⌉ + 1)`
- Each pass reads and writes all blocks
- Initial run creation + merge passes

## Join Operations
**Nested-Loop Join**
- For each tuple tr in outer relation r, scan entire inner relation s
- Check join condition for each pair (tr, ts)
- Cost: `br + (nr × bs)` block transfers + `nr + br` seeks
- Simple but expensive for large relations

**Block Nested-Loop Join**
- Improvement: use blocks instead of tuples for outer loop
- For each block of r, scan entire s once
- Cost: `br + (br × bs)` block transfers + `2 × br` seeks
- Much better when relations are large
- Can use M-1 blocks for outer relation to reduce passes

**Indexed Nested-Loop Join**
- Use existing index on inner relation to find matching tuples
- For each tuple tr in r, use index to lookup matching tuples in s
- Cost: `br × (tT + tS) + nr × c`
  - c = cost of single index lookup plus cost to retrieve matching records
- Efficient when inner relation has index on join attribute

**Merge Join**
- Both relations must be sorted on join attributes
- Scan both relations concurrently, merging matching tuples
- Cost: `br + bs` block transfers + `⌈br/bb⌉ + ⌈bs/bb⌉` seeks
- Very efficient for sorted relations or when sorting cost is acceptable
- Each block read only once

**Hash Join**
- Partition both relations using hash function on join attributes
- Join corresponding partitions
- **Phases**:
  1. **Partition**: Hash both r and s into partitions
  2. **Build and Probe**: For each partition, build in-memory hash table for r, probe with s tuples
- Cost: `3(br + bs)` block transfers (assuming partitions fit in memory)
- Efficient for large relations, especially when no indices exist

**When Each Algorithm is Used**:
- **Nested-loop**: Small relations, no index available
- **Block nested-loop**: General purpose, especially with limited memory
- **Indexed nested-loop**: Index exists on inner relation join attribute
- **Merge join**: Relations are sorted or can be sorted efficiently
- **Hash join**: Large relations, no useful indices, sufficient memory for partitioning

## Evaluation of Expressions
**Materialization**
- Evaluate one operation at a time
- Store intermediate result on disk (materialize it)
- Use intermediate result as input to next operation
- **Process**: Bottom-up evaluation of expression tree
- **Advantage**: Simple to implement, can handle any query
- **Disadvantage**: Cost of writing and reading intermediate results from disk

**Pipelining**
- Pass results of one operation directly to next operation without storing on disk
- Operations execute concurrently
- Tuples are passed along as they are produced
- **Types**:
  - **Demand-driven (lazy)**: Parent operation requests tuples from child
  - **Producer-driven (eager)**: Child operation pushes tuples to parent
- **Advantage**: Eliminates cost of storing and reading intermediate results; faster execution
- **Limitation**: Not all operations can be pipelined (e.g., sort, hash join build phase require full input)

**Comparison**:
- Pipelining is generally more efficient when applicable
- Some operations (blocking operations like sort, aggregation) require materialization
- Modern systems combine both approaches: pipeline where possible, materialize when necessary

## Exam Focus Points
- **Definitions**: Query processing, query-evaluation plan, query optimization
- **Steps**: Parsing → Optimization → Evaluation (know what happens in each)
- **Cost Model**: Understanding disk I/O cost formula (block transfers and seeks)
- **Selection Algorithms**: Know when to use A1 (linear scan), A2 (primary index), A4 (secondary index)
- **Join Algorithms**: Understand cost and appropriate use cases for nested-loop, block nested-loop, indexed nested-loop, merge join, and hash join
- **Sort-Merge**: Know the two phases (create runs, merge runs) and cost formula
- **Materialization vs Pipelining**: Advantages and limitations of each approach
- **Cost Calculations**: Be able to calculate or compare costs for different algorithms given relation statistics
- **Algorithm Selection**: Given a query and available indices, identify best evaluation method

## Quick Final Summary
- Query processing transforms SQL queries into efficient execution plans through parsing, optimization, and evaluation
- Cost of query execution is measured primarily by disk I/O (block transfers and seeks)
- Selection operations use different algorithms based on available indices: linear scan, primary index, secondary index
- External sort-merge handles sorting of large relations through creating sorted runs and merging them
- Join algorithms vary in efficiency: nested-loop (simple), block nested-loop (better), indexed (uses index), merge (sorted input), hash (partitioned)
- Query evaluation uses materialization (store intermediate results) or pipelining (pass results directly) or combination
- Optimization chooses the lowest-cost plan among equivalent relational algebra expressions using statistics

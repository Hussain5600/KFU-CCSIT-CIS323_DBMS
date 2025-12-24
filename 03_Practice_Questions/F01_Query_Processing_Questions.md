# Practice Questions – Query Processing

## Section A: Multiple Choice Questions (MCQs)

1. Which of the following best describes a logical query plan?
    - A. The sequence of disk I/O operations
    - B. The actual algorithms used for execution
    - C. The abstract relational algebra representation of a query
    - D. The physical storage layout

2. What is the primary factor considered in query cost estimation in DBMS?
    - A. CPU cycles
    - B. Number of disk I/O operations
    - C. Network latency
    - D. Number of tuples processed

3. Which access path is most efficient for retrieving a single record by primary key?
    - A. Sequential file scan
    - B. Secondary index scan
    - C. Primary index scan
    - D. Hash join

4. Which join algorithm is most suitable when both relations are sorted on the join attribute?
    - A. Nested-loop join
    - B. Merge join
    - C. Hash join
    - D. Block nested-loop join

5. What is the main advantage of pipelining over materialization in query execution?
    - A. Lower disk I/O cost
    - B. Simpler implementation
    - C. More accurate results
    - D. Faster CPU processing

6. In query processing, what does an access path refer to?
    - A. The order of SQL statements
    - B. The method used to locate data in storage
    - C. The type of join used
    - D. The buffer size

7. Which operation typically requires materialization in query execution?
    - A. Selection
    - B. Projection
    - C. Sorting
    - D. Index scan

8. What is the main difference between a physical and a logical query plan?
    - A. Physical plans use relational algebra, logical plans use SQL
    - B. Logical plans specify algorithms, physical plans specify operations
    - C. Logical plans are abstract, physical plans are implementation-specific
    - D. Physical plans ignore disk I/O

9. Which join algorithm is most efficient when there is an index on the join attribute of the inner relation?
    - A. Block nested-loop join
    - B. Indexed nested-loop join
    - C. Hash join
    - D. Merge join

10. What is the cost of a linear file scan for selection operation?
    - A. Number of tuples
    - B. Number of blocks read
    - C. Number of seeks
    - D. Number of indices

**Answers:** Q1: C, Q2: B, Q3: C, Q4: B, Q5: A, Q6: B, Q7: C, Q8: C, Q9: B, Q10: B

--------------------------------------------------

## Section B: Short Answer Questions

1. **Briefly explain the difference between a logical and a physical query plan.**

   **Answer:** A logical query plan is an abstract representation of a query using relational algebra operations without specifying how to execute them. A physical query plan specifies the actual algorithms and access methods (e.g., which join algorithm, which index to use) to execute the query.

2. **Why is disk I/O cost more important than CPU cost in query processing?**

   **Answer:** Disk I/O operations are significantly slower than CPU operations. Reading and writing data blocks from/to disk takes milliseconds, while CPU operations take nanoseconds. Therefore, minimizing disk access is the primary goal in query optimization.

3. **What is an access path, and why does it matter in query execution?**

   **Answer:** An access path is the method used to locate and retrieve data from storage (e.g., sequential scan, index scan, hash lookup). It matters because different access paths have different costs, and choosing the right one significantly impacts query performance.

4. **Differentiate between materialization and pipelining in query evaluation.**

   **Answer:** Materialization evaluates operations one at a time and stores intermediate results on disk before passing them to the next operation. Pipelining passes tuples directly from one operation to the next without storing intermediate results, reducing disk I/O and improving efficiency.

5. **Why might a DBMS choose a block nested-loop join over a simple nested-loop join?**

   **Answer:** Block nested-loop join processes entire blocks instead of individual tuples in the outer loop, significantly reducing the number of times the inner relation is scanned. This reduces disk I/O cost, especially for large relations.

6. **Explain the role of statistics in query cost estimation.**

   **Answer:** Statistics (such as number of tuples, number of blocks, distinct values) help the query optimizer estimate the cost of different execution plans by predicting the size of intermediate results and the number of disk accesses required.

--------------------------------------------------

## Section C: Problem-Solving / Query Evaluation

1. **Given a query that joins two relations, R and S, where R is much smaller than S and there is an index on S's join attribute, outline the best execution strategy. State any assumptions.**

   **Answer:** Use indexed nested-loop join with R as the outer relation and S as the inner relation. For each tuple in R, use the index on S to find matching tuples. This minimizes disk I/O because we avoid scanning the entire S relation for each R tuple. 
   
   **Assumptions:** The index on S is efficient (e.g., B+ tree), and R fits in memory or is significantly smaller than S.

2. **Consider a selection operation on a relation with 10,000 blocks and no index. Estimate the disk I/O cost and explain your reasoning.**

   **Answer:** The disk I/O cost is approximately 10,000 block transfers plus 1 seek (for sequential scan). Since there is no index, a linear file scan is required, which reads all blocks sequentially. Each block must be read to check records against the selection condition.



# Practice Questions – Query Optimization

## Section A: Multiple Choice Questions (MCQs)

1. **The primary goal of query optimization is to:**
    - A. Translate SQL to relational algebra
    - B. Select the execution plan with the lowest estimated cost
    - C. Execute queries in the order they are written
    - D. Validate query syntax

2. **Which of the following is NOT a factor used in cost-based query optimization?**
    - A. Number of tuples in relations
    - B. Availability of indexes
    - C. Names of database users
    - D. Distribution of attribute values

3. **What does selectivity measure in query optimization?**
    - A. The number of indexes available
    - B. The fraction of tuples that satisfy a selection condition
    - C. The speed of disk I/O operations
    - D. The number of joins in a query

4. **Why might two equivalent relational algebra expressions have different execution costs?**
    - A. They produce different results
    - B. They use different algorithms and create different intermediate result sizes
    - C. They require different SQL syntax
    - D. One is correct and the other is incorrect

5. **In heuristic optimization, which rule is generally applied to improve query performance?**
    - A. Perform joins before selections
    - B. Use the largest relation first
    - C. Perform selections as early as possible
    - D. Avoid using indexes

6. **Database statistics are used by the query optimizer to:**
    - A. Store query results
    - B. Estimate the cost of different execution plans
    - C. Create new indexes automatically
    - D. Execute transactions

7. **What is the difference between a logical and a physical query plan?**
    - A. Logical plans execute faster than physical plans
    - B. Logical plans specify what operations to perform; physical plans specify how to execute them
    - C. Physical plans use SQL; logical plans use relational algebra
    - D. There is no difference

8. **High selectivity in a selection condition typically indicates that:**
    - A. Most tuples satisfy the condition
    - B. Very few tuples satisfy the condition
    - C. No index is needed
    - D. The query will fail

9. **Which statistic is most useful for estimating the result size of a selection operation?**
    - A. Number of distinct values in the selection attribute
    - B. Name of the relation
    - C. Type of storage device
    - D. Query execution time

10. **The optimizer generates multiple execution plans for the same query because:**
    - A. It doesn't know which one is correct
    - B. Different equivalent expressions and algorithms have different costs
    - C. Users request multiple plans
    - D. The database is distributed

**Answers:** Q1: B, Q2: C, Q3: B, Q4: B, Q5: C, Q6: B, Q7: B, Q8: B, Q9: A, Q10: B

--------------------------------------------------

## Section B: Query Optimization Problem [8 marks]

**1. Transform the following expression into an equivalent rule [1 mark]:**

`σθ₁∧θ₂(R)`

**Answer:** `σθ₁(σθ₂(R))` - Conjunctive selections can be decomposed into a sequence of individual selections.

---

**2. Cost-based optimization [7 marks]:**

Optimize the following query by showing the evaluation of at least two alternative plans and determining which is the least costly.

**Assumptions:**
- Worst case: only one block per relation available in memory
- Uniform distribution of values per attribute
- Neglect seek and transfer times
- Materialized approach is used
- Departments are equally distributed (CS, IS, IT, SE)

**Facts:**
- Records of Student (`n_student`): 40,000
- Blocks of Student (`b_student`): 2,000
- Records of Enrollment (`n_enrollment`): 120,000
- Blocks of Enrollment (`b_enrollment`): 6,000
- Index on `dept`: Height of B+ tree = 3

**Query:**
```sql
SELECT S.StudentID, E.CourseID
FROM STUDENT S, ENROLLMENT E
WHERE S.StudentID = E.StudentID
AND S.dept = 'CS';
```

**Answer / Evaluation:**

**Plan A (Selection first):**

**a) Selection with linear search:**
- Cost = `b_student` = 2,000 blocks
- Output: 10,000 tuples (Calculated as 40,000 records / 4 distinct departments)

**b) Selection with index-based scan:**
- Cost = `h + 1 + n` (where n is blocks of retrieved records)
- Selection selectivity = 40,000 / 4 = 10,000 tuples
- Assume 10,000 tuples occupy 500 blocks
- Total Cost = 3 + 1 + 500 = 504 blocks
- **Conclusion:** Index scan is cheaper

**Then Join:** (Since there is no index on join attributes, use Nested-Loop Join)

**a) Student (after selection) is outer relation:**
- Cost = `Ns × br + br` = 10,000 × 6,000 + 500 = 60,000,500 blocks

**b) Enrollment is outer relation:**
- Cost = `Ns × br + br` = 120,000 × 500 + 6,000 = 60,006,000 blocks
- **Conclusion:** Method (a) is cheaper

**Total Least Cost (Plan A):** 504 (selection) + 60,000,500 (join) = **60,001,004 blocks**

---

**Plan B (Join first, then selection):**

**Join without selection:**
- Using Nested-Loop Join with Student as outer relation
- Cost = `Ns × br + br` = 40,000 × 6,000 + 2,000 = 240,002,000 blocks
- Output: Large intermediate result

**Then Selection:**
- Apply selection on result
- Cost = scanning intermediate result

**Total Cost (Plan B):** Much higher than Plan A

**Conclusion:** **Plan A is significantly better** because performing selection first reduces the data volume before the expensive join operation.

--------------------------------------------------

## Section C: Short Answer Questions

1. **Briefly explain what cost-based query optimization means and how it differs from rule-based optimization.**

   **Answer:** Cost-based optimization selects the execution plan with the lowest estimated cost using database statistics. Rule-based optimization uses predefined heuristics without considering actual data characteristics.

2. **What role do database statistics play in query optimization? Give two examples of statistics maintained by the DBMS.**

   **Answer:** Statistics help the optimizer estimate costs and predict intermediate result sizes. Examples: (1) Number of tuples (nr) and blocks (br), (2) Number of distinct values V(A,r) for each attribute.

3. **Define selectivity and explain why it is important in choosing between an index scan and a sequential scan.**

   **Answer:** Selectivity is the fraction of tuples satisfying a selection condition. High selectivity favors index scans (direct access to few tuples). Low selectivity favors sequential scans (reading most blocks anyway).

4. **Why can a single SQL query have multiple equivalent execution plans? What makes them "equivalent"?**

   **Answer:** A query can use different algorithms, access methods, and operation orders. Plans are "equivalent" if they produce the same result. For example, different join orders or using nested-loop vs hash join.

5. **Explain the heuristic rule "perform selections early" and why it generally improves query performance.**

   **Answer:** Apply filters before expensive operations like joins. This reduces tuples processed by subsequent operations, decreasing disk I/O and keeping intermediate results small.

6. **What is the relationship between cardinality estimation and join ordering in query optimization?**

   **Answer:** Cardinality estimation predicts intermediate result sizes. The optimizer uses these estimates to choose join orderings that minimize intermediate results, improving efficiency.

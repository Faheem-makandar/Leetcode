# Consecutive Numbers - SQL Solution

## Problem
Find all numbers that appear at least **three times consecutively** in the `Logs` table.

## Table Schema
| Column | Type | Description |
|:---|:---|:---|
| id | int | Primary key, autoincrement from 1 |
| num | varchar | The number as string |

## Example

### Input
| id | num |
|:---|:---|
| 1 | 1 |
| 2 | 1 |
| 3 | 1 |
| 4 | 2 |
| 5 | 1 |
| 6 | 2 |
| 7 | 2 |

### Output
| ConsecutiveNums |
|:---|
| 1 |

**Explanation:** `1` appears at ids 1, 2, 3 — three consecutive times.

---

## Solutions

### Solution 1: Self-Join (Recommended for Interviews)
```sql
SELECT DISTINCT l1.num AS ConsecutiveNums
FROM Logs l1
JOIN Logs l2 ON l1.id = l2.id - 1
JOIN Logs l3 ON l2.id = l3.id - 1
WHERE l1.num = l2.num
  AND l2.num = l3.num;

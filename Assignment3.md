
## Normalization and Its Types

**Normalization** is the process of organizing data in a database to reduce data redundancy (duplicate data) and improve data integrity. It involves dividing large tables into smaller related tables and establishing relationships between them.

### Types of Normalization

| Type | Description | Example / Purpose |
|---|---|---|
| 1NF (First Normal Form) | Ensures that each column contains atomic (single) values and there are no repeating groups. | Each cell contains only one value. |
| 2NF (Second Normal Form) | Must be in 1NF and every non-key attribute must depend on the whole primary key. | Removes partial dependencies. |
| 3NF (Third Normal Form) | Must be in 2NF and have no transitive dependencies. | Removes indirect dependencies between non-key attributes. |
| BCNF (Boyce-Codd Normal Form) | A stronger version of 3NF where every determinant must be a candidate key. | Removes certain types of redundancy not handled by 3NF. |
| 4NF (Fourth Normal Form) | Must be in BCNF and contain no non-trivial multivalued dependencies. | Removes multivalued dependencies. |
| 5NF (Fifth Normal Form) | Must be in 4NF and have no non-trivial join dependencies. | Eliminates redundancy caused by join dependencies. |

### Advantages of Normalization

1. Reduces data redundancy.
2. Improves data consistency.
3. Maintains data integrity.
4. Saves database storage space.
5. Makes database maintenance easier.

### Conclusion

Normalization is an important database design technique used to organize data efficiently, minimize duplication, and maintain data integrity.

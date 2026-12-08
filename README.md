# SQL vs NoSQL: Relational and Document Databases Compared (Topic B09)

Course: Team Project – IT · Track: basic (40 minutes) · Topic ID: **B09 – SQL vs NoSQL**

## Authors and contributions

| Student ID | Name | GitHub | Contribution |
|---|---|---|---|
| **72593** | Lazariev Danyil | vistula-team-project-72593 | Introduction, running example, relational model, SQL (CRUD, JOIN, normalization, transactions/ACID), SQL strengths and limits, recording |
| **72121** | Kiril Chepel | vistula-team-project-72121 | NoSQL families, document model, MongoDB CRUD, embedding vs referencing, aggregation, BASE/CAP, scaling, mistakes |

Shared: comparison table, decision guide, AI-evaluation example, summary. See the Git history for individual commits.

## Links

- GitHub repository: https://github.com/vistula-team-project-72121/presentation-sql-vs-nosql
- YouTube recording: https://youtu.be/H7uuYQIwzoQ *(unlisted)*
- PowerPoint: [presentation.pptx](presentation.pptx)

## Learning objectives

After watching, a viewer can:
1. Explain tables, primary/foreign keys and one-to-many relations.
2. Read and write basic SQL: SELECT/INSERT/UPDATE/DELETE, JOIN, transactions.
3. Explain JSON-like documents, collections, and embedding vs referencing.
4. Describe ACID, BASE and the CAP theorem in plain language.
5. Choose between SQL and NoSQL for a project and avoid common mistakes.

## Contents and timestamps

- 00:00 Introduction
- 01:11 Learning objectives and agenda
- 02:40 Where the database sits
- 04:17 Running example: tasks and categories
- 05:38 The relational model
- 07:16 Schema as an ER diagram
- 08:50 SQL: schema and CRUD
- 10:23 JOIN: putting data back together
- 12:00 Normalization and constraints
- 13:46 Transactions and ACID
- 15:25 SQL: strengths and limits
- 17:10 NoSQL: four families (Kiril)
- 18:40 The document model
- 20:15 MongoDB: CRUD
- 22:02 Embed or reference?
- 23:47 Same data, two models
- 25:25 Querying: JOIN vs $lookup
- 27:05 Consistency: ACID, BASE and CAP
- 28:57 Myth check: transactions and schema
- 30:45 Scaling: up or out
- 32:27 SQL vs NoSQL at a glance
- 34:27 Common mistakes
- 36:08 Decision guide
- 37:48 Example: storing AI evaluation data
- 39:22 Summary
- 41:03 References

## Running example

A task manager: a `task` (title, status OPEN/DONE) belongs to one `category`; a category has many tasks. The same three demo tasks are used in every SQL and MongoDB example. No real personal data is used.

## Note on scope

This is a theoretical presentation (basic track). No runnable application is required or included. All code snippets are short teaching examples (PostgreSQL SQL and MongoDB shell syntax) using demo data.

## References

- PostgreSQL Documentation: https://www.postgresql.org/docs/
- MongoDB Manual (data modelling, CRUD, aggregation, transactions, schema validation): https://www.mongodb.com/docs/manual/
- E. F. Codd, *A Relational Model of Data for Large Shared Data Banks*, 1970
- S. Gilbert, N. Lynch, *Brewer's Conjecture and the Feasibility of Consistent, Available, Partition-Tolerant Web Services*, 2002
- M. Kleppmann, *Designing Data-Intensive Applications*, O'Reilly

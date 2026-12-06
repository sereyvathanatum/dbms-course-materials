# Week 15: Capstone presentation and handover

> Printable version: [README.pdf](README.pdf)

**Learning outcomes:** CLO1–CLO6

## Lesson

- Demo order: question → data source → query → result. Explain your design choices.
- Show only what you ran. Each member explains one relationship, one query and one security decision.
- State limits: data date, rounding, unfinished features.
- Send peer evaluation privately to your instructor, not in the repository.

## Worked example

Use `work.md` as your checklist and the [capstone](../../capstone/README.md) folder for your project.

<!-- tables:start -->

## Your project schema

Show your own tables or collections, columns, types and keys in your project README and demo.

Tables: [data guide](../../data/README.md).

<!-- tables:end -->

## Lab tasks

1. Can another team run the project from a fresh clone? Ask a teammate to follow only your README and record anything they could not reproduce.
2. What records and relationships does your project rely on? Show where the data came from and how your import produces the schema in your ERD.
3. Pick a decision or application screen from your project. Demonstrate the SQL report or lookup that supports it, explain the database objects involved, and show a parameterized query used by the app.
4. Which application question does your MongoDB pipeline answer, and which request uses Redis? Run the pipeline on your project data and demonstrate the same request before and after the cache is filled.
5. What would a maintainer need to verify your demo and take over the project? Submit the report, demo outline, contribution log and captured results, then answer questions about your choices.

## Homework

1. Individual reflection: what you built and what you'd improve.
2. Final submission and private peer evaluation, as your instructor directs.

## Capstone sprint

**Final:** A repository others can run, with data source, report, demo and contribution log.

## Submit

Answers in `work.md`, reflection in `reflection.md`, output in `results/`. Commit and push. See [SUBMISSIONS.md](../../SUBMISSIONS.md).

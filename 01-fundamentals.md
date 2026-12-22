## Module 1 

DBMS:
PostgreSQL - open-source and free
MySQL - freeand opensource
SQL Server - microsoft - paid (T-SQL languange)
Oracle - Paid product (very large organszation)(PL/SQL)
SQLite - no server, small

each has their own dialect

but can share the same standard languange (world-recognised)

different system are attuned for each:

1.OLTP - online txn processing
2.OLAP - online analytical processing - analytics at same time

what actually happens in between (from script running and the result)?

step 1: the client send the text to the server (the client is where we type the sql)
- any clients work, vendor tools (VScode, pgadmin4)
step 2: server parse the script, check the grammar, read script.
step 3: the server check the name
step 4: the server make a plan (after script reading)
    - the server could read the table one by one
    - check where the price is <15 for example, sort it
    - if ada index, it will jump straight

step 5: execute the plan
step 6: rows back to client

## Module 2







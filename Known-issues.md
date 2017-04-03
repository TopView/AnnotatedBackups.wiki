**A fix is planned for these**
* Forms are tested for open and then auto-closed, but Tables and Queries are not yet tested or closed.  SO embedded DB (HSQLDB) record edits won't be saved if in open tables or queries.  

***

**A fix is not planned for these**

* Dual boot linux/windows users may want to change the timestamp seconds delimiter to work with both systems, rather than either.  (Windows does not allow a colon so we change it to an underline, and we keep the colon in linux for improved readability.)

  Author's note: I don't do development in windows anymore, so don't feel the need to make it work 100% dual boot safe.  So long as it works in linux and windows, that is good enough for me.)
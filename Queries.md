## Querying the data
The schema is practically straight from 4chan's API. You can run this command to view the relational version of it (where `a` is the board and `no` and `resto` is the OP num):
```sql
select * from public."a" where no = 196659047 or resto = 196659047 order by no;
```

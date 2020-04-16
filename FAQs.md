Welcome to the FAQs.

### Why is there no output?
Set your `ENA_LOG` environment variable to `ena=info`.
```shell
$ export ENA_LOG=ena=info	# unix
$ $env:ENA_LOG='ena=info'	# powershell
```

### How can I use Asagi's schema?
It's done through [`VIEWS`](https://www.postgresqltutorial.com/managing-postgresql-views/) with `_asagi` appended to every board. So you can query it like 
```sql
select * from public.diy_asagi;
```
Where `public` is the schema and `diy` is the board.

### How is it so lightweight?
By using green threads and Rust.

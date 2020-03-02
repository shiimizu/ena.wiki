Welcome to the FAQs.

### Why is there no output?
Set your `ENA_LOG` environment variable to `info`.
```shell
$ export ENA_LOG=info	# unix
$ $env:ENA_LOG='info'	# powershell
```

### How are you so lightweight?
By using green threads and Rust.
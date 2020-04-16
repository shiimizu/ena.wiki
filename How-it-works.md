# Overview
Each board is run concurrently side by side by default.  
3 threads in total, one for live threads, the other for archived threads, and the last background thread for media files.  
Each thread is fetched from their respective endpoints and then further processed into the database.  
Media files are fetched in the background so live/archived threads have priority.  

The respective thread entry in the cache/metadata is updated only when all threads from their respective endpoints have finished downloading. This means if you stop the program halfway or anytime before a threads list is finished, and restart the program, the list of threads will use the one from the cache with addition to the new threads fetched.  
This is done by default to prevent data loss caused by hiatuses when the program isn't archiving. If you have already downloaded all ~150 of live threads _and_ you _know_ you won't miss much, such as a simple restart, then it is recommended to toggle this behavior through the [environment variables](https://github.com/shiimizu/ena/wiki/Configuration#extra-environment-variables) before starting the program again.   

_tl;dr:_  
\> Me stop program before done. Start again. Fetch same threads from last time + new live ones.

# A closer look
The secret is the `UPSERT` functionality that a _relational_ database provides. Each row consists of a post with all its respective fields. The `UPSERT` inserts the post if there's none, or updates that post with the new post fields.  
 
`JOIN`s are used to get modified (added/deleted/last-modified) threads and combined (in-db + new) threads. The combined threads are only done on each startup of the program because it compares against the entire db for deleted/archived to get filtered threads of in-db + new threads.  
The way its done is that the first post `no` from the new thread is used as a restraint to only get posts in the database after that `no`. This is useful if a large thread is pruned but still alive, to get a selection of posts, rather than the entire thread.

The cost of `INSERT` and `SET`/`UPDATE` is next to none. This is why it would be challenging and inefficient with No-SQL databases as you would have to **unpack** and **traverse** the `posts` array from the json every time. You would also have to do the same thing just to search for something.

---

**Things to account for:**
* OP field changes
* Post deletions
* Every post field changes. Contrary to popular belief, all posts are mutable due to the fact that Mods exist, and can ban any poster at any time (ie. change the comment text).

The first two can be handled somewhat easily. The third is not possible without questionable overhead.

In theory, by using the power of `UPSERT`s, every thread and post can expect to retain 100% accuracy.

## Data loss
As mentioned above, in the event of a crash, or simply not running, Ena will use the cached list threads from before the event and diff, patch, and merge with the new threads so you always get up-to-date posts and media. As long as the hiatus permits not missing OS losing any posts in the meantime, you need not worry. A network failure will cause to retry as many amounts specified until moving on.
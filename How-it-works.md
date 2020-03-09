# Overview
Each board is run concurrently and runs 2 threads side by side as well. One for live threads and the other for archived threads.  
Each thread is fetched from their respective json listings and then further processed into the database.  
Afterwards the media files are fetched.  

I have tried 3 threads with the latter dedicated to media downloading but it didn't work out as the scheduler hardly ever got to it, resulting in an unbearable lag in having to wait for the media just to be fetched! Trying to exit out of the program felt like being held hostage.  

The respective cache/metadata is updated only when all their respective threads have finished downloading. This means if you stop the program halfway or anytime before a threads list is finished, and restart the program, the list of threads will use the one from the cache in addition to new threads fetched. This is done by default to prevent data loss caused by hiatuses when the program isn't archiving. If you have already downloaded all ~150 of live threads and you know you won't miss much, such as a simple restart, then it is recommended to toggle this behavior through the [environment variables](https://github.com/shiimizu/ena/wiki/Configuration#extra-environment-variables) before starting the program again.   
tl;dr:  
\> Me stop program before done. Start again. Fetch same threads from last time + new live ones. Yay! Me like this program..good.

# A closer look
The secret is the `UPSERT` functionality that a relational database provides. Each row consists of a post with all its respective fields. The `UPSERT` inserts the post if there's none, or updates that post with the new post fields. Not a single `JOIN` is necessary. The cost of `INSERT` and `SET` is next to none. This is why it would be challenging and inefficient with No-SQL databases as you would have to **unpack** and **traverse** the `posts` array from the json every time.

---

**Things to account for:**
* OP field changes
* Post deletions
* Every post field changes. Contrary to popular belief, all posts are mutable due to the fact that Mods exist, and can ban any poster at any time (ie. change the comment text).

The first two can be handled somewhat easily. The third is not possible without questionable overhead.

In theory, by using the power of `UPSERT`s, every post can expect to retain 100% accuracy.

---

<details><summary>Previous implementations</summary>
<p>


# The case for concurrency
Imagine an office, at the workplace. There are workers available.

Say there's only one worker and one board. The worker is assigned to the board and goes through a list of threads, processing them sequentially because they only have so many hands to work with.

If there's 1 worker and 2 boards. The worker has to finish all the threads in board `a` before getting to board `b`. 

If there's 2 workers and 2 boards, they are assigned to their own boards respectively. If one finishes their list of threads, they may help another worker with their list of threads, finishing the work for that board much faster.

If there's 2 workers and 1 board, both workers can work on that board, doubling the speed it takes to get done.

If there's 3 workers and 2 boards, there's an overflow of workers, so the 3rd worker can help another worker at board that has threads to be processed. So 2 workers end up in board `a` and 1 worker in board `b`.  

I hope you get sense of what's going on.

Each worker can only process IO tasks sequentially because they are bound to a limit. In our case it's the `ratelimit`.

More workers = more hands.  
In our case, workers = proxies.  
The more proxies you have, the more IP addresses, the more API requests you can make, the more threads to be processed concurrently or in parallel.

---
# Core functionality

Threads are fetched from `threads.json` and `archive.json` with the `If-Modified-Since` header every `refreshDelay` seconds.

Some processing happens and only the new, modified, and deleted threads are kept and pushed to the queue.

Each thread is popped off the queue and gets sent to be worked on.
* **New/Modified** → Download thread and each post is upserted to DB → For each post with media, download it and upsert the hashsum (sha256) to DB
* **Deleted** → Download to check if 404, if it is, mark it as deleted in DB

Some behind the scenes work is done to orchestrate multiple proxies with multiple boards

**Note:** If after a prolonged amount of time where the archiver is stopped, there's no way to tell that the previous threads that were being polled were completely finished with all it's corresponding posts. Essentially, data was lost in the timespan of the archiver's hiatus. The thread is marked deleted even though it may not have been polled to completion. The same applies to media files.

---

>No really, how does it work?

The secret is the UPSERT functionality that a relational database gives us. It inserts the post if there's none, or updates that post with the new post fields. Not a single `JOIN` is necessary. The cost of `INSERT` and `SET` is next to none. This is why it would be challenging and inefficient to do using No-SQL databases as you would have to **unpack** and **traverse** the `posts` array every time.

**Things to account for:**
* OP field changes
* Post deletions
* Every post field changes. Contrary to popular belief, all posts are mutable due to the fact that Mods exist, and can ban any poster at any time.

The first two can be handled somewhat easily. The third is not possible without questionable overhead.

In theory, the method laid out above has the ability to retain all posts with **100% accuracy**.


</p>
</details>

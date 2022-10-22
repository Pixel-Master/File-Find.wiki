Q: **What is File-Find and how does it work?**

A: File-Find is an open-source macOS Utility, that makes it easy to find Files. To search fill in the filters you need and leave the filters you don't need empty.

Q: **Why does File-Find crash when searching?**

A: File-Find is only using one thread. That's why it looks like File-Find "doesn't react".

Q: **How to clean the Cache?**

A: File-Find is saving the cache under `/Users/USERNAME/Library/Application Support/File-Find/Cached Searches`. The Cache gets cleaned up on start up, that means to clean the cache just restart File Find
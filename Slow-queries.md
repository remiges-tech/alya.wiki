Slow queries must be processed asynchronously.

These things may not even be queries -- they may be updates, but may take a lot of time (in excess of 10 seconds). Such operations too will be processed through a slow query framework, which is a part of Alya.

# Brute-force detector in Python
Date: 2026-12-26

- What my tool does:
reads login logs, counts failed logins for each ip, and warns me if one IP fails too many times

- What a loop (`for`) does:
Repeats the same steps for every item, one at a time.

- What `if` does:
Runs code only when something is true

- What `Counter` does:
A scoreboard that keeps a seprate count for each name 

- What a threshold is:
The limit where normal becomes suspicious
- What a false positive is:
An alarm when nothing is really wrong
- A mistake I made and how I fixed it:
My line count showed 115 instead of 10,because i started at 15 and added 10 each time. i fixed it by starting at 0 and adding 1.
i got 3 alerts instead of 1, because my limit was 1. i fixed it by setting THRESHOLD = 5.

# Submission

Fork URL: (https://github.com/gabriel-zeta/devops-lab-log-detective-gabo)

## Files to commit

- [X] `analyze.sh` and `alert.sh`: your two scripts, committed to the repo

## Questions

Answer in your own words. Where a question asks for output, paste it in a code block.

### Q1. Tell the story of the night in 5-8 lines: when did the outage start and end, which endpoint failed, and what was the peak minute? Back every claim with the command that produced it.

**Your answer:**

The outage hit the /shorten endpoint. Every server error in the log was a 502 on that path, 1112 in total.
awk '$9 >= 500 {print $7, $9}' data/access.log | sort | uniq -c

It started at 03:12 and ended at 03:18.
awk '$9 >= 500 {print substr($4,14,8)}' data/access.log | sort | sed -n '1p;$p'

The worst minute was 03:15 with 187 errors.
awk '$9 >= 500 {print substr($4,14,5)}' data/access.log | sort | uniq -c | sort -rn | head -1

It was not a DDoS. Around 198 normal IPs got errors, about the same number as in a busy hour, and none of them stood out. The service behind /shorten simply went down.

### Q2. Which IP is scraping Clippy and how do you know it is a bot and not a busy customer? Which IP is attacking the admin login and what evidence shows it?

**Your answer:**

The scraper is 198.51.100.77. It made 3500 requests, far more than any real user, and it identifies itself as python-requests, not a browser. It only asked for short links, most of them returned 404 because it was guessing codes, and it ran nonstop from 09:00 to 11:59.

The login attacker is 203.0.113.9. It sent 600 login attempts to /admin/login in 10 minutes, around 22:00, and all of them failed with 401. Its user agent is hydra, a password brute force tool.

### Q3. Paste the output of `./verify.sh`. It must end with **ALL CHECKS PASSED**.

~~~
== analyze.sh ==
PASS  analyze.sh exists and is executable
PASS  analyze.sh uses strict mode
PASS  output matches exactly on the incident log
PASS  output matches exactly on a different log (no hard-coding)
PASS  works on a log with no server errors at all
PASS  a missing file gives exit code 2 and a message
PASS  no argument gives a usage message and exit code 2
== alert.sh ==
PASS  alert.sh exists and is executable
PASS  2.3% errors with threshold 1% -> ALERT, exit 1
PASS  2.3% errors with threshold 5% -> OK, exit 0
PASS  quiet log with threshold 0.5% -> OK
PASS  no arguments: usage and exit code 2

ALL CHECKS PASSED (12/12)
~~~
### Q4. **Tear down.** Paste the output of `./verify-teardown.sh`. It must end with **TEARDOWN VERIFIED**.

**Your answer:**

~~~
gabo@gz:~/DevOpsIH/Projects/devops-lab-log-detective-gabo$ ./teardown.sh
./verify-teardown.sh
Lab environment removed.
PASS  data/ (the generated log) is gone

TEARDOWN VERIFIED (1/1)
~~~

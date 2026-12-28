# Day 6: Linux and the path of a web request

## The case: why did orders fail?
- Failed requests, how many:6
- Page that failed: Order Page
- First failure, time:[29/Dec/2026:10:14:00 +0530] "POST /order HTTP/1.1" 500 512
- Last failure, time:[29/Dec/2026:10:21:00 +0530] "POST /order HTTP/1.1" 500 512
- Cause, from error.log: No space left on device
- So that it doesn't happen again, I would: It will happen again but to prevent we can setup an alarm for when the disk is 80% full, delete old logs automatically, use a larger disk

## Web request
- Slowest stage in my timing (DNS, TCP, TLS or answer): TLS = 0.039603
- What a listener can read with http but not with https: A listner with http can read Website name, page name, password and content where as an listner with https can only read website name nothing apart from that

## For my mentor
- The command I will use most, and why: pwd, Specifies the current location
- One question I still have:Amongst all the commands we learned today which one should I focus on more and can you show an example of how you solved/ or are solving an issue with that command

# Introduction

Comments and results of the [threading2 milestone](https://github.com/andresriancho/w3af/issues?labels=&milestone=2&page=1&state=open) which relates to the [threading2 branch](https://github.com/andresriancho/w3af/tree/threading2)

# Blockers

* All **smoke tests** need to PASS and run in less than 2 minutes.

<table class="wiki">
<tr><td><strong>Section</strong></td><td><strong>Sub-Section</strong></td><td><strong>Time</strong> (sec)</td><td><strong>Result</strong></td><td><strong>Comments</strong>
</td></tr><tr><td>core</td><td>data</td><td>16</td><td>PASS</td><td>None
</td></tr><tr><td></td><td>controllers</td><td>28</td><td>PASS</td><td>None
</td></tr><tr><td></td><td>ui</td><td>28</td><td>PASS</td><td>None
</td></tr><tr><td>plugins</td><td>attack</td><td>9</td><td>PASS</td><td>None
</td></tr><tr><td></td><td>audit</td><td>6</td><td>PASS</td><td>None
</td></tr><tr><td></td><td>auth</td><td>4</td><td>PASS</td><td>None
</td></tr><tr><td></td><td>bruteforce</td><td>11</td><td>PASS</td><td>None
</td></tr><tr><td></td><td>crawl</td><td>11</td><td>PASS</td><td>None
</td></tr><tr><td></td><td>grep</td><td>7</td><td>PASS</td><td>None
</td></tr><tr><td></td><td>infrastructure</td><td>6</td><td>PASS</td><td>None
</td></tr><tr><td></td><td>output</td><td>10</td><td>PASS</td><td>None
</td></tr></table>

Total smoke tests time: 136 seconds. PASS!

* **All tests need to PASS**

<table class="wiki">
<tr><td><strong>Section</strong></td><td><strong>Sub-Section</strong></td><td><strong>Result</strong></td><td><strong>Comment</strong>
</td></tr><tr><td>core</td><td>data</td><td>PASS</td><td>None
</td></tr><tr><td></td><td>controllers</td><td>PASS</td><td>None
</td></tr><tr><td></td><td>ui</td><td><strong>FAIL</strong></td><td>test isolation issue!
</td></tr><tr><td>plugins</td><td>attack</td><td><strong>FAIL</strong></td><td>nosetests --config=nose.cfg -a smoke -v 460 496
</td></tr><tr><td></td><td>audit</td><td><strong>FAIL</strong></td><td>None
</td></tr><tr><td></td><td>auth</td><td><strong>FAIL</strong></td><td>None
</td></tr><tr><td></td><td>bruteforce</td><td><strong>FAIL</strong></td><td>None
</td></tr><tr><td></td><td>crawl</td><td><strong>FAIL</strong></td><td>None
</td></tr><tr><td></td><td>grep</td><td><strong>FAIL</strong></td><td>None
</td></tr><tr><td></td><td>infrastructure</td><td><strong>FAIL</strong></td><td>None
</td></tr><tr><td></td><td>output</td><td><strong>FAIL</strong></td><td>None
</td></tr></table>

# Must-Haves #

## Core
  * Verify if error handling works as expected and unittest all of it:
    * Ctrl+C does what we expect (in both console and gui)
    * Ctrl+C still stops the crawl process? Verify documentation.
  * OS detection needs to be in the core (near 404 fingerprinting). Add also ICMP fingerprinting and filename case sensitiviness index.html vs. indEX.html in URLs.
  * Review this comment and the associated code: "This except clause will catch unexpected errors For the first N errors, return an empty response... Then a w3afMustStopException will be raised"

## Strategy
 * Define Queue.Queue sizes for all input and output Queues in consumers so that they don't consume huge amounts of memory.
 * Status
  * Show progress and status in some meaningful way in both consoleUI and gtkUI
  * Fix this error: "Current value can never be greater than max value!"
 * Add a one-time "show and accept" window for w3af's disclaimer (core/data/constants/disclaimer.py):
  * GUI support is still missing, Console is done.

## Audit
  * All audit plugins need to have unittests. Missing unittest:
   * redos.py . ''Shay Chen ‏@sectooladdict: try the premium login page of the latest puzzlemall. Watch http://www.youtube.com/watch?v=3k_eJ1bcCro&feature=plcp''
   * csrf.py. Waiting for answer from Taras on algorithm used.
   * frontpage.py #> Need to define how to test it without a Windows environment
  * The plugins that require a thread-safe fix are:
   * redos.py 
   * csrf.py (but it is a work in progress).

## Attack
 * All attack plugins should use shell_identifiers to extract information.
 * Attack plugins should support the case when the application returns the expected command output more than once.
 * Make sure the fast_exploit works with the vulnerability templates

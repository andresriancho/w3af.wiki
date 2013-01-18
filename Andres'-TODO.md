Reminder of things to do for the [https://sourceforge.net/apps/trac/w3af/browser/branches/threading2 threading2] branch:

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

* Unittest GTK_UI:
    * ~~[wiki:GUITestingRequirements Decide which one w3af is going to use]~~. Done: dogtail.
    * Generic UI tests:
        * Click around the UI, open all tools and close them, open help from menu, etc.
        * Perform a valid scan and verify vulnerabilities appear in log and KB; exploit the vulnerability and execute a command in the shell; execute a payload in the shell
        * Perform a valid scan and verify vulnerabilities appear in log and KB; clear results; perform a scan with different configuration and verify results
        * Perform a scan to an invalid URL, check that the error is handled
        * Perform a scan to an invalid URL, correct the error and run a scan to a valid URL, verify the results
        * Perform a scan to a URL that's offline
        * Perform a scan to a valid URL with no plugins
        * Try to start a scan without saving the plugin options
        * Create a profile with 1 enabled plugin from each family, click on "Empty Profile" and then back on the newly created plugin. Verify that the configuration is there.
    * Tools test:
        * Manual request editor:
            * Send request to a local web server, assert at the web server level that the information is correct
            * Try to send and invalid request, assert exception correctly handled
            * Send a request to an offline web server
   * Fuzzy request editor:
    * Send N requests to a local web server, assert at the web server level that the information is correct
    * Try to send and invalid request, assert exception correctly handled
    * Send a request to an offline web server
   * Encode/Decode tool:
    * Decode using URL encoding
    * Encode using URL encoding
    * Decode invalid data using base64
   * Export request tool:
    * Export request to python
    * Export request to html
    * Export request to ajax
    * Export request to ruby
   * Local Proxy:
    * Send request using urllib2 configured to go through the proxy, do not modify and forward to the remote server
    * Send request using urllib2 configured to go through the proxy, modify and forward to the remote server
    * Send request to an offline URL using urllib2 configured to go through the proxy, forward to the remote server
  * Unittest GTK_UI lsp command output (./w3af_console -n -s scripts/script-local_file_include-payload-debug.w3af)
  * Unittest GTK_UI running payload without parameters
  * Unittest GTK_UI running payload with parameters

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

# Once I'm done
After all this is done, merge into trunk. The next steps are:
 * Maybe the w3af scan should run on a different process and the GTK UI should be running in a process where no other threads are running? This would be easy to achieve if KB and CF are in sqlite backends.
 * Split plugins into vendor-specific and generic types.
 * Add an object that inherits from info() and represents a system fingerprint. We should have different classes of fingerprint objects, one for OS, other for HTTP daemon, other for programming language, other for programming framework, etc. These should be stored in the KB by the infrastructure plugins that do this job. In the future this could be used by the core to cross this info with an XML file that says "PHP version X.Y.Z has vulnerability CVE-12345".
 * Verify results from http://sectoolmarket.com/scans/7.html and enhance our plugins to get better results
  * Taras' change on XSS should improve those results
  * We should have unittests that point to WAVSEP; WAVSEP should be included in moth3
  * Is there a bug that produces this? "I had a major issue with the sql injection plugins of W3AF - when I used the sqli plugin and the blindsqli plugin - one of them prevented the other from even working"
 * Move grep plugins to a multiprocessing process pool. In order to achieve this EPIC task, these steps should be performed first:
 * Move knowledgeBase and config to sqlite databases; and use sqlite's concurrency (https://www.sqlite.org/faq.html#q5) in our favor: each process should open a connection to the sqlite file, when creating a new process we don't need to share the whole kb/cf, we just share the name of the file where the data is stored.
  * Remove the ugly kb and cf "singleton" objects
  * Remove output manager "singleton" objects and *potentially* replace it with http://docs.python.org/library/multiprocessing.html (See logging section).
 * Attack parameter names, something like http://host/foo<script>...</script>=3 , details here http://blog.portswigger.net/2008/08/attacking-parameter-names.html
 * Glob DoS plugin: "<?php glob($_GET["a"]); ?> with .../blah.php?a=*/../*/../*/../*/../*/../*/../* "
 * Verify if I can write a plugin or core component that exploits the 8.3 filename format as explained by Bogdan in a blog post. Tomas sent iis_short_name_brute.py a while ago which could be useful; but I was thinking about something that wouldn't depend on a separate wordlist. My idea would work more like:
   * Intercept all HTTP requests and responses
   * Verify if the remote server supports 8.3
   * If the response was a 404, and the remote server supports 8.3 try the short name instead.
   The good thing about this is that if the user enabled 8.3 and nikto, and nikto requests /backup2012.tgz and it doesn't exist, the 8.3 would request /backup~1.tgz and that might exist. The bad thing is that it is a mixture between a grep plugin (needs to read all http traffic) and a crawl plugin (needs to perform requests and return new URLs to the core); which might be difficult to implement respecting the framework's rules.
 * New crawl plugin: http://host.tld/images.jsp?id=3    #>    http://host.tld/images/
 * New plugin to detect XXE. Basic vulnerable script available @ moth (audit/xxe/). Once detected, I could check for RCE with a payload that contains (<!DOCTYPE root [<!ENTITY foo SYSTEM "expect://id">]>) just like it is explained here: https://gist.github.com/3623896
 * All our code NEEDS to pass without any issues through pylint use [http://turbogears.org/1.0/docs/UsingPylint.html these tricks] to make them pass and verify all errors and exceptions.
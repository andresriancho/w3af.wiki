# Introduction
Simple wiki page to help me decide which GUI testing environment I’ll use for w3af.

# Requirements

Got seven requirements, each one receives a 1-10 importance multiplier. Then, each testing framework receives a 1-10 score for each requirement and finally the total score for a testing framework is calculated like multiplier_1 * req_score_1 + … + multiplier_7 * req_score_7

* **Mainstream**: If everybody uses X, it will be part of Python one day and receive support and even more attention (like the [http://www.voidspace.org.uk/python/mock/ Mock] module).
* **Pure-Python**: It’s a plus if I don’t have to learn any new
    (external) tool and all tests can be defined in pure-python.
* **Maintainable**: Tests need to be maintainable. Warning: Tools
    based on screenshots.
* **Based on unittests**: If based on unittests module it is more
    likely that I’ll be able to run the tests with nosetests or any
    other tool that runs unittests.
* **Easy to code**: New tests shouldn’t take more time than coding
    the window I’m testing
* **Can be run without X windows**: This is an important thing but I
    realize that it might not be possible. Depending on X means that
    when running the tests you have to leave the screen alone to avoid
    interfering with the test. Also, tests can not be run at the same
    time.
* **Community support**
* Does the tool have a community and/or company that supports it?
* Is the tool maintained? When was the latest release/svn commit?

# Comparison

<table class="wiki">
<tr><td><strong>Testing framework</strong></td><td><strong>Mainstream</strong>(10)</td><td><strong>Pure-Python</strong>(8)</td><td><strong>Maintainable</strong>(7)</td><td><strong>Based on unittests</strong>(10)</td><td><strong>Easy to code</strong>(8)</td><td><strong>Without X</strong>(9)</td><td><strong>Community support</strong>(9)</td><td><strong>Total Score</strong>
</td></tr><tr><td><a class="ext-link" href="http://ldtp.freedesktop.org/wiki"><span class="icon">LDTP</span></a></td><td>10</td><td>10</td><td>10</td><td>9</td><td>10</td><td>10</td><td>8</td><td><strong>582</strong>
</td></tr><tr><td><a class="ext-link" href="http://bazaar.launchpad.net/~chicharreros/magicicada/trunk/files/head:/magicicada/gui/gtk/tests/"><span class="icon">unittest + twisted's trial</span></a></td><td>5</td><td>10</td><td>10</td><td>10</td><td>8</td><td>10</td><td>5</td><td><strong>499</strong>
</td></tr><tr><td><a class="ext-link" href="http://mago.ubuntu.com/"><span class="icon">mago</span></a> (based on LDTP)</td><td>8</td><td>10</td><td>10</td><td>10</td><td>10</td><td>10</td><td>0</td><td><strong>500</strong>
</td></tr><tr><td><a class="ext-link" href="http://gintas.pov.lt/guitest/"><span class="icon">guitest</span></a></td><td>0</td><td>10</td><td>8</td><td>10</td><td>7</td><td>10</td><td>1</td><td><strong>391</strong>
</td></tr><tr><td><a class="ext-link" href="https://wiki.ubuntu.com/Xpresser"><span class="icon">Xpresser</span></a></td><td>5</td><td>8</td><td>1</td><td>8</td><td>6</td><td>6</td><td>5</td><td><strong>348</strong>
</td></tr><tr><td><a class="ext-link" href="http://texttest.carmen.se/index.php?page=ui_testing&amp;n=storytext_and_gtk"><span class="icon">StoryText</span></a></td><td>5</td><td>5</td><td>8</td><td>5</td><td>5</td><td>5</td><td>4</td><td><strong>317</strong>
</td></tr><tr><td><a class="ext-link" href="http://sikuli.org/"><span class="icon">sikuli</span></a></td><td>8</td><td>1</td><td>5</td><td>1</td><td>7</td><td>1</td><td>5</td><td><strong>243</strong>
</td></tr></table>

# Comments

* guitest is too old and unmaintained, discarding as it might be a solution but won’t scale in the long run.
* unittest+trial sounds interesting, used by Canonical. Not well documented, but it works. More focused on unittest than functional testing.
* LDTP is great, but it is more functional testing than unit-testing. Maybe the solution is to merge LDTP and unittest+trial?
* mago is based on LDTP, has good documentation on how to run tests in  [http://mago.ubuntu.com/Documentation/RunningOnHudson Hudson with xvfb]. Still need to understand the advantages of using mago instead of LDTP. The mago project is not supported anymore
* Xpresser tests seem too fragile, if I re-arrange the widgets in a window (but don’t change anything else) they will fail. Tests are not that easy to code since I have to take screenshots of everything I want to focus on, click x-N pixels from a location, etc.

# Final decision

## Failed
We’ll use LDTP for functional testing of w3af’s GTK UI because:
* The active community and development
* Good documentation
* Pure-Python
* Depends on a11y which is a stable API
* Based on python’s unittest module

The only concern, which will require more research is how to run LDTP tests in xvfb. **This proved to be a deal breaker that made me move to dogtail**.

If needed we’ll use unittest+trial for unit testing UI modules.

## Now
Using dogtail, see the **After the decision was made...** section.

# After the decision was made...

* [http://ldtp.freedesktop.org/wiki/RecordHOWTO RecordHOWTO] says that we should use something called LDTPEditor which [http://download.freedesktop.org/ldtp/movies/gcalctool-record.ogg looks very cool and useful] but in the mailing list they say [http://lists.freedesktop.org/archives/ldtp-dev/2010-August/001010.html it is deprecated]. The solution is to “use the API available in LDTP (like getobjectlist, getobjectproperty etc)”.

* Created   [https://sourceforge.net/apps/trac/w3af/browser/branches/threading2/core/ui/gtkUi/tests/ldtp\_wrapper/sniff.py?rev=6006 my own sniff].

* Started to play around with LDTP and after some failures sent an   [http://lists.freedesktop.org/archives/ldtp-dev/2012-October/001187.htmlemail to the mailing list]. I recommend you read through the whole thread. The summary is that LDTP doesn’t recognize any DISPLAY environment variables; which breaks my requirements of running tests on the same box using Xvfb.

* After some more searching I found the dogtail project, which was very similar to LDTP AND it supported the DISPLAY environment variable. I'm writing a wrapper around this tool at the moment of writing these lines. The objective is to be able to run dogtail tests with nosetests, which seems to work!

# References
* General:
    * http://wiki.python.org/moin/PythonTestingToolsTaxonomy#GUI_Testing_Tools
* unittest + twister's trial:
    * http://bazaar.launchpad.net/~chicharreros/magicicada/trunk/files/head:/magicicada/gui/gtk/tests/
    * http://bazaar.launchpad.net/~ubuntuone-control-tower/ubuntuone-control-panel/stable-2-0/files/head:/ubuntuone/controlpanel/gui/gtk/
* LDTP:
    * If moth would have Gnome we could do this! https://www.youtube.com/watch?v=ojAN8MktFHE (awesome!) The only issue is that the code that I'm testing needs to be deployed to moth before running the test (svn up before any test is run is not good since we don't want to commit broken code - maybe scp?). The tests would live in any developer box, the code being tested would be there too, and then it is moved to moth for running the test.
* http://mago.ubuntu.com/ , **deprecated** (latest release: 2010). jcollado on IRC: "the reason no more effort has been put into it is that the a11y layer isn't that stable as we though, meaning that it's difficult to write tests that are reproducible". And mago uses LDTP, so it seems that LDTP should suffer from this issue too.

# Calculate total score

    def calc(scores):
        mult = (10,8,7,10,8,9,9)
        total = 0
        assert len(mult) == len(scores)
        for i in xrange(len(scores)):
            total += scores[i] * mult[i]
        return total

    print calc((0,10,8,10,7,10,1))


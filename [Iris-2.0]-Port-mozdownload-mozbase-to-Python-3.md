### Title: 
[Iris 2.0] Support Python 3 in Mozdownload and Mozbase

### Author(s):
AndreiH

### Tracking issue:
https://github.com/mozilla/iris2/issues/2

### Short description:
Porting Mozdownload and Mozbase to support Python 3.

### Use case(s):
[Mozdownload](https://github.com/mozilla/mozdownload) and [Mozbase](https://dxr.mozilla.org/mozilla-central/source/testing/mozbase/) are used by Iris for testing. Libraries used to simplify the use and testing of Firefox Browser.
A lot of people from the community are asking for this [support](https://bugzilla.mozilla.org/show_bug.cgi?id=1093212).

As the libraries only work with Python 2, these modifications will add Mozbase and Mozdownload support also for Python 3.

The following Moz packages are all in the top 500 most downloaded PyPI packages of all time:
* mozdevice
* mozfile
* mozhttpd
* mozinfo
* mozlog
* moznetwork
* mozprocess
* mozprofile
* mozrunner
* mozsystemmonitor
* moztest
* mozversion


### Implementation:

- **Overview**

Issues and bugs regarding these modifications: 
1. Mozdownload: https://github.com/mozilla/mozdownload/issues/4151.
2. Mozbase: https://bugzilla.mozilla.org/show_bug.cgi?id=1093212
     * Mozprocess: https://bugzilla.mozilla.org/show_bug.cgi?id=1428713
     * Mozrunner: https://bugzilla.mozilla.org/show_bug.cgi?id=1428714
     * Mozdevice: https://bugzilla.mozilla.org/show_bug.cgi?id=1428708
     * Mozversion: https://bugzilla.mozilla.org/show_bug.cgi?id=1471920
     * Mozlog: https://bugzilla.mozilla.org/show_bug.cgi?id=1471648
 
- **Sample code**

TBD

- **Setup**



### Risks:
Python BUG: https://bugs.python.org/issue32745
ctypes string pointer fields should accept embedded null characters

More details to come

### Estimated schedule:
- xxxx-xx-xx Spec due date (this)
- xxxx-xx-xx Implementation
- xxxx-xx-xx Code review
- xxxx-xx-xx Testing
- xxxx-xx-xx Final check-in date

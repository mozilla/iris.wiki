### Title: 
[Iris 2.0] Support Python 3 in Mozdownload and Mozbase

### Author(s):
AndreiH

### Tracking issue:
https://github.com/mozilla/iris2/issues/2

### Short description:
Porting Mozdownload and Mozbase to support Python 3

### Use case(s):
[Mozdownload](https://github.com/mozilla/mozdownload) and [Mozbase](https://dxr.mozilla.org/mozilla-central/source/testing/mozbase/) are used by Iris to test the Firefox Browser.
As the libraries only work with Python 2, these modifications will bring Mozbase and Mozdownload working with Python 3 also.
Issues and bugs regarding these modifications: 
1. Mozdownload: https://github.com/mozilla/mozdownload/issues/4151.
2. Mozbase: https://bugzilla.mozilla.org/show_bug.cgi?id=1093212
     * Mozprocess: https://bugzilla.mozilla.org/show_bug.cgi?id=1428713
     * Mozrunner: https://bugzilla.mozilla.org/show_bug.cgi?id=1428714
     * Mozdevice: https://bugzilla.mozilla.org/show_bug.cgi?id=1428708
     * Mozversion: https://bugzilla.mozilla.org/show_bug.cgi?id=1471920
     * Mozlog: https://bugzilla.mozilla.org/show_bug.cgi?id=1471648

### Implementation:

- **Overview**

A Travis .yml config is used to configure the job. This file will contain the branches or the set of branches on which the job will run. Also this is the place where the connection between AWS instances and the project code is also made.
 
- **Sample code**

TBD

- **Setup**

Travis has an install feature. This can be used to install all of the system dependencies.

### Risks:

TBD

### Estimated schedule:
- xxxx-xx-xx Spec due date (this)
- xxxx-xx-xx Implementation
- xxxx-xx-xx Code review
- xxxx-xx-xx Testing
- xxxx-xx-xx Final check-in date

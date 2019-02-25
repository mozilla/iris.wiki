### Title:
New test case format (in progress)

### Author(s):
Matt Wobensmith

### Tracking issue:
n/a

### Short description:
A design for how to represent test cases in Iris 2.0

### Use case(s):
Iris 2.0 uses `pytest` for test case execution. Therefore, we need to reconfigure how test cases are written from Iris 1.0. Also, the model we settle on needs to be generic enough so that all targets - Firefox and otherwise - can use it.

### Implementation:

- **Overview**

An Iris 1.0 test case has about four major components:

* **Identification:** how to represent this test case in the Control Center, reports, and other user-facing areas.
* **Setup:** values needed to determine how to prepare the environment for this test.
* **Run:** the test logic itself.
* **Teardown:** any cleanup logic that needs to be executed before moving to the next test.

Because `pytest` replaces our custom test runner, we need to decide where to place this logic in the Iris 2.0 world.

Identification and setup are mixed together in Iris 1.0 within the `__init__` and `setup` methods. Here are the current values - including Firefox-specific items - specified in these two places:

```
__init__:

self.meta
self.fx_version
self.exclude
self.test_title
self.exclude
self.prefs
self.channel
self.locale
self.platform
self.tags
self.test_case_id
self.test_suite_id
self.blocked_by

setup:

self.profile
self.set_profile_pref()
self.maximize_window

# These are Firefox command-line parameters
self.devtools
self.import_wizard
self.js_debugger
self.js_console
self.preferences
self.private_browsing
self.private_window
self.profile_manager
self.safe_mode
self.search
self.set_default_browser
self.window_size
```

In Iris 2.0, we need to pull out the values that apply to all targets - not just Firefox - and put them somewhere. These values are:

```
description # formerly 'meta'
enabled
locale
platform
tags
values
```

When a target - such as Firefox - has additional values, they can be moved to either marker functions or to the `values` object above. When items are placed in the `values` object, the Control Center will be aware of them and display them properly.

For Firefox, these properties are candidates to be moved to markers or the `values` object, as above:

```
blocked_by
channel
exclude
fx_version
maximize_window
prefs
profile
test_case_id
test_suite_id

# Firefox params 

devtools
import_wizard
js_debugger
js_console
preferences
private_browsing
private_window
profile_manager
safe_mode
search
set_default_browser
window_size
```

Exact details of this are still TBD.

Run and teardown logic - still TBD.


- **Sample code**

Either real or pseudo code to describe what the logic will look like. Use `code formatting` for better readability.

- **New and/or changed files and directories**

List of additions/changes to the project structure - estimated.

- **Control Center**

What impact, if any, does this feature have on the Control Center? Think about runtime arguments, test case format, and anything that will display in the Control Center web page.

- **Localization**

Does this feature impact localization? 

- **Documentation**

Will this feature require new docs, or changes to existing ones?

- **Bootstrap** 

Does this feature require changes or additions to the bootstrap scripts? What software and/or system configs are required?

- **Setup**

Does this feature require new Python libraries, or otherwise affect the setup process?


### Risks:

- **Dependencies on other people/teams/software.**

Is this feature ready to be implemented or are we waiting for others? Are there any outstanding (or potential) issues in dependent software that we need to be aware of? 

- **Other factors that could influence functionality or schedule.**

Do you anticipate any changes that could impact your design? 

### Estimated schedule:
- xxxx-xx-xx Spec due date (this)
- xxxx-xx-xx Implementation
- xxxx-xx-xx Code review
- xxxx-xx-xx Testing
- xxxx-xx-xx Final check-in date

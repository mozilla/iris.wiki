# Create the ability to retrieve information about Bugzilla bugs and GitHub issues.


## Title:

Bug Manager

## Authors:

Ionut Budeanu, Silviu Checherita (mentoring)

## Tracking issue:

[16](https://github.com/mozilla/iris2/issues/16)

## Short description:

The integration system with Bugzilla and GitHub will provide a simple API to determine GitHub and Bugzilla bug status, which can be used to determine whether a test should be run.

## Use case:

This API will be used to determine whether a test should be run. Currently we know that we have tests that are `blocked by` a Bugzilla bug or a Github issue. At the beginning of each test there will be a hook where we'll check the bug or issue status and depends on the response received from API we'll know if the bug is still reproducible or is fixed in order for test to be run. 

Our current system to determine if a test should run it's a really time consumer. This feature will make the bug status identification process a lot easier because everything will be verified automatically in manner of seconds and in the future we'll no longer need to verify the bug status manually.

### Bugzilla Response Example:

```
"flags": [`
        `{`
          `"type_id": 11,`
          `"modification_date": "2014-09-28T21:03:47Z",`
          `"name": "blocker",`
          `"status": "?",`
          `"id": 2906,`
          `"setter": "user@bugzilla.org",`
          `"creation_date": "2014-09-28T21:03:47Z"`
        `}`
      `],`
      `"resolution": "INVALID",`
      `"id": 35,`
      `"qa_contact": "",`
      `"version": "1.0",`
      `"status": "RESOLVED",`
      `"creator": "user@bugzilla.org",`
      `"cf_drop_down": "---",`
      `"summary": "test bug",`
      `"last_change_time": "2014-09-23T19:12:17Z",`
      `"platform": "All",`
      `"url": "",`
      `"classification": "Unclassified",`
      `"cc_detail": [
```

The information needed from the above example contains fields like `id`, `status` and `paltform`.

These fields will be retrieved using the `bugzilla` library with which we can log in to the `Bugzilla` using an `API key` provided by the Bugzilla platform. Also with this library we can parse the response JSON and we can retrieve various information like in the above example.

### GitHub Response Example:

## Implementation

* **Overview**

The implementation starts by creating a new Python Package called `bugzilla` where a `Bugzilla` class will be created. Inside of it the methods for all API's needed will be created (`login()`, `get_bug_by_id` etc.).
After that, the next step is to create a method that checks bug status and mark bug as blocked or runnable. The `config.ini` file will be used for login process.

* **New section for config.ini file**

```

#Bugzilla integration section
#for connecting to Bugzilla in order to determine a bug status

[Bugzilla]
username=username
password=password_token
bugzilla_url='https://bugzilla.mozilla.org/rest/login?'

```

A bug status can be determined without a login but there are some circumstances where some bugs requires from user to be logged in. Also this functionality can help us in the future.

* **Sample Code**

```
# This Source Code Form is subject to the terms of the Mozilla Public
# License, v. 2.0. If a copy of the MPL was not distributed with this file,
# You can obtain one at http://mozilla.org/MPL/2.0/.

import urllib
from iris.configuration.config_parser import get_config_property


class BugzillaAPI(object):

    def __init__(self):
        self.login()

    def login(self):
        """
        Retrieve token after login
        :return: token_id
        """

        #Credentials retrieved from config.ini file

        self.user = get_config_property(Bugzilla, 'username')
        self.password = get_config_property(Bugzilla, 'password')

        result = requests.get('https://bugzilla.mozilla.org/rest/login?login=' + user + '&password=' + password)

        return result

    def get_bug_by_id(self, bug_id, token):
        """
        Retrieve bug based on id

        :param bug_id: Id of the searched bug
        :return: Json object with bug details
        """

        bug = requests.get('https://bugzilla.mozilla.org/rest/bug/' + bug_id)

        return bug

    def get_bug_status(self):

        """
        Will parse the result from the get_bug_by_id()
        :return: Value from the bug status field
        """
        return bug_status
```

- **New and/or changed files and directories**

New Python Package that includes a BugzillaAPI class.

- **Control Center**

N/A

- **Localization**

No. 

- **Documentation**

Will this feature require new docs, or changes to existing ones?

- **Bootstrap** 

Does this feature require changes or additions to the bootstrap scripts? What software and/or system configs are required?

- **Setup**

Does this feature require new Python libraries, or otherwise affect the setup process?


### Risks:

- **Dependencies on other people/teams/software.**

Waiting for the necessary support from Iris 2. Also the possibility to change the implementation and/or adding new libraries i think can represent a small risk.

- **Other factors that could influence functionality or schedule.**

Do you anticipate any changes that could impact your design? 

### Estimated schedule:
- xxxx-xx-xx Spec due date (this)
- xxxx-xx-xx Implementation
- xxxx-xx-xx Code review
- xxxx-xx-xx Testing
- xxxx-xx-xx Final check-in date
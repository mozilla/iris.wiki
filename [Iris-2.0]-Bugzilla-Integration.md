# Create support for identify and retrieve information about the Bugzilla bugs


## Title:

Bugzilla Integration

## Authors:

Ionut Budeanu, Silviu Checherita(mentoring)

## Tracking issue:

[16](https://github.com/mozilla/iris2/issues/16)

## Short description:

The integration system with Bugzilla will have to include 3 basic features: Bugzilla Login, Bug identification and Identified bug status. These feature methods aims to provide data for Iris in order to know what is the resolution for a bug just to know if it can be run or not.

## Use case:

First step to be made is represented by the Login process.

The Bugzilla REST API called BzApi offers support for login process by using simply `username` and `password` as an argument to an HTTP call and if the credentials are correct the user will be logged in.

Second step and third step are represented by identifying the bug that blocks the Iris tests.

In order to verify the resolution of the bug Iris needs to identify it inside the Bugzilla. For that two methods called `get_bug_by_id()` and `get_bug_status()` will be developed and inside of them the Bugzilla REST API will be used to retrieve the details of the bug/bugs.

### Example:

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

## Implementation

* **Overview**

The implementation starts by creating a new Python Package called `bugzilla` where a `Bugzilla` class will be created.

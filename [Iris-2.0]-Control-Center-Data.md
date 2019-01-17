### Title:
Control Center Data

### Author(s):
Matt Wobensmith

### Tracking issue:
TBD

### Short description:
The files and format required to display data in the Control Center, and the logic within Iris to generate these files.

### Use case:
This feature enables the Control Center.

### Implementation:

- **Overview**

There will be several discrete JSON files required to display various parts of the Control Center page. This spec will break down the details of these files and how they correspond to the page designs. Also, the spec will give some insight into how this data is generated.
 
- **Sample code**

`runs.json`<p>
TBD

`run.json`<p>
TBD

`targets.json`
```
{
  "targets": [1]
  [
    {
      "name": "TARGET_NAME", [2]
      "icon": "IMAGE_NAME.png", [3]
      "tests": [4]
      [ 
        {
          "name": "PACKAGE_NAME", [5]
          "children": [6]
          [
            {
             "description": "TEST_DESCRIPTION", [7]
             "enabled": true/false, [8]
             "file": "/PATH/TO/TEST.py", [9]    
             "locale": "LIST_OF_LOCALES", [10]
             "name": "TEST_NAME", [11]
             "platform": ["linux", "osx", "win"], [12]
             "tags": "TAG_NAMES", [13]
            }
          ]
        }
      ],
      "settings": [14]
      [
        {
          "type": "checkbox", [15]
          "label": "LABEL", [16]
          "value": true/false [17]
        },
        {
          "type": "list", [18]
          "label": "LABEL", [19]
          "value": [] [20]
        },
        {
          "type": "text", [21]
          "label": "LABEL", [22]
          "value": "TEXT" [23]
        }        
      ]
    }
  ]
}
```


  * [1] The root property `targets` is an array with zero or more target objects.
  * [2] A target object will always have a `name`, which will be displayed in the left nav.
  * [3] A target object will always have an `icon`, which will be displayed to the left of its name in the left nav.
  * [4] A target object will always have a `tests` array, with zero or more test objects.
  * [5] A package object will always have a `name`, which is displayed in the accordion/list.
  * [6] A package object will always have a `children` array, with zero or more objects (packages or tests).
  * [7] A test object will always have a `description`, which is displayed below the test name in the accordion/list.
  * [8] A test object will always have a boolean property `enabled`, which will affect the visual state of the test name in the accordion/list.
  * [9] A test object will always have a property named `file`, equal to the path to the test.
  * [10] A test object will always have a property named `locale`, with a comma-separated list of locale abbreviations (e.g. `"en-US, zh-CN, es-ES, de, fr, ru, ar, ko, pt-PT, vi, pl, tr, ro, ja"`)
  * [11] A test object will always have a property named `name`, which is displayed in the accordion/list.
  * [12] A test object will always have a property named `platform`, which is array of names that is used to build a visual representation in the right pane.
  * [13] A test object will always have a property named `tags`, which is a string of comma-delimited values.
  * [14] A target object will always have a property named `settings`, which is an array of zero or more ordered HTML controls to be displayed in the right pane.
  * [15] An HTML element object uses the property `type` to indicate which control to display, here as a checkbox.
  * [16] An HTML element object uses the property `label` to indicate the desired string to display next to this checkbox.
  * [17] This HTML element object uses the boolean property `value` to indicate default checked state of this checkbox.
  * [18] An HTML element object with property `type` equal to `list` specifies a drop-down list.
  * [19] This `label` property is used to specify what label to display next to the drop-down list.
  * [20] This HTML element object uses the `value` property to specify an array of values to display in the list.
  * [21] An HTML element object with property `type` equal to `text` specifies an editable text field.
  * [22] This `label` property is used to specify what label to display next to the text field.
  * [23] This HTML element uses the `value` property to specify what - if any - default text should populate this text field.

**Notes:**

* A package may contain any number of children, and they can be packages or tests. The example here only has one level of packages.

* These are the properties that all tests will have. However, a test may have additional properties and they should be listed along side the base properties mentioned here. All properties should be alphabetized before display.

  * Universal test properties: `description, enabled (bool), file, locale, name, platform [], tags`
    * Proposed changes from current tests:
      * Rename `meta` to `description`
      * Rename `module` to `file`

* The `settings` should be rendered in the page in the order that they are specified in this array. This is to allow the target module developer to have some influence over the look of the settings panel.


<p>



- **New and/or changed files and directories**

- **Localization**

- **Documentation**

- **Bootstrap** 

- **Setup**


### Risks:

- **Dependencies on other people/teams/software.**

- **Other factors that could influence functionality or schedule.**

### Estimated schedule:
- xxxx-xx-xx Spec due date (this)
- xxxx-xx-xx Implementation
- xxxx-xx-xx Code review
- xxxx-xx-xx Testing
- xxxx-xx-xx Final check-in date

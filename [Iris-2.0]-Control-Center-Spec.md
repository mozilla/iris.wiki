# Iris 2.0 Control Center Spec

### Author(s):
Kristin Taylor, Paul Silaghi

### Tracking issue:
[#11](https://github.com/mozilla/iris2/issues/11)

### Short description:
Experience, interface and interaction design of the control center.

### Use case(s):
Because the control center is the users tool to access Iris’ testing capabilities, its successful design and development is essential for product growth and success.

### Implementation:


- **Overview**

Iris 2.0 Control Center will give our users the ability to test multiple applications. In the mockup bellow they are shown as Firefox, Slack, Chrome, Safari and Web App. 

![Create a New Run - Iris 2.0 Control Center](https://i.imgur.com/gPxqIvv.png)

![Runs Table - Iris 2.0 Control Center](https://i.imgur.com/tHosYV6.png)

![View Failed Assert - Iris 2.0 Control Center](https://i.imgur.com/wI2MJho.png)

![Debug Images - Iris 2.0 Control Center](https://i.imgur.com/ckMNjNG.png)

- **New and/or changed files and directories**

List of additions/changes to the project structure - estimated.

- **Control Center**

  * Control Center will get a new design split in 2 pages: 'Create New Run' and 'All Runs'.
  * Control Center will display the data from all target applications Iris will be able to run on: Firefox, Chrome, Safari etc.
  * Control Center will use different JSON formats to load the data.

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

[2019-01-17] Part A of the Control Center is complete and being built. Work on Part B has begun and will rely on approval of team members.

[2019-02-28] The control center utilize [a 3rd party library](https://benhowell.github.io/react-grid-gallery/ ) for debug thumbnails and image carousel. 

[2019-0-2-28] The control center will utilize [a 3rd party library](https://github.com/github/time-elements) to calculate the completed time on the runs table. 


- **Other factors that could influence functionality or schedule.**

Do you anticipate any changes that could impact your design? 

### Areas for future exploration

**Search**: 
The ability to search for tests cases would allow for easier discoverability of tests and add to Iris' usefulness. Search was part of UI mock-ups, but was set aside because we did not anticipate having the time and technical capabilities to successfully engineer it.

### Estimated schedule:
- 2019-03-01 Spec due date (this)
- xxxx-xx-xx Implementation
- xxxx-xx-xx Code review
- xxxx-xx-xx Testing
- xxxx-xx-xx Final check-in date
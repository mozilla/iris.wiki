### Title: 
CI improvements

### Author(s):
Roxana Robotin, Andrei Filip

### Tracking issue:
[13](https://github.com/mozilla/iris2/issues/13)

### Short description:
Continuous integration is made using Travis and AWS machines to start test builds integrated in our GitHub project.

### Use case(s):
At the moment we only integrated, with Travis, 2 tests which run using a Linux image each time a commit is made in GitHub. This is because we don't have Keyboard manipulation support on Travis yet (our tests use many keyboard shortcuts)

This will be fixed with a better handle of the keyboard character ctype codes

Travis build can start at a certain hour each day. Also a specific set of tests can be run on each commit in git on different branches. It is also possible to run tests on only one OS 

### Implementation:

- **Overview**

A Travis .yml config is used to configure the job. This file will contain the branches or the set of branches on which the job will run. Also this is the place where the connection between AWS instances and the project code is also made.
 
- **Sample code**

`deploy:
      - provider: s3
        ⋮ # rest of S3 deployment for MyApp.zip
      - provider: codedeploy
        access_key_id: "YOUR AWS ACCESS KEY"
        secret_access_key: "YOUR AWS SECRET KEY"
        bucket: "S3 Bucket"
        key: latest/MyApp.zip
        application: MyApp
        deployment_group: MyDeploymentGroup`

- **Setup**

Travis has an 'install' feature. This can be used to install all of the system dependencies.

### Risks:

An AWS EC2 instance is needed to run the tests. Also we need an AWS account with at least start and stop instance permissions.

### Estimated schedule:
- xxxx-xx-xx Spec due date (this)
- xxxx-xx-xx Implementation
- xxxx-xx-xx Code review
- xxxx-xx-xx Testing
- xxxx-xx-xx Final check-in date

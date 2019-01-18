## Add support for Region class to retrieve a list of subregions

### Title:
Smart region handling 

### Author:
Ioana Crisan, Silviu Checherita

### Tracking issue:
[9](https://github.com/mozilla/iris2/issues/9)

### Short description: 
The get_matrix(m,n) method acts on the current region and returns a "matrix" object(a list of lists) containing new Region objects representing that Region's subdivisions.

**Example:**
```
If a Region named r is 100 x 100 pixels at coordinates (0, 0), the call to 
r.get_matrix(2,2) will return a matrix of 2 by 2 elements, with each element 
sized to 50 x 50 pixels.

[ [ Region(0,0,50,50), Region(50,0,50,50) ],
  [ Region(0,50,50,50), Region(50,50,50,50) ] ]

```

### Use case:
User can use some reserved getter properties to take advantage of this feature and not being required to permanently create new regions for each test case/helper method that he writes.

**Example:**
```
Region.TOP_HALF = get_matrix(1,2)[0][0]
Region.BOTTOM_HALF = get_matrix(1,2)[0][1]

Region.LEFT_HALF = get_matrix(2,1)[0][0]
Region.RIGHT_HALF = get_matrix(2,1)[1][0]

Region.TOP_THIRD = get_matrix(1,3)[0][0]
Region.MIDDLE_THIRD_HORIZONTAL = get_matrix(1,3)[0][1]
Region.BOTTOM_THIRD = get_matrix(1,3)[0][2]

Region.LEFT_THIRD = get_matrix(3,1)[0][0]
Region.MIDDLE_THIRD_VERTICAL = get_matrix(3,1)[1][0]
Region.RIGHT_THIRD = get_matrix(3,1)[2][0]

Region.UPPER_LEFT_CORNER = get_matrix(2,2)[0][0]
Region.UPPER_RIGHT_CORNER = get_matrix(2,2)[1][0]
Region.BOTTOM_LEFT_CORNER = get_matrix(2,2)[0][1]
Region.BOTTOM_RIGHT_CORNER = get_matrix(2,2)[1][1]
```
**Usage:**
```
my_region = Screen().TOP_HALF
is_found = exists(my_pattern, my_region)

even_smaller = my_region.LEFT_HALF
is_found = exists(another_pattern, even_smaller)
```

### Implementation:

- **Overview**

More details about how you will create this feature. 
 
- **Sample code**

TBD

- **New and/or changed files and directories**



- **Control Center**

This feature is not available in the Control Center, so no impact.

- **Localization**



- **Documentation**



- **Bootstrap** 

No changes are required to the bootstrap scripts.

- **Setup**

No changes are required to the setup scripts.


### Risks:

- **Dependencies on other people/teams/software.**

No known dependencies.

- **Other factors that could influence functionality or schedule.**



### Estimated schedule:
- xxxx-xx-xx Spec due date (this)
- xxxx-xx-xx Implementation
- xxxx-xx-xx Code review
- xxxx-xx-xx Testing
- xxxx-xx-xx Final check-in date




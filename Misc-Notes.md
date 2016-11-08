This page is for miscellaneous notes--important notes that don't belong elsewhere but for documentation purposes.

11/8/2016: We ran into an issue with Travis CI after some packages were updated. Previous builds that passed now failed after the updates. We found that the property `sudo: required` in our `.yml` file seemed to resolve this issue.
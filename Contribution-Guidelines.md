### CLA and Licenses
WIP

### Code review expectations and guidelines
Code will be submitted by project members as pull requests and will go through public code review. Code must be approved by a member of the TST. The TST can also delegate review privileges/responsibilities to project members.
We should have specific guidelines. Here’s an example to start: https://github.com/thoughtbot/guides/tree/master/code-review 

Look at the LF for community standards and code review standards

Google will submit pull requests and accept public review (conflicts are resolved by Google team)

May be to dev/google branch depending on overhead/velocity

### Code style guidelines
We expect code that is contributed to the project to adhere to specific style guidelines.

Start with https://google.github.io/styleguide/cppguide.html then follow absl guidelines

Any exceptions? (E.g. synchronization, locking, concurrency)

Mutex via absl patterns, prefer scoped locks

### Documentation guidelines
For module level documentation, the documentation should be checked in along with the code. This means writing new documentation for new modules, or possibly updating documentation for existing modules. This documentation will be reviewed as part of the code review process. For high level documentation on bigger features, you should write some of the documentation in the wiki as part of the feature proposal to the TST, forms basis for documentation type #1. 

### Unit testing guidelines
From ONOS: “Unit tests are a fundamental part of ensuring the stability of ONOS. Any new classes or system components should be accompanied by unit tests. For existing code, any changes that do not alter functionality should pass existing tests; however, existing tests should also be modified to reflect any changes that alter the behavior of a class or interface. Existing tests should not be disabled when new functionality is added, unless the tests are obsolete. All available unit tests are run as part of a full build process. Contributions should pass all tests and build successfully before being submitted. Minimum code coverage via unit tests is 95%. More details can be found in the Unit Test Guidelines documentation.”
What are Google’s expectations? 90% is Ali’s expectation
gtest/gmock suite tutorials




### Feature proposals and reviews

For larger features and projects...
Provide template for proposals
Design reviewed and discussed at weekly meetings by TST

### CI testing framework
Every pull request and commit to master will be tested automatically -- unit tests and integration tests. Eventually, it would be nice if commits could be built, deployed to hardware in a test lab, and tested.
Can use Jenkins (used by weird/legacy stuff at G), TravisCI, CircleCI, etc.
Compliance testing (eventually part of Stratum)
Test infrastructure could be a big subproject
This could be leveraged for hardware integration testing



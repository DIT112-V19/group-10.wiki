Requirements:
1. (F) Continuous integration shall support the development of the code
2. (NF) The android code test coverage should be at least 20%

Implementation:

Travis CI system protects the master branch from code that does not build or fails the implemented unit tests. The test coverage is calculated by CodeCov system each time a pull request is created or updated.
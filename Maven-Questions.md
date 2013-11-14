There are three lifecycle phases:

- clean
- default
- site

And within each lifecylcle, there are multiple phases.

- clean
  - pre-clean
  - clean
  - post-clean
- default
  - validate
  - initialize
  - ...
  - compile
  - ...
  - test-compile
  - ...
  - test
  - ...
  - package
  - ...
  - integration-test
  - ...
  - verify
  - install
  - deploy
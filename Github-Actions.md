This project has ```ci/cd.yml``` & ```playwright.yml``` that are executed on push & pull request.

### ci/cd.yml
Installs, Load environment variables, Builds & Runs Unit/Integration Tests


### playwright.yml
Runs the e2e test

### Actions secrets and variables
Is available in the repository inside the section ```secrets and variables``` then ```Actions```.

This is one option to be able to use variables trough Github Actions.
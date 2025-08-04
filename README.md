# Githu-action-and-CI-CD-course-project-YAML

## 1. YAML syntax for workflow:
* YAML is a human readable serialization standard use for configuration of files.
* Key concept: Indetation, key-value pairs, and lists.
* Example:
  ~~~~
    name: Example Workflow
    on: [push]
    ~~~~

   ## 2. Workflow Structure and components: 
   * Workflow file: Located in .github/workflow directory e.g main,yml
   * Jobs: Define task like building, testing, deploying.
   * Steps: individual task within a job
   * Actions: reusable units of code within steps.
   * Events: triggers for workflow e.g push and pull request.
   * Runners: the server where the job runs e.g ubuntu-latest.

## IMPLEMENTING CONTINUOUS INTEGRATION:
### BUILDING AND TESTING CODE
### Setting up build job:
1. Defining the build job:
   * In github Action workflow file e.g (.github/workflow/main.yml), start by defining a job named `build`
   * This job is responsible for building your code.

~~~~
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
    # Steps will be defined next
~~~~
2. Adding build steps: 
* Each step in the job perfoms a specific task.

* Here we add three steps: Checkout the code, installing dependencies, and running the build script.

~~~~
steps:
- uses: actions/checkout@v2
  # 'actions/checkout@v2' is a pre-made action that checks out your repository under $GITHUB_WORKSPACE, so your workflow can access it.

- name: Install dependencies
  run: npm install
  # 'npm install' installs the dependencies defined in your project's 'package.json' file.

- name: Build
  run: npm run build
  # 'npm run build' runs the build script defined in your 'package.json'. This is typically used for compiling or preparing your code for deployment.
~~~~


### Running test in the workflow:
1. Adding test steps
   * After the build step, include steps to execute your work script.
   * This ensure that your code is not only built but passes the test.

  ~~~~
- name: Run tests
  run: npm test
  # 'npm test' runs the test script defined in your 'package.json'. It's crucial for ensuring that your code works as expected before deployment.
  ~~~~ 

  ## ADDITIONAL YAML CONCEPTS IN GITHUB ACTIONS:
  1. Using Environment Variables
   * Environment variables can be defined at the workflow, job or step level.
   * The allow you to dynamically pss configuration and settings.

~~~~
env:
  CUSTOM_VAR: value
  # Define an environment variable 'CUSTOM_VAR' at the workflow level.

jobs:
  example:
    runs-on: ubuntu-latest
    steps:
    - name: Use environment variable
      run: echo $CUSTOM_VAR
      # Access 'CUSTOM_VAR' in a step.
~~~~  

2. Working with secrets:
   * secrets are encrypted variables set in your Github repository settings
   * Ideal for storing sensitive data like access tokens, password, e.t.c
~~~~
jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
    - name: Use secret
      run: |
        echo "Access Token: ${{" secrets.ACCESS_TOKEN "}}"
        # Use 'ACCESS_TOKEN' secret defined in the repository settings.
~~~~

3. Conditional execution:
   * You can control when job, steps and workflow run base on conditions.
~~~~
jobs:
  conditional-job:
    runs-on: ubuntu-latest
    if: github.event_name == 'push' && github.ref == 'refs/heads/main'
    # The job runs only for push events to the 'main' branch.
    steps:
    - uses: actions/checkout@v2
~~~~

4. Using output and inputs between steps:
   * Share data between steps in a job using output.
~~~~
jobs:
  example:
    runs-on: ubuntu-latest
    steps:
    - id: step-one
      run: echo "::set-output name=value::$(echo hello)"
      # Set an output named 'value' in 'step-one'.
    - id: step-two
      run: |
        echo "Received value from previous step: ${{" steps.step-one.outputs.value "}}"
        # Access the output of 'step-one' in 'step-two'.
~~~~

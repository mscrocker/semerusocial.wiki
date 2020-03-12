# CI/CD

This project will implement a CI/CD workflow using a Jenkins server, and defining a set of pipelines inside of the Jenkinsfile folder of the root folder.

In this section you can check all the pipelines that have been defined for the CI/CD of this project.

## Development pipeline

This pipeline is defined in the development_pipeline Jenkinsfile. It's goal is to give easy feedback to the developers who are working in new features, by validating, compiling, running unitary tests, and packaging the project. In order to implement this pipeline, the next phases have been defined:

### Validate Phase

Here the code is checked for syntax errors, missing files, and style errors.

* Input: The source code of the project
* Output: The source code of the project validated


### Compile Phase

Here the code gets compiled.

* Input: The source code of the project validated
* Output: The compiled code of the project

### Test Phase

Here the unit tests of the code are run.

* Input: Both the source code of the project validated and the compiled code
* Output: Both the source code and the compiled code of the project unit tested

### Package Phase

Here the code gets packaged into "war" files.

* Input: Both the source code and the compiled code of the project unit tested
* Output: Two artifacts:
    * backend artifact
    * frontend artifact

## Test pipeline

This pipeline is aimed to monitor the project's health. It will be run in every commit that is made to the master branch, and, in order to supply that health information, it will run tests in a much more intensive way. In this pipeline, integration tests will be run with the two different databases configuration that are available to use. Also, benchmarks will get executed so a performance indicator can be given to the repository owner. In order to have this needs covered, these stages will be called:

### Verify Phase

Here, the next maven commands will be run in parallel:

* verify -P h2: The integration tests are run with the h2 database
* verify -P mysql: The integration tests are run with the mysql database

The stage has these input and outputs:

* Input: The source code of the project unit tested
* Output: The source code of the project tested at integration level

### Benchmark Phase

Here, the next maven command will be run:

* verify -P h2,benchmark: The benchmark is run

The stage has these input and outputs:
* Input: The source code of the project tested at integration level
* Output: The source code of the project benchmarked


## Deploy pipeline

This pipeline's goal is to implement the Continuous Delivery aspect of the CI/CD general spirit. It will be run in every commit that is made to the master branch, right after the test pipeline if it was succesfull (since any master commit should be deployable). This pipeline will package the resulting pipelines in order to easilly deploy it to an application container.

## Support pipeline

This is an auxiliary pipeline whose objective is to call the necessary pipelines that better fit each situation.



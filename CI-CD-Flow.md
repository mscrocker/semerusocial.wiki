# CI/CD

This project will implement a CI/CD workflow using a Jenkins server, and defining a set of pipelines inside of the Jenkinsfile folder of the root folder.

In this section you can check all the pipelines that have been defined for the CI/CD of this project.

## Development pipeline

This pipeline is defined in the development_pipeline Jenkinsfile. It's goal is to give easy feedback to the developers who are working in new features, by validating, compiling, running unitary tests, and packaging the project. In order to implement this pipeline, the maven phases that best match the given needs have been chosen:

* validate: Here the code is checked for syntax errors, missing files, and style errors.
* compile: Here the code gets compiled.
* test: Here the unit tests of the code are run.
* package: Here the code gets packaged into two "war" files: one for the backend, and another one for the frontend.

At this point, there is no need to test with different databases.

## Test pipeline

This pipeline is aimed to monitor the project's health. It will be run in every commit that is made to the master branch, and, in order to supply that health information, it will run tests in a much more intensive way. In this pipeline, integration tests will be run with the two different databases configuration that are available to use. Also, benchmarks will get executed so a performance indicator can be given to the repository owner. In order to have this needs covered, these maven phases will be called with the given profiles:

* verify -P h2 -> The integration tests are run with the h2 database
* verify -P mysql -> The integration tests are run with the mysql database
* verify -P h2,benchmark -> The benchmark is run

## Deploy pipeline

This pipeline's goal is to implement the Continuous Delivery aspect of the CI/CD general spirit. It will be run in every commit that is made to the master branch, right after the test pipeline if it was succesfull (since any master commit should be deployable). This pipeline will package the resulting pipelines in order to easilly deploy it to an application container.

## Support pipeline

This is an auxiliary pipeline whose objective is to call the necessary pipelines that better fit each situation.



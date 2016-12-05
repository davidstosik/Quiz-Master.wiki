# Continuous integration / Continuous deployment

With the help of Codeship, every push to Github triggers a build that will run the full test suite.

In addition, every push to master triggers a deploy on Heroku. This also includes building the API documentation and deploying it along the application.

Code coverage and application health are also monitored with Code Climate.

The badges at the top show the state of the master branch.


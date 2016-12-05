With the help of [Codeship](https://app.codeship.com/projects/187688), every push to Github triggers a build that will run the full test suite.

In addition, every push to the `master` branch triggers a deploy on [Heroku](https://dashboard.heroku.com/apps/quiz-master-ds). This also includes building the [[API documentation|API]] and deploying it along with the application.

Code coverage and application health are also monitored with [Code Climate](https://codeclimate.com/github/davidstosik/Quiz-Master).

The badges in the wiki's footer, and at the top of the [README file](https://github.com/davidstosik/Quiz-Master/blob/master/README.md) show the live state of the `master` branch.
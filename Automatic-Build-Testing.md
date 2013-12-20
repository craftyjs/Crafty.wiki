GitHub repositories support automatic build testing with the help of [Travis CI](https://travis-ci.org/). 

### What is Travis CI?
Travis CI is hooked into a repository as a service. Every time a new commit is made to the repository, Travis CI can automatically build the project and run any tests that are specified. Travis CI also has a central database where the service logs if the latest build of the repository passes the tests or not.

### How does Travis CI do this exactly?
It runs the command `npm test` from the root of the repository. The `npm test` script is defined in the `package.json` file, which in turn runs `grunt check`. See [[Building|Building]] for more info on what `grunt check` does.

### How can I, as a contributor, benefit from automatic build testing?
You can enable Travis CI for your fork of Crafty's repository. Each time you make a commit to your fork, Travis CI will test if your code passes all tests.   
When you submit a pull request to the original Crafty repository, Travis CI will append a status message to your pull request. This status message will indicate whether your commits passed the tests or not. 
The developers can then go ahead and merge your pull request, without fearing that your contribution may break the code.

### How do I enable Travis CI for my fork?
Follow [Step 1](http://about.travis-ci.org/docs/user/getting-started/#Step-one%3A-Sign-in) and [Step 2](http://about.travis-ci.org/docs/user/getting-started/#Step-two%3A-Activate-GitHub-Service-Hook). You can skip the rest of the steps, as the required `.travis.yml` file is already included in Crafty's repository.   
If you just make little changes to your code (e.g. you update the readme) and you do not want Travis to automatically test your commit, you can [skip a Travis build](http://about.travis-ci.org/docs/user/how-to-skip-a-build/#Not-All-Commits-Need-CI-Builds).
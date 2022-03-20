# Contributing

We welcome new contributions to `extJWNL` project. `extJWNL` is a fairly standard open source project and tries to follow good open source practices. If you want to fix a bug, update the documentation, implement or suggest a new feature or something else - please, feel free to do so if you can and reach out to us if you need help or have questions.

There are many ways to contribute. Lets list few options, starting from simple and easy ones to better ones: 

  * think of a change, ask for a change. 
  * think of a change, change what you like, use it yourself. 
  * think of a change, change what you like, share with others. in whatever form you like, wherever you like. 
  * think of a change, change what you like, share with others. let us know, we try to integrate your changes. 
  * think of a change, ask us, change what you like, share with others through the project.

There are many good open source practices documented online. Below are few pointers to get started.

## Documentation

For Javadoc and code comments read Oracle's [How to Write Doc Comments for the Javadoc Tool](https://www.oracle.com/technical-resources/articles/java/javadoc-tool.html) and pick up bits of common sense in [Atlassian Javadoc Standards](http://confluence.atlassian.com/display/CONF29/Javadoc+Standards).

## Code

Read Sun's [Code Conventions for the Java Programming Language](https://www.oracle.com/java/technologies/javase/codeconventions-contents.html) and [Google Java Style Guide](https://google.github.io/styleguide/javaguide.html).

### VCS

We use [Git](http://git-scm.com/) as our version control system. Choose the version for your OS in the [download section of Git site](http://git-scm.com/download).

We recommend that those working under Windows configure Git to ignore file permissions by issuing the following configuration command in the repository: 

`git config core.filemode false`

As a general recommendation we advise to make atomic well-commented commits: 

  * Atomic: Include in one commit all changes related to one logical change. For example, if you fix 2 bugs, include each one in a separate commit. 
  * Well-commented: For each commit write an explanatory message, which describes the changes you did at a high level, higher than 'diff' will show. For example, writing "refactoring" is too obscure, this will require looking in the diff; writing "changed variable a to b, supported interface c in class d and e" is better, but does not describe what is changed at a high level; while "improved standard collections framework support in D and E: changed variable a type to b, supported interface C in class D and E" is even better, because it contains high level change information (before :) as well as lower level details (after :). 

### IDE

There are some good IDEs available out there, such as [IDEA](http://www.jetbrains.com/idea/) and [Eclipse](http://www.eclipse.org/). 

### Development

We adopt the standard pull request flow: fork, change what you like in a separate branch, submit a pull request. See more in [Github Docs - About pull requests](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-pull-requests).
> Code quality has a practical impact on both your agility and the cost of development. You can’t change buggy code fast enough to be truly agile. Existing bugs can easily increase dev costs (and time) by 10x. You can't afford not to fix them.<br>― <cite>Allen Holub</cite>

## Abstraction ##

> Premature optimization is the root of all evil.<br>― <cite>Donald Knuth</cite>

Don't abstract when you don't have to. Often causes pain, results in bloated code and fewer developers understand what is going on. Write tests instead so that you can safely [refactor](https://martinfowler.com/bliki/DefinitionOfRefactoring.html) when really needed.

Remember: Duplication is far cheaper than the wrong abstraction.

## Refactoring ##

We encourage all contributors to refactor whenever they see a specific issue and they are working on related code anyways (so that you can validate if your changes are helpful). This way, there is no need for extra refactoring tickets or epics.

Remember: Ugly code is not a problem as long as there are tests, there are no security issues and you can easily refactor later. Nobody needs beautiful code that doesn't work.

## Going Fast ##
> Feel free to think ahead, just don't code ahead. But also, don't feel the need to decide so many details ahead. Learn enough to get started and build only what you need.<br>— <cite>J. B. Rainsberger</cite>

Remember: You have to go slow before you can go fast. Keep it simple. Done is better than perfect. Be pragmatic. Stay focused.

## Test Coverage [![Test Coverage](https://codecov.io/gh/symlex/symlex-core/branch/master/graph/badge.svg)](https://codecov.io/gh/symlex/symlex-core) ##
[Test coverage](https://martinfowler.com/bliki/TestCoverage.html) is a useful tool for finding untested parts of our codebase. Test coverage is of little use as a numeric statement of how good our tests are.

A coverage log file is automatically created by PHPUnit and sent to [Codecov](https://codecov.io/gh/symlex/symlex-core) every time our project was successfully built and tested on [Travis CI](https://travis-ci.org/symlex/symlex-core). Codecov provides a beautiful UI for displaying coverage reports and renders a badge showing the current test coverage. Custom settings for our report are located in [codecov.yml](https://github.com/symlex/symlex-core/blob/master/codecov.yml). For example, `range: 50..90` means the badge will be green if coverage is >= 90% and red if it is <= 50%.

Remember: We strive for complete test coverage. Code that cannot be tested is flawed.

Next: **[[Documentation]]**

[[Back to Getting Started|Getting Started]]
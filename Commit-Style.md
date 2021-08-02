The following guidelines should be followed for helpful commits.

# Commit changed files together
If a change is made in one file also required changes in another file, commit them together. For example, if a change is made in `matrix.h` that also required changing `matrix.c`, such as adding a new function, commit them together. However, if an algorithm was changed in one file and only code cleanup was done in another, commit them separately.

# Only change one thing at a time
Make sure each commit only include ones change at a time. It makes it easier to understand what was changed in regards to actual functional changes and simple code cleanup.

# Make the commit messages helpful
Because commit messages are the first thing people look at, it is important to make the commit messages useful and clear while also being as brief as possible. The point is to explain what was changed as clearly as possible without explaining something that can be found by simply reading the code.

In addition to this, the following prefixes should be used for every commit message:
* :bug: `:bug:`:  Bug fix
* :sparkles: `:sparkles:`:  New features
* :wrench: `:wrench:`:  Internal changes (i.e., algorithms) that don't change the programming interface
* :books: `:books:`:  Documentation changes
* :triangular_ruler: `:triangular_ruler:`:  Code cleanup
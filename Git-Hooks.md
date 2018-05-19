This doc will explain what a git hook is and how to set up a `pre-commit` hook.

# What is this?

A hook is a command or script to run at a defined point in time of issuing a git command.

A `pre-commit` hook is a script executed when the user is issuing the command `git commit`

The commit will succeed if the script executes successfully (exits with status code 0).


# Why, though?

It's a good idea to run linters and other neat tools that confirms your code works before it gets commited.

Once your PR is up you can be sure travis won't complain about linting because you will never forget to flake8!


# How do I even?

When you `git clone` one of our repos, a hidden folder called `.git` will be created in the folder it clones into. Create a new file called `pre-commit` at this location: `.git/hooks/`

Add the command to run flake8 in the file


## Windows
> For windows git requires the #!/bin/sh though it technically is ignored on windows

```bash
#!/bin/sh
echo "-- Linting code with flake8 --"
cmd //C "C:\Program Files\Python36\Scripts\flake8.exe"
```

## Linux / Darwin

### Just flake8 it.
```bash
#!/bin/bash
echo "-- Linting code with flake8 --"
flake8
```
### Flake8 & Dependency lock

```bash
#!/bin/bash

# Locking dependencies before a commit speeds things up in the build process.

echo "Searching for pipenv and Pipfile"

if [ -f Pipfile ] && hash pipenv 2>/dev/null; then
    echo "Detected pipenv... locking dependencies, CTRL+C to skip dependency locking."
    pipenv lock 2> /dev/null
    git add Pipfile.lock 2&> /dev/null # Add the new changes
else
    echo "Could not find pipenv and/or Pipfile. Not locking deps."
fi


echo "Linting code using flake8..."
flake8

```

# Extra credit

if you feel bold, you can set up the unit testing to run as a pre-push hook!

See the unit testing documentation on how to run tests, good luck!

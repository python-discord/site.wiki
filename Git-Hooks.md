This doc will explain what a git hook is and how to set up a pre-commit hook.

# What is this?

A hook is a command or script to run at a defined point in time of issuing a git command.

a pre-commit hook is a script executed when the user is issuing the command `git commit`

The commit will succeed if the script executes successfully (exits with status code 0).

# Why, though?

It's a good idea to run linters and other neat tools that confirms your code works before it gets commited.

Once your PR is up you can be sure travis won't complain about linting because you will never forget to flake8!

# How do I even?

at the root of the project and make the pre-commit file here: `.git/hooks/pre-commit`

Add the command to run flake8 in the file


## Windows
> For windows git requires the #!/bin/sh though it technically is ignored on windows

```bash
#!/bin/sh
echo "flake8'ing"
cmd //C "C:\Program Files\Python36\Scripts\flake8.exe"
```

## Linux / Darwin
```bash
#!/bin/bash
echo "flake8'ing"
flake8
```

The `echo` is of course entirely optional!

# Extra credit

if you feel bold, you can set up the unit testing to run as a pre-push hook!

See the unit testing documentation on how to run tests, good luck!

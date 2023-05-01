# Variables

## Special Variables

- $0 - The name of the Bash script.
- $1 - $9 - The first 9 arguments to the Bash script. (As mentioned above.)
- $# - How many arguments were passed to the Bash script.
- $@ - All the arguments supplied to the Bash script.
- $? - The exit status of the most recently run process.
- $$ - The process ID of the current script.
- $USER - The username of the user running the script.
- $HOSTNAME - The hostname of the machine the script is running on.
- $SECONDS - The number of seconds since the script was started.
- $RANDOM - Returns a different random number each time is it referred to.
- $LINENO - Returns the current line number in the Bash script.

## Use

- $1, $2, ...
- The first, second, etc command line arguments to the script.
-
- variable=value
- To set a value for a variable. Remember, no spaces on either side of =
- Quotes " '
- Double will do variable substitution, single will not.
- variable=$( command )
- Save the output of a command into a variable
- export var1
- Make the variable var1 available to child processes.

# Std In and Out

## use a string put int script that needs a user response

```bash
export GH_TOKEN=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;
act=$(gh auth status -t >>(tee -a) 2>&1 | sed -n 's/.*Token: //p');
if [[ "$act" == *"$GH_TOKEN"* ]]
then echo $GH_TOKEN | gh auth login --with-token;  
```

## use output from a script to set a variable

> tee can be used to create a file from output
> here i take the out put pipe that and error output

```shell
 2 >&1 piped into stnd out
```

>  File descriptor 1 is the standard output (stdout).
>  File descriptor 2 is the standard error (stderr).
> 2> redirects stderr to an (unspecified) file.
> &1 redirects stderr to stdout.```

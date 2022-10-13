## use a string put int script that needs a user response
```bash
export GH_TOKEN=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;
act=$(gh auth status -t >>(tee -a) 2>&1 | sed -n 's/.*Token: //p');
if [[ "$act" == *"$GH_TOKEN"* ]]
then echo $GH_TOKEN | gh auth login --with-token;  
```

## use output from a script to set a variable
> tee can be used to create a file from output
> here i take the out put pipe that and error output which is 2 >&1 piped into stnd out
>> File descriptor 1 is the standard output (stdout).
>> File descriptor 2 is the standard error (stderr).
>>> 2> redirects stderr to an (unspecified) file.
>>> &1 redirects stderr to stdout.
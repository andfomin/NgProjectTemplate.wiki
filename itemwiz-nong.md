#### Message
It looks like Angular CLI is not installed globally.

#### Explanation
To double check that Angular CLI is installed globally on your machine, execute `ng --version` manually in a Command Prompt window.

You may sometimes see this warning, although you are pretty sure that Angular CLI is installed globally.
The template wizard executes the `ng --version` command and reads its output to make a decision. That command uses a third-party library to change the output text color, but the library doesn't support output redirection on Windows 7 and the command fails.

The dialog allows you to choose automatic installation if you know that this warning is false.



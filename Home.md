Welcome to the webproxy-jungle wiki!


## CGI for dynamic content
> CGI: Common Gateway Interface
- We can pass the variables for dynamic content using CGI Environment Variables.
- When server gets request for dynamic content, server forks a child process and then run CGI program in the context of the child.
- `setenv(variable name, overwrite)`: set the environmental variable. If overwrite is nonzero, value already existed will be changed.
- `Dup2(fd, STDOUT_FILENO)`: redirect child process's STDOUT_FILENO to fd (STDOUT_FILENO = fd)
- `Execve(const char *pathname, char *const argv[], char *const envp[])` : run executable object file (p.721, CSAPP)
    - argv: pointer for command-line arguments
    - envp: <a href="https://man7.org/linux/man-pages/man7/environ.7.html">environ</a>






## Q&A
### What's the difference between URI and URL?
> URL(Uniform Resource Locator)<br>
> URI(Uniform Resource Identifier)
- URL is subset of URI.
- URL specifies contains about the method(e.g. protocol) to be used and be used for web.




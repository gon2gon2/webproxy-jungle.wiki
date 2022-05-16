Welcome to the webproxy-jungle wiki!


## CGI for dynamic content
> CGI: Common Gateway Interface
- We can pass the variables for dynamic content using CGI Environment Variables.
- When server gets request for dynamic content, server forks a child process and then run CGI program in the context of the child.
- `setenv(variable name, overwrite)`: set the environmental variable. If overwrite is nonzero, value already existed will be changed.
- `Dup2(old, new)`: make old be the copy of new.



## Q&A
### What's the difference between URI and URL?
> URL(Uniform Resource Locator)<br>
> URI(Uniform Resource Identifier)
- URL is subset of URI.
- URL specifies contains about the method(e.g. protocol) to be used and be used for web.




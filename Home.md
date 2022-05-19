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


## Issues(Closed)
- [html이 렌더링되지 않고 태그가 그대로 나오는(plain text) 버그](https://github.com/gon2gon2/webproxy-jungle/issues/1)
- [다른 사람들에게선 `QUERY_STRING`이 나오지 않는데 나만 나오는 버그](https://github.com/gon2gon2/webproxy-jungle/issues/2)
- [자동채점 프로그램(driver.sh)이 프록시와 캐시를 채점 못하는 버그](https://github.com/gon2gon2/webproxy-jungle/issues/14)
- [`serve_dynamic`에 `HEADER` 요청을 했는데 `GET`처럼 오는 이유](https://github.com/gon2gon2/webproxy-jungle/issues/14)
## Issues(나중에 돌아볼 문제들)
- [Part 3. 캐싱](https://github.com/gon2gon2/webproxy-jungle/issues/11)
- [server에서 proxy에서 오는 요청만 응답하게 개선](https://github.com/gon2gon2/webproxy-jungle/issues/12)
- [재진입 가능성이란?](https://github.com/gon2gon2/webproxy-jungle/issues/16)
- [병렬로 덧셈하기](https://github.com/gon2gon2/webproxy-jungle/issues/15)
- [build http header 로직 이해](https://github.com/gon2gon2/webproxy-jungle/issues/13)
- [](https://github.com/gon2gon2/webproxy-jungle/issues/15)




## Q&A
### What's the difference between URI and URL?
> URL(Uniform Resource Locator)<br>
> URI(Uniform Resource Identifier)
- URL is subset of URI.
- URL specifies contains about the method(e.g. protocol) to be used and be used for web.

This guide covers a workaround to keep `urcli` running when it crashes and exits.

Recent changes to the Reviews API cause `urcli` to crash with error messages such as:
- `Error: getaddrinfo ENOTFOUND review-api.udacity.com review-api.udacity.com:443`
- `The API is returning the following error: "Error: socket hang up"`

This issue has not been fixed yet, so for the time being, you can create a "wrapper" runner for `urcli`
- ### Unix

Save it as `urcli_runner` in a directory which is included int your `$PATH`, then run `chmod +x urcli_runner` to give it executable permission.

```shell
#!/usr/bin/sh
while :
do
    urcli assign # or your regular urcli command
done
```
- ### Windows

Save the following lines as `urcli_runner.bat` and run from Command Prompt (Start>Run>cmd)

```batch
urcli assign
rem Or your regular urcli command
urcli_runner.bat
```

> Windows method does not work for me, although [this](https://superuser.com/a/678488) is how it should work.
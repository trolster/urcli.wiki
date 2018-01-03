This guide covers a workaround to keep `urcli` running if it crashes.

Recent changes to the Reviews API cause `urcli` to sometimes crash with error messages such as:
- `Error: getaddrinfo ENOTFOUND review-api.udacity.com review-api.udacity.com:443`
- `The API is returning the following error: "Error: socket hang up"`

This issue has not been fixed yet, so for the time being, you can create a "wrapper" runner for `urcli`
- ### Unix Systems (MacOS and Linux)

Save it as `urcli_runner` in your home directory, then run `chmod +x ~/urcli_runner` to give it executable permission.

```shell
#!/usr/bin/env sh
while :
do
    urcli assign all # or your regular urcli command
    sleep 60
done
```

To run the script, use the command `~/urcli_runner`.

To exit the script, use your normal urcli exit keyboard shortcuts, and then press CTRL-C to exit the `urcli_runner` script.

- ### Windows Systems

Save it as `urcli_runner.bat` in your Desktop (or any other folder that you like!).

```
:loop

urcli assign # or your regular urcli command

timeout /t 30 /nobreak

goto loop
```

To run the script, please double-click on `urcli_runner.bat` batch file.

To exit the script, use your normal urcli exit keyboard shortcuts, and then press CTRL-C to exit the `urcli_runner.bat` script.
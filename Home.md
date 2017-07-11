`urcli` is a Command Line Interface, created by/for Udacity reviewers, and used for interacting with the [Udacity Reviews API](https://review.udacity.com/api-doc/index.html).

It's created by [Mikkel Trolle Larsen](https://github.com/trolster), and is maintained by [Gustavo Bragança](https://github.com/gabraganca) and [Mikkel Trolle Larsen](https://github.com/trolster).

## What's new in v4?

Version 4 of the software (version 3 was skipped over) is mainly a quality-of-life upgrade. And it's meant to make it easier for new reviewers to get started with. In particular it now includes executable versions of urcli (see below).

There are also a few changes to the way both the `revenue` and the `assign` commands work under the hood. And the main advantage is that `assign` now updates every 5 minutes instead of every 55 minutes. That means a lot less chance of losing your place in the queue because of network issues.

Lastly it introduces the ability to run scripts when you open a review through the UI. It's still a bit experimental, but it works.

## Executables

If you don't know how to use Node and npm, you can use the [executables](https://github.com/trolster/urcli/tree/master/executables) instead. The executables do not have any requirements beyond the terminal (they do not require Node or npm). The only difference in terms of usage is that you have to write the name of the executable rather than "urcli". So the `assign` command on a mac would look like this in the terminal:

```
cd path/to/executable
./urcli-macos assign all
```

Basically you are just replacing the text "urcli" with "./urcli-macos" for all your commands. And if you rename the executable to "urcli" the command becomes `./urcli assign all`. So practically no difference.

The executables do not require an install step.

The executables are all version 4.0.8 of urcli as of 2017-07-11.
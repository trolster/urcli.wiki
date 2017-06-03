Disclaimer: The people who create and maintain `urcli` don't work for Udacity and no one from Udacity is working on `urcli`. `urcli` is free and open source software, made for free by reviewers just like you.

## How does the queue system work?

First of all, there is not one queue but a queue for each project type. And every time you get a review assigned, you get kicked out of _all_ queues you were in. This important to understand. You do _not_ keep you place in other queues when you get a submission assigned, you get kicked from all queues.

So the main objective of scripts like `urcli` is to automate the process of getting back into the queues once you've got a submission assigned. And if your position doesn't change after an assignment, it's because you were last in the queue already (or, in the case where you keep first place, you are the only one in the queue).

The other important thing that `urcli` does is keep you in the queue once you are there. If your request for submissions isn't updated it gets deleted after an hour. So `urcli` will refresh your request for you every 5 minutes, so you don't get kicked out of the queues you are in. `urcli` keeps your request refreshed for as long as it runs.

## I got kicked back in the queue without getting a submission assigned! What gives?

`urcli` doesn't tamper with the queue information. In other words, the information you see is what is returned from the API. So if you get bumped back in the queue, without receiving a submission, it could be caused by one of two things:
1. You lost your internet connection for more than 55 minutes and it caused `urcli` to be unable to refresh your request.
2. The API has a bug or someone at Udacity is messing with the queue positions..

If you haven't had any Internet connectivity problems, it's probably worth it to report it as a bug.

## `urcli` is untested and unofficial. Why doesn't Udacity have an official program for reviewers to use?

`urcli` is definitely not untested. It runs on all platforms largely without issue. But it's true that it's not an official program and that Udacity has no hand in how it's made or where it's going. If it's you complaint that Udacity should be making an official program themselves, you really need to take it up with Udacity.

That being said, we agree! Udacity should make an awesome official app that works as well or better than `urcli`. It was never the intention of `urcli` to become the de facto official program for reviewers, it just kind of happened.
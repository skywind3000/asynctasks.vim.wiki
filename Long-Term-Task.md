When there are tasks running for hours, here are some tips for you.

## Enable Notification

```ini
[.test-help]
...
notify=echo
```

And you will receive a notification in your command line when the job finished:

![](https://skywind3000.github.io/images/p/asynctasks/long-1.png)

## Silent Quickfix

You can prevent quickfix open by:

```ini
[xxx]
...
silent=1
```

If there is a silent=1 in your task, quickfix window will not open automatically no matter g:asyncrun_open is set or not.
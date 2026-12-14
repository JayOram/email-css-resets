# Old Non-CSS resets / normalise
Old HTML code to normalise and reset email client behaviour that isn't required any more.

## Intro
Similar to the old CSS resets file - the aim of this file is to list the now not needed HTML resets/code that has historically been included in email code.

These have been tested, but whenever you are removing code, make sure you test your emails to make sure nothing untoward happens - if it does, drop an issue here!

All code to be removed has a date when tested and a note for which email client version needed it. For example: 

The below meta element was needed for Apple Mail 10 - due to it adding an earlier version of the dark mode spec. As of October 2019 Apple no longer support macOS 10.12 Sierra which Apple Mail shipped with.

```<meta content="light dark" name="supported-color-schemes">```


## Code

*Viewport initial-scale=1.0*

The below meta tag helps set up the viewport for your email. 

```<meta name="viewport" content="width=device-width, initial-scale=1.0 ">```

`initial-scale=1.0` is no longer needed, as initially found by [Manuel Matuzović](https://matuzo.at/blog/2026/html-boilerplate#viewport-essential)

The meta tag now only needs:

```<meta name="viewport" content="width=device-width">```
   




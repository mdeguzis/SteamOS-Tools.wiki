# About

Unofficial GOG downloader.

# Usage

To use lgogdownloader, you must first login:

```
lgogdownloader --login
```

This will create a cookies file in `~/.config/lgogdownlaoder`. If it does not, see the troubleshooting section.

Once you are logged in, you can issue other commands, such as listing your games. For a complete list, see [here](http://sprunge.us/cKIA) or see `man lgogdownloader`.

```
lgogdownloader --list
```

# Common issues

## HTTP Login Failed

>Login form contains reCAPTCHA. Login with browser and export cookies to ...

**Resolution**

Too many login attempts can prompt a [reCAPTCHA](https://www.google.com/recaptcha) challenge, which the downloader cannot handle. Wait 1 hour minutes and try again. This was confirmed via GOG support. In extreme cases, the timeout can be 24 hours. If you do not want to wait, do as told and export your cookies file to the specified directory. 

# Exporting cookies

If you need to export cookies, check one of the available entries below.

## Chrome

This can be done manually, but is far easier with the popular Chrome Extension ["Cookies.txt export"] (https://chrome.google.com/webstore/detail/cookietxt-export/lopabhfecdfhgogdbojmaicoicjekelh?hl=en).

## Chrome (Android)

This is not an easy task, but it [can be done](http://note.taable.com/post/15FC/forum.xda-developers.com/general/general/how-export-cookies-android-chrome-t3376277).

## Firefox
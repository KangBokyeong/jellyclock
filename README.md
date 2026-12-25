# Jellyclock

A flip clock made of glass for your Mac desktop. Free, with no account, no ads and no data collected.

[한국어](README.ko.md)

![Jellyclock on a dark aurora wallpaper](images/en-01.jpg)

## Features

- **Glass you make your own:** light, dark or any color, with adjustable transparency and corners, four fonts and any text color
- **Widget Mode:** the clock sits on the desktop, behind your other windows
- **Lock Position** and **Open at Login**
- **Focus timer:** 25-minute focus with 5-minute breaks, or 50 with 10, with the time left in the menu bar
- English and Korean

![Customize window](images/en-03.jpg)
![Focus timer](images/en-05.jpg)

## Requirements

macOS 14 or later, on Apple silicon or Intel. The glass looks its best on macOS 26 or later; earlier versions show a frosted look. It has not been tried on a real Intel Mac yet.

## Install

1. Download `Jellyclock-1.0.zip` from [**Releases**](https://github.com/KangBokyeong/jellyclock/releases/latest) and double-click it to unzip.
2. Move **Jellyclock** to your **Applications** folder.
3. Open it. macOS will say it could not check the app, because Jellyclock is **not notarized by Apple** (that needs a paid developer membership). Close the message without moving the app to the Trash.
4. Open **System Settings > Privacy & Security**, scroll down to **Security**, and click **Open Anyway** next to Jellyclock. The button is there for about an hour after you try to open the app.
5. Confirm with your login password. You only need to do this once for each version.

Only do this if you trust where you got the file. To check that your download is the one published here, compare the result of this command with the checksum on the release page:

```
shasum -a 256 ~/Downloads/Jellyclock-1.0.zip
```

## Use

Right-click the clock to open its menu. **Customize…** changes the look, and **Focus Timer** starts a focus session. Notifications are requested the first time you start one.

## Privacy

Jellyclock makes no network connections. Your settings stay on your Mac.

## Uninstall

Turn off **Open at Login** if you use it, choose **Quit Jellyclock**, and move the app to the Trash.

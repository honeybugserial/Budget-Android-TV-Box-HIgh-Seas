<p align="center">
  <a href="https://raw.githubusercontent.com/honeybugserial/Budget-Android-TV-Box-HIgh-Seas/refs/heads/main/sail-clean.png">
    <img src="https://raw.githubusercontent.com/honeybugserial/Budget-Android-TV-Box-HIgh-Seas/refs/heads/main/sail-clean.png" alt="Robot pirate captain sailing through a digital ocean" width="672">
  </a>
</p>

# Android TV Box - A budget high seas setup.

### Updated Dec 2026

---

TL;DR

Do these things:

You want to subscribe to duck media for a Silo share
- https://shop.iduck.xyz

Then you want to buy a subscription on TREX for live IPTV
- https://www.zusott.com/pricing

Install these apks:

Silo
https://siloserver.org/download

IPVIO
https://github.com/Emrodev/IPVIO-Stream

Projectivy Launcher
https://github.com/honeybugserial/Budget-Android-TV-Box-HIgh-Seas/tree/main#apks-and-other-links

Good TV Apps
https://github.com/honeybugserial/Budget-Android-TV-Box-HIgh-Seas/tree/main#apks-and-other-links

You now have good medias to watch.

---

## Silo: Duck Media

Duck Media is still by far the best provider I've found for media server
shares. I've used it in my setup for over a year, and the service is about as
rock solid as it gets.

The worst I have experienced has been small interruption or minor account issue here and 
there, but it's extremely rare for content to go down. When something has gone wrong, it
was fixed quickly, and support has always replied reasonably promptly with clear help.

> **Update, December 2026:** Duck Media has moved away from Emby shares
> entirely and now offers Silo, Jellyfin, and Plex. I hadn't heard of Silo before
> the switch, but the stock Silo client app on Android TV has worked great for
> me. I personally do not like plex that much anymore. Aside from not being
free, it just seems clunky.

- https://shop.iduck.xyz/

## IPTV:

### Ordering
After trying a few options, I finally found the best place to order IPTV
through. The rates are much, much cheaper than anywhere else I've looked. I
suspect that's because it's effectively buying direct instead of going through
a reseller, but I can't confirm that.

As an added bonus, everything runs through a single account, and it's easy to
switch to another provider if one isn't working out. There are 18 providers to
choose from in total.

- https://www.zusott.com/

### TREX Provider
I had seen TRex recommended a number of times, so it was the first IPTV service
Been using it several months at this point, nothing to really complain about.
The VOD service that is included works much better than I had expected it to.
However, the qualities of these are not nearly as good as using a emby/plex/silo
type share. VOD is typically 720p with strero audio. 

https://zusott.com/blog/best-trex-iptv-subscription-provider

## IPTV Client: IPVIO Stream

[IPVIO Stream](https://github.com/Emrodev/IPVIO-Stream) is the **best** IPTV
client I have found. It's free, open source, highly customizable, and has been
rock solid for me.

My favorite feature is how it handles setup. When you add a playlist, it creates
a local web page that you can open on your phone or computer. You fill in all
your information there instead of trying to type everything with a remote and an
on-screen keyboard.

## Devices

### Boxes

| Device | RAM / Storage | Network | Dolby Vision | Price |
| ------ | ------------- | ------- | ------------ | ----- |
| [Onn 4K Pro (2026)](https://www.walmart.com/ip/4K-PRO-STREAMING/18382213962) | 3GB / 32GB | Wi-Fi 6, Ethernet | Yes | $59.98 |
| [Homatics Box R 4K Plus](https://www.homatics.com/products/box-r-4k-plus) | 4GB / 32GB | Wi-Fi 6, Gigabit Ethernet | Yes | $149.99 |

### Sticks and Dongles

| Device | RAM / Storage | Network | Dolby Vision | Price |
| ------ | ------------- | ------- | ------------ | ----- |
| [Onn 4K TV Stick (2026)](https://www.walmart.com/ip/onn-4K-Streaming-Device-Google-TV-Gemini-NEW-2026-Model-Fast-Streaming-Ultra-HD-8GB-Storage-2GB-RAM-Remote-Voice-Control-U-S-Compatible/18355665352) | 2GB / 8GB | Wi-Fi 5 | Not listed | Check link |
| [Homatics Dongle G 4K](https://www.homatics.com/pages/homatics-dongle-g-4k) | 2GB / 8GB or 32GB | Ethernet, Wi-Fi not listed | Not listed | Not listed |

*Specs come from the product pages. Prices were checked in late 2026 and may
change.*


## Latest budget setup
[Onn 4k Tv Stick](https://www.walmart.com/ip/onn-4K-Streaming-Device-Google-TV-Gemini-NEW-2026-Model-Fast-Streaming-Ultra-HD-8GB-Storage-2GB-RAM-Remote-Voice-Control-U-S-Compatible/18355665352) - $49.98


| Service           | 3 months   | Per month        |
| ----------------- | ---------- | ---------------- |
| Duck Media (Silo) | $28.50     | $9.50            |
| TRex (IPTV)       | $11.00     | about $3.67      |
| **Total**         | **$39.50** | **about $13.17** |

*Prices as of December 2026.*

Total: $89.48

All in less than $100 for an android tv device with 3 months of service for both IPTV and on-demnds style movies & tv shows etc. Not too shabby.

---

# APKs and Other Links

## Media Server Clients

| App      | Platforms            | Links                                                                                                               |
| -------- | -------------------- | ------------------------------------------------------------------------------------------------------------------- |
| Moonfin  | Android TV, Apple TV | [GitHub](https://github.com/Moonfin-Client/)                                                                        |
| Wholphin | Android              | [GitHub](https://github.com/damontecres/Wholphin)                                                                   |
| Jellyfin | Multiple             | [Client downloads](https://jellyfin.org/downloads/clients/) · [Server GitHub](https://github.com/jellyfin/jellyfin) |
| Silo     | Android TV, Apple TV | [Downloads](https://siloserver.org/download)                                                                        |

## IPTV Players

| App          | Platforms                       | Links                                             |
| ------------ | ------------------------------- | ------------------------------------------------- |
| IPVIO Stream | Android TV, Google TV, Fire TV  | [GitHub](https://github.com/Emrodev/IPVIO-Stream) |
| iptvX        | Android, Android TV, Apple tvOS | [Website](https://iptvx.app/)                     |

## Android TV Apps

| App                 | What it does                    | Links                                                  |
| ------------------- | ------------------------------- | ------------------------------------------------------ |
| TV Bro              | Web browser made for TV remotes | [GitHub](https://github.com/truefedex/tv-bro)          |
| SmartTube           | Alternative YouTube client      | [GitHub](https://github.com/yuliskov/smarttube)        |
| TizenTube Cobalt    | Alternative YouTube client      | [GitHub](https://github.com/reisxd/TizenTubeCobalt)    |

## Totally Not Mod APKs or anything pirated.

Projectivy Launcher [FileCR](https://filecr.com/android/projectivy-launcher/)

Lots of TV Apps     [Github](https://github.com/Haiq6/LamBassV2N.github.io)

## APK Tools

| App                 | What it does           | Links                                                                          |
| ------------------- | ---------------------- | ------------------------------------------------------------------------------ |
| Universal Installer | Installs app packages  | [F-Droid](https://f-droid.org/packages/app.pwhs.universalinstaller/)           |
| App Manager         | Manages installed apps | [F-Droid](https://f-droid.org/en/packages/io.github.muntashirakon.AppManager/) |

## Online Tools

- [StreamCheck Finder](https://streamcheck.pro/finder)







[![Hits](https://hits.sh/github.com/honeybugserial/Budget-Android-TV-Box-HIgh-Seas.svg)](https://hits.sh/github.com/honeybugserial/Budget-Android-TV-Box-HIgh-Seas/)

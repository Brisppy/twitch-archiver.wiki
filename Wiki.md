## Table of Contents
  * [Configuration Files](#configuration-files)
    * [Authentication Token Storage](#authentication-token-storage)
  * [How files are stored](#how-files-are-stored)
  * [Real-time Archiver](#real-time-archiver)
  * [OAuth Token](#oauth-token)
  * [Watch Mode](#watch-mode)
  * [Error Notifications](#error-notifications)
  * [Running twitch-archiver as a Service](#running-twitch-archiver-as-a-service)
    * [Systemd Service Setup](#systemd-service-setup)
  * [Environment Variables](#environment-variables)
  * [Notes](#notes)
  * [Planned Features](#planned-features)
  * [Why?](#why)

## Configuration Files
By default, configuration files are stored in `$HOME/.config/twitch-archiver`

This holds the config file (config.ini), VOD database used when archiving channels (vods.db), and is where lock files are stored to prevent multiple instances of TA from overwriting each other.

        CONFIG_DIR ─┬─ config.ini
                    │
                    ├─ vods.db
                    │
                    └─ .lock.xxxxxxx

### Authentication Token Storage

Authentication tokens are stored in this file, the contents will be empty unless you supply the script with the relevant argument(s) which will then be saved to this file. Here's what an empty file will look like:
```
[settings]
pushbullet_key =
oauth_token =
discord_webhook =
```

You can view the stored configuration by supplying `--show-config` when you run the script, or edit the file manually - the default location being `$HOME/.config/twitch-archiver/config.ini`, where `$HOME` is your user directory.

These authentication parameters are loaded into TA **first**, but will be overwritten if you pass different authentication parameters to the script when running it.

*Note: the configuration file will be created the first time you use TA.*

## How files are stored
VODs are downloaded to the specified directory. If downloading a channel, an individual folder will be created for that specific channel.
When supplying just VOD ID(s), the vod is downloaded to a folder inside the supplied directory.

        DIRECTORY ─┬─ CHANNEL_a ─┬─ VOD_a ─┬─ vod.mp4
                   │             │         ├─ vod.json
                   │             │         ├─ verbose_chat.json
                   │             │         ├─ readable_chat.log
                   │             │         └─ thumbnail.jpg
                   │             │
                   │             └─ VOD_b ─── *
                   │
                   ├─ CHANNEL_b ─┬─ VOD_c ─── *
                   │             │
                   │             └─ VOD_d ─── *
                   │
                   ├─ VOD_e ─┬─ vod.mp4
                   │         ├─ vod.json
                   │         ├─ verbose_chat.json
                   │         ├─ readable_chat.log
                   │         └─ thumbnail.jpg
                   │
                   └─ VOD_f ─── *

## Real-time Archiver
Currently, there are two methods for grabbing live streams. Either by downloading the VOD which Twitch creates (which is behind the stream by ~5 minutes), or by grabbing the stream data itself like your browser does.

In order to grab all stream data up until the point a stream is deleted Twitch-Archiver can use both methods simultaneously.
By default, this real-time archiving is **not enabled** as it can require frequent user intervention for some streamers.

The real-time archiver works *most* of the time, but I would not recommend using real-time archiving if:
  * The streamer uses mid-roll ads.
  * The streamer separates their audio (such as music) onto a separate track which Twitch doesn't archive.

On exception to this is if you have Twitch Turbo, or are subscribed to the channel in which case see the [OAuth Token](#oauth-token) section for how to use these.

If you do use the real-time archiver and encounter a VOD which complains about the VOD length being outside the acceptable range you will either need to delete the `parts` directory and re-download if the VOD is still available on Twitch, or create a file named `.ignorelength` inside of the VOD folder containing `parts`, `merged.ts` and `vod.mp4` for that particular VOD which will bypass VOD length verification.

## OAuth Token
In order for Twitch to honour Twitch Turbo or channel Subscriptions you will need to retrieve your OAuth token from your browser and pass it to Twitch Archiver with the `--oauth-token` argument or associated Environment Variable. This will prevent both pre-roll and mid-roll ads from creating gaps in the stream archive as long as your subscription is active.
You will need to be logged in on the account to get this token.

1. Open the developer controls in your browser (F12) and open the 'Network' panel.
2. Navigate to any twitch channel.
3. Search for 'gql' in the search bar.
4. Click on one of the results.
5. Grab the value after `OAuth` in the 'Authorization' header. This is the token you pass to Twitch Archiver. In the case of the below screenshot, the token you would provide is `abcdefghijklmnopqrstuvwxyz1234`.

![Screenshot of the dev console showing the location of the Authorization header.](https://i.imgur.com/hdYsdAw.png)

## Watch Mode
Watch mode can be used by adding the `-w` argument, repeatedly checking every 10 seconds for new VODs.

My recommendation is to set up a systemd service to manage the starting / restarting of twitch-archiver, see [Systemd Service Setup](#systemd-service-setup) for how this can be done.

## Error Notifications
If you would like to be notified when a VOD or stream download fails you can set up push notifications with the following options.

Error notifications can be configured either by setting up a [Pushbullet](https://www.pushbullet.com/) account and passing your pushbullet key via the `-p` or `--pushbullet-key` arguments.

Alternatively you can set up Discord notifications by [creating a webhook](https://support.discord.com/hc/en-us/articles/228383668-Intro-to-Webhooks) and passing the URL via the `-W` or `--discord-webhook` arguments.

## Running twitch-archiver as a Service
I would recommend running twitch-archiver as a service under Linux. This makes use of the watch mode to repeatedly look for new VODs or streams to download.

### Systemd Service Setup
To run twitch-archiver as an automatic, self-restarting service:

First grab the service unit file and reload systemd.

    # wget https://gist.githubusercontent.com/Brisppy/cdaa7bd812b11c07fdbb16e935777a48/raw/f71a8db4da7fe7abfb0c3ef974834f15befc8930/twitch-archiver@.service -P /etc/systemd/system/
    # systemctl daemon-reload

Then start twitch-archiver replacing `CHANNEL` with the name of a channel you wish to archive. Repeat this for every channel you want to archive.

    # systemctl start twitch-archiver@CHANNEL.service
    # systemctl enable twitch-archiver@CHANNEL.service

## Environment Variables
The following environment variables are also supported for configuration. Command line arguments take precedence and the same default values are used for unset environment variables.

| Environment Variable                 | Equivalent Flag        | Example                                     |
|--------------------------------------|------------------------|---------------------------------------------|
| `TWITCH_ARCHIVER_CHANNEL`            | `--channel`            | `TWITCH_ARCHIVER_CHANNEL=channel1,channel2` |
| `TWITCH_ARCHIVER_VOD_ID`             | `--vod-id`             | `TWITCH_ARCHIVER_VOD_ID=12763849`           |
| `TWITCH_ARCHIVER_CHAT`               | `--chat`               | `TWITCH_ARCHIVER_CHAT=false`                |
| `TWITCH_ARCHIVER_VIDEO`              | `--video`              | `TWITCH_ARCHIVER_VIDEO=false`               |
| `TWITCH_ARCHIVER_THREADS`            | `--threads`            | `TWITCH_ARCHIVER_THREADS=30`                |
| `TWITCH_ARCHIVER_DIRECTORY`          | `--directory`          | `TWITCH_ARCHIVER_DIRECTORY=/var/archive`    |
| `TWITCH_ARCHIVER_WATCH`              | `--watch`              | `TWITCH_ARCHIVER_WATCH=false`               |
| `TWITCH_ARCHIVER_LIVE_ONLY`          | `--live-only`          | `TWITCH_ARCHIVER_LIVE_ONLY=false`           |
| `TWITCH_ARCHIVER_ARCHIVE_ONLY`       | `--archive-only`       | `TWITCH_ARCHIVER_ARCHIVE_ONLY=false`        |
| `TWITCH_ARCHIVER_HIGHLIGHTS`         | `--highlights`         | `TWITCH_ARCHIVER_HIGHLIGHTS=false`          |
| `TWITCH_ARCHIVER_REAL_TIME_ARCHIVER` | `--real-time-archiver` | `TWITCH_ARCHIVER_REAL_TIME_ARCHIVER=false`  |
| `TWITCH_ARCHIVER_LOG_FILE`           | `--log-file`           | `TWITCH_ARCHIVER_LOG_FILE=/var/twitch.log`  |
| `TWITCH_ARCHIVER_CONFIG_DIR`         | `--config-dir`         | `TWITCH_ARCHIVER_CONFIG_DIR=/var/twitch`    |
| `TWITCH_ARCHIVER_DISCORD_WEBHOOK`    | `--discord-webhook`    | `TWITCH_ARCHIVER_DISCORD_WEBHOOK=https://`  |
| `TWITCH_ARCHIVER_PUSHBULLET_KEY`     | `--pushbullet-key`     | `TWITCH_ARCHIVER_PUSHBULLET_KEY=abc123`     |
| `TWITCH_ARCHIVER_OAUTH_TOKEN`        | `--oauth-token`        | `TWITCH_ARCHIVER_oauth_token=abc123`        |
| `TWITCH_ARCHIVER_TMP_DIR`            | n/a                    | `TWITCH_ARCHIVER_TMP_DIR=/cache`            |

## Notes
* The downloaded VOD duration is used to verify that the VOD was successfully downloaded and combined properly, this is checked against Twitch's own API, which can show incorrect values. If you come across a VOD with a displayed length in the Twitch player longer than it actually goes for (If the VOD finishes before the timestamp end is reached), create a file named `.ignorelength` inside the VOD's directory (where `vod.json` and `verbose_chat.log` are stored), you may also want to verify that the VOD file matches the Twitch video after archiving too.
* If a VOD is deleted while it is being archived, all the vod information will be saved, and the VOD will be combined as-is and chat exported.
* If your config (and thus vod database) is stored on an SMB/CIFS share, you may encounter issues with querying and adding to the sqlite database. This can be resolved by mounting the share with the `nobrl` option on linux.
* If you intend to push chat logs to an ELK stack, [this gist](https://gist.github.com/Brisppy/ddcf4d5bbb73f957181743faadb959e3) should have everything you need.
* By default, the highest quality VOD is downloaded. This can be changed via the `-q QUALITY` argument, where quality can be `best`, `worst`, or a custom value in the format `[resolution]p[framerate]`, for example `1080p60` or `720p30` would be valid values. If an exact match for the quality cannot be found, any quality of a matching **resolution** will be downloaded; for example, if you select `720p60`, and only `720p30` is available, `720p30` would be downloaded. Similarly, if you select `1080p30` and only `1080p60` is found, then `1080p60` would be downloaded instead. If no match is found, the highest quality will be downloaded.
* Dashboard uploads are not currently supported by the channel archiver. Only archived streams will be grabbed.

### Planned Features
- [ ] Improve VOD download speed using separate download and file move workers (may need someone to test with >1Gbit connection).
- [ ] Implement chat archiving for streams without VODs.
- [ ] Create and automate release of compiled .exe.
- [ ] Make the README more visually interesting.

## Why?
To put it simply - **I don't like when data is deleted**.

I originally began work on the first version of this script in response to the copyright storm in which most Twitch streamers purged their old VODs in fear of DMCA.

At the time, and even now I could not find any script which would allow for the AUTOMATED archival of both the video AND chat for a particular VOD, and especially not one which can do this while the VOD is still live.

This script seeks to cover this, while also offers other functionality for those with a penchant for archiving data, or who wish to download VODs for other reasons.

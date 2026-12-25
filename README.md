# Telugu IPTV for VLC

A VLC-compatible M3U playlist of Telugu channels with publicly listed stream candidates from IPTV-org's India stream list.

## Upstream IPTV-org playlists

The source project and global reference playlist are included here for traceability:

- Global all-channel playlist: https://iptv-org.github.io/iptv/index.m3u
- Telugu-language playlist: https://iptv-org.github.io/iptv/languages/tel.m3u
- India country playlist: https://iptv-org.github.io/iptv/countries/in.m3u
- This project's Telugu-focused playlist: https://raw.githubusercontent.com/Saikiran-Dhonthoju/telugu-iptv-vlc/main/Telugu-TV.m3u

The global `index.m3u` is a source/reference playlist containing channels across countries and languages; it is not itself a Telugu-only channel stream. The Telugu-language playlist is the direct upstream language-filtered reference. This project further narrows its own generated playlist to Telugu-language India feeds with matching candidate streams in IPTV-org's India stream list.

## Open in VLC

1. Open VLC on Windows.
2. Press **Ctrl+N** (Media → Open Network Stream).
3. Paste:

   https://raw.githubusercontent.com/Saikiran-Dhonthoju/telugu-iptv-vlc/main/Telugu-TV.m3u

4. Select **Play**.

## What this playlist currently contains

- 63 channel entries.
- Grouped by category, including News, Entertainment, Movies, Music, Devotional, Comedy, Kids, Sports and more.
- One preferred candidate URL per channel where a matching entry exists in IPTV-org's India stream list.

This is a snapshot playlist. It is not a full list of every Telugu channel, and it does not automatically find or create stream URLs for channels missing from the source playlist.

## Requested channels currently missing

- **Gemini TV:** represented by **Sun Gemini** in the current playlist. IPTV-org's India stream list has one Sun Gemini candidate; it is not independently playback-tested.
- **Gemini Music:** the old channel record is marked closed and replaced by Sun Gemini Music. No matching stream entry was found in IPTV-org's India stream list.
- **Gemini Comedy:** the old channel record is marked closed and replaced by Sun Gemini Comedy. No matching stream entry was found in IPTV-org's India stream list.
- **Maa Music / Star Maa Music:** the channel catalogue recognises Star Maa Music (also called Maa Music), but no matching stream entry was found in IPTV-org's India stream list.

The current repository therefore does **not yet** include working VLC stream URLs for Gemini Music, Gemini Comedy or Maa Music / Star Maa Music. A channel's presence in a catalogue does not mean a usable free stream is available.

## Verification and limitations

Stream URLs are community-listed candidates. They may be offline, geo-restricted, require headers, expire, or fail in VLC. An HTTP/HLS response alone does not prove playback or rights-holder authorisation. Use only streams you are legally entitled to access. This project does not bypass subscriptions, DRM, account authentication or other access controls.

The official Sun Network channel pages list Sun Gemini Music and Sun Gemini Comedy, and Sun NXT advertises live TV through its app. Those are official viewing options, not public raw M3U URLs for VLC.

## Source data

- IPTV-org India stream list: https://github.com/iptv-org/iptv/blob/master/streams/in.m3u
- IPTV-org channel catalogue: https://github.com/iptv-org/database/blob/master/data/channels.csv
- IPTV-org feed metadata: https://github.com/iptv-org/database/blob/master/data/feeds.csv
- Sun Network: https://www.sunnetwork.in/
- Sun NXT: https://www.sunnxt.com/

## Repository contents

- Telugu-TV.m3u — the hosted VLC playlist.
- README.md — this project description and current limitations.

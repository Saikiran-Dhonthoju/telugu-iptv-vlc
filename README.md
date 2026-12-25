# Telugu IPTV for VLC

A Telugu-focused M3U playlist project for VLC on Windows. It uses IPTV-org's public channel/feed metadata and India stream candidates, and keeps a complete channel catalogue so channels without candidate streams remain visible for future research.

## Upstream IPTV-org playlists

- Global playlist (the URL supplied for this project): https://iptv-org.github.io/iptv/index.m3u
- Telugu-language playlist: https://iptv-org.github.io/iptv/languages/tel.m3u
- India country playlist: https://iptv-org.github.io/iptv/countries/in.m3u
- IPTV-org India stream source: https://github.com/iptv-org/iptv/blob/master/streams/in.m3u

The global `index.m3u` contains channels across countries and languages; it is not a Telugu-only playlist. IPTV-org publishes a separate Telugu-language playlist. This project goes further for its India-focused scope: it uses Telugu-language India feed records, matches them to stream candidates in the India stream source, and provides a separate catalogue for channels without matches. The upstream playlist URLs are documented references, not channel stream entries to paste inside another M3U.

## Open this project's playlist in VLC

1. Open VLC on Windows.
2. Press **Ctrl+N** (Media → Open Network Stream).
3. Paste:

https://raw.githubusercontent.com/Saikiran-Dhonthoju/telugu-iptv-vlc/main/Telugu-TV.m3u

4. Select **Play**.

## Current project snapshot

- **138** Telugu-language India channel/feed IDs in the catalogue.
- **63** channels with at least one matching candidate in IPTV-org's India stream list.
- **172** distinct candidate stream URLs across those channels.
- **75** catalogue entries without a matching candidate in the India stream list.
- `Telugu-TV.m3u` contains one preferred candidate per channel (63 entries).
- `Telugu-TV-all-sources.m3u` contains all 172 candidate URL variants.

These are discovery counts from the current source snapshot, not a guarantee that channels are live or playable. The direct IPTV-org Telugu-language playlist is broader/different in scope; IPTV-org's playlist documentation lists 67 Telugu channels at the time checked.

## Requested channels and current gaps

- **Gemini TV:** the old record is marked closed/replaced by Sun Gemini. One Sun Gemini candidate is included, but is not independently playback-tested.
- **Gemini Music:** replaced by Sun Gemini Music; no matching current India stream candidate found.
- **Gemini Comedy:** replaced by Sun Gemini Comedy; no matching current India stream candidate found.
- **Maa Music / Star Maa Music:** present in the channel catalogue; no matching current India stream candidate found.

These channels remain listed in `channel_catalog.csv` / `channels_without_candidate_stream.csv`. A channel catalogue record is not itself a playable IPTV link. No stream URL is fabricated to fill a gap.

## Repository files

- `Telugu-TV.m3u` — main VLC playlist, one preferred candidate per channel.
- `Telugu-TV-all-sources.m3u` — every distinct candidate URL found for channels with streams.
- `channel_catalog.csv` — full Telugu-language India channel/feed catalogue and candidate status.
- `channels_without_candidate_stream.csv` — channels without a matching current India stream candidate.
- `UPSTREAM_SOURCES.md` — source playlist references and explanation of their roles.
- `build_telugu_iptv.py` — refreshes the playlists and catalogue from IPTV-org source data.
- `verify_streams.py` — checks whether URLs return HLS manifests.
- `update_and_check.bat` — Windows helper.

## Refresh and verify on Windows

From Command Prompt in the project folder (Python 3.10+):

```bat
py -3 build_telugu_iptv.py
py -3 verify_streams.py Telugu-TV.m3u
py -3 verify_streams.py Telugu-TV-all-sources.m3u --output all_sources_check.csv
```

An HLS manifest response does not prove VLC playback, long-term availability, or rights-holder authorisation. Confirm picture and audio in VLC. Some links may be offline, geo-restricted, expire, or require headers.

## Responsible use

Only publicly listed candidate URLs are used. This project does not bypass subscriptions, DRM, paywalls, authentication, or regional access controls. Use only streams you are legally entitled to access.

## Source data

- https://github.com/iptv-org/iptv
- https://github.com/iptv-org/database
- https://www.sunnetwork.in/
- https://www.sunnxt.com/

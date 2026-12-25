# Telugu IPTV for VLC

A categorized M3U playlist for Telugu-language India channels. It combines channel/feed metadata with publicly listed stream candidates from IPTV-org's India playlist.

## Open in VLC

1. Open VLC.
2. Select **Media → Open Network Stream** (or press Ctrl+N).
3. Paste this URL and select **Play**:

   https://raw.githubusercontent.com/Saikiran-Dhonthoju/telugu-iptv-vlc/main/Telugu-TV.m3u

## Project files

- `Telugu-TV.m3u` — main VLC playlist, one preferred candidate per channel.
- `Telugu_IPTV_VLC_Project.zip` — complete original project package.
- `channel_catalog_snapshot.csv` — discovered Telugu-language India channel IDs and candidate status.
- `channels_without_candidate_stream.csv` — channels without a matching stream candidate.
- `build_telugu_iptv.py` — refreshes source data and rebuilds the playlist/catalogue.
- `verify_streams.py` — checks whether URLs return an HLS manifest.
- `update_and_check.bat` — Windows helper to rebuild and test the main playlist.

## Important verification note

The playlist contains candidate links sourced from IPTV-org public/community data. They have not been independently playback-tested by this project. An HLS response does not guarantee playback in VLC or prove that a stream is authorized for every viewer or region. Use only streams you are legally entitled to access. No paywall, DRM, account authentication or subscription restriction is bypassed.

## Source snapshot

The project discovery snapshot identified 138 Telugu-language India channel IDs, 63 with candidate streams and 75 without a matching candidate in the IPTV-org India playlist. These are source-discovery counts, not guarantees of live availability.

## Sources

- https://github.com/iptv-org/iptv/blob/master/streams/in.m3u
- https://github.com/iptv-org/database/tree/master/data
- https://github.com/iptv-org/iptv

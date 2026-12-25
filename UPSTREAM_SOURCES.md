# Upstream playlist references

This project is intended to improve the Telugu-channel discovery and VLC experience using IPTV-org as an upstream source.

- Global IPTV-org playlist (the URL supplied for this project): https://iptv-org.github.io/iptv/index.m3u
- IPTV-org Telugu-language playlist: https://iptv-org.github.io/iptv/languages/tel.m3u
- IPTV-org India playlist: https://iptv-org.github.io/iptv/countries/in.m3u
- IPTV-org India source stream file: https://github.com/iptv-org/iptv/blob/master/streams/in.m3u
- This project's hosted Telugu playlist: https://raw.githubusercontent.com/Saikiran-Dhonthoju/telugu-iptv-vlc/main/Telugu-TV.m3u

The global index is an all-country, all-language playlist, not a Telugu-only playlist. The `languages/tel.m3u` URL is IPTV-org's direct Telugu-language playlist. The project-specific M3U is built by filtering Telugu-language India feed records and matching them to public candidate streams in IPTV-org's India stream source.

Important: these upstream playlists are channel/stream collections. The URL of a playlist itself is not a channel stream and should not be inserted as an `#EXTINF` channel entry into another M3U. Add individual channel stream URLs as entries instead.

Streams may be unavailable, region-restricted, or require headers. Presence in a community playlist does not prove authorisation or playback reliability. Use only streams you are entitled to access.

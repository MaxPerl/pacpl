# pacpl

This is an unofficial fork of pacpl by Philip Lyons. Modified by Maximilian Lika, 2026. Changes:

- use pragma use utf8;
- use gnudb.gnudb.org instead of freedb.freedb.org
- Enable MP3 tags also with the encoder ffmpeg (MP3::Tag->config(write_v24 => 1);
- Decode cddb metadata into utf-8 format
- use Ogg::Vorbis::Header::PurePerl for ogg tags, so that pacpl can handle double-quote characters in title tags (see https://bugs.launchpad.net/ubuntu/+source/pacpl/+bug/533111 and https://sourceforge.net/p/pacpl/bugs/22/)

Licensed under GPLv3 or later.
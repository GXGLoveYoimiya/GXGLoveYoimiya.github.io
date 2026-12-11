> Project: [GXGLoveYoimiya/QQMusicFurigana](https://github.com/GXGLoveYoimiya/QQMusicFurigana)

## Why I Made This

When listening to Japanese songs, it's often hard to know how to read the kanji in the lyrics—especially with song-specific readings you can't find in a dictionary. QQ Music Furigana is an LSPosed module that displays furigana directly above the kanji in Japanese lyrics in QQ Music.

## Features

- Displays furigana in the lyrics view, the single-line lyric on the cover view, and the bottom mini player. Furigana is always centered directly above the kanji, and its color, karaoke highlight, and outline follow the lyrics.
- Uses Kuromoji + the UniDic dictionary to segment words by context and pick readings.
- **Corrected with romaji lyrics**: When a song has romaji lyrics, they are used to correct readings, catching song-specific readings (such as 「運命」 sung as さだめ, or 「本気」 as マジ).
- **Names**: Singers, voice actors, lyricists/composers, bands, and similar names are annotated using a built-in list; names not on the list are looked up online and cached.
- **Numbers**: Full-width numbers are read according to their value and the following counter (１００回 ひゃっかい, ４月 しがつ, ２０日 はつか).
- Chinese lyrics and Chinese translations are not annotated.

## Network Access

Network requests are only made when encountering a name or word not in the built-in dictionaries, sending only the term itself. It queries 萌娘百科, Kotobank, Japanese Wikipedia, and ニコニコ大百科 in order, and caches the results in QQ Music's private directory.

## Requirements

- Android 12 or higher, rooted, with LSPosed installed
- QQ Music (tested on 20.9.8.8)

## Download

Download the APK from [Releases](https://github.com/GXGLoveYoimiya/QQMusicFurigana/releases), enable it in LSPosed (the QQ Music scope is selected automatically), then force-stop and reopen QQ Music. The module has no settings screen.

Readings are made as accurate as possible, but perfection is not guaranteed; the module may stop working after a QQ Music update.

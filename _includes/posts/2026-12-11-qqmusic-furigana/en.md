> Project: [GXGLoveYoimiya/ReQQMusic](https://github.com/GXGLoveYoimiya/ReQQMusic)
>
> Formerly QQ Music Furigana; renamed Re:QQ Music in 1.4.

## Why I Made This

At first I only wanted furigana on Japanese lyrics in QQ Music: I often couldn't tell how the kanji were read, and the special readings used in songs aren't in any dictionary. Then I noticed that local songs were often matched to covers, karaoke tracks, or other-language versions, and that Japanese MP3 tags came out garbled, so I fixed those too and renamed the module Re:QQ Music.

Apart from furigana, every feature has its own toggle and is off by default.

## Features

### Furigana for Japanese lyrics

- Furigana appears on the lyrics page, the single-line lyric on the cover page, and the mini player bar. It is always centered above the kanji and follows the lyric's color, karaoke highlight, and outline.
- Kuromoji with the UniDic dictionary segments each line in context to choose readings.
- **Romaji correction**: when a song has romaji lyrics, they are used to correct readings, so special sung readings show up (運命 sung as さだめ, 本気 as マジ).
- **Names**: singers, voice actors, lyricists, composers, and so on are read from a built-in list; names not in the list are looked up online and cached.
- **Numbers**: read according to the value and the counter that follows (１００回 ひゃっかい, ４月 しがつ, 1人 ひとり).
- Chinese lyrics and Chinese translations are left alone.

### Local song matching

- **Matching mode**, one of three: QQ Music as-is; QQ Music matching with safeguards (rejects results with a big duration difference, or karaoke, live, and other-language versions); or matching by the module (searches by title, artist, and duration, excludes covers, re-uploads, DJ and sped-up versions, and puts unclear songs under "To confirm" for you to choose).
- **AI-assisted matching**: when the rules can't decide, an AI API you configure picks the result. Paste an API key and the provider (DeepSeek, Qwen, Kimi, Gemini, OpenAI, and more) is detected automatically.
- **Manual matching**: tap the cover or title in a local song's menu to open the matching panel, where you can search, choose, or restore a match.
- Optionally match all unmatched local songs in the background after QQ Music starts.

### Local files and the player

- **Tag fixes**: re-reads title, artist, and album to fix garbled or missing tags, such as Japanese MP3 tags.
- **Better chorus markers**: chorus markers on the progress bar use the progress bar's color, or a color you choose.

### Settings

- A settings screen (from the launcher icon or the LSPosed module list) lets you toggle features, restart QQ Music, switch the interface language, and check for updates. Updates are also checked when QQ Music starts; this can be turned off.

## Network access

- The module goes online only for names or words not in its dictionaries, and sends only that word. It looks it up on Moegirlpedia, Kotobank, Japanese Wikipedia, and Nicopedia, and caches the result in QQ Music's private storage.
- Song matching uses QQ Music's own search API.
- With AI-assisted matching on, information about songs the rules can't decide is sent only to the AI API you configured.

## Requirements

- Android 12 or later, rooted, with LSPosed
- QQ Music (tested on 20.9.8.8)

## Download

Download the APK from [Releases](https://github.com/GXGLoveYoimiya/ReQQMusic/releases), enable it in LSPosed (QQ Music is checked automatically as the scope), then force-stop QQ Music and open it again.

Upgrading from QQ Music Furigana: 1.4 has a new package name and installs as a separate app. After installing it, uninstall the old module (or disable it in LSPosed) so the two don't run at the same time.

Furigana is as accurate as I can make it, but not guaranteed to be right every time; the module may stop working after a QQ Music update.

# Spicetify Romaja Lyrics
[Spicetify](https://github.com/spicetify/spicetify-cli) extension to convert Korean lyrics to Romaja. 

## Features

- Automatically detects and romanizes Korean lyrics.
- Supports newer Spotify lyric layouts, with legacy selectors retained as fallbacks.
- Performs romanization locally without external API requests.
- Detects lyric changes automatically using MutationObserver.

## ⚙️ Install Manually
Copy `romaja_lyrics.js` into your [Spicetify](https://github.com/spicetify/spicetify-cli) extensions directory:
| **Platform** | **Path**                                                                               |
|------------|------------------------------------------------------------------------------------------|
| **Linux**      | `~/.config/spicetify/Extensions` or `$XDG_CONFIG_HOME/.config/spicetify/Extensions/` |
| **MacOS**      | `~/.config/spicetify/Extensions` or `$SPICETIFY_CONFIG/Extensions`                   |
| **Windows**    | `%appdata%/spicetify/Extensions/`                                               |

After putting the extension file into the correct folder, run the following command to install the extension:
```
spicetify config extensions romaja_lyrics.js
spicetify apply
```

## Usage

Open the lyrics for any Korean song to automatically display its romanized lyrics.

Press Ctrl + Tab to toggle between the original Korean lyrics and Romaja.

## Credit

[Romaja Lyrics](https://github.com/41pha1/spicetify-extensions/tree/main/romaja-lyrics) uses a modified version of [fujaru's](https://github.com/fujaru) [aromanize-js](https://github.com/fujaru/aromanize-js) Korean transliteration utility to convert the lyrics client side. 

Be sure to give them some love as well!

##  More
🌟 Like it? Gimme some love!    
[![Github Stars badge](https://img.shields.io/github/stars/41pha1/spicetify-extensions?logo=github&style=social)](https://github.com/41pha1/spicetify-extensions/)

If you find any bugs or have any suggestion for improvement, please [create a new issue](https://github.com/41pha1/spicetify-extensions/issues/new/choose) on the GitHub repo.    
![https://github.com/41pha1/spicetify-extensions/issues](https://img.shields.io/github/issues/41pha1/spicetify-extensions?logo=github)

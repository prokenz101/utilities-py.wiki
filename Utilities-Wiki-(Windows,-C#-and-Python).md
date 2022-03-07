## Welcome to the Utilities wiki!

This wiki is only for the windows version of [utilities-py](https://github.com/prokenz101/utilities-py) and [utilities-cs](https://github.com/prokenz101/utilities-cs). If you were looking for a wiki for the linux version of utilities-py, then tough luck because it doesn't exist yet.

If you are coming here from the C# version of utilities, then please make sure you only check commands that are supported by C#. You can find a logo of C# on every command under the "Supported Versions" if it is supported, or you can look through the table of all commands, which shows said logo.

If you are still confused then you can contact me on discord [here](#Got-any-Doubts).

## Notes:
Here are just some quick notes for you to read before you start playing around and going ham with utilities.

1. **Avoid** playing around with file paths and renaming files. Utilities will not work properly if file names are different. This will not matter to you if you are using the C# version.

2. Follow correct syntax. If you intentionally try and mess with the syntax of commands like autoclick, then there will be bugs. Most commands are able to handle running commands with no arguments like running just `copypaste` with no key, but some commands like autoclick aren't able to do that. (Although the C# version of autoclick does not mind if you pass parameters wrongly, it will just error and do nothing.)

3. Bugs. If you find a bug, you are very much requested to post it in the **issues** page of the repository. I'll try and fix it as soon as possible, but no promises.

<br />

## Use (Python):
Type your command and press F8.

**Alternatively**, you can use Shift + F8 if you don't want utilities-py to press Ctrl + A.

The video might be able to explain a bit better:

<img src="https://github.com/prokenz101/utilities-py/blob/main/media/shiftF8showcase.gif"/>

In the first one, we see that pressing F8 selects the entire thing, making it basically useless. But in the second one, we select the command for utilities-py to run and then press shift + F8.

## Use (C#):
Type your command and press Ctrl + F8.

There is no Shift + F8 thing here, but I might add that later on.

<br />

## Current Utilities:
| Utility | Summary | Supported Versions |
---|---|:-:|
| [Google Search](#google-search) | Searches google. | <img src="https://github.com/prokenz101/utilities-py/blob/main/media/python 24x24.png"/> <img src="https://github.com/prokenz101/utilities-py/blob/main/media/csharp 24x24.png"/> |
| [Youtube Search](#youtube-search) | Searches youtube. | <img src="https://github.com/prokenz101/utilities-py/blob/main/media/python 24x24.png"/> <img src="https://github.com/prokenz101/utilities-py/blob/main/media/csharp 24x24.png"/> |
| [Google Images Search](#google-images-search) | Searches google images. | <img src="https://github.com/prokenz101/utilities-py/blob/main/media/python 24x24.png"/> <img src="https://github.com/prokenz101/utilities-py/blob/main/media/csharp 24x24.png"/> |
| [Translate](#translate) | Translates text via google translate. | <img src="https://github.com/prokenz101/utilities-py/blob/main/media/python 24x24.png"/>  <img src="https://github.com/prokenz101/utilities-py/blob/main/media/csharp 24x24.png"/> |
| [All](#all) | Gives you every form of text that you can get in utilities-cs. | <img src="https://github.com/prokenz101/utilities-py/blob/main/media/csharp 24x24.png"/> |
| [Spacer](#spacer) | Spaces out text -> h e l l o. | <img src="https://github.com/prokenz101/utilities-py/blob/main/media/python 24x24.png"/> <img src="https://github.com/prokenz101/utilities-py/blob/main/media/csharp 24x24.png"/> |
| [Sarcasm](#sarcasm) | Randomly switches case, lIkE ThIs | <img src="https://github.com/prokenz101/utilities-py/blob/main/media/python 24x24.png"/> <img src="https://github.com/prokenz101/utilities-py/blob/main/media/csharp 24x24.png"/> |
| [Spoilerspam](#spoilerspam) | Turns each induvidual letter into a spoiler. (For Discord) | <img src="https://github.com/prokenz101/utilities-py/blob/main/media/python 24x24.png"/> <img src="https://github.com/prokenz101/utilities-py/blob/main/media/csharp 24x24.png"/> |
| [Copypaste](#copypaste) | Copies annoying-to-get characters to the clipboard. | <img src="https://github.com/prokenz101/utilities-py/blob/main/media/python 24x24.png"/> <img src="https://github.com/prokenz101/utilities-py/blob/main/media/csharp 24x24.png"/> |
| [Emojify](#emojify) | Turns each letter into an emoji (For Discord) | <img src="https://github.com/prokenz101/utilities-py/blob/main/media/python 24x24.png"/> <img src="https://github.com/prokenz101/utilities-py/blob/main/media/csharp 24x24.png"/> |
| [Randchar](#randchar) | Generates a set number of random characters. | <img src="https://github.com/prokenz101/utilities-py/blob/main/media/python 24x24.png"/> <img src="https://github.com/prokenz101/utilities-py/blob/main/media/csharp 24x24.png"/> |
| [Binary](#binary) | Turns text into binary characters and vice versa. | <img src="https://github.com/prokenz101/utilities-py/blob/main/media/python 24x24.png"/> <img src="https://github.com/prokenz101/utilities-py/blob/main/media/csharp 24x24.png"/> |
| [Hexadecimal](#hexadecimal) | Turns text into hexadecimal and vice versa. | <img src="https://github.com/prokenz101/utilities-py/blob/main/media/python 24x24.png"/> <img src="https://github.com/prokenz101/utilities-py/blob/main/media/csharp 24x24.png"/> |
| [Base64](#base64) | Encodes and decodes text into Base64. | <img src="https://github.com/prokenz101/utilities-py/blob/main/media/csharp 24x24.png"/> |
| [Base32](#base32) | Encodes and decodes text into Base32 | <img src="https://github.com/prokenz101/utilities-py/blob/main/media/csharp 24x24.png"/> |
| [GZip](#gzip) | Compresses and Decompresses text into GZip. | <img src="https://github.com/prokenz101/utilities-py/blob/main/media/csharp 24x24.png"/> |
| [SHA1](#shahashing) | Hashes text into SHA1 | <img src="https://github.com/prokenz101/utilities-py/blob/main/media/csharp 24x24.png"/> |
| [SHA256](#shahashing) | Hashes text into SHA256 | <img src="https://github.com/prokenz101/utilities-py/blob/main/media/csharp 24x24.png"/> |
| [SHA384](#shahashing) | Hashes text into SHA384 | <img src="https://github.com/prokenz101/utilities-py/blob/main/media/csharp 24x24.png"/> |
| [SHA512](#shahashing) | Hashes text into SHA512 | <img src="https://github.com/prokenz101/utilities-py/blob/main/media/csharp 24x24.png"/> |
| [Morse](#morse) | Turns text into morse code, and vice versa. | <img src="https://github.com/prokenz101/utilities-py/blob/main/media/csharp 24x24.png"/> |
| [Spam](#spam) | Types text repeatedly. | <img src="https://github.com/prokenz101/utilities-py/blob/main/media/python 24x24.png"/> |
| [Autoclick](#autoclick) | An autoclicker. | <img src="https://github.com/prokenz101/utilities-py/blob/main/media/python 24x24.png"/> <img src="https://github.com/prokenz101/utilities-py/blob/main/media/csharp 24x24.png"/> |
| [TapeMouse](#tapemouse) | Holds down a specific mouse button. | <img src="https://github.com/prokenz101/utilities-py/blob/main/media/python 24x24.png"/> |
| [Notification](#notification) | Allows you to send a Windows Toast Notification. | <img src="https://github.com/prokenz101/utilities-py/blob/main/media/csharp 24x24.png"/> |
| [Reverse](#reverse) | Reverses text, like this -> siht ekil | <img src="https://github.com/prokenz101/utilities-py/blob/main/media/python 24x24.png"/> <img src="https://github.com/prokenz101/utilities-py/blob/main/media/csharp 24x24.png"/> |
| [Bubble](#bubble) | Turns text into bubbletext -> ⓛⓘⓚⓔ ⓣⓗⓘⓢ | <img src="https://github.com/prokenz101/utilities-py/blob/main/media/python 24x24.png"/> <img src="https://github.com/prokenz101/utilities-py/blob/main/media/csharp 24x24.png"/> |
| [DoubleStruck](#doublestruck) | Converts letters into doublestruck -> 𝕙𝕖𝕝𝕝𝕠 | <img src="https://github.com/prokenz101/utilities-py/blob/main/media/python 24x24.png"/> <img src="https://github.com/prokenz101/utilities-py/blob/main/media/csharp 24x24.png"/> |
| [Cursive](#cursive) | Converts letters into cursive -> 𝓱𝓮𝓵𝓵𝓸 | <img src="https://github.com/prokenz101/utilities-py/blob/main/media/python 24x24.png"/> <img src="https://github.com/prokenz101/utilities-py/blob/main/media/csharp 24x24.png"/> |
| [Creepy](#creepy) | Converts letters into creepy text -> h̴̜̕ḗ̸̫̽l̸͔̠̝̪̯͇͐̓͆l̸͔̠̝̪̯͇͐̓͆o̵̧̜̖͈̲͔͂͋́͝ | <img src="https://github.com/prokenz101/utilities-py/blob/main/media/python 24x24.png"/> <img src="https://github.com/prokenz101/utilities-py/blob/main/media/csharp 24x24.png"/> |
| [Flip](#flip) | Flips text. hello -> ollǝɥ | <img src="https://github.com/prokenz101/utilities-py/blob/main/media/python 24x24.png"/> <img src="https://github.com/prokenz101/utilities-py/blob/main/media/csharp 24x24.png"/> |
| [Exponent](#exponent) | Turns numbers and letters into exponents. | <img src="https://github.com/prokenz101/utilities-py/blob/main/media/python 24x24.png"/> <img src="https://github.com/prokenz101/utilities-py/blob/main/media/csharp 24x24.png"/> |
| [MathItalic](#mathitalic) | Turns letters into math italic letters. xyz -> 𝑥𝑦𝑧 | <img src="https://github.com/prokenz101/utilities-py/blob/main/media/csharp 24x24.png"/> |
| [Remind](#remind) | A basic reminder. | <img src="https://github.com/prokenz101/utilities-py/blob/main/media/python 24x24.png"/> <img src="https://github.com/prokenz101/utilities-py/blob/main/media/csharp 24x24.png"/> |
| [Title](#title) | Turns Each First Letter Into Capital Letter. | <img src="https://github.com/prokenz101/utilities-py/blob/main/media/python 24x24.png"/> <img src="https://github.com/prokenz101/utilities-py/blob/main/media/csharp 24x24.png"/> |
| [Uppercase](#uppercase) | TURNS EVERY LETTER INTO UPPERCASE!!! | <img src="https://github.com/prokenz101/utilities-py/blob/main/media/python 24x24.png"/> <img src="https://github.com/prokenz101/utilities-py/blob/main/media/csharp 24x24.png"/> |
| [Lowercase](#lowercase) | turns every uppercase letter into lowercase... | <img src="https://github.com/prokenz101/utilities-py/blob/main/media/python 24x24.png"/> <img src="https://github.com/prokenz101/utilities-py/blob/main/media/csharp 24x24.png"/> |
| [Snakecase](#snakecase) | converts_text_into_snake_case | <img src="https://github.com/prokenz101/utilities-py/blob/main/media/csharp 24x24.png"/> |
| [Camelcase](#camelcase) | convertsTextIntoCamelCase | <img src="https://github.com/prokenz101/utilities-py/blob/main/media/csharp 24x24.png"/> |
| [ArrowMouse](#arrowmouse) | Lets you move mouse pointer using arrow keys. | <img src="https://github.com/prokenz101/utilities-py/blob/main/media/python 24x24.png"/> |
| [Format](#format) | Formats a sentence with other utilities. | <img src="https://github.com/prokenz101/utilities-py/blob/main/media/python 24x24.png"/> <img src="https://github.com/prokenz101/utilities-py/blob/main/media/csharp 24x24.png"/> |
| [Percentage](#percentage) | Finds `n` percentage of a number. | <img src="https://github.com/prokenz101/utilities-py/blob/main/media/csharp 24x24.png"/> |
| [Divide](#divide) | Divides two numbers and returns quotient and remainder. | <img src="https://github.com/prokenz101/utilities-py/blob/main/media/csharp 24x24.png"/> |
| [Cube Root](#cube-root) | Finds cube root of a number. | <img src="https://github.com/prokenz101/utilities-py/blob/main/media/python 24x24.png"/> <img src="https://github.com/prokenz101/utilities-py/blob/main/media/csharp 24x24.png"/> |
| [HCF](#hcf) | Finds HCF of numbers. | <img src="https://github.com/prokenz101/utilities-py/blob/main/media/python 24x24.png"/> <img src="https://github.com/prokenz101/utilities-py/blob/main/media/csharp 24x24.png"/> |
| [LCM](#lcm) | Finds LCM of numbers. | <img src="https://github.com/prokenz101/utilities-py/blob/main/media/python 24x24.png"/> <img src="https://github.com/prokenz101/utilities-py/blob/main/media/csharp 24x24.png"/> |
| [Fraction](#fraction) | Generates a fraction. 1/2 -> ¹⁄₂ | <img src="https://github.com/prokenz101/utilities-py/blob/main/media/python 24x24.png"/> <img src="https://github.com/prokenz101/utilities-py/blob/main/media/csharp 24x24.png"/> |
| [Randnum](#randnum) | Generates a random number from two start and end points. | <img src="https://github.com/prokenz101/utilities-py/blob/main/media/python 24x24.png"/> <img src="https://github.com/prokenz101/utilities-py/blob/main/media/csharp 24x24.png"/> |
| [Factorial](#factorial)| Finds the factorial of a number. | <img src="https://github.com/prokenz101/utilities-py/blob/main/media/python 24x24.png"/> <img src="https://github.com/prokenz101/utilities-py/blob/main/media/csharp 24x24.png"/> |
| [CommaSeperator](#CommaSeperator) | Adds commas to every 3rd digit of a number. 120000 -> 120,000 | <img src="https://github.com/prokenz101/utilities-py/blob/main/media/python 24x24.png"/> <img src="https://github.com/prokenz101/utilities-py/blob/main/media/csharp 24x24.png"/> |
| [Exit](#exit) | Exits utilities. | <img src="https://github.com/prokenz101/utilities-py/blob/main/media/csharp 24x24.png"/> |

<br />

## Managing Utilities Settings
This feature only exists for the C# version of utilities. If you are coming here from python, then you can ignore this entire thing.

Supported versions (basically the line above): <img src="https://github.com/prokenz101/utilities-py/blob/main/media/csharp 24x24.png"/> 

### All modes of the main `settings` command:
There are many modes of the settis command, they are:
- `modify` This allows you to modify a setting. More info on modifying settings is shown below.
- `reset` Resets all settings back to default.
- `list` Lists all the settings that you can change.
- `open` Opens the settings.json file where all the settings are stored.
- `refresh` Refreshes the program's settings when you make changes to the settings.json file. (You can also just re-open utilities-cs for the same effect.)

### All settings (these are case-sensitive):
- `disableNotifications` Prevents utilities-cs from sending any toast notifications at all. Not recommended. Default Value: **false**.
- `disableClipboardManipulation` Prevents utilities-cs from copying any text to the clipboard, this makes commands like `cursive` completely useless. **Not at all recommended**. Default Value: **false**.
- `copyingHotkeyDelay` This denotes how long utilities-cs waits when you press the Ctrl + F8 hotkey. It goes like: {Wait for n milliseconds} then press Ctrl + A {Wait for n milliseconds} then press Ctrl + C, setting this to a low value can make the copying so fast that it copies nothing and just errors. Default Value: **25**.
- `autoPaste` Makes utilities-cs automatically paste anything that it copies. If you run cursive then it will instantly paste the text that is converted to cursive. This works very well with `pressEscape`. Default value: **false**.
- `pressEscape` This denotes if utilities-cs will press the escape key when Ctrl + F8 is ran. Utilities commands were mostly designed to run in [PowerToys](https://github.com/microsoft/powertoys), so when a command was run, it would automatically close the PowerToys Run search bar. Default Value: **true**.
- `allCommandHideNames` This denotes if the `all` command will show what command mode is being used before the text. Like instead of `Cursive: 𝓱𝓮𝓵𝓵𝓸` it will only show `𝓱𝓮𝓵𝓵𝓸`. It basically just hides the cursive``.

### Changing a setting:
Syntax: `settings modify <setting> <value>`

Example: `settings modify autoPaste true` or `settinsg modify pressEscape false`

**Mutually Exclusive settings:** `autoPaste` and `disableClipboardManipulation` cannot be true at the same time, as there is nothing to automatically paste if the program cannot copy anything. You can try to make them both true, but utilities-cs should just prevent you from doing it and give you a notification should you try to.

**Warning:** This feature is sort of experimental and might bug out randomly and cause the settings feature to completely stop working. If you want to manually reset the settings by yourself, you can find the `settings.json` file that will be generated in `%appdata%\utilities-cs\`. If modifying the values does not work, you can change the values yourself here, or just delete the entire file if you want to. **Do not change any of the datatypes for the settings, like making `pressEscape`'s value to an integer. It is hardcoded to be a boolean and will 100% crash the program.**

There are no aliases for the `settings` command.

<br />

# How to use all of the utilities:

## Google Search 
A simple utility that searches google. Prefix is `- `.

Supported Versions: <img src="https://github.com/prokenz101/utilities-py/blob/main/media/python 24x24.png"/> <img src="https://github.com/prokenz101/utilities-py/blob/main/media/csharp 24x24.png"/>

Note: There must be a space in between the `-` and the search query.

Example: `- hello world` opens ["hello world"](https://www.google.com/search?q=hello+world) in google.

There are no aliases for this utility.

<br />

## Youtube Search
A utility which searches youtube, similar to google search. Prefix is `youtube`.

Supported Versions: <img src="https://github.com/prokenz101/utilities-py/blob/main/media/python 24x24.png"/> <img src="https://github.com/prokenz101/utilities-py/blob/main/media/csharp 24x24.png"/>

Example: `youtube drinking amoung us potion at 3 am` searches [that](https://www.youtube.com/watch?v=dQw4w9WgXcQ) in youtube.

Aliases: `yt`

<br />

## Google Images Search
A utility which searches google images. Prefix is `images`.

Example: `images landscape` opens google images with landscape in the search bar.

Supported Versions: <img src="https://github.com/prokenz101/utilities-py/blob/main/media/python 24x24.png"/> <img src="https://github.com/prokenz101/utilities-py/blob/main/media/csharp 24x24.png"/>

There are no aliases for this utility.

<br />

## Translate
A utility which searches google translate. Prefix is `translate`.

Supported Versions: <img src="https://github.com/prokenz101/utilities-py/blob/main/media/python 24x24.png"/> <img src="https://github.com/prokenz101/utilities-py/blob/main/media/csharp 24x24.png"/>

Syntax: `translate <language> <query>`

Example: `translate french Hello.` which opens [that](https://translate.google.com/?sl=en&tl=fr&text=Hello.&op=translate) in google translate.

List of languages:
```
english, french, spanish, japanese, chinese, arabic
```

There are no aliases for this utility.

<br />

## All
A utility that gives you every form of text that is possible within utilities-cs.

Supported versions: <img src="https://github.com/prokenz101/utilities-py/blob/main/media/csharp 24x24.png"/>

### Syntax:
`all <mode> <text>`

### Modes:
- everything
- encodings
- fancy

**Example:** `all encodings hello world` will give you:

```
"Binary: 01101000 01100101 01101100 01101100 01101111 00100000 01110111 01101111 01110010 01101100 01100100

Hexadecimal: 68 65 6c 6c 6f 20 77 6f 72 6c 64

Base64: aGVsbG8gd29ybGQ=

Base32: NBSWY3DPEB3W64TMMQ

GZip: CwAAAB+LCAAAAAAAAArKSM3JyVcozy/KSQEAAAD//wMAhRFKDQsAAAA=

SHA1: 2aae6c35c94fcfb415dbe95f408b9ce91ee846ed

SHA256: b94d27b9934d3e08a52e52d7da7dabfac484efe37a5380ee9088f7ace2efcde9

SHA384: fdbd8e75a67f29f701a4e040385e2e23986303ea10239211af907fcbb83578b3e417cb71ce646efd0819dd8c088de1bd

SHA512: 309ecc489c12d6eb4cc40f50c902f2b4d0ed77ee511a7c7a9bcd3ca86d4cd86f989dd35bc5ff499670da34255b45b0cfd830e81f605dcf7dc5542e93ae9cd76f"
```

**Example 2:** `all fancy hello world` will give you:

```
"Spacer: h e l l o   w o r l d

UpperCase: HELLO WORLD

LowerCase: hello world

Cursive: 𝓱𝓮𝓵𝓵𝓸 𝔀𝓸𝓻𝓵𝓭

BubbleText: ⓗⓔⓛⓛⓞ ⓦⓞⓡⓛⓓ

DoubleStruck: 𝕙𝕖𝕝𝕝𝕠 𝕨𝕠𝕣𝕝𝕕

Creepy: h̴̜̕ḗ̸̫̽l̸͔̠̝̪̯͇͐̓͆l̸͔̠̝̪̯͇͐̓͆o̵̧̜̖͈̲͔͂͋́͝ w̸͉͂̈́̅̌̊o̵̧̜̖͈̲͔͂͋́͝r̶͍̎l̸͔̠̝̪̯͇͐̓͆d̸͉͛̈́̊̍͘

Reversed: dlrow olleh

Exponentiated: ʰᵉˡˡᵒ ʷᵒʳˡᵈ

Flipped: plɹoʍ ollǝɥ

TitleCase: Hello World

Morse: .... . .-.. .-.. --- / .-- --- .-. .-.. -.. 

MathItalic: ℎ𝑒𝑙𝑙𝑜 𝑤𝑜𝑟𝑙𝑑"
```

There are no aliases for this utility.

<br />

## Spacer
A utility that spaces out your text.

Supported Versions: <img src="https://github.com/prokenz101/utilities-py/blob/main/media/python 24x24.png"/> <img src="https://github.com/prokenz101/utilities-py/blob/main/media/csharp 24x24.png"/>

Example: `spacer hello world` returns h e l l o   w o r l d

There are no aliases for this utility.

## Sarcasm
Utility which alternates your text from uppercase to lowercase.

Supported Versions: <img src="https://github.com/prokenz101/utilities-py/blob/main/media/python 24x24.png"/> <img src="https://github.com/prokenz101/utilities-py/blob/main/media/csharp 24x24.png"/>

Example: `sarcasm hello world!` returns "hElLo wOrLd!"

There are no aliases for this utility.

<br />

## Spoilerspam
Utility which adds || before and after a letter to turn it into a spoiler turning each induvidual letter into its own spoiler.

Supported Versions: <img src="https://github.com/prokenz101/utilities-py/blob/main/media/python 24x24.png"/> <img src="https://github.com/prokenz101/utilities-py/blob/main/media/csharp 24x24.png"/>

This is mostly used in discord to "troll" or annoy your friends.

Example: `spoilerspam hello world` returns ||h||||e||||l||||l||||o|||| ||||w||||o||||r||||l||||d||

Or this image:

<img src="https://github.com/prokenz101/utilities-py/blob/main/media/spoilerspamexample.png"/>

In this image, we can see that each induvidual letter is its own spoiler.

There are no aliases for this utility.

<br />

## Copypaste
A utility used to set your clipboard to characters that are more annoying to get.

Supported Versions: <img src="https://github.com/prokenz101/utilities-py/blob/main/media/python 24x24.png"/> <img src="https://github.com/prokenz101/utilities-py/blob/main/media/csharp 24x24.png"/>

Example: `cp divide` (the divison symbol) copies ÷ to your clipboard.

Copypaste is most useful for getting french letters without a french keyboard.

List of all strings in copypaste: (I'm too lazy to type it all out so you can just have the dictionary.)
```
{ "aigu e", "é" },
{ "aigu E", "É" },
{ "grave a", "à" },
{ "grave e", "è" },
{ "grave u", "ù" },
{ "grave A", "À" },
{ "grave E", "È" },
{ "grave U", "Ù" },
{ "chapeau a", "â" },
{ "chapeau e", "ê" },
{ "chapeau i", "î" },
{ "chapeau o", "ô" },
{ "chapeau u", "û" },
{ "chapeau A", "Â" },
{ "chapeau E", "Ê" },
{ "chapeau I", "Î" },
{ "chapeau O", "Ô" },
{ "chapeau U", "Û" },
{ "trema e", "ë" },
{ "trema i", "ï" },
{ "trema u", "ü" },
{ "bullet", "•" },
{ "trema E", "Ë" },
{ "trema I", "Ï" },
{ "trema U", "Ü" },
{ "cedille c", "ç" },
{ "cedille C", "Ç" },
{ "3164", "ㅤ" },
{ "hangul filler", "ㅤ" },
{ "divison", "÷" },
{ "divide", "÷" },
{ "multi", "×" },
{ "!=", "≠" },
{ "congruence", "≅" },
{ "greater than or equal to", "≥" },
{ ">=", "≥" },
{ "lesser than or equal to", "≤" },
{ "<=", "≤" },
{ "shrug", @"¯\_(ツ)_/¯" },
{ "trademark", "™️" },
{ "tm", "™️" },
{ "registered","®" },
{ "rtm", "®" },
{ "copyright", "©️" },
{ "music", "♩♪♫♬" },
{ "therefore", "∴" },
{ "<==", "⇐" },
{ "==>", "⇒" },
{ "<-", "⭠" },
{ "->", "⭢" },
{ "<<-", "↞" },
{ "->>", "↠" }
```

Aliases: `cp`

<br />

## Emojify
A utility which converts all your text into emojis on discord.

Supported Versions: <img src="https://github.com/prokenz101/utilities-py/blob/main/media/python 24x24.png"/> <img src="https://github.com/prokenz101/utilities-py/blob/main/media/csharp 24x24.png"/>

Example: `emojify hello world!` returns 
```
:regional_indicator_h: :regional_indicator_e: :regional_indicator_l: :regional_indicator_l: :regional_indicator_o: :black_large_square: :regional_indicator_w: :regional_indicator_o: :regional_indicator_r: :regional_indicator_l: :regional_indicator_d: :exclamation:
```

Or this image:

<img src="https://github.com/prokenz101/utilities-py/blob/main/media/emojifyexample.png"/>

Copypasting that into discord will show all the letters as their own emoji.

There are no aliases for this utility.

<br />

## Randchar
A utility that generates a set amount of random characters.

Supported Versions: <img src="https://github.com/prokenz101/utilities-py/blob/main/media/python 24x24.png"/> <img src="https://github.com/prokenz101/utilities-py/blob/main/media/csharp 24x24.png"/>

Example: `randchar 15` will generate 15 random characters. Like: QIDsmpmIpQSVvgG

There are no aliases for this utility.

<br />

## Binary
A utility that converts text into binary and vice versa.

Supported Versions: <img src="https://github.com/prokenz101/utilities-py/blob/main/media/python 24x24.png"/> <img src="https://github.com/prokenz101/utilities-py/blob/main/media/csharp 24x24.png"/>

This utility detects if the text is binary or not and then changes it accordingly.


Example: `binary 1101000 1100101 1101100 1101100 1101111 00100000 1110111 1101111 1110010 1101100 1100100` returns "hello world".

Example 2: `binary hello world` returns "1101000 1100101 1101100 1101100 1101111 00100000 1110111 1101111 1110010 1101100 1100100".

There are no aliases for this utility.

<br />

## Hexadecimal
A utility that converts text into hexadecimal and vice versa.

Supported Versions: <img src="https://github.com/prokenz101/utilities-py/blob/main/media/python 24x24.png"/> <img src="https://github.com/prokenz101/utilities-py/blob/main/media/csharp 24x24.png"/>

This utility detects if all text is 2 letters, starts with a number and ends with a letter from `a` to `f`. If all conditions listed are met, then the utility will convert the hexadecimal into regular text. And if not, then you will get hexadecimal.

Example: `hexadecimal hello world` returns "68 65 6c 6c 6f 20 77 6f 72 6c 64".

Example 2: `hexadecimal 68 65 6c 6c 6f 20 77 6f 72 6c 64` returns "hello world".

Aliases: `hex`

<br />

## Base64
A utility that encodes text into Base64, and also decodes Base64 into regular ASCII text.

Supported Versions: <img src="https://github.com/prokenz101/utilities-py/blob/main/media/csharp 24x24.png"/>

This utility will detect if the text is Base64 by itself. It does not need to be told if the text that is given is Base64.

Example: `base64 hello world` will return "aGVsbG8gd29ybGQ=", 

Example 2: `base64 VGhpcyBpcyBqdXN0IGFuIGV4YW1wbGU=` will return "This is just an example.".

There are no aliases for this command.

<br />

## Base32
A utility that encodes text into Base32, and also decodes Base32 into regular ASCII text.

Supported Versions: <img src="https://github.com/prokenz101/utilities-py/blob/main/media/csharp 24x24.png"/>

This utility cannot detect if the text given is Base32 by itself. So it will have to be provided with what it is supposed to do.

### Modes:
- `to` Encodes ASCII text to Base32.
- `from` Decodes Base32 into ASCII text.

Syntax: `base32 <mode> <text/base32>

Example 1: `base32 to hello world` returns "NBSWY3DPEB3W64TMMQ"

Example 2: `base32 from KRUGS4ZANFZSA2TVON2CAYLOEBSXQYLNOBWGKLQ` returns "This is just an example."

There are no aliases for this utility.

<br />

## GZip
This utility compresses and decompresses text into GZip and from GZip.

Supported Versions: <img src="https://github.com/prokenz101/utilities-py/blob/main/media/csharp 24x24.png"/>

This utility cannot detect if the text given is already GZip. So it will have to be provided with what it is supposed to do.

### Modes:
- `to` Compresses text to GZip.
- `from` Decompresses text from GZip.

Example: `gzip to hello world` returns "CwAAAB+LCAAAAAAAAArKSM3JyVcozy/KSQEAAAD//wMAhRFKDQsAAAA=".

Example 2: `gzip from CwAAAB+LCAAAAAAAAArKSM3JyVcozy/KSQEAAAD//wMAhRFKDQsAAAA=` returns "hello world".

There are no aliases for this utility.

<br />

## SHAHashing
This utility hashes text into the various SHA forms.

Supported versions: <img src="https://github.com/prokenz101/utilities-py/blob/main/media/csharp 24x24.png"/>

### Modes:
- SHA1
- SHA256
- SHA384
- SHA512

Example: `sha256 hello world` returns "b94d27b9934d3e08a52e52d7da7dabfac484efe37a5380ee9088f7ace2efcde9".

Example 2: `sha384 hello world` returns "fdbd8e75a67f29f701a4e040385e2e23986303ea10239211af907fcbb83578b3e417cb71ce646efd0819dd8c088de1bd".

There are no aliases other than the main modes for this utility.

<br />

## Morse
Similar to hex, this utility converts text into morse code and morse code back to text.

Supported Versions: <img src="https://github.com/prokenz101/utilities-py/blob/main/media/csharp 24x24.png"/>

Example: `morse hello world` returns ".... . .-.. .-.. --- / .-- --- .-. .-.. -..".

Running `morse .... . .-.. .-.. --- / .-- --- .-. .-.. -.. ` will give you "hello world" back. 

There are no aliases for this utility.

<br />

## Spam
A more interesting utility.

Supported Versions: <img src="https://github.com/prokenz101/utilities-py/blob/main/media/python 24x24.png"/>

This utility types whatever you ask it to and presses enter a set amount of times at a set interval at a set typing speed. The syntax is a bit complex but easy if you understand it.

If you want to stop the spammer, then put your mouse in any corner of the screen while it starts to type, it should give a notification showing that it has stopped spamming.

Syntax: `spam {number} {typing speed} {text} {--interval=int in seconds}`

Example: `spam 10 0.04 hello world! --interval=3` will type "hello world!" 10 times every 3 seconds hitting a letter every 0.04 seconds.

Note: If you want the spammer to spam infinitely, then use `infinite` as a number, example: `spam infinite 0.04 hello world --interval=3` which spams "hello world" every 3 seconds forever hitting each key every 0.04.

Another Note: If you do not want an interval, then you can leave that blank. Example: `spam infinite hello world` which spams "hello world" at max speed forever. However, this can crash certain apps due to how fast it types, so tread carefully.

Another Another Note: If you don't want an interval in typing speed (make it type extremely fast), then you can use `fast` as the typing speed, example: `spam infinite fast hello world --interval=3` which spams "hello world" every 3 seconds at maximum typing speed forever. Using `fast` can also crash apps due to the high speed typing.

There are no aliases for this utility.

<br />

## Autoclick
Another interesting utility.

Supported Versions: <img src="https://github.com/prokenz101/utilities-py/blob/main/media/python 24x24.png"/> <img src="https://github.com/prokenz101/utilities-py/blob/main/media/csharp 24x24.png"/>

This utility uses the mouse and clicks at a set interval, for a set amount of times. The syntax is a bit different to spam's syntax.

If you want to stop the autoclicker, press F7 for the python version, and Ctrl + F7 for the C# version.

Syntax: `autoclick {interval in milliseconds} {mouse button: left or right} {count}`

Example: `autoclick 2500 left 50` left clicks every 2.5 seconds 50 times.

Note: If you do not want an interval, then leave that blank, and if you do not have a set count and want to click forever, then leave that blank as well. For example, if you want the fastest possible autoclicker clicking forever, you can type `autoclick left`.

There are no aliases for this utility.

<br />

## TapeMouse
A simple utility which holds down the mouse button that you specify.

Supported Versions: <img src="https://github.com/prokenz101/utilities-py/blob/main/media/python 24x24.png"/>

To stop the mouse from being taped down, just click on the mouse button you specified. If you taped the right mouse button, then just right click to stop it.

Syntax: `tapemouse {mousebutton: left or right}`

Example: `tapemouse left` holds down the left mouse button.

There are no aliases for this utility.

<br />

## Notification
A utility that allows you to send your own Windows Toast Notification.

Supported Versions: <img src="https://github.com/prokenz101/utilities-py/blob/main/media/csharp 24x24.png"/>

Syntax: `"<title>" "<subtitle>" <duration>`

Example: `notification "hello world" "this is a test notification" 5`

If you send a notification that is longer than ~8 seconds, then it will not stay on screen for 8 seconds, but instead will go to the action center, where it will be removed after the amount of time you set, or you can get rid of it yourself.

Aliases: `notify`, `notif`

<br />

## Reverse
Another simple utility which reverses text.

Supported Versions: <img src="https://github.com/prokenz101/utilities-py/blob/main/media/python 24x24.png"/> <img src="https://github.com/prokenz101/utilities-py/blob/main/media/csharp 24x24.png"/>

Example: `reverse hello world` returns "dlrow olleh".

There are no aliases for this utility.

<br />

## Bubble
Another simple utility which turns all letters and numbers into bubbles.

Supported Versions: <img src="https://github.com/prokenz101/utilities-py/blob/main/media/python 24x24.png"/> <img src="https://github.com/prokenz101/utilities-py/blob/main/media/csharp 24x24.png"/>

Example: `bubble hello world 12345` returns ⓗⓔⓛⓛⓞ ⓦⓞⓡⓛⓓ ①②③④⑤.

There are no aliases for this utility.

<br />

## Doublestruck
A utility similar to bubbletext. This utility turns all letters into their doublestruck form.

Supported Versions: <img src="https://github.com/prokenz101/utilities-py/blob/main/media/python 24x24.png"/> <img src="https://github.com/prokenz101/utilities-py/blob/main/media/csharp 24x24.png"/>

Example: `doublestruck hello world!` returns 𝕙𝕖𝕝𝕝𝕠 𝕨𝕠𝕣𝕝𝕕!

Aliases: `dbs`

<br />

## Cursive
Another utility similar to bubbletext and doublestruck. This one turns all letters into cursive letters.

Supported Versions: <img src="https://github.com/prokenz101/utilities-py/blob/main/media/python 24x24.png"/> <img src="https://github.com/prokenz101/utilities-py/blob/main/media/csharp 24x24.png"/>

Example: `cursive hello world!` returns 𝓱𝓮𝓵𝓵𝓸 𝔀𝓸𝓻𝓵𝓭!

There are no aliases for this utility.

<br />

## Creepy
Another utility similar to cursive, doublestruck etc. This one turns all letters into creepy letters..?

Supported Versions: <img src="https://github.com/prokenz101/utilities-py/blob/main/media/python 24x24.png"/> <img src="https://github.com/prokenz101/utilities-py/blob/main/media/csharp 24x24.png"/>

Example: `creepy hello world!` returns h̴̜̕ḗ̸̫̽l̸͔̠̝̪̯͇͐̓͆l̸͔̠̝̪̯͇͐̓͆o̵̧̜̖͈̲͔͂͋́͝ w̸͉͂̈́̅̌̊o̵̧̜̖͈̲͔͂͋́͝r̶͍̎l̸͔̠̝̪̯͇͐̓͆d̸͉͛̈́̊̍͘!

There are no aliases for this utility.

<br />

## Flip
~~Does a flip~~

This utility flips letters. There's not much more to it than that.

Supported Versions: <img src="https://github.com/prokenz101/utilities-py/blob/main/media/python 24x24.png"/> <img src="https://github.com/prokenz101/utilities-py/blob/main/media/csharp 24x24.png"/>

Example: `flip do a flip!` returns !dᴉlɟ ɐ op. (It also reverses the text.)

There are no aliases for this utility.

<br />

## Exponent
A utility that converts text into its superscript form.

Mostly used for exponents in math, like x². It is the same thing as x^2, but looks fancier.

Supported Versions: <img src="https://github.com/prokenz101/utilities-py/blob/main/media/python 24x24.png"/> <img src="https://github.com/prokenz101/utilities-py/blob/main/media/csharp 24x24.png"/>

Syntax: `exponent {text or numbers}`

Example: `exponent hello world 12345` returns ʰᵉˡˡᵒ ʷᵒʳˡᵈ ¹²³⁴⁵.

Aliases: `ep`

<br />

## MathItalic
A utility that converts text into its math italic form.

Supported Versions: <img src="https://github.com/prokenz101/utilities-py/blob/main/media/csharp 24x24.png"/>

Example: `mathitalic x + y = z` returns 𝑥 + 𝑦 = 𝑧.

Aliases: `mai`

<br />

## Remind
A utility that sends a reminder in the form of a notification.

Supported Versions: <img src="https://github.com/prokenz101/utilities-py/blob/main/media/python 24x24.png"/> <img src="https://github.com/prokenz101/utilities-py/blob/main/media/csharp 24x24.png"/>

Units:
```
"s" = second
"m" = minute
"h" = hour
```

Syntax: `remind {time} {text}`

Example: `remind 15s hello world` gives me a notification in 15 seconds.

Note: If you do not specify text, the utility will still work; instead telling you that the time is up.

There are no aliases for this utility.

<br />

## Title
A very simple utility that turns the first letter of text to uppercase.

Supported Versions: <img src="https://github.com/prokenz101/utilities-py/blob/main/media/python 24x24.png"/> <img src="https://github.com/prokenz101/utilities-py/blob/main/media/csharp 24x24.png"/>

Example: `title hello how are you doing` returns "Hello How Are You Doing"

There are no aliases for this utility.

<br />

## Uppercase
An extremely simple utility that turns all lowercase text into uppercase.

Supported Versions: <img src="https://github.com/prokenz101/utilities-py/blob/main/media/python 24x24.png"/> <img src="https://github.com/prokenz101/utilities-py/blob/main/media/csharp 24x24.png"/>

Example: `uppercase hello world` returns "HELLO WORLD".

Aliases: `upper`

<br />

## Lowercase
Another extremely simple utility that converts all uppercase text into lowercase.

Supported Versions: <img src="https://github.com/prokenz101/utilities-py/blob/main/media/python 24x24.png"/> <img src="https://github.com/prokenz101/utilities-py/blob/main/media/csharp 24x24.png"/>

Example: `lowercase HELLO WORLD` returns "hello world".

Aliases: `lower`

## Arrowmouse
A utility that starts an autohotkey, allowing you to move your mouse using the arrow keys on your keyboard.

Supported Versions: <img src="https://github.com/prokenz101/utilities-py/blob/main/media/python 24x24.png"/>

Syntax: `arrowmouse {enable or disable}`

There are no aliases for this utility.

<br />

## Snakecase
A utility that converts tesxt into snakecase.

Supported Versions: <img src="https://github.com/prokenz101/utilities-py/blob/main/media/csharp 24x24.png"/>

Example: `snakecase hello world` returns "hello_world".

There are no aliases for this utility.

<br />

## Camelcase
A utility that converts text to camelcase.

Supported Versions: <img src="https://github.com/prokenz101/utilities-py/blob/main/media/csharp 24x24.png"/>

Example: `camelcase hello world` returns "helloWorld".

There are no aliases for this utility.

<br />

## Format
A utility that formats text inside curly braces to utilities.

Supported Versions: <img src="https://github.com/prokenz101/utilities-py/blob/main/media/python 24x24.png"/> <img src="https://github.com/prokenz101/utilities-py/blob/main/media/csharp 24x24.png"/>

This one is a bit difficult to explain so I'll just use an example.

Example: `format {cursive hello} {doublestruck world}`

We can see in the example that two seperate commands are given in the same sentence, so utilities formats the sentence and turns it into "𝓱𝓮𝓵𝓵𝓸 𝕨𝕠𝕣𝕝𝕕".

Format only reads commands that are inside curly braces, if you put something inside curly braces that IS NOT a utilities command, then the program will error.

This is especially useful when typing out mathematical expressions with several exponents. Like
```bash
format x{ep 2} + y{ep 3} {cp divide} z{ep 4}
```
will turn into: x² + y³ ÷ z⁴.

This utility takes a bit longer to run that the others, due to it having to run several other functions and overall just do a lot of things, so you will have to be patient while running it.

There are no aliases for this utility.

<br />

## Percentage
A utility that finds the `n` percent of another number.

Supported versions: <img src="https://github.com/prokenz101/utilities-py/blob/main/media/csharp 24x24.png"/>

Syntax: `percentage <n>% of <num>`

Example: `percentage 23% of 400` returns 92.

The % after the first number and the `of` are required. Without them, the function will not run.

Aliases: `percent`, `%`

Example with alias: `% 50% of 971` returns 485.5

<br />

## Divide
A utility that divides two numbers, but instead of returning a decimal number, it will return the quotient as well as the remanderremainder.

Supported Versions: <img src="https://github.com/prokenz101/utilities-py/blob/main/media/csharp 24x24.png"/>

Example: `divide 12 7` will return "Answer: 1 and Remainder: 5".

Example 2: `divide 15 5` will return "Answer: 3".

There are no aliases for this utility.

<br />

## Cube Root
A utility which finds the cube root of a number, sends the answer as a notification and copies it to your clipboard.

Supported Versions: <img src="https://github.com/prokenz101/utilities-py/blob/main/media/python 24x24.png"/> <img src="https://github.com/prokenz101/utilities-py/blob/main/media/csharp 24x24.png"/>

This utility does make use of the `cbrt()` function in numpy.

Example: `cuberoot 729` returns 9.0

Aliases: `cbrt`

<br />

## HCF
A utility that finds the HCF of any amount of numbers.

Supported Versions: <img src="https://github.com/prokenz101/utilities-py/blob/main/media/python 24x24.png"/> <img src="https://github.com/prokenz101/utilities-py/blob/main/media/csharp 24x24.png"/>

**Note:** Numbers must be seperated with spaces, and no commas.

Example: `hcf 12 48 96` returns the HCF of those numbers, which is 12.

Aliases: `gcd`

<br />

## LCM
A utility that finds the LCM of any amount of numbers.

Supported Versions: <img src="https://github.com/prokenz101/utilities-py/blob/main/media/python 24x24.png"/> <img src="https://github.com/prokenz101/utilities-py/blob/main/media/csharp 24x24.png"/>

Similar to HCF, numbers must be seperated with spaces, and no commas.

Example: `lcm 12 128 256` returns the LCM of those numbers, which is 768.

There are no aliases for this utility.

<br />

## Fraction
A more complex utility which generates a fraction from a regular divison problem.

Supported Versions: <img src="https://github.com/prokenz101/utilities-py/blob/main/media/python 24x24.png"/> <img src="https://github.com/prokenz101/utilities-py/blob/main/media/csharp 24x24.png"/>

Example: `fraction pog1/2` returns ᵖᵒᵍ¹⁄₂

This command does work with letters; however, some letters are not there in subscript form, so you will be greeted by an error if you use them. For example: doing `fraction 1/b` will give you an error, because the letter b is not available in subscript form.

List of letters that are not available in subscript:
```
b, c, d, f, g, w, y and z
```

Aliases: `fc`

<br />

## Randnum
A utility that generates a random number, similar to the [random number generator](https://www.google.com/search?q=random+number+generator) that you find on google.

Supported Versions: <img src="https://github.com/prokenz101/utilities-py/blob/main/media/python 24x24.png"/> <img src="https://github.com/prokenz101/utilities-py/blob/main/media/csharp 24x24.png"/>

Syntax: `randnum <first number>, <second number>`

Example: `randnum 1, 5` generates a random number from 1 to 5.

**Note:** A comma is necessary for seperating the two numbers.

This utility makes use of the `randint()` function in `random`.

Aliases: `randint`

<br />

## Factorial
A utility that finds the factorial of a number. If you don't know what a factorial is, then read [this](https://en.wikipedia.org/wiki/Factorial).

Supported Versions: <img src="https://github.com/prokenz101/utilities-py/blob/main/media/python 24x24.png"/> <img src="https://github.com/prokenz101/utilities-py/blob/main/media/csharp 24x24.png"/>

Syntax: `factorial <number>`

Example: `factorial 15` returns 1307674368000.

This utility makes use of the `factorial()` function in the `math` module.

There are no aliases for this utility.

<br />

## CommaSeperator
A utility that adds commas to a number. This follows the international system of numbers where commas are placed every 3 numbers.

Supported Versions: <img src="https://github.com/prokenz101/utilities-py/blob/main/media/python 24x24.png"/> <img src="https://github.com/prokenz101/utilities-py/blob/main/media/csharp 24x24.png"/>

Example: `commaseperator 123456789` returns 123,456,789.

Aliases: `cms`

<br />

## Exit
Exits utilities.

Supported Versions: <img src="https://github.com/prokenz101/utilities-py/blob/main/media/csharp 24x24.png"/>

This will not give any sort of notification when it exits, it will just leave.

Example: `exit` will close utilities.

There are no aliases for this utility.

<br />

## Got any Doubts?
Feel free to contact me on discord.

```
101#9729
```
And also if there were any typos, please DM me on discord.
Adding songs should be easy! Simply put the lyrics for the song in the folder "to_process".

Each lyrics file should follow a specific format, although it's a pretty easy one. There are a series of fields, followed by the lyrics in one language, and then optionally the lyrics in english as well (if they're not already). Each section is separated by a line containing two or more '=' signs. This will be shown in more detail below.

## Header fields ##
Thy lyrics file should have some number of header fields as the first bunch of lines. the accepted fields are as follow:
* ARTIST - the name of the artist
* ALBUM - the name of the album
* SONG - the name of the song
* LANGUAGE - the language of the song
* CREDITS - the credits for the song. Who wrote it, etc. This is optional
* ALB_LINK- the name of the folder the album this belongs to resides in. This is conditionally optional 
* ART_LINK - the name of the folder the artist is under. This is conditionally optional
* SONG_LINK - the name of the file you want to save the song in. This is optional

If the ALB_LINK or ART_LINK fields are left out, the system searches for just the first word of the ALBUM or ARTIST field, puts it in lower case, and sets that as the save path. If the SONG_LINK field is left out, the new file will be saved under the same name as the file being processed.

Alternatively, you can set these fields more directly in the ARTIST or ALBUM fields, by surrounding part of the artist name or album name in curly brackets. For example, if the artist is Muireann Nic Amhlaoibh, and you know her records are under her last name, you can specify that by:

`ARTIST="Muireann Nic {Amhlaoibh}"`

If it still can't find the specified folders, for artist or album, don't worry! It'll prompt you for them at run time instead, at which point you'll have one more chance to fix that. If the truth is that album or artist simply don't exist on here yet, you can just hit enter. The system will just save it in the root directory, and you can move it around as you wish, or make the folders and then add it yourself afterwards. The point here is to give as much flexibility as possible here.

## Lyrics ##
The lyrics themselves are just plaintext. By default, python opens files as UTF-8 files, so if you include accent marks over characters that should process just fine. However, if you don't want to type accent marks (some systems that can be hard), I've programmed in some shortcuts as well. In these examples, I'm using a, but it works with any other vowels or valid characters as well:
* \\`a = à
* \\'a = á
* \\^a = â

Sometimes you want to do fancy things with your lyrics. Maybe only the chorus is in a different language, or maybe there's other forms of alternating languages. There's also capabilities for that built in!

To mark a specific verse or chorus as needing a translation, mark the first line of that with an exclamation mark followed by a unique identifier. Then, in the next section, start a block with that same exclamation mark + identifier. The system will find them and pair them up for you! An example is shown below:

    .
    .
    .
    !s1 Aoidh, na d\'ean cadal idir
    .
    .
    .
    ====
    .
    .
    .
    !s1 Aoidh, don't sleep at all tonight
    .
    .
    .

Gets parsed to:
| | |
|---|---|
| Aoidh, na dèan cadal idir | Aoidh, don't sleep at all tonight |

without the lines before it or after it getting formatted in that way.

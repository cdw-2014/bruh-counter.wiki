# Release 1.4 - July 21, 2020

New features:
- The recently played songs, the currently playing song, and the queued songs can be viewed using the bruhqueue command.
- The songs listed in the bruhqueue output can now be saved to a playlist and played back later using the bruhplaylist command. For example: <code>bruhplaylist create MyPlaylist1</code> to save playlist, and <code>bruhplaylist MyPlaylist1</code> to play it.
- Bruhvolume can be used by passing in a percentage from 0-100% or a floating point number from 0-1 as a parameter.

Bug Fixes:
- Fixed a bug causing the queue to not be cleared when bruhstop is used.

For the time being, the bruhqueue command is optimized and may take several seconds to respond. This issue will be fixed in an upcoming release, and other song information such as length, time queued, and suggester will also be available.

[Link to branch](https://github.com/cdw-2014/bruh-counter/tree/release/1.4)


***


# Release 1.3 - July 18, 2020

New features:
- Songs can be added to the start of the queue using the new bruhnext command. The song will play directly after the current song even if other songs have already been queued.
- The bot is becoming slightly more sentiment in this release. It will express confusion whenever a long, rambling message is sent that makes little to no sense.

Bug Fixes:
- Before the bot would trigger if it finds "bruh" anywhere in a message, including links. This was changed so that it will no longer trigger unless the word is used by itself.

While it doesn't effect bot usage, a test environment was also added in this release. This just means that WIP bot features can be tested with a different bot instance.

[Link to branch](https://github.com/cdw-2014/bruh-counter/tree/release/1.3)


***


# Release 1.2 - July 11, 2020

New features:
- Songs from YouTube can now be queued using the bruhplay command by entering the name of the video rather than the URL.
- Music can now be paused and resumed using the 'bruhpause' and 'bruhresume' commands.

For the time being, bruhsounds are disabled while bruhplay is in use. To use bruhsounds, you will have to use 'bruhstop' or manually disconnect the bot from the voice channel. This will clear the music queue.

[Link to branch](https://github.com/cdw-2014/bruh-counter/tree/release/1.2)


***


# Release 1.1 - June 30, 2020

Added support for enhanced polls with up to 4 options.

To create a simple poll with only upvote and downvote reaction options, use `!poll Are you having a good day?`

Now you can also use the following command with the proper quotation format to create polls with 2, 3, or 4 options:

`!poll -3 "What should we play?" "Minecraft" "CS:GO" "League of Legends"`

The first quotation block is the question followed by the three options. The same format can be used with "-2" or "-4" flags.

[Poll Example](https://imgur.com/a/dICnlIN)

[Link to branch](https://github.com/cdw-2014/bruh-counter/tree/release/1.1)
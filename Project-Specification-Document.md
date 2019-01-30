# Requirements Specification Document

## Purpose:
Solidify key concepts and features and make sure everybody is on the same page. Anything kept on this document means we agree on the core concepts. This can then be turned into an official SRS as we begin writing user stories and acceptance criteria.

## Project Title:
Jukebox Roundtable

## Project Description:
Jukebox Roundtable is a collaborative group playlist. Users can listen and contribute their own songs to the playlist.

## Core Functionality and Features:
* No Jukebox Roundtable accounts
* Each user gets 1 song per rotation (may change in “Party Mode” mentioned below
* Playlist is deleted after 30 minutes idle or 24 hours
* Join any playlist you have the room code for (can do via URL like plug.dj, where you join by going to jukebox.rt/<roomcode>
* Host/user distinction (carry over from House Party)
* Playlists are locked (host chooses a room code)
* Hosts can choose to enable “Party Mode”
* Features of “Party Mode” include:
* Approval/disapproval button for songs
* Vote to skip (after X% of votes)
* Steal a spot in queue (after certain number of thumbs up)
* Peek at next song
* Voting system
* Votes don’t do anything other than show approval/disapproval. This may be different in “Party Mode”
* When a user joins a playlist, they can immediately join the queue.
* This is not default, that way they can join to just listen too
* When they join the queue, they are added to the bottom of the playlist
* Hosts are unable to modify the ordering
* There is an invisible master playlist for the song order
* When a room expires, the room code is freed up and you must start a new one.
* You can pay a monthly fee to keep a permanent room code

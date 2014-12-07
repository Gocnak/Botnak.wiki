# Forming the Raffle

To start a raffle, type the following in chat:

    !startraffle <keyword> <time> <optional permission>

where

    <keyword> is the keyword users have to type to enter the raffle

    <time> is the time interval that the raffle will last for

    <optional permission> is the int permission of people allowed to enter the raffle, if not specified, defaults to everyone

The optional permission is not needed, however defining one allows you to exclude groups of certain permissions from the raffle.

# Usage

When the raffle is created, users have the defined time interval to say the keyword in the chat. The message doesn't need to start with a '!' but only needs the keyword contained in it. Users can only enter once, so spamming the command will not do anything to increase any odds.

After the time interval is passed, Botnak will [randomly select a user](https://github.com/Gocnak/Botnak/blob/master/src/main/java/util/misc/Raffle.java#L94) to be the winner.

# Example

Starting the raffle with

    !startraffle test 2m 1
will make donors, subs, and mods have 2 minutes to type "test" in the chat if they want to enter the raffle.


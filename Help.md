| Just want a quick list of commands? See [Quick Commands](https://github.com/rossjrw/tars/wiki/Quick-Commands) |
| --- |

### What is TARS?

TARS is an IRC bot primarily for aiding IO in social media promotion, but also has a bunch of other things it can do. The following is a list of all the commands that TARS knows.

Whenever you see a command such as `.search`, keep in mind that you can also use this command by pinging TARS at the start of your message: `TARS: search`

Command templates: `.commandname requiredargument [optionalargument] [--tagged taggedargument]`

"commandname" is the name of the command. "requiredargument" is required. Anything in [square brackets] is not required. Tagged arguments must come after their tag - for example, in the above command `.commandname requiredargument --tagged taggedargument` is valid, but `.commandname requiredargument taggedargument` is not.

### Table of Contents
* [Features](#noncommand)
    * [SCP-matching](#scpmatch)
    * [Chevronning](#chevronning)
    * [Joining/Leaving](#jl)
    * [Deferral](#deferral)
* [General Commands](#general)
    * [Help](#help)
    * [Search](#search)
    * [Last Created](#lastcreated)
    * [Regex Search](#regexsearch)
    * [Show More](#showmore)
    * [Tags](#tags)
    * [User](#user)
    * [Author Page](#au)
    * [Alias](#alias)
    * [Seen](#seen)
* [Staff-Only Commands](#staffonly)
    * [Promote](#promote)
* [Controller-only Commands](#controller)
* [Gimmick Commands](#gimmick)

<br>

<a name="noncommand" />

# Features

Usually TARS is operated with specific commands, but it has some features that aren't command-related.

<a name="scpmatch" />

## SCP-matching

TARS will automatically provide a link for a message that's just an SCP number (it'll ignore any pings in the message). It'll also provide a link for a message that contains an SCP number prefixed with "!", e.g. "!SCP-4000".

<a name="chevronning" />

## Chevronning

`TARS: ^`

Tagging TARS in a message that's just a caret (or a chevron) is like saying "TARS, take a good hard look at the last message that was posted". TARS will take a look at the message above the chevron and attempt to parse any command that's there. If it doesn't find anything, it'll move up to the previous message, and will keep doing so until it finds a command.

Chevronning has a variety of effects:
* If the message contains any SCP numbers, TARS will provide links for them all
* If the whole message body, minus any pings, is a match for an article on the wiki, TARS will provide a link for it
* If TARS finds a command that starts with the wrong character (e.g. `!search` or `search`), it will execute it
* If TARS finds a command that it previously ignored because another bot was present, it will execute it
* Otherwise, TARS will not do anything.

Append a number after the chevron to change how many messages are checked, e.g. `TARS: ^ 20`. There is a hard limit of 50, and the default is 10.

Change the number of chevrons to skip commands. `^` will execute the first command that is found, `^^` will skip the first command and execute the second command, and so on.

An empty message that pings TARS and nothing else, eg `TARS:`, is equivalent to `TARS: ^ 1`.

<a name="jl" />

## Joining/Leaving

TARS will join any channel that it's invited to. This channel will be added to the auto-join list.

If TARS is kicked from a channel, it will leave, and the channel will be removed from the auto-join list.

<a name="deferral">

## Deferral (to other bots)

If someone posts a command like `.help` in a channel, if there are multiple bots there, they may all try to parse it at once! To avoid this, SCP IRC bots are in a hierarchy in which the bot at the top will always try to parse the command, and all the other bots will only try to parse it if all the bots above them in the hierarchy are not present.

jarvis is at the top of the hierarchy. Secretary_Helen is next. TARS is right at the bottom.

If jarvis or Secretary_Helen are in the channel, TARS will ignore any commands that they would usually pick up on. Look for 🇯 and/or 🇭 after the command name to see whether or not this is the case for each command.

However, if either of those bots fails the request (e.g. not finding anything in a **`.search`**) then TARS will automatically try as well. (If TARS also fails to find anything, it won't say anything.)

To force TARS to parse a command, either ping it at the start of the message, or prefix the command with two dots, e.g. **`..search`**. jarvis and Secretary_Helen won't pick up on it.

<br>

<a name="general" />

# General Commands

<a name="help" />

## .help 🇯 🇭

Provides a link to both this page and [Quick Commands](https://github.com/rossjrw/tars/wiki/Quick-Commands).

<a name="search" />

## .search, .sea, .s 🇯 🇭

Searches the wiki for pages, and provides URLs and basic info about the page that matches your search criteria.

`.search [title] [--tags tags] [--author author] [--rating rating] [--created created] [--fullname] [--regex] [--summary]`

* **title**<br>
Search for pages whose title contains all of these words. Words are space-separated. If neither **-f** nor **-x** are present, anything wrapped in quotes (`"`) will be treated as a single word. Not case sensitive.
* **--tags, -t**<br>
Filter pages by tags. `+scp` means pages tagged scp. `-scp` means pages not tagged scp. Default is "+".
* **--author, -a**<br>
Filter pages by exact author name.
* **--rating, -r**<br>
Filter pages by a rating number. Prefix the number with any of `>`, `<`, `=`. Default is `>`. Can also specify a range of ratings with two dots, e.g. `20..50`.
* **--created, -c**<br>
Filter pages by date of creation. Rewrite dates are ignored. Date must be of the format YYYY-MM-DD, YYYY-MM or YYYY. Can use the same prefixes as **rating**, and also supports ranges of dates in the same way.<br>
* **--category, -y**<br>
Exactly the same as **--tags**, except for Wikidot categories instead. Reminder: the default page category is "_default".
* **--fullname, -f**<br>
Instead of searching for all words in **title**, TARS will search for a page that exactly matches the **title** (SCP titles included).
* **--regex, -x**<br>
Instead of treating **title** as a series of words, TARS will treat it as a single regular expression. If **-x** is specified, **-f** will do nothing. You must start and end the regular expression with `/`.
* **--random, -n, -d**<br>
If your search matches more than one article, TARS will return a random one from the list.
* **--summary, -s, -u**<br>
Instead of providing a link to a single article, TARS will summarise all articles that match the search criteria.

Example: `TARS: search -t +scp +meta -r >100 -c 2014` - _matches pages tagged both "scp" and "meta", with a rating of more than 100, posted in 2014._

Example: `.s Insurgency --rating 20..80 --created 2018-06..2018` - _matches pages that contain the word "Insurgency" in the title, which have a rating of between 20 and 80, and were created between June 1st 2018 and the end of 2018._

If TARS finds more that one article that matches your criteria, it will provide a list of matches and ask if you meant any of them. To pick your article from the list, see the **`showmore`** command.

<a name="lastcreated">

## .lastcreated, .lc, .l, .recent 🇯 🇭

TARS will generate a list of the 3 most recently created pages.

`.lastcreated [--tags tags] [--author author] [--rating rating] [--created created] [--fullname]`

* **--tags, -t**
* **--author, -a**
* **--rating, -r**
* **--created, -c**
* **--category, -y**<br>
Exactly the same implementation as **`.search`** for additional filtering before showing the results.

Example: `.lc -a Croquembouche` - _shows the last 3 articles posted by Croquembouche._

<a name="regexsearch" />

## .regexsearch, .regexsea, .rsea, .rs

Exactly the same as **`search`**, except the **--regex** flag is enabled by default.

Example: `.rs /^SCP-\d*2/` - _matches articles that start with "SCP-" followed by any amount of numbers so long as that number ends in a 2_

<a name="showmore" />

## .showmore, .sm 🇯 🇭

When TARS presents you with a list of articles to pick from, use this command to pick which one you want to see.

Example: `.sm 2` - _pick the 2nd article from the list_

Anyone can **`.sm`** one of TARS' lists, even if they didn't send the command that created it.

You can always **`.sm`** the last list that TARS created in a given channel, even if TARS has been offline. When a new list is created in a channel, it will overwrite the old list.

Over time, TARS will learn which articles are picked more often than others, and will move those to the top of the list.

<a name="tags" />

## .tags 🇯

Find pages with the given tags.

`.tags tale alchemy-department` is the same as `.search -t +tale +alchemy-department`.

<a name="user">

## .user 🇯 🇭

`.user username`

Fetches the Wikidot user page for a given user. Must specify their Wikidot username exactly.

<a name="au" />

## .authorpage, .author, .au 🇯 🇭

`.au [username]`

Fetches the author page for a given user. You must specify their Wikidot name exactly, although if you name an IRC user, TARS will check its list of aliases (see **`.alias`**) as well. If you don't specify anyone, TARS will try to find your author page instead (and it'll check your aliases, too).

<a name="alias" />

## .alias

`.alias [names] [--remove] [--list]`

Add an alternate name(s) for yourself into TARS' database. These names are used for **`.authorpage`** and **`.seen`**.

* **names:**<br>
A list of names to associate with your current IRC name. Separate multiple names with spaces. If your name contains a space, wrap it in quotes.
* **--remove, r:**<br>
Instead of being added to the database, the names will be removed.
* **--list, -l:**<br>
List all aliases associated with your name.

If TARS notices that you look up a single person a lot, it'll ask if that person is you and recommend that you add that name as an alias. It will only do this once.

Example: `.alias "James Bond" James_Bond 007`

<a name="seen" />

## .seen 🇯 🇭

`.seen name`

TARS will tell you when this user was last active.

It'll tell you two things:
1. When the user last sent a message in this channel
2. When the user last sent a message in any channel

<br>

<a name="staffonly" />

# Staff-Only Commands

Some commands are reserved for SCP staff only.

<a name="promote" />

## .promote

Promote an article or message on SCP social media.

`.promote [message] [--article article] [--image image] [--facebook image] [--twitter image] [--tumblr image] [--reddit] [--instagram]`

* **message**<br>
The message to be posted in the announcement. If you don't supply a message, TARS will ask you for separate messages.
* **--article, -a**<br>
The full URL of the article that needs promotion.
* **--image, -m**<br>
The full URL of an image to send with the post.
* **--facebook, -f**<br>
* **--twitter, -w**<br>
* **--tumblr, -b**<br>
* **--reddit, -r**<br>
* **--instagram, -i**<br>
Include any or all of these tags to post to the respective social media accounts. Include a "true" or "false" after each one to include the image specified in **--image**. Default is "true". Reddit will always be false and Instagram will always be true (if you don't specify an image, you won't be able to post to Instagram).

The **`.promote`** command can only be used by an **operator** or higher in #site42, the Internet Outreach channel.

Once you've called **`.promote`**, TARS will message you privately. This private conversation will not be logged and the bot owner will not have access to these message. TARS will take you through a series of simple questions to confirm that you do actually want to post things to the social media accounts.

TARS will ask you for passwords and/or API keys to the accounts. These are necessary in order for TARS to post. At the end of the session, you'll be asked whether or not you want to keep the passwords saved. If you do, it'll make things faster next time by keeping the passwords in an encrypted file. If you don't, the passwords will be purged.

At any point during the session, type "ABORT" to cancel everything.

<br>

<a name="controller" />

# Controller-only Commands

The following commands will only work if you are a Controller of TARS. The bot owner picks who the Controllers are.

* **.join channel:** Join a channel
* **.leave [channel]:** Leave the current channel or a given one
* **.die, .shutdown, .kys:** Robots dream of electric sheep
* **.autojoin [--list] [--add channels] [--remove channels]:** View, add to or remove from the autojoin list
* **.ff [--add ff] [--remove ff] [--list]:** You know what this does already

<br>

<a name="gimmick">

# Gimmick Commands

The following commands are just simple gimmicks, usually added by request.

* **hug:** Hugs!
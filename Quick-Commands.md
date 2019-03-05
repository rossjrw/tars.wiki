| Need more detail? See [Help](https://github.com/rossjrw/tars/wiki/Help) |
| --- |

Whenever you see a command such as `.search`, keep in mind that you can also use this command by pinging TARS at the start of your message: `TARS: search`

If jarvis or Secretary_Helen are in a channel, TARS will ignore any commands that they would usually pick up on. However, if either of those bots fails the request (e.g. not finding anything in a **`.search`**) then TARS will try as well.

To force TARS to parse a command, either ping it at the start of the message, or prefix the command with a "t", e.g. **`.tsearch`**.

##### Table of Contents
* [Non-Commands](#noncommand)
    * [SCP-matching](#scpmatch)
    * [Chevronning](#chevronning)
    * [Joining/Leaving](#jl)
* [General Commands](#general)
    * [Search](#search)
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


***


<a name="noncommand" />

# Non-Commands

<a name="scpmatch" />

## SCP-matching

TARS will automatically provide a link for a message that's just an SCP number (it'll ignore any pings in the message). It'll also provide a link for a message that contains an SCP number prefixed with "!", e.g. "!SCP-4000".

<a name="chevronning" />

## Chevronning

`TARS: ^`

Force TARS to parse the previous message. Append a number after the chevron to change how many messages are checked, e.g. `TARS: ^ 20`. Max 50, default 10. Add chevrons to skip commands.

<a name="jl" />

## Joining/Leaving

`/invite` and `/kick`.

<a name="general" />

# General Commands

<a name="search" />

## .search, .sea, .s

Searches the wiki for pages, and provides URLs and basic info about the page that matches your search criteria.

`.search [title] [--tags tags] [--author author] [--rating rating] [--created created] [--fullname] [--regex] [--summary]`

* **title**<br>
Search for pages whose title contains all of these words.
* **--tags, -t**<br>
Filter pages by tags.
* **--author, -a**<br>
Filter pages by exact author name.
* **--rating, -r**<br>
Filter pages by a rating number.
* **--created, -c**<br>
Filter pages by date of creation.
* **--category, -y**<br>
Filter pages by Wikidot categories.
* **--fullname, -f**<br>
Force exact match of title.
* **--regex, -x**<br>
Switch to regex search.
* **--summary, -u, -s**<br>
Generates a summary instead of providing links.

<a name="regexsearch" />

## .regexsearch, .regexsea, .rsea, .rs

`.rs [arguments]` = `.s -x [arguments]`

<a name="showmore" />

## .showmore, .sm

`.sm [number]`

Pick an item from a list.

<a name="tags" />

## .tags

Find pages with the given tags.

`.tags [arguments]` = `.s -t [arguments]`

<a name="user" />

## .user

`.user username`

Fetches the Wikidot user page for a given user.

<a name="au" />

## .authorpage, .author, .au

`.au [username]`

Fetches the author page for a given user.

<a name="alias" />

## .alias

`.alias [names] [--remove] [--list]`

Add an alternate name(s) for yourself into TARS' database.

<a name="seen" />

## .seen

`.seen name`

TARS will tell you when this user was last active.

<a name="staffonly" />

# Staff-Only Commands

<a name="promote" />

## .promote

`.promote [message] [--article article] [--image image] [--facebook image] [--twitter image] [--tumblr image] [--reddit] [--instagram]`

Promote an article or message on SCP social media.

<a name="controller" />

# Controller-only Commands

* **.join channel:** Join a channel
* **.leave:** Leave the current channel
* **.die, .shutdown, .kys:** Shutdown TARS completely
* **.autojoin [--list] [--add channels] [--remove channels]:** View, add to or remove from the autojoin list
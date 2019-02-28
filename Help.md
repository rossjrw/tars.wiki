TARS is an IRC bot primarily for aiding IO in social media promotion, but also has a bunch of other things it can do. The following is a list of all the commands that TARS knows.

Whenever you see a command such as `.search`, keep in mind that you can also use this command by pinging TARS at the start of your message: `TARS: search`

# General Commands

## .search, .sea, .s

`.search [title] [--tags tags] [--author author] [--rating rating] [--created created] [--fullname] [--regex] [--summary]`

* **title**<br>
Search for pages whose title contains all of these words. Words are space-separated. Anything wrapped in quotes will be treated as a single word.
* **--tags, -t**<br>
Filter pages by tags. `+scp` means pages tagged scp. `-scp` means pages not tagged scp. Default is "+".
* **--author, -a**<br>
Filter pages by exact author name.
* **--rating, -r**<br>
Filter pages by a rating number. Prefix the number with any of `>`, `<`, `=`. Default is `>`. Can also specify a range of ratings with two dots, e.g. `20..50`.
* **--created, -c**<br>
Filter pages by date of creation. Rewrite dates are ignored. Date must be of the format YYYY-MM-DD, YYYY-MM or YYYY. Can use the same prefixes as **rating**, and also supports ranges of dates in the same way.
* **--fullname, -f**<br>
Instead of searching for all words in the **title**, TARS will search for a page that exactly matches the **title** (SCP titles included).

* **--regex, -r**<br>
Instead of treating the **title** as a series of words, TARS will treat it as a single regular expression. If **-r** is specified, **-f** will do nothing. You must start and end the regular expression with `/`.

* **--summary, -u, -s**<br>
Instead of providing a link to a single article, TARS will summarise all articles that match the search criteria.

Example: `TARS: search -t +scp +meta -r >100 -c 2014`

If TARS finds more that one article that matches your criteria, it will provide a list of matches and ask if you meant any of them. To pick your article from the list, see the `showmore` command.
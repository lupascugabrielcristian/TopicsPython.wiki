## Commands
### Topics
Show all topics<br>
`sat`

Show specific topic<br>
`swt index`

Add new topic <br>
`at title=[new_title]`

Remove a topic <br>
`rt index`

Change title <br>
`ct index title=[new_title]`

Change comment <br>
`cc index comment=[new_comment]`

### Links
Add new link <br>
`al index link=[newlink]`

Remove a link <br>
`rl index link=[link_index]`

Change a link<br>
`cl index link=[link_index] new=[new_link]`

Add new tag to a link<br>
`tag index link=[link_index] t=[tag_string] t=[tag_string]`

### Searching
Search topics by title<br>
`st search=[search_text]`

Search in tags<br>
`stags search=[search_text]`

### Datastore
Save to datastore<br>
`save`

Use specific datastore <br>
`use db=[json_file_name]`

SEARCH_IN_LINKS_COMMAND = "sl"
SHOW_COMMANDS = "sc"
PRINT_COMMAND = "com"


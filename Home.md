## Prequisites
python2

## Start
python2 jsondata.py

## Commands
### Topics
Show all topics<br>
`sat`

For the following commands, _index_ is the number corresponding to the topic displayed with _sat_ command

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

General search <br>
`search [query1] [query2] ...`

### Datastore
Save to datastore<br>
`save`

Use specific datastore <br>
`use db=[json_file_name]`

Download data stores<br>
`download`

Show available datastores<br>
`dbs`


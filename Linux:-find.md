## Find files
`find <dir> -type f`

## Find directories
`find <dir> -type d`

## Find files by name
`find . -name '<filename>'`

## Find a file without a specific word
`find . ! -name '*<word>*'`

## Find files by extension:`
`find . -name '*.<extension>'`

## Find and run a command:
`find <dir> -type f -exec <command> {} \;`

`find <dir> -type d -exec <command> {} \;`

## Find files older than x time:
`find <dir> -mtime <x>`

## Find file newer than x time:
`find <dir> -mtime +<x>`
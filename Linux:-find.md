## find files
`find <dir> -type f`

## find directories
`find <dir> -type d`

## find files by name
`find . -name '<filename>'`

## find a file without a specific word
`find . ! -name '*<word>*'`

## find files by extension:`
`find . -name '*.<extension>'`

## find and run a command:
`find <dir> -type f -exec <command> {} \;`

`find <dir> -type d -exec <command> {} \;`

## find files older than x time:
`find <dir> -mtime <x>`

## find file newer than x time:
`find <dir> -mtime +<x>`
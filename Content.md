## PROMPTS

* Given a configuration task, use Business Manager to work with Content Assets, Content Slots and Content Folders

## Content Link functions

$url()$ - creates an absolute URL that retains the protocol of the outer request
$httpUrl()$ - creates an absolute url, but with the http protocol,
$httpsUrl()$ - creates an absolute url, but with the https protocol,
$include()$ - can be used to include the result of another server call

example"

`<a href="$url('Search-Show', 'cgid', 'mens')$" >`

1st param : 'controller-function'

2nd param: resource type

3rd param: identifier
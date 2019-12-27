# Overview
[Git](http://git-scm.com) is an amazing distributed version control system (DVCS).  Unfortunately using it directly can be cryptic and require some practice to use properly.

# Commands
* __Update from remote:__  `git pull --rebase`

## Tags
* __Add a tag:__ `git tag -a [tag] -m "[message]"`
* __List tags:__ `git tag -l`
* __Remove a tag locally:__  `git tag -d [tag]`
* __Remove a tag remotely:__  `git push origin :refs/tags/[tag]`

# Troubleshooting

## Commit Issues With vi
* __Problem:__  when committing or merging you get a message such as, "There was a problem with the editor 'vi'."
* __Solution:__ `git config --global core.editor $(which vim)`
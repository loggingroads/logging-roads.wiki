# To deploy to the staging

`git push`

# To deploy to production at loggingroads.org 

*this is a bit of a hack, will clean up*

* cd into logging-roads directory
* `jekyll serve --baseurl '' `
* kill the server process (`ctrl-c`)
* `scp -r -P 2020 _site/ <username>@loggingroads.org:/home/james/dev/site/`

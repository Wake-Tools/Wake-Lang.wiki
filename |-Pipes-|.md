Wake use the Pipes and Filters unix style.

> command1 `|` command2 `|` command3

This usually connect std to stdout, so we create a pipeline

###### Example filter file content, before sending output to app:

cat file | grep filter | app


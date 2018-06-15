## Basics

Action                                        | Command
----------------------------------------------|--------------
Prefix combo                                  | `ctrl + space`
list every bound key and tmux command it runs | `tmux list-keys`
list every tmux command and arguments         | `tmux list-commands`
list every session, window, pane, its pid     | `tmux info`
reload tmux config                            | `tmux source-file ~/.tmux.conf` or `prefix + r`

## Session Management

Action                          | Command
--------------------------------|-----------------
create new tmux session         | `tmux new -s session_name`
attach to existing tmux session | `tmux attach -t session_name`
switch to existing session      | `tmux switch -t session_name`
list tmux sessions              | `tmux list-sessions`
detach from current session     | `tmux detach` or `prefix + d`

## Window Management

All actions can be run by typing `tmux <action>`

Action                | Command
----------------------|----------
new-window            | `prefix + c`
select-window -t :0-9 | `prefix + 0-9`
rename-window         | `prefix + ,`
move window           | `ctrl + shift + left or right`

## Pane Management

Action                       | Command       
-----------------------------|---------------
split-window (vertical)      | `prefix + |`
split-window -h (horizontal) | `prefix + -`
swap-pane -[UDLR]            | `prefix + { or }`
select-pane -[UDLR]          | `prefix + [HJKL]


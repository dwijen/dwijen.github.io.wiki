## Commands

The Prefix key is **ctrl+b**

*  To Create a session 
   > tmux 

*  To create another session from tmux session 
   > prefix + c

* To  exit from a session 
   > ctrl + d

* To split a tmux session in mutiple pane
  > prefix + % 
  >
  > prefix + "

* Navigate between panes
  > ctrl +b  arrow key 

* To go to next or previous tmux terminal in the same session 
  > prefix + n 
  >
  > prefix + p

* To go to a pan 
  > prefix + <pane_number>
  >
  > prefix +3 will take to pane 3 in the same window

* To list down all the windows in a tmux session 
   > prefix + w

* To list down all the session in a tmux session 
   > prefix + s

* To list down all key shortcut
  > prefix + ?

* To detach a session and run in background
  > prefix + d

* To attach to a session name top 
   > $ tmux attach -t top

* To show list of tmux session 
   > $ tmux ls

* To rename the session name from tmux session
  > prefix + $
  >
  > After that enter the new session name 

* To rename the session name from terminal
  > tmux rename-session -t old_name new_name

* Create a new tmux sesion with name
  > tmux new -s session_name

* If you have multiple windows in a session. You want to zoom a particular window.
   > Go to the windows and press **prefix +z**
   >
   > To zoom back out press **prefix + z** again

* To resize the pane 
  > prefix: resize pane -D 30 (Down by 30 pixel)
  > 
  > prefix: resize pane -U 30 (Up by 30 pixel) 
  >
  > Similarly can use Left(-L) and right(-R)

* To kill a tmux session 
  > tmux kill-session -t session_name

> tmux custom config can be done by creating ~/.tmux.conf file

* To add scrolling in a pane 
  > prefix + [
  >
  > It will take to copy mode and you can use arrow key to go up and down 
  >
  > To exit from copy mode press q


*  Enable mouse mode in tmux
    > Prefix + : set mouse on 
    > 
    > try clicking or resizing now and scroll


#### You can create a tmux script also 
   ```shell
   SESSION=dev
   tmux new-session -d -s $SESSION
   tmux new-window -t $SESSION:1 -n 'window_name'
   tmux select-window -t $SESSION:1
   tmux split-window -h 
   tmux send-keys 'cd/example/react; python -m SimpleHTTPServer' C-m 
   tmux attach -t $SESSION
   ```

   > Execute the above script like : sh script.sh , it will create a session name **dev** with two windows 
   > 
   > It will split the window
   > 
   > Also run the command to execute SimpleHttpServer. The C-m represents enter key


#### Pair Programming 
* ssh to a same server . I call it terminal 1 and terminal 2.
* After that, from terminal 1 create a tmux session
    * tmux new-session -s pair
    > It will launch a tmux session
* Now from terminal 2 
   * execute tmux ls 
   * You will see the pair session 
   * execute tmux attach -t pair

* That's it. Now both are shared and both will be seeing the same screen


## TODO
Copy Paste in TMUX

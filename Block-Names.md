Each block has a unique identifier that can be used to pick it out in an `onChange` function. Here's a list of them:
```
motion_movesteps
motion_turnright
motion_turnleft
motion_pointindirection
motion_pointtowards
motion_gotoxy
operator_add
operator_subtract
operator_multiply
operator_divide
operator_random
operator_lt
operator_equals
operator_gt
operator_and
operator_or
operator_not
operator_join
operator_letter_of
operator_length
operator_mod
operator_round
operator_mathop
wedo_setcolor
wedo_motorspeed
wedo_whentilt
wedo_whendistanceclose
control_wait
control_repeat
control_forever
control_if
control_if_else
control_wait_until
control_repeat_until
control_stop
control_start_as_clone
control_create_clone_of
control_delete_this_clone
event_whenflagclicked
event_whenbroadcastreceived
event_broadcast
event_broadcastandwait
```

This list was generated with the following code:
```
var names = "";
sb3theme.onChange(function(name, block, classes, blockData) {names += name + "\n";});
```
...and then opening each tab of the flyout.
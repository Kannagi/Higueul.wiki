`jump` allows you to jump into a label, but it can be a pointer, you simply put the name of its variable.

Labels are written with name + `:`

You can use them in your code, the labels do not create an error, but you can have a warning if it does not exist (that the label has the value zero).

Example:
```
jump label:;

label:

jump varptr;

.data.l label:;
```
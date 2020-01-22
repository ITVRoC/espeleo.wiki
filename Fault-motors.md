### Steps to reset a fault motor

If one or more of espeleo motors are in fault, you must reset them until they're working in order to use the robot.

To reset fault motors, run this line in Terminal:

```
ps -ef | grep 'lib/kacanopen/kacanopen_espeleo_bridge' | awk '{print $2}' | head -n 1 | xargs kill -9
```

 
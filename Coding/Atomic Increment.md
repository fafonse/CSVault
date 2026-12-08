A hardware-based increment that forces incrementation to be linearized/serialized.

- Basically if you're incrementing a counter with 2 different [[Thread|threads]], atomic increment prevents a *race condition*. 
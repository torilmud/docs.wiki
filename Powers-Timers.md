
[//]: # (Info for timerOptions is found in 5.json under domains. Please do not alphabetize to allow easy updating!)

# Powers: Timers

The timer option is an array of options that can contain up to three values.

**Format:**

```json
"timer": {
    "timerDuration": <duration #>,
    "timerCycles": <cycle #>,
    "timerOptions": [ "<options>" ]
},
```

* `timerDuration`: How long does the timer last?

* `timerCycles`: How many cycles does the timer go through during its duration?

* `timerOptions`: Array of options for the timer. Pick _`ONE`_ from the list below.

## Timer Options

* `Initial`
* `Restricted`
* `Persistent`
* `Single`
* `No radius`
* `Retarget`
* `No drag`

Sir Timealot has two core objects that store timers: 

## TimerSet

The TimerSet holds multiple timers. It serves to show a page of timers.

A TimerSet can first start timing by:
* Starting the first timer
* Starting all the timers
* Starting no timers -- each one must be individually activated

When a page of timers are paused, the TimerSet needs to know which timers are running, so that it can restart them.

This leads to the following spec:

```javascript
{
  name: myTimer,
  next: [myTimer1, myTimer2,... myTimerN], // Governs which timers will start on first run, and which will reset
  running: [myTimer1, myTimer2,... myTimerN], // Governs which timers will pause/play
}
```

## Timer

An individual timer. 

```javascript
{
  name: myTimer1,
  next: myTimer2, // When this completes, do we auto-start another timer?
  state: 'paused',  // Allows for individual toggling of timers
  alarm: 'ding',  // Not implemented
  startTime: [date Date],  // When was this started? Allows us to set startTimes to past if we're not running in the foreground, but a timer should've been started
  currentTime: 12400, // How much time is left. Allows for toggling of timers individually or globally, without losing any user-generated pause time
}
```
# Description
- The server has Time Cycle which manages player's everything  
- Sequence: `WaitingTime -> MakingTime -> TestingTime -> ChallengingTime  -> WaitingTime -> ...` (cycle)
-----
# RelayTime List
## `WaitingTime`
> - start: when someone becomes a maker with breaking room core
> - end: after WaitingTime time
> - Maker(`Waiter`): prepare for next Time
> - Challenger(`Waiter`): prepare for next Time

## `MakingTime`
> - start: after WaitingTime
> - end: after MakingTime time or maker end up making room or maker quit the server
> - Maker(`Maker`): make room(should put core block)
> - Challenger(`Waiter`): enjoy other rooms

## `TestingTime`
> - start: after MakingTime
> - end: after success for testing or fail for testing or maker quit the server
> - Maker(`Tester`): should clear own room for certainty
> - Challenger(`Waiter`): enjoy other rooms

## `ChallengingTime`
> - start: after ChallengingTime(previous) or after TestingTime
> - end: after someone break the core
> - Maker(`Viewer`): just watch
> - Challenger(`Challenger`): try to find the core



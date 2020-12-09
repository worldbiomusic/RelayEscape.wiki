# Description
- The server has Time Cycle which manages player's everything  
- Sequence: `WaitingTime -> MakingTime -> TestingTime -> ChallengingTime  -> WaitingTime` (cycle)
-----
# RelayTime List
## `WaitingTime`
> - start: when someone becomes a maker with breaking room core
> - end: after WaitingTime time
> - content: maker and challenger can prepare for next Time

## `MakingTime`
> - start: after WaitingTime
> - end: after MakingTime time or maker end up making room or maker quit the server
> - content: maker can make room and challengers can enjoy other rooms

## `TestingTime`
> - start: after MakingTime
> - end: after success for testing or fail for testing or maker quit the server
> - content: maker should clear own room for certainty and challengers can enjoy other rooms

## `ChallengingTime`
> - start: after ChallengingTime(previous) or after TestingTime
> - end: after someone break the core
> - content: challengers try to find the core


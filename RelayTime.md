# `English`
# Description
- The server has Time Cycle which manages player's everything  
- Sequence: `WaitingTime -> MakingTime -> TestingTime -> ChallengingTime  -> WaitingTime -> ...` (cycle)
- At the beggining of each time, goods that math the role of the RelayTime are automatically add to inventory
- Every RelayTime has its own life time, after the end of the life time, it automatically moves to the next RelayTime according to the cycle flow

-----
# RelayTime List
## [WaitingTime][WaitingTime]
> - start: when someone becomes a maker with breaking room core
> - end: after WaitingTime time
> - Maker(`Waiter`): prepare for next Time
> - Challenger(`Waiter`): prepare for next Time

## [MakingTime][MakingTime]
> - start: after WaitingTime
> - end: after MakingTime time or maker end up making room or maker quit the server
> - Maker(`Maker`): make room(should put core block)
> - Challenger(`Waiter`): enjoy other rooms

## [TestingTime][TestingTime]
> - start: after MakingTime
> - end: after success for testing or fail for testing or maker quit the server
> - Maker(`Tester`): should clear own room for certainty
> - Challenger(`Waiter`): enjoy other rooms

## [ChallengingTime][ChallengingTime]
> - start: after ChallengingTime(previous) or after TestingTime
> - end: after someone break the core
> - Maker(`Viewer`): just watch
> - Challenger(`Challenger`): try to find the core
---------------------------------------------------------------------------------------------------------------------
---------------------------------------------------------------------------------------------------------------------
---------------------------------------------------------------------------------------------------------------------
# `Korean`
# 설명
- 이 서버는 유저의 모든걸 관리하는 시간사이클 가지고 있습니다
- 순서: `WaitingTime -> MakingTime -> TestingTime -> ChallengingTime  -> WaitingTime -> ...` (cycle)
- 매 타임이 시작될 때마다 `해당 타임의 역할`에 맞는 굿즈가 자동으로 인벤토리에 지급됩니다
- 모든 시간사이클은 각자의 수명시간을 가지고 있습니다. 수명시간이 다 한 후에는 사이클흐름에 맞게 다음 시간사이클로 자동으로 넘어갑니다
-----
# RelayTime List
## [WaitingTime][WaitingTime]
> - 시작: 누군가 core를 부셔서 maker가 됬을 때
> - 끝: WaitingTime 후에
> - Maker(`Waiter`): 다음 시간 준비
> - Challenger(`Waiter`): 다음 시간 준비

## [MakingTime][MakingTime]
> - 시작: WaitingTime 후에
> - 끝: MakingTime 후에 or maker가 룸 다 만들었을 때 or maker 가 서버를 나갔을 때
> - Maker(`Maker`): 룸을 만듬(코어 놓아야 함)
> - Challenger(`Waiter`): 다른 룸 즐기기

## [TestingTime][TestingTime]
> - 시작: MakingTime 후에
> - 끝: success 성공 or 실패 or maker 가 서버를 나갔을 때
> - Maker(`Tester`): 확실성을 위해서 테스트를 성송해야 함
> - Challenger(`Waiter`): 다른 룸 즐기기

## [ChallengingTime][ChallengingTime]
> - 시작: ChallengingTime(previous) 후에 or TestingTime 후에
> - 끝: 누군가 코어를 부쉈을때
> - Maker(`Viewer`): 관전
> - Challenger(`Challenger`): 코어를 찾기




[WaitingTime]: https://github.com/worldbiomusic/RelayEscape/wiki/WaitingTime
[MakingTime]: https://github.com/worldbiomusic/RelayEscape/wiki/MakingTime
[TestingTime]: https://github.com/worldbiomusic/RelayEscape/wiki/TestingTime
[ChallengingTime]: https://github.com/worldbiomusic/RelayEscape/wiki/ChallengingTime
# Methods
* `void` AddUnit(TeamUnitType team, string unit)
* `void` CallCICar()
* `void` CallMTFHelicopter()
* `void` DimScreen()
* `void` End()
* `void` ForceTeamRespawn(bool isCI)
* `void` InvokeStaticMethod(this Type type, string methodName, object[] param)
* `void` RemoveUnit(int id)
* `void` RenameUnit(TeamUnitType team, int id, string newName)
* `void` Restart()
* `void` ShowRoundSummary(RoundSummary.SumInfo_ClassList remainingPlayers, LeadingTeam team)
* `void` Start()

# Properties
* `int` ScpKills { get; set; } `Get number of killed players by scp`
* `int` EscapedDPersonnel { get; set; } `Get number of escaped class D`
* `bool` LobbyLock { get; set; } `Lobby locked? true = Locked, false = unlocked`
* `bool` Lock { get; set; } `Lock round? true = lock, false = unlock`
* `bool` Ended { get; } `Round Ended? true = Yes, false = No`
* `bool` IsStarted { get; } `Round Started? true = Yes, false = No`
* `float` NextRespawn { get; set; }
* `int` CurrentRound { get; }
* `DateTime` StartedTime { get; }
* `int` EscapedScientists { get; set; } `Get number of escaped scientists`
* `TimeSpan` ElapsedTime { get; }
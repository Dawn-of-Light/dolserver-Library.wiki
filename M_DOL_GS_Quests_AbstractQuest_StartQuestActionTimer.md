# AbstractQuest.StartQuestActionTimer Method 
 

\[Missing <summary> documentation for "M:DOL.GS.Quests.AbstractQuest.StartQuestActionTimer(DOL.GS.GamePlayer,DOL.GS.Quests.AbstractQuest.eQuestCommand,System.Int32,System.String)"\]

**Namespace:**&nbsp;<a href="N_DOL_GS_Quests">DOL.GS.Quests</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public virtual void StartQuestActionTimer(
	GamePlayer player,
	AbstractQuest.eQuestCommand command,
	int seconds,
	string label = ""
)
```

**VB**<br />
``` VB
Public Overridable Sub StartQuestActionTimer ( 
	player As GamePlayer,
	command As AbstractQuest.eQuestCommand,
	seconds As Integer,
	Optional label As String = ""
)
```

**C++**<br />
``` C++
public:
virtual void StartQuestActionTimer(
	GamePlayer^ player, 
	AbstractQuest.eQuestCommand command, 
	int seconds, 
	String^ label = L""
)
```

**F#**<br />
``` F#
abstract StartQuestActionTimer : 
        player : GamePlayer * 
        command : AbstractQuest.eQuestCommand * 
        seconds : int * 
        ?label : string 
(* Defaults:
        let _label = defaultArg label ""
*)
-> unit 
override StartQuestActionTimer : 
        player : GamePlayer * 
        command : AbstractQuest.eQuestCommand * 
        seconds : int * 
        ?label : string 
(* Defaults:
        let _label = defaultArg label ""
*)
-> unit 
```


#### Parameters
&nbsp;<dl><dt>player</dt><dd>Type: <a href="T_DOL_GS_GamePlayer">DOL.GS.GamePlayer</a><br />\[Missing <param name="player"/> documentation for "M:DOL.GS.Quests.AbstractQuest.StartQuestActionTimer(DOL.GS.GamePlayer,DOL.GS.Quests.AbstractQuest.eQuestCommand,System.Int32,System.String)"\]</dd><dt>command</dt><dd>Type: <a href="T_DOL_GS_Quests_AbstractQuest_eQuestCommand">DOL.GS.Quests.AbstractQuest.eQuestCommand</a><br />\[Missing <param name="command"/> documentation for "M:DOL.GS.Quests.AbstractQuest.StartQuestActionTimer(DOL.GS.GamePlayer,DOL.GS.Quests.AbstractQuest.eQuestCommand,System.Int32,System.String)"\]</dd><dt>seconds</dt><dd>Type: System.Int32<br />\[Missing <param name="seconds"/> documentation for "M:DOL.GS.Quests.AbstractQuest.StartQuestActionTimer(DOL.GS.GamePlayer,DOL.GS.Quests.AbstractQuest.eQuestCommand,System.Int32,System.String)"\]</dd><dt>label (Optional)</dt><dd>Type: System.String<br />\[Missing <param name="label"/> documentation for "M:DOL.GS.Quests.AbstractQuest.StartQuestActionTimer(DOL.GS.GamePlayer,DOL.GS.Quests.AbstractQuest.eQuestCommand,System.Int32,System.String)"\]</dd></dl>

## See Also


#### Reference
<a href="T_DOL_GS_Quests_AbstractQuest">AbstractQuest Class</a><br /><a href="N_DOL_GS_Quests">DOL.GS.Quests Namespace</a><br />
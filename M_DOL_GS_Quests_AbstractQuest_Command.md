# AbstractQuest.Command Method 
 

\[Missing <summary> documentation for "M:DOL.GS.Quests.AbstractQuest.Command(DOL.GS.GamePlayer,DOL.GS.Quests.AbstractQuest.eQuestCommand,DOL.GS.AbstractArea)"\]

**Namespace:**&nbsp;<a href="N_DOL_GS_Quests">DOL.GS.Quests</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public virtual bool Command(
	GamePlayer player,
	AbstractQuest.eQuestCommand command,
	AbstractArea area = null
)
```

**VB**<br />
``` VB
Public Overridable Function Command ( 
	player As GamePlayer,
	command As AbstractQuest.eQuestCommand,
	Optional area As AbstractArea = Nothing
) As Boolean
```

**C++**<br />
``` C++
public:
virtual bool Command(
	GamePlayer^ player, 
	AbstractQuest.eQuestCommand command, 
	AbstractArea^ area = nullptr
)
```

**F#**<br />
``` F#
abstract Command : 
        player : GamePlayer * 
        command : AbstractQuest.eQuestCommand * 
        ?area : AbstractArea 
(* Defaults:
        let _area = defaultArg area null
*)
-> bool 
override Command : 
        player : GamePlayer * 
        command : AbstractQuest.eQuestCommand * 
        ?area : AbstractArea 
(* Defaults:
        let _area = defaultArg area null
*)
-> bool 
```


#### Parameters
&nbsp;<dl><dt>player</dt><dd>Type: <a href="T_DOL_GS_GamePlayer">DOL.GS.GamePlayer</a><br />\[Missing <param name="player"/> documentation for "M:DOL.GS.Quests.AbstractQuest.Command(DOL.GS.GamePlayer,DOL.GS.Quests.AbstractQuest.eQuestCommand,DOL.GS.AbstractArea)"\]</dd><dt>command</dt><dd>Type: <a href="T_DOL_GS_Quests_AbstractQuest_eQuestCommand">DOL.GS.Quests.AbstractQuest.eQuestCommand</a><br />\[Missing <param name="command"/> documentation for "M:DOL.GS.Quests.AbstractQuest.Command(DOL.GS.GamePlayer,DOL.GS.Quests.AbstractQuest.eQuestCommand,DOL.GS.AbstractArea)"\]</dd><dt>area (Optional)</dt><dd>Type: <a href="T_DOL_GS_AbstractArea">DOL.GS.AbstractArea</a><br />\[Missing <param name="area"/> documentation for "M:DOL.GS.Quests.AbstractQuest.Command(DOL.GS.GamePlayer,DOL.GS.Quests.AbstractQuest.eQuestCommand,DOL.GS.AbstractArea)"\]</dd></dl>

#### Return Value
Type: Boolean<br />\[Missing <returns> documentation for "M:DOL.GS.Quests.AbstractQuest.Command(DOL.GS.GamePlayer,DOL.GS.Quests.AbstractQuest.eQuestCommand,DOL.GS.AbstractArea)"\]

## See Also


#### Reference
<a href="T_DOL_GS_Quests_AbstractQuest">AbstractQuest Class</a><br /><a href="N_DOL_GS_Quests">DOL.GS.Quests Namespace</a><br />
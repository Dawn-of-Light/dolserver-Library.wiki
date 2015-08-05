# PacketLib187.SendQuestWindow Method (GameNPC, GamePlayer, RewardQuest, Boolean)
 

\[Missing <summary> documentation for "M:DOL.GS.PacketHandler.PacketLib187.SendQuestWindow(DOL.GS.GameNPC,DOL.GS.GamePlayer,DOL.GS.Quests.RewardQuest,System.Boolean)"\]

**Namespace:**&nbsp;<a href="N_DOL_GS_PacketHandler">DOL.GS.PacketHandler</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
protected override void SendQuestWindow(
	GameNPC questNPC,
	GamePlayer player,
	RewardQuest quest,
	bool offer
)
```

**VB**<br />
``` VB
Protected Overrides Sub SendQuestWindow ( 
	questNPC As GameNPC,
	player As GamePlayer,
	quest As RewardQuest,
	offer As Boolean
)
```

**C++**<br />
``` C++
protected:
virtual void SendQuestWindow(
	GameNPC^ questNPC, 
	GamePlayer^ player, 
	RewardQuest^ quest, 
	bool offer
) override
```

**F#**<br />
``` F#
abstract SendQuestWindow : 
        questNPC : GameNPC * 
        player : GamePlayer * 
        quest : RewardQuest * 
        offer : bool -> unit 
override SendQuestWindow : 
        questNPC : GameNPC * 
        player : GamePlayer * 
        quest : RewardQuest * 
        offer : bool -> unit 
```


#### Parameters
&nbsp;<dl><dt>questNPC</dt><dd>Type: <a href="T_DOL_GS_GameNPC">DOL.GS.GameNPC</a><br />\[Missing <param name="questNPC"/> documentation for "M:DOL.GS.PacketHandler.PacketLib187.SendQuestWindow(DOL.GS.GameNPC,DOL.GS.GamePlayer,DOL.GS.Quests.RewardQuest,System.Boolean)"\]</dd><dt>player</dt><dd>Type: <a href="T_DOL_GS_GamePlayer">DOL.GS.GamePlayer</a><br />\[Missing <param name="player"/> documentation for "M:DOL.GS.PacketHandler.PacketLib187.SendQuestWindow(DOL.GS.GameNPC,DOL.GS.GamePlayer,DOL.GS.Quests.RewardQuest,System.Boolean)"\]</dd><dt>quest</dt><dd>Type: <a href="T_DOL_GS_Quests_RewardQuest">DOL.GS.Quests.RewardQuest</a><br />\[Missing <param name="quest"/> documentation for "M:DOL.GS.PacketHandler.PacketLib187.SendQuestWindow(DOL.GS.GameNPC,DOL.GS.GamePlayer,DOL.GS.Quests.RewardQuest,System.Boolean)"\]</dd><dt>offer</dt><dd>Type: System.Boolean<br />\[Missing <param name="offer"/> documentation for "M:DOL.GS.PacketHandler.PacketLib187.SendQuestWindow(DOL.GS.GameNPC,DOL.GS.GamePlayer,DOL.GS.Quests.RewardQuest,System.Boolean)"\]</dd></dl>

## See Also


#### Reference
<a href="T_DOL_GS_PacketHandler_PacketLib187">PacketLib187 Class</a><br /><a href="Overload_DOL_GS_PacketHandler_PacketLib187_SendQuestWindow">SendQuestWindow Overload</a><br /><a href="N_DOL_GS_PacketHandler">DOL.GS.PacketHandler Namespace</a><br />
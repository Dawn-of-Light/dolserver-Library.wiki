# DataQuest.OnLivingIsDying Method 
 

\[Missing <summary> documentation for "M:DOL.GS.Quests.DataQuest.OnLivingIsDying(DOL.GS.GameLiving,DOL.GS.GameObject,System.Collections.Generic.List{DOL.GS.GamePlayer})"\]

**Namespace:**&nbsp;<a href="N_DOL_GS_Quests">DOL.GS.Quests</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
protected virtual void OnLivingIsDying(
	GameLiving dying,
	GameObject killer,
	List<GamePlayer> playerKillers
)
```

**VB**<br />
``` VB
Protected Overridable Sub OnLivingIsDying ( 
	dying As GameLiving,
	killer As GameObject,
	playerKillers As List(Of GamePlayer)
)
```

**C++**<br />
``` C++
protected:
virtual void OnLivingIsDying(
	GameLiving^ dying, 
	GameObject^ killer, 
	List<GamePlayer^>^ playerKillers
)
```

**F#**<br />
``` F#
abstract OnLivingIsDying : 
        dying : GameLiving * 
        killer : GameObject * 
        playerKillers : List<GamePlayer> -> unit 
override OnLivingIsDying : 
        dying : GameLiving * 
        killer : GameObject * 
        playerKillers : List<GamePlayer> -> unit 
```


#### Parameters
&nbsp;<dl><dt>dying</dt><dd>Type: <a href="T_DOL_GS_GameLiving">DOL.GS.GameLiving</a><br />\[Missing <param name="dying"/> documentation for "M:DOL.GS.Quests.DataQuest.OnLivingIsDying(DOL.GS.GameLiving,DOL.GS.GameObject,System.Collections.Generic.List{DOL.GS.GamePlayer})"\]</dd><dt>killer</dt><dd>Type: <a href="T_DOL_GS_GameObject">DOL.GS.GameObject</a><br />\[Missing <param name="killer"/> documentation for "M:DOL.GS.Quests.DataQuest.OnLivingIsDying(DOL.GS.GameLiving,DOL.GS.GameObject,System.Collections.Generic.List{DOL.GS.GamePlayer})"\]</dd><dt>playerKillers</dt><dd>Type: System.Collections.Generic.List(<a href="T_DOL_GS_GamePlayer">GamePlayer</a>)<br />\[Missing <param name="playerKillers"/> documentation for "M:DOL.GS.Quests.DataQuest.OnLivingIsDying(DOL.GS.GameLiving,DOL.GS.GameObject,System.Collections.Generic.List{DOL.GS.GamePlayer})"\]</dd></dl>

## See Also


#### Reference
<a href="T_DOL_GS_Quests_DataQuest">DataQuest Class</a><br /><a href="N_DOL_GS_Quests">DOL.GS.Quests Namespace</a><br />
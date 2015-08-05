# AbstractServerRules.GetLivingRealm Method 
 

\[Missing <summary> documentation for "M:DOL.GS.ServerRules.AbstractServerRules.GetLivingRealm(DOL.GS.GamePlayer,DOL.GS.GameLiving)"\]

**Namespace:**&nbsp;<a href="N_DOL_GS_ServerRules">DOL.GS.ServerRules</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public virtual byte GetLivingRealm(
	GamePlayer player,
	GameLiving target
)
```

**VB**<br />
``` VB
Public Overridable Function GetLivingRealm ( 
	player As GamePlayer,
	target As GameLiving
) As Byte
```

**C++**<br />
``` C++
public:
virtual unsigned char GetLivingRealm(
	GamePlayer^ player, 
	GameLiving^ target
)
```

**F#**<br />
``` F#
abstract GetLivingRealm : 
        player : GamePlayer * 
        target : GameLiving -> byte 
override GetLivingRealm : 
        player : GamePlayer * 
        target : GameLiving -> byte 
```


#### Parameters
&nbsp;<dl><dt>player</dt><dd>Type: <a href="T_DOL_GS_GamePlayer">DOL.GS.GamePlayer</a><br />\[Missing <param name="player"/> documentation for "M:DOL.GS.ServerRules.AbstractServerRules.GetLivingRealm(DOL.GS.GamePlayer,DOL.GS.GameLiving)"\]</dd><dt>target</dt><dd>Type: <a href="T_DOL_GS_GameLiving">DOL.GS.GameLiving</a><br />\[Missing <param name="target"/> documentation for "M:DOL.GS.ServerRules.AbstractServerRules.GetLivingRealm(DOL.GS.GamePlayer,DOL.GS.GameLiving)"\]</dd></dl>

#### Return Value
Type: Byte<br />\[Missing <returns> documentation for "M:DOL.GS.ServerRules.AbstractServerRules.GetLivingRealm(DOL.GS.GamePlayer,DOL.GS.GameLiving)"\]

#### Implements
<a href="M_DOL_GS_ServerRules_IServerRules_GetLivingRealm">IServerRules.GetLivingRealm(GamePlayer, GameLiving)</a><br />

## See Also


#### Reference
<a href="T_DOL_GS_ServerRules_AbstractServerRules">AbstractServerRules Class</a><br /><a href="N_DOL_GS_ServerRules">DOL.GS.ServerRules Namespace</a><br />
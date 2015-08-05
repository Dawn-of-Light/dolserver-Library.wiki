# NormalServerRules.IsAllowedToJoinGuild Method 
 

\[Missing <summary> documentation for "M:DOL.GS.ServerRules.NormalServerRules.IsAllowedToJoinGuild(DOL.GS.GamePlayer,DOL.GS.Guild)"\]

**Namespace:**&nbsp;<a href="N_DOL_GS_ServerRules">DOL.GS.ServerRules</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public override bool IsAllowedToJoinGuild(
	GamePlayer source,
	Guild guild
)
```

**VB**<br />
``` VB
Public Overrides Function IsAllowedToJoinGuild ( 
	source As GamePlayer,
	guild As Guild
) As Boolean
```

**C++**<br />
``` C++
public:
virtual bool IsAllowedToJoinGuild(
	GamePlayer^ source, 
	Guild^ guild
) override
```

**F#**<br />
``` F#
abstract IsAllowedToJoinGuild : 
        source : GamePlayer * 
        guild : Guild -> bool 
override IsAllowedToJoinGuild : 
        source : GamePlayer * 
        guild : Guild -> bool 
```


#### Parameters
&nbsp;<dl><dt>source</dt><dd>Type: <a href="T_DOL_GS_GamePlayer">DOL.GS.GamePlayer</a><br />\[Missing <param name="source"/> documentation for "M:DOL.GS.ServerRules.NormalServerRules.IsAllowedToJoinGuild(DOL.GS.GamePlayer,DOL.GS.Guild)"\]</dd><dt>guild</dt><dd>Type: <a href="T_DOL_GS_Guild">DOL.GS.Guild</a><br />\[Missing <param name="guild"/> documentation for "M:DOL.GS.ServerRules.NormalServerRules.IsAllowedToJoinGuild(DOL.GS.GamePlayer,DOL.GS.Guild)"\]</dd></dl>

#### Return Value
Type: Boolean<br />\[Missing <returns> documentation for "M:DOL.GS.ServerRules.NormalServerRules.IsAllowedToJoinGuild(DOL.GS.GamePlayer,DOL.GS.Guild)"\]

#### Implements
<a href="M_DOL_GS_ServerRules_IServerRules_IsAllowedToJoinGuild">IServerRules.IsAllowedToJoinGuild(GamePlayer, Guild)</a><br />

## See Also


#### Reference
<a href="T_DOL_GS_ServerRules_NormalServerRules">NormalServerRules Class</a><br /><a href="N_DOL_GS_ServerRules">DOL.GS.ServerRules Namespace</a><br />
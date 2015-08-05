# AbstractServerRules.IsAllowedToAttack Method 
 

\[Missing <summary> documentation for "M:DOL.GS.ServerRules.AbstractServerRules.IsAllowedToAttack(DOL.GS.GameLiving,DOL.GS.GameLiving,System.Boolean)"\]

**Namespace:**&nbsp;<a href="N_DOL_GS_ServerRules">DOL.GS.ServerRules</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public virtual bool IsAllowedToAttack(
	GameLiving attacker,
	GameLiving defender,
	bool quiet
)
```

**VB**<br />
``` VB
Public Overridable Function IsAllowedToAttack ( 
	attacker As GameLiving,
	defender As GameLiving,
	quiet As Boolean
) As Boolean
```

**C++**<br />
``` C++
public:
virtual bool IsAllowedToAttack(
	GameLiving^ attacker, 
	GameLiving^ defender, 
	bool quiet
)
```

**F#**<br />
``` F#
abstract IsAllowedToAttack : 
        attacker : GameLiving * 
        defender : GameLiving * 
        quiet : bool -> bool 
override IsAllowedToAttack : 
        attacker : GameLiving * 
        defender : GameLiving * 
        quiet : bool -> bool 
```


#### Parameters
&nbsp;<dl><dt>attacker</dt><dd>Type: <a href="T_DOL_GS_GameLiving">DOL.GS.GameLiving</a><br />\[Missing <param name="attacker"/> documentation for "M:DOL.GS.ServerRules.AbstractServerRules.IsAllowedToAttack(DOL.GS.GameLiving,DOL.GS.GameLiving,System.Boolean)"\]</dd><dt>defender</dt><dd>Type: <a href="T_DOL_GS_GameLiving">DOL.GS.GameLiving</a><br />\[Missing <param name="defender"/> documentation for "M:DOL.GS.ServerRules.AbstractServerRules.IsAllowedToAttack(DOL.GS.GameLiving,DOL.GS.GameLiving,System.Boolean)"\]</dd><dt>quiet</dt><dd>Type: System.Boolean<br />\[Missing <param name="quiet"/> documentation for "M:DOL.GS.ServerRules.AbstractServerRules.IsAllowedToAttack(DOL.GS.GameLiving,DOL.GS.GameLiving,System.Boolean)"\]</dd></dl>

#### Return Value
Type: Boolean<br />\[Missing <returns> documentation for "M:DOL.GS.ServerRules.AbstractServerRules.IsAllowedToAttack(DOL.GS.GameLiving,DOL.GS.GameLiving,System.Boolean)"\]

#### Implements
<a href="M_DOL_GS_ServerRules_IServerRules_IsAllowedToAttack">IServerRules.IsAllowedToAttack(GameLiving, GameLiving, Boolean)</a><br />

## See Also


#### Reference
<a href="T_DOL_GS_ServerRules_AbstractServerRules">AbstractServerRules Class</a><br /><a href="N_DOL_GS_ServerRules">DOL.GS.ServerRules Namespace</a><br />
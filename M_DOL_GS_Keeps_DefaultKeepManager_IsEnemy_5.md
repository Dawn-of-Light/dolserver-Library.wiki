# DefaultKeepManager.IsEnemy Method (GameKeepGuard, GamePlayer, Boolean)
 

\[Missing <summary> documentation for "M:DOL.GS.Keeps.DefaultKeepManager.IsEnemy(DOL.GS.Keeps.GameKeepGuard,DOL.GS.GamePlayer,System.Boolean)"\]

**Namespace:**&nbsp;<a href="N_DOL_GS_Keeps">DOL.GS.Keeps</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public virtual bool IsEnemy(
	GameKeepGuard checker,
	GamePlayer target,
	bool checkGroup
)
```

**VB**<br />
``` VB
Public Overridable Function IsEnemy ( 
	checker As GameKeepGuard,
	target As GamePlayer,
	checkGroup As Boolean
) As Boolean
```

**C++**<br />
``` C++
public:
virtual bool IsEnemy(
	GameKeepGuard^ checker, 
	GamePlayer^ target, 
	bool checkGroup
)
```

**F#**<br />
``` F#
abstract IsEnemy : 
        checker : GameKeepGuard * 
        target : GamePlayer * 
        checkGroup : bool -> bool 
override IsEnemy : 
        checker : GameKeepGuard * 
        target : GamePlayer * 
        checkGroup : bool -> bool 
```


#### Parameters
&nbsp;<dl><dt>checker</dt><dd>Type: <a href="T_DOL_GS_Keeps_GameKeepGuard">DOL.GS.Keeps.GameKeepGuard</a><br />\[Missing <param name="checker"/> documentation for "M:DOL.GS.Keeps.DefaultKeepManager.IsEnemy(DOL.GS.Keeps.GameKeepGuard,DOL.GS.GamePlayer,System.Boolean)"\]</dd><dt>target</dt><dd>Type: <a href="T_DOL_GS_GamePlayer">DOL.GS.GamePlayer</a><br />\[Missing <param name="target"/> documentation for "M:DOL.GS.Keeps.DefaultKeepManager.IsEnemy(DOL.GS.Keeps.GameKeepGuard,DOL.GS.GamePlayer,System.Boolean)"\]</dd><dt>checkGroup</dt><dd>Type: System.Boolean<br />\[Missing <param name="checkGroup"/> documentation for "M:DOL.GS.Keeps.DefaultKeepManager.IsEnemy(DOL.GS.Keeps.GameKeepGuard,DOL.GS.GamePlayer,System.Boolean)"\]</dd></dl>

#### Return Value
Type: Boolean<br />\[Missing <returns> documentation for "M:DOL.GS.Keeps.DefaultKeepManager.IsEnemy(DOL.GS.Keeps.GameKeepGuard,DOL.GS.GamePlayer,System.Boolean)"\]

#### Implements
<a href="M_DOL_GS_Keeps_IKeepManager_IsEnemy_5">IKeepManager.IsEnemy(GameKeepGuard, GamePlayer, Boolean)</a><br />

## See Also


#### Reference
<a href="T_DOL_GS_Keeps_DefaultKeepManager">DefaultKeepManager Class</a><br /><a href="Overload_DOL_GS_Keeps_DefaultKeepManager_IsEnemy">IsEnemy Overload</a><br /><a href="N_DOL_GS_Keeps">DOL.GS.Keeps Namespace</a><br />
# HealthChangedEventArgs Constructor 
 

Initializes a new instance of the <a href="T_DOL_Events_HealthChangedEventArgs">HealthChangedEventArgs</a> class

**Namespace:**&nbsp;<a href="N_DOL_Events">DOL.Events</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public HealthChangedEventArgs(
	GameObject source,
	GameLiving.eHealthChangeType type,
	int amount
)
```

**VB**<br />
``` VB
Public Sub New ( 
	source As GameObject,
	type As GameLiving.eHealthChangeType,
	amount As Integer
)
```

**C++**<br />
``` C++
public:
HealthChangedEventArgs(
	GameObject^ source, 
	GameLiving.eHealthChangeType type, 
	int amount
)
```

**F#**<br />
``` F#
new : 
        source : GameObject * 
        type : GameLiving.eHealthChangeType * 
        amount : int -> HealthChangedEventArgs
```


#### Parameters
&nbsp;<dl><dt>source</dt><dd>Type: <a href="T_DOL_GS_GameObject">DOL.GS.GameObject</a><br />\[Missing <param name="source"/> documentation for "M:DOL.Events.HealthChangedEventArgs.#ctor(DOL.GS.GameObject,DOL.GS.GameLiving.eHealthChangeType,System.Int32)"\]</dd><dt>type</dt><dd>Type: <a href="T_DOL_GS_GameLiving_eHealthChangeType">DOL.GS.GameLiving.eHealthChangeType</a><br />\[Missing <param name="type"/> documentation for "M:DOL.Events.HealthChangedEventArgs.#ctor(DOL.GS.GameObject,DOL.GS.GameLiving.eHealthChangeType,System.Int32)"\]</dd><dt>amount</dt><dd>Type: System.Int32<br />\[Missing <param name="amount"/> documentation for "M:DOL.Events.HealthChangedEventArgs.#ctor(DOL.GS.GameObject,DOL.GS.GameLiving.eHealthChangeType,System.Int32)"\]</dd></dl>

## See Also


#### Reference
<a href="T_DOL_Events_HealthChangedEventArgs">HealthChangedEventArgs Class</a><br /><a href="N_DOL_Events">DOL.Events Namespace</a><br />
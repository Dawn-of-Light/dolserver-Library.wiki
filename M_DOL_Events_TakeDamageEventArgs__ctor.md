# TakeDamageEventArgs Constructor 
 

Initializes a new instance of the <a href="T_DOL_Events_TakeDamageEventArgs">TakeDamageEventArgs</a> class

**Namespace:**&nbsp;<a href="N_DOL_Events">DOL.Events</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public TakeDamageEventArgs(
	GameObject damageSource,
	eDamageType damageType,
	int damageAmount,
	int criticalAmount
)
```

**VB**<br />
``` VB
Public Sub New ( 
	damageSource As GameObject,
	damageType As eDamageType,
	damageAmount As Integer,
	criticalAmount As Integer
)
```

**C++**<br />
``` C++
public:
TakeDamageEventArgs(
	GameObject^ damageSource, 
	eDamageType damageType, 
	int damageAmount, 
	int criticalAmount
)
```

**F#**<br />
``` F#
new : 
        damageSource : GameObject * 
        damageType : eDamageType * 
        damageAmount : int * 
        criticalAmount : int -> TakeDamageEventArgs
```


#### Parameters
&nbsp;<dl><dt>damageSource</dt><dd>Type: <a href="T_DOL_GS_GameObject">DOL.GS.GameObject</a><br />\[Missing <param name="damageSource"/> documentation for "M:DOL.Events.TakeDamageEventArgs.#ctor(DOL.GS.GameObject,DOL.GS.eDamageType,System.Int32,System.Int32)"\]</dd><dt>damageType</dt><dd>Type: <a href="T_DOL_GS_eDamageType">DOL.GS.eDamageType</a><br />\[Missing <param name="damageType"/> documentation for "M:DOL.Events.TakeDamageEventArgs.#ctor(DOL.GS.GameObject,DOL.GS.eDamageType,System.Int32,System.Int32)"\]</dd><dt>damageAmount</dt><dd>Type: System.Int32<br />\[Missing <param name="damageAmount"/> documentation for "M:DOL.Events.TakeDamageEventArgs.#ctor(DOL.GS.GameObject,DOL.GS.eDamageType,System.Int32,System.Int32)"\]</dd><dt>criticalAmount</dt><dd>Type: System.Int32<br />\[Missing <param name="criticalAmount"/> documentation for "M:DOL.Events.TakeDamageEventArgs.#ctor(DOL.GS.GameObject,DOL.GS.eDamageType,System.Int32,System.Int32)"\]</dd></dl>

## See Also


#### Reference
<a href="T_DOL_Events_TakeDamageEventArgs">TakeDamageEventArgs Class</a><br /><a href="N_DOL_Events">DOL.Events Namespace</a><br />
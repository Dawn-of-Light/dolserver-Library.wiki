# DyingEventArgs Constructor (GameObject, List(GamePlayer))
 

Initializes a new instance of the <a href="T_DOL_Events_DyingEventArgs">DyingEventArgs</a> class

**Namespace:**&nbsp;<a href="N_DOL_Events">DOL.Events</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public DyingEventArgs(
	GameObject killer,
	List<GamePlayer> playerKillers
)
```

**VB**<br />
``` VB
Public Sub New ( 
	killer As GameObject,
	playerKillers As List(Of GamePlayer)
)
```

**C++**<br />
``` C++
public:
DyingEventArgs(
	GameObject^ killer, 
	List<GamePlayer^>^ playerKillers
)
```

**F#**<br />
``` F#
new : 
        killer : GameObject * 
        playerKillers : List<GamePlayer> -> DyingEventArgs
```


#### Parameters
&nbsp;<dl><dt>killer</dt><dd>Type: <a href="T_DOL_GS_GameObject">DOL.GS.GameObject</a><br />\[Missing <param name="killer"/> documentation for "M:DOL.Events.DyingEventArgs.#ctor(DOL.GS.GameObject,System.Collections.Generic.List{DOL.GS.GamePlayer})"\]</dd><dt>playerKillers</dt><dd>Type: System.Collections.Generic.List(<a href="T_DOL_GS_GamePlayer">GamePlayer</a>)<br />\[Missing <param name="playerKillers"/> documentation for "M:DOL.Events.DyingEventArgs.#ctor(DOL.GS.GameObject,System.Collections.Generic.List{DOL.GS.GamePlayer})"\]</dd></dl>

## See Also


#### Reference
<a href="T_DOL_Events_DyingEventArgs">DyingEventArgs Class</a><br /><a href="Overload_DOL_Events_DyingEventArgs__ctor">DyingEventArgs Overload</a><br /><a href="N_DOL_Events">DOL.Events Namespace</a><br />
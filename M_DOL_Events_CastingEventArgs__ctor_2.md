# CastingEventArgs Constructor (ISpellHandler, GameLiving, AttackData)
 

Initializes a new instance of the <a href="T_DOL_Events_CastingEventArgs">CastingEventArgs</a> class

**Namespace:**&nbsp;<a href="N_DOL_Events">DOL.Events</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public CastingEventArgs(
	ISpellHandler handler,
	GameLiving target,
	AttackData ad
)
```

**VB**<br />
``` VB
Public Sub New ( 
	handler As ISpellHandler,
	target As GameLiving,
	ad As AttackData
)
```

**C++**<br />
``` C++
public:
CastingEventArgs(
	ISpellHandler^ handler, 
	GameLiving^ target, 
	AttackData^ ad
)
```

**F#**<br />
``` F#
new : 
        handler : ISpellHandler * 
        target : GameLiving * 
        ad : AttackData -> CastingEventArgs
```


#### Parameters
&nbsp;<dl><dt>handler</dt><dd>Type: <a href="T_DOL_GS_Spells_ISpellHandler">DOL.GS.Spells.ISpellHandler</a><br />\[Missing <param name="handler"/> documentation for "M:DOL.Events.CastingEventArgs.#ctor(DOL.GS.Spells.ISpellHandler,DOL.GS.GameLiving,DOL.GS.AttackData)"\]</dd><dt>target</dt><dd>Type: <a href="T_DOL_GS_GameLiving">DOL.GS.GameLiving</a><br />\[Missing <param name="target"/> documentation for "M:DOL.Events.CastingEventArgs.#ctor(DOL.GS.Spells.ISpellHandler,DOL.GS.GameLiving,DOL.GS.AttackData)"\]</dd><dt>ad</dt><dd>Type: <a href="T_DOL_GS_AttackData">DOL.GS.AttackData</a><br />\[Missing <param name="ad"/> documentation for "M:DOL.Events.CastingEventArgs.#ctor(DOL.GS.Spells.ISpellHandler,DOL.GS.GameLiving,DOL.GS.AttackData)"\]</dd></dl>

## See Also


#### Reference
<a href="T_DOL_Events_CastingEventArgs">CastingEventArgs Class</a><br /><a href="Overload_DOL_Events_CastingEventArgs__ctor">CastingEventArgs Overload</a><br /><a href="N_DOL_Events">DOL.Events Namespace</a><br />
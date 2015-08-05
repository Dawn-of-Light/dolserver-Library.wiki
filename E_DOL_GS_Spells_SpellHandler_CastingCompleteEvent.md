# SpellHandler.CastingCompleteEvent Event
 

\[Missing <summary> documentation for "E:DOL.GS.Spells.SpellHandler.CastingCompleteEvent"\]

**Namespace:**&nbsp;<a href="N_DOL_GS_Spells">DOL.GS.Spells</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public event CastingCompleteCallback CastingCompleteEvent
```

**VB**<br />
``` VB
Public Event CastingCompleteEvent As CastingCompleteCallback
```

**C++**<br />
``` C++
public:
virtual  event CastingCompleteCallback^ CastingCompleteEvent {
	void add (CastingCompleteCallback^ value);
	void remove (CastingCompleteCallback^ value);
}
```

**F#**<br />
``` F#
abstract CastingCompleteEvent : IEvent<CastingCompleteCallback,
    EventArgs>
override CastingCompleteEvent : IEvent<CastingCompleteCallback,
    EventArgs>
```


#### Value
Type: <a href="T_DOL_GS_Spells_CastingCompleteCallback">DOL.GS.Spells.CastingCompleteCallback</a>

#### Implements
<a href="E_DOL_GS_Spells_ISpellHandler_CastingCompleteEvent">ISpellHandler.CastingCompleteEvent</a><br />

## See Also


#### Reference
<a href="T_DOL_GS_Spells_SpellHandler">SpellHandler Class</a><br /><a href="N_DOL_GS_Spells">DOL.GS.Spells Namespace</a><br />
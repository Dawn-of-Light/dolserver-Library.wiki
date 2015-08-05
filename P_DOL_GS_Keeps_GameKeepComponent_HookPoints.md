# GameKeepComponent.HookPoints Property 
 

\[Missing <summary> documentation for "P:DOL.GS.Keeps.GameKeepComponent.HookPoints"\]

**Namespace:**&nbsp;<a href="N_DOL_GS_Keeps">DOL.GS.Keeps</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public IDictionary<int, GameKeepHookPoint> HookPoints { get; set; }
```

**VB**<br />
``` VB
Public Property HookPoints As IDictionary(Of Integer, GameKeepHookPoint)
	Get
	Set
```

**C++**<br />
``` C++
public:
virtual property IDictionary<int, GameKeepHookPoint^>^ HookPoints {
	IDictionary<int, GameKeepHookPoint^>^ get () sealed;
	void set (IDictionary<int, GameKeepHookPoint^>^ value) sealed;
}
```

**F#**<br />
``` F#
abstract HookPoints : IDictionary<int, GameKeepHookPoint> with get, set
override HookPoints : IDictionary<int, GameKeepHookPoint> with get, set
```


#### Property Value
Type: IDictionary(Int32, <a href="T_DOL_GS_Keeps_GameKeepHookPoint">GameKeepHookPoint</a>)

#### Implements
<a href="P_DOL_GS_Keeps_IGameKeepComponent_HookPoints">IGameKeepComponent.HookPoints</a><br />

## See Also


#### Reference
<a href="T_DOL_GS_Keeps_GameKeepComponent">GameKeepComponent Class</a><br /><a href="N_DOL_GS_Keeps">DOL.GS.Keeps Namespace</a><br />
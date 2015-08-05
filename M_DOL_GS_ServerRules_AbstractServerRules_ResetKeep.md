# AbstractServerRules.ResetKeep Method 
 

\[Missing <summary> documentation for "M:DOL.GS.ServerRules.AbstractServerRules.ResetKeep(DOL.GS.Keeps.GuardLord,DOL.GS.GameObject)"\]

**Namespace:**&nbsp;<a href="N_DOL_GS_ServerRules">DOL.GS.ServerRules</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public virtual void ResetKeep(
	GuardLord lord,
	GameObject killer
)
```

**VB**<br />
``` VB
Public Overridable Sub ResetKeep ( 
	lord As GuardLord,
	killer As GameObject
)
```

**C++**<br />
``` C++
public:
virtual void ResetKeep(
	GuardLord^ lord, 
	GameObject^ killer
)
```

**F#**<br />
``` F#
abstract ResetKeep : 
        lord : GuardLord * 
        killer : GameObject -> unit 
override ResetKeep : 
        lord : GuardLord * 
        killer : GameObject -> unit 
```


#### Parameters
&nbsp;<dl><dt>lord</dt><dd>Type: <a href="T_DOL_GS_Keeps_GuardLord">DOL.GS.Keeps.GuardLord</a><br />\[Missing <param name="lord"/> documentation for "M:DOL.GS.ServerRules.AbstractServerRules.ResetKeep(DOL.GS.Keeps.GuardLord,DOL.GS.GameObject)"\]</dd><dt>killer</dt><dd>Type: <a href="T_DOL_GS_GameObject">DOL.GS.GameObject</a><br />\[Missing <param name="killer"/> documentation for "M:DOL.GS.ServerRules.AbstractServerRules.ResetKeep(DOL.GS.Keeps.GuardLord,DOL.GS.GameObject)"\]</dd></dl>

#### Implements
<a href="M_DOL_GS_ServerRules_IServerRules_ResetKeep">IServerRules.ResetKeep(GuardLord, GameObject)</a><br />

## See Also


#### Reference
<a href="T_DOL_GS_ServerRules_AbstractServerRules">AbstractServerRules Class</a><br /><a href="N_DOL_GS_ServerRules">DOL.GS.ServerRules Namespace</a><br />
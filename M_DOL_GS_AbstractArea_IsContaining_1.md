# AbstractArea.IsContaining Method (IPoint3D, Boolean)
 

\[Missing <summary> documentation for "M:DOL.GS.AbstractArea.IsContaining(DOL.GS.IPoint3D,System.Boolean)"\]

**Namespace:**&nbsp;<a href="N_DOL_GS">DOL.GS</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public abstract bool IsContaining(
	IPoint3D spot,
	bool checkZ
)
```

**VB**<br />
``` VB
Public MustOverride Function IsContaining ( 
	spot As IPoint3D,
	checkZ As Boolean
) As Boolean
```

**C++**<br />
``` C++
public:
virtual bool IsContaining(
	IPoint3D^ spot, 
	bool checkZ
) abstract
```

**F#**<br />
``` F#
abstract IsContaining : 
        spot : IPoint3D * 
        checkZ : bool -> bool 

```


#### Parameters
&nbsp;<dl><dt>spot</dt><dd>Type: <a href="T_DOL_GS_IPoint3D">DOL.GS.IPoint3D</a><br />\[Missing <param name="spot"/> documentation for "M:DOL.GS.AbstractArea.IsContaining(DOL.GS.IPoint3D,System.Boolean)"\]</dd><dt>checkZ</dt><dd>Type: System.Boolean<br />\[Missing <param name="checkZ"/> documentation for "M:DOL.GS.AbstractArea.IsContaining(DOL.GS.IPoint3D,System.Boolean)"\]</dd></dl>

#### Return Value
Type: Boolean<br />\[Missing <returns> documentation for "M:DOL.GS.AbstractArea.IsContaining(DOL.GS.IPoint3D,System.Boolean)"\]

#### Implements
<a href="M_DOL_GS_IArea_IsContaining_1">IArea.IsContaining(IPoint3D, Boolean)</a><br />

## See Also


#### Reference
<a href="T_DOL_GS_AbstractArea">AbstractArea Class</a><br /><a href="Overload_DOL_GS_AbstractArea_IsContaining">IsContaining Overload</a><br /><a href="N_DOL_GS">DOL.GS Namespace</a><br />
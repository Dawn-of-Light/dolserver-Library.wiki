# GameObject.IsObjectInFront Method 
 

\[Missing <summary> documentation for "M:DOL.GS.GameObject.IsObjectInFront(DOL.GS.GameObject,System.Double,System.Boolean)"\]

**Namespace:**&nbsp;<a href="N_DOL_GS">DOL.GS</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public virtual bool IsObjectInFront(
	GameObject target,
	double viewangle,
	bool rangeCheck = true
)
```

**VB**<br />
``` VB
Public Overridable Function IsObjectInFront ( 
	target As GameObject,
	viewangle As Double,
	Optional rangeCheck As Boolean = true
) As Boolean
```

**C++**<br />
``` C++
public:
virtual bool IsObjectInFront(
	GameObject^ target, 
	double viewangle, 
	bool rangeCheck = true
)
```

**F#**<br />
``` F#
abstract IsObjectInFront : 
        target : GameObject * 
        viewangle : float * 
        ?rangeCheck : bool 
(* Defaults:
        let _rangeCheck = defaultArg rangeCheck true
*)
-> bool 
override IsObjectInFront : 
        target : GameObject * 
        viewangle : float * 
        ?rangeCheck : bool 
(* Defaults:
        let _rangeCheck = defaultArg rangeCheck true
*)
-> bool 
```


#### Parameters
&nbsp;<dl><dt>target</dt><dd>Type: <a href="T_DOL_GS_GameObject">DOL.GS.GameObject</a><br />\[Missing <param name="target"/> documentation for "M:DOL.GS.GameObject.IsObjectInFront(DOL.GS.GameObject,System.Double,System.Boolean)"\]</dd><dt>viewangle</dt><dd>Type: System.Double<br />\[Missing <param name="viewangle"/> documentation for "M:DOL.GS.GameObject.IsObjectInFront(DOL.GS.GameObject,System.Double,System.Boolean)"\]</dd><dt>rangeCheck (Optional)</dt><dd>Type: System.Boolean<br />\[Missing <param name="rangeCheck"/> documentation for "M:DOL.GS.GameObject.IsObjectInFront(DOL.GS.GameObject,System.Double,System.Boolean)"\]</dd></dl>

#### Return Value
Type: Boolean<br />\[Missing <returns> documentation for "M:DOL.GS.GameObject.IsObjectInFront(DOL.GS.GameObject,System.Double,System.Boolean)"\]

## See Also


#### Reference
<a href="T_DOL_GS_GameObject">GameObject Class</a><br /><a href="N_DOL_GS">DOL.GS Namespace</a><br />
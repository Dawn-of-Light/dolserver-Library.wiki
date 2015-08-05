# GameObject.GetSpotFromHeading Method 
 

**Note: This API is now obsolete.**

\[Missing <summary> documentation for "M:DOL.GS.GameObject.GetSpotFromHeading(System.Int32,System.Int32@,System.Int32@)"\]

**Namespace:**&nbsp;<a href="N_DOL_GS">DOL.GS</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
[ObsoleteAttribute("Use GetPointFromHeading")]
public void GetSpotFromHeading(
	int distance,
	out int tx,
	out int ty
)
```

**VB**<br />
``` VB
<ObsoleteAttribute("Use GetPointFromHeading")>
Public Sub GetSpotFromHeading ( 
	distance As Integer,
	<OutAttribute> ByRef tx As Integer,
	<OutAttribute> ByRef ty As Integer
)
```

**C++**<br />
``` C++
public:
[ObsoleteAttribute(L"Use GetPointFromHeading")]
void GetSpotFromHeading(
	int distance, 
	[OutAttribute] int% tx, 
	[OutAttribute] int% ty
)
```

**F#**<br />
``` F#
[<ObsoleteAttribute("Use GetPointFromHeading")>]
member GetSpotFromHeading : 
        distance : int * 
        tx : int byref * 
        ty : int byref -> unit 

```


#### Parameters
&nbsp;<dl><dt>distance</dt><dd>Type: System.Int32<br />\[Missing <param name="distance"/> documentation for "M:DOL.GS.GameObject.GetSpotFromHeading(System.Int32,System.Int32@,System.Int32@)"\]</dd><dt>tx</dt><dd>Type: System.Int32<br />\[Missing <param name="tx"/> documentation for "M:DOL.GS.GameObject.GetSpotFromHeading(System.Int32,System.Int32@,System.Int32@)"\]</dd><dt>ty</dt><dd>Type: System.Int32<br />\[Missing <param name="ty"/> documentation for "M:DOL.GS.GameObject.GetSpotFromHeading(System.Int32,System.Int32@,System.Int32@)"\]</dd></dl>

## See Also


#### Reference
<a href="T_DOL_GS_GameObject">GameObject Class</a><br /><a href="N_DOL_GS">DOL.GS Namespace</a><br />
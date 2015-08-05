# DefaultKeepManager.GetBorderKeepLocation Method 
 

\[Missing <summary> documentation for "M:DOL.GS.Keeps.DefaultKeepManager.GetBorderKeepLocation(System.Int32,System.Int32@,System.Int32@,System.Int32@,System.UInt16@)"\]

**Namespace:**&nbsp;<a href="N_DOL_GS_Keeps">DOL.GS.Keeps</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public virtual void GetBorderKeepLocation(
	int keepid,
	out int x,
	out int y,
	out int z,
	out ushort heading
)
```

**VB**<br />
``` VB
Public Overridable Sub GetBorderKeepLocation ( 
	keepid As Integer,
	<OutAttribute> ByRef x As Integer,
	<OutAttribute> ByRef y As Integer,
	<OutAttribute> ByRef z As Integer,
	<OutAttribute> ByRef heading As UShort
)
```

**C++**<br />
``` C++
public:
virtual void GetBorderKeepLocation(
	int keepid, 
	[OutAttribute] int% x, 
	[OutAttribute] int% y, 
	[OutAttribute] int% z, 
	[OutAttribute] unsigned short% heading
)
```

**F#**<br />
``` F#
abstract GetBorderKeepLocation : 
        keepid : int * 
        x : int byref * 
        y : int byref * 
        z : int byref * 
        heading : uint16 byref -> unit 
override GetBorderKeepLocation : 
        keepid : int * 
        x : int byref * 
        y : int byref * 
        z : int byref * 
        heading : uint16 byref -> unit 
```


#### Parameters
&nbsp;<dl><dt>keepid</dt><dd>Type: System.Int32<br />\[Missing <param name="keepid"/> documentation for "M:DOL.GS.Keeps.DefaultKeepManager.GetBorderKeepLocation(System.Int32,System.Int32@,System.Int32@,System.Int32@,System.UInt16@)"\]</dd><dt>x</dt><dd>Type: System.Int32<br />\[Missing <param name="x"/> documentation for "M:DOL.GS.Keeps.DefaultKeepManager.GetBorderKeepLocation(System.Int32,System.Int32@,System.Int32@,System.Int32@,System.UInt16@)"\]</dd><dt>y</dt><dd>Type: System.Int32<br />\[Missing <param name="y"/> documentation for "M:DOL.GS.Keeps.DefaultKeepManager.GetBorderKeepLocation(System.Int32,System.Int32@,System.Int32@,System.Int32@,System.UInt16@)"\]</dd><dt>z</dt><dd>Type: System.Int32<br />\[Missing <param name="z"/> documentation for "M:DOL.GS.Keeps.DefaultKeepManager.GetBorderKeepLocation(System.Int32,System.Int32@,System.Int32@,System.Int32@,System.UInt16@)"\]</dd><dt>heading</dt><dd>Type: System.UInt16<br />\[Missing <param name="heading"/> documentation for "M:DOL.GS.Keeps.DefaultKeepManager.GetBorderKeepLocation(System.Int32,System.Int32@,System.Int32@,System.Int32@,System.UInt16@)"\]</dd></dl>

#### Implements
<a href="M_DOL_GS_Keeps_IKeepManager_GetBorderKeepLocation">IKeepManager.GetBorderKeepLocation(Int32, Int32, Int32, Int32, UInt16)</a><br />

## See Also


#### Reference
<a href="T_DOL_GS_Keeps_DefaultKeepManager">DefaultKeepManager Class</a><br /><a href="N_DOL_GS_Keeps">DOL.GS.Keeps Namespace</a><br />
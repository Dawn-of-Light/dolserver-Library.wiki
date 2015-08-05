# DefaultKeepManager.GetKeepsCloseToSpot Method (UInt16, IPoint3D, Int32)
 

\[Missing <summary> documentation for "M:DOL.GS.Keeps.DefaultKeepManager.GetKeepsCloseToSpot(System.UInt16,DOL.GS.IPoint3D,System.Int32)"\]

**Namespace:**&nbsp;<a href="N_DOL_GS_Keeps">DOL.GS.Keeps</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public virtual IEnumerable GetKeepsCloseToSpot(
	ushort regionid,
	IPoint3D point3d,
	int radius
)
```

**VB**<br />
``` VB
Public Overridable Function GetKeepsCloseToSpot ( 
	regionid As UShort,
	point3d As IPoint3D,
	radius As Integer
) As IEnumerable
```

**C++**<br />
``` C++
public:
virtual IEnumerable^ GetKeepsCloseToSpot(
	unsigned short regionid, 
	IPoint3D^ point3d, 
	int radius
)
```

**F#**<br />
``` F#
abstract GetKeepsCloseToSpot : 
        regionid : uint16 * 
        point3d : IPoint3D * 
        radius : int -> IEnumerable 
override GetKeepsCloseToSpot : 
        regionid : uint16 * 
        point3d : IPoint3D * 
        radius : int -> IEnumerable 
```


#### Parameters
&nbsp;<dl><dt>regionid</dt><dd>Type: System.UInt16<br />\[Missing <param name="regionid"/> documentation for "M:DOL.GS.Keeps.DefaultKeepManager.GetKeepsCloseToSpot(System.UInt16,DOL.GS.IPoint3D,System.Int32)"\]</dd><dt>point3d</dt><dd>Type: <a href="T_DOL_GS_IPoint3D">DOL.GS.IPoint3D</a><br />\[Missing <param name="point3d"/> documentation for "M:DOL.GS.Keeps.DefaultKeepManager.GetKeepsCloseToSpot(System.UInt16,DOL.GS.IPoint3D,System.Int32)"\]</dd><dt>radius</dt><dd>Type: System.Int32<br />\[Missing <param name="radius"/> documentation for "M:DOL.GS.Keeps.DefaultKeepManager.GetKeepsCloseToSpot(System.UInt16,DOL.GS.IPoint3D,System.Int32)"\]</dd></dl>

#### Return Value
Type: IEnumerable<br />\[Missing <returns> documentation for "M:DOL.GS.Keeps.DefaultKeepManager.GetKeepsCloseToSpot(System.UInt16,DOL.GS.IPoint3D,System.Int32)"\]

#### Implements
<a href="M_DOL_GS_Keeps_IKeepManager_GetKeepsCloseToSpot">IKeepManager.GetKeepsCloseToSpot(UInt16, IPoint3D, Int32)</a><br />

## See Also


#### Reference
<a href="T_DOL_GS_Keeps_DefaultKeepManager">DefaultKeepManager Class</a><br /><a href="Overload_DOL_GS_Keeps_DefaultKeepManager_GetKeepsCloseToSpot">GetKeepsCloseToSpot Overload</a><br /><a href="N_DOL_GS_Keeps">DOL.GS.Keeps Namespace</a><br />
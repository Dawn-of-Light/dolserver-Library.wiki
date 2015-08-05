# DefaultKeepManager.GetKeepsCloseToSpot Method (UInt16, Int32, Int32, Int32, Int32)
 

\[Missing <summary> documentation for "M:DOL.GS.Keeps.DefaultKeepManager.GetKeepsCloseToSpot(System.UInt16,System.Int32,System.Int32,System.Int32,System.Int32)"\]

**Namespace:**&nbsp;<a href="N_DOL_GS_Keeps">DOL.GS.Keeps</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public virtual ICollection<AbstractGameKeep> GetKeepsCloseToSpot(
	ushort regionid,
	int x,
	int y,
	int z,
	int radius
)
```

**VB**<br />
``` VB
Public Overridable Function GetKeepsCloseToSpot ( 
	regionid As UShort,
	x As Integer,
	y As Integer,
	z As Integer,
	radius As Integer
) As ICollection(Of AbstractGameKeep)
```

**C++**<br />
``` C++
public:
virtual ICollection<AbstractGameKeep^>^ GetKeepsCloseToSpot(
	unsigned short regionid, 
	int x, 
	int y, 
	int z, 
	int radius
)
```

**F#**<br />
``` F#
abstract GetKeepsCloseToSpot : 
        regionid : uint16 * 
        x : int * 
        y : int * 
        z : int * 
        radius : int -> ICollection<AbstractGameKeep> 
override GetKeepsCloseToSpot : 
        regionid : uint16 * 
        x : int * 
        y : int * 
        z : int * 
        radius : int -> ICollection<AbstractGameKeep> 
```


#### Parameters
&nbsp;<dl><dt>regionid</dt><dd>Type: System.UInt16<br />\[Missing <param name="regionid"/> documentation for "M:DOL.GS.Keeps.DefaultKeepManager.GetKeepsCloseToSpot(System.UInt16,System.Int32,System.Int32,System.Int32,System.Int32)"\]</dd><dt>x</dt><dd>Type: System.Int32<br />\[Missing <param name="x"/> documentation for "M:DOL.GS.Keeps.DefaultKeepManager.GetKeepsCloseToSpot(System.UInt16,System.Int32,System.Int32,System.Int32,System.Int32)"\]</dd><dt>y</dt><dd>Type: System.Int32<br />\[Missing <param name="y"/> documentation for "M:DOL.GS.Keeps.DefaultKeepManager.GetKeepsCloseToSpot(System.UInt16,System.Int32,System.Int32,System.Int32,System.Int32)"\]</dd><dt>z</dt><dd>Type: System.Int32<br />\[Missing <param name="z"/> documentation for "M:DOL.GS.Keeps.DefaultKeepManager.GetKeepsCloseToSpot(System.UInt16,System.Int32,System.Int32,System.Int32,System.Int32)"\]</dd><dt>radius</dt><dd>Type: System.Int32<br />\[Missing <param name="radius"/> documentation for "M:DOL.GS.Keeps.DefaultKeepManager.GetKeepsCloseToSpot(System.UInt16,System.Int32,System.Int32,System.Int32,System.Int32)"\]</dd></dl>

#### Return Value
Type: ICollection(<a href="T_DOL_GS_Keeps_AbstractGameKeep">AbstractGameKeep</a>)<br />\[Missing <returns> documentation for "M:DOL.GS.Keeps.DefaultKeepManager.GetKeepsCloseToSpot(System.UInt16,System.Int32,System.Int32,System.Int32,System.Int32)"\]

#### Implements
<a href="M_DOL_GS_Keeps_IKeepManager_GetKeepsCloseToSpot_1">IKeepManager.GetKeepsCloseToSpot(UInt16, Int32, Int32, Int32, Int32)</a><br />

## See Also


#### Reference
<a href="T_DOL_GS_Keeps_DefaultKeepManager">DefaultKeepManager Class</a><br /><a href="Overload_DOL_GS_Keeps_DefaultKeepManager_GetKeepsCloseToSpot">GetKeepsCloseToSpot Overload</a><br /><a href="N_DOL_GS_Keeps">DOL.GS.Keeps Namespace</a><br />
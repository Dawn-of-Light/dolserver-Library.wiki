# SummonTheurgistPet.GetPetLocation Method 
 

\[Missing <summary> documentation for "M:DOL.GS.Spells.SummonTheurgistPet.GetPetLocation(System.Int32@,System.Int32@,System.Int32@,System.UInt16@,DOL.GS.Region@)"\]

**Namespace:**&nbsp;<a href="N_DOL_GS_Spells">DOL.GS.Spells</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
protected override void GetPetLocation(
	out int x,
	out int y,
	out int z,
	out ushort heading,
	out Region region
)
```

**VB**<br />
``` VB
Protected Overrides Sub GetPetLocation ( 
	<OutAttribute> ByRef x As Integer,
	<OutAttribute> ByRef y As Integer,
	<OutAttribute> ByRef z As Integer,
	<OutAttribute> ByRef heading As UShort,
	<OutAttribute> ByRef region As Region
)
```

**C++**<br />
``` C++
protected:
virtual void GetPetLocation(
	[OutAttribute] int% x, 
	[OutAttribute] int% y, 
	[OutAttribute] int% z, 
	[OutAttribute] unsigned short% heading, 
	[OutAttribute] Region^% region
) override
```

**F#**<br />
``` F#
abstract GetPetLocation : 
        x : int byref * 
        y : int byref * 
        z : int byref * 
        heading : uint16 byref * 
        region : Region byref -> unit 
override GetPetLocation : 
        x : int byref * 
        y : int byref * 
        z : int byref * 
        heading : uint16 byref * 
        region : Region byref -> unit 
```


#### Parameters
&nbsp;<dl><dt>x</dt><dd>Type: System.Int32<br />\[Missing <param name="x"/> documentation for "M:DOL.GS.Spells.SummonTheurgistPet.GetPetLocation(System.Int32@,System.Int32@,System.Int32@,System.UInt16@,DOL.GS.Region@)"\]</dd><dt>y</dt><dd>Type: System.Int32<br />\[Missing <param name="y"/> documentation for "M:DOL.GS.Spells.SummonTheurgistPet.GetPetLocation(System.Int32@,System.Int32@,System.Int32@,System.UInt16@,DOL.GS.Region@)"\]</dd><dt>z</dt><dd>Type: System.Int32<br />\[Missing <param name="z"/> documentation for "M:DOL.GS.Spells.SummonTheurgistPet.GetPetLocation(System.Int32@,System.Int32@,System.Int32@,System.UInt16@,DOL.GS.Region@)"\]</dd><dt>heading</dt><dd>Type: System.UInt16<br />\[Missing <param name="heading"/> documentation for "M:DOL.GS.Spells.SummonTheurgistPet.GetPetLocation(System.Int32@,System.Int32@,System.Int32@,System.UInt16@,DOL.GS.Region@)"\]</dd><dt>region</dt><dd>Type: <a href="T_DOL_GS_Region">DOL.GS.Region</a><br />\[Missing <param name="region"/> documentation for "M:DOL.GS.Spells.SummonTheurgistPet.GetPetLocation(System.Int32@,System.Int32@,System.Int32@,System.UInt16@,DOL.GS.Region@)"\]</dd></dl>

## See Also


#### Reference
<a href="T_DOL_GS_Spells_SummonTheurgistPet">SummonTheurgistPet Class</a><br /><a href="N_DOL_GS_Spells">DOL.GS.Spells Namespace</a><br />
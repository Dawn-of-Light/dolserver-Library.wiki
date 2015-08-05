# Zone Constructor 
 

Initializes a new instance of the <a href="T_DOL_GS_Zone">Zone</a> class

**Namespace:**&nbsp;<a href="N_DOL_GS">DOL.GS</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public Zone(
	Region region,
	ushort id,
	string desc,
	int xoff,
	int yoff,
	int width,
	int height,
	ushort zoneskinID,
	bool isDivingEnabled,
	int waterlevel,
	bool islava,
	int xpBonus,
	int rpBonus,
	int bpBonus,
	int coinBonus,
	byte realm
)
```

**VB**<br />
``` VB
Public Sub New ( 
	region As Region,
	id As UShort,
	desc As String,
	xoff As Integer,
	yoff As Integer,
	width As Integer,
	height As Integer,
	zoneskinID As UShort,
	isDivingEnabled As Boolean,
	waterlevel As Integer,
	islava As Boolean,
	xpBonus As Integer,
	rpBonus As Integer,
	bpBonus As Integer,
	coinBonus As Integer,
	realm As Byte
)
```

**C++**<br />
``` C++
public:
Zone(
	Region^ region, 
	unsigned short id, 
	String^ desc, 
	int xoff, 
	int yoff, 
	int width, 
	int height, 
	unsigned short zoneskinID, 
	bool isDivingEnabled, 
	int waterlevel, 
	bool islava, 
	int xpBonus, 
	int rpBonus, 
	int bpBonus, 
	int coinBonus, 
	unsigned char realm
)
```

**F#**<br />
``` F#
new : 
        region : Region * 
        id : uint16 * 
        desc : string * 
        xoff : int * 
        yoff : int * 
        width : int * 
        height : int * 
        zoneskinID : uint16 * 
        isDivingEnabled : bool * 
        waterlevel : int * 
        islava : bool * 
        xpBonus : int * 
        rpBonus : int * 
        bpBonus : int * 
        coinBonus : int * 
        realm : byte -> Zone
```


#### Parameters
&nbsp;<dl><dt>region</dt><dd>Type: <a href="T_DOL_GS_Region">DOL.GS.Region</a><br />\[Missing <param name="region"/> documentation for "M:DOL.GS.Zone.#ctor(DOL.GS.Region,System.UInt16,System.String,System.Int32,System.Int32,System.Int32,System.Int32,System.UInt16,System.Boolean,System.Int32,System.Boolean,System.Int32,System.Int32,System.Int32,System.Int32,System.Byte)"\]</dd><dt>id</dt><dd>Type: System.UInt16<br />\[Missing <param name="id"/> documentation for "M:DOL.GS.Zone.#ctor(DOL.GS.Region,System.UInt16,System.String,System.Int32,System.Int32,System.Int32,System.Int32,System.UInt16,System.Boolean,System.Int32,System.Boolean,System.Int32,System.Int32,System.Int32,System.Int32,System.Byte)"\]</dd><dt>desc</dt><dd>Type: System.String<br />\[Missing <param name="desc"/> documentation for "M:DOL.GS.Zone.#ctor(DOL.GS.Region,System.UInt16,System.String,System.Int32,System.Int32,System.Int32,System.Int32,System.UInt16,System.Boolean,System.Int32,System.Boolean,System.Int32,System.Int32,System.Int32,System.Int32,System.Byte)"\]</dd><dt>xoff</dt><dd>Type: System.Int32<br />\[Missing <param name="xoff"/> documentation for "M:DOL.GS.Zone.#ctor(DOL.GS.Region,System.UInt16,System.String,System.Int32,System.Int32,System.Int32,System.Int32,System.UInt16,System.Boolean,System.Int32,System.Boolean,System.Int32,System.Int32,System.Int32,System.Int32,System.Byte)"\]</dd><dt>yoff</dt><dd>Type: System.Int32<br />\[Missing <param name="yoff"/> documentation for "M:DOL.GS.Zone.#ctor(DOL.GS.Region,System.UInt16,System.String,System.Int32,System.Int32,System.Int32,System.Int32,System.UInt16,System.Boolean,System.Int32,System.Boolean,System.Int32,System.Int32,System.Int32,System.Int32,System.Byte)"\]</dd><dt>width</dt><dd>Type: System.Int32<br />\[Missing <param name="width"/> documentation for "M:DOL.GS.Zone.#ctor(DOL.GS.Region,System.UInt16,System.String,System.Int32,System.Int32,System.Int32,System.Int32,System.UInt16,System.Boolean,System.Int32,System.Boolean,System.Int32,System.Int32,System.Int32,System.Int32,System.Byte)"\]</dd><dt>height</dt><dd>Type: System.Int32<br />\[Missing <param name="height"/> documentation for "M:DOL.GS.Zone.#ctor(DOL.GS.Region,System.UInt16,System.String,System.Int32,System.Int32,System.Int32,System.Int32,System.UInt16,System.Boolean,System.Int32,System.Boolean,System.Int32,System.Int32,System.Int32,System.Int32,System.Byte)"\]</dd><dt>zoneskinID</dt><dd>Type: System.UInt16<br />\[Missing <param name="zoneskinID"/> documentation for "M:DOL.GS.Zone.#ctor(DOL.GS.Region,System.UInt16,System.String,System.Int32,System.Int32,System.Int32,System.Int32,System.UInt16,System.Boolean,System.Int32,System.Boolean,System.Int32,System.Int32,System.Int32,System.Int32,System.Byte)"\]</dd><dt>isDivingEnabled</dt><dd>Type: System.Boolean<br />\[Missing <param name="isDivingEnabled"/> documentation for "M:DOL.GS.Zone.#ctor(DOL.GS.Region,System.UInt16,System.String,System.Int32,System.Int32,System.Int32,System.Int32,System.UInt16,System.Boolean,System.Int32,System.Boolean,System.Int32,System.Int32,System.Int32,System.Int32,System.Byte)"\]</dd><dt>waterlevel</dt><dd>Type: System.Int32<br />\[Missing <param name="waterlevel"/> documentation for "M:DOL.GS.Zone.#ctor(DOL.GS.Region,System.UInt16,System.String,System.Int32,System.Int32,System.Int32,System.Int32,System.UInt16,System.Boolean,System.Int32,System.Boolean,System.Int32,System.Int32,System.Int32,System.Int32,System.Byte)"\]</dd><dt>islava</dt><dd>Type: System.Boolean<br />\[Missing <param name="islava"/> documentation for "M:DOL.GS.Zone.#ctor(DOL.GS.Region,System.UInt16,System.String,System.Int32,System.Int32,System.Int32,System.Int32,System.UInt16,System.Boolean,System.Int32,System.Boolean,System.Int32,System.Int32,System.Int32,System.Int32,System.Byte)"\]</dd><dt>xpBonus</dt><dd>Type: System.Int32<br />\[Missing <param name="xpBonus"/> documentation for "M:DOL.GS.Zone.#ctor(DOL.GS.Region,System.UInt16,System.String,System.Int32,System.Int32,System.Int32,System.Int32,System.UInt16,System.Boolean,System.Int32,System.Boolean,System.Int32,System.Int32,System.Int32,System.Int32,System.Byte)"\]</dd><dt>rpBonus</dt><dd>Type: System.Int32<br />\[Missing <param name="rpBonus"/> documentation for "M:DOL.GS.Zone.#ctor(DOL.GS.Region,System.UInt16,System.String,System.Int32,System.Int32,System.Int32,System.Int32,System.UInt16,System.Boolean,System.Int32,System.Boolean,System.Int32,System.Int32,System.Int32,System.Int32,System.Byte)"\]</dd><dt>bpBonus</dt><dd>Type: System.Int32<br />\[Missing <param name="bpBonus"/> documentation for "M:DOL.GS.Zone.#ctor(DOL.GS.Region,System.UInt16,System.String,System.Int32,System.Int32,System.Int32,System.Int32,System.UInt16,System.Boolean,System.Int32,System.Boolean,System.Int32,System.Int32,System.Int32,System.Int32,System.Byte)"\]</dd><dt>coinBonus</dt><dd>Type: System.Int32<br />\[Missing <param name="coinBonus"/> documentation for "M:DOL.GS.Zone.#ctor(DOL.GS.Region,System.UInt16,System.String,System.Int32,System.Int32,System.Int32,System.Int32,System.UInt16,System.Boolean,System.Int32,System.Boolean,System.Int32,System.Int32,System.Int32,System.Int32,System.Byte)"\]</dd><dt>realm</dt><dd>Type: System.Byte<br />\[Missing <param name="realm"/> documentation for "M:DOL.GS.Zone.#ctor(DOL.GS.Region,System.UInt16,System.String,System.Int32,System.Int32,System.Int32,System.Int32,System.UInt16,System.Boolean,System.Int32,System.Boolean,System.Int32,System.Int32,System.Int32,System.Int32,System.Byte)"\]</dd></dl>

## See Also


#### Reference
<a href="T_DOL_GS_Zone">Zone Class</a><br /><a href="N_DOL_GS">DOL.GS Namespace</a><br />
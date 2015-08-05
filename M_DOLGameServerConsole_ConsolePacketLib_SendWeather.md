# ConsolePacketLib.SendWeather Method 
 

\[Missing <summary> documentation for "M:DOLGameServerConsole.ConsolePacketLib.SendWeather(System.UInt32,System.UInt32,System.UInt16,System.UInt16,System.UInt16)"\]

**Namespace:**&nbsp;<a href="N_DOLGameServerConsole">DOLGameServerConsole</a><br />**Assembly:**&nbsp;DOLServer (in DOLServer.exe) Version: 1.9.7.18698

## Syntax

**C#**<br />
``` C#
public void SendWeather(
	uint x,
	uint width,
	ushort speed,
	ushort fogdiffusion,
	ushort intensity
)
```

**VB**<br />
``` VB
Public Sub SendWeather ( 
	x As UInteger,
	width As UInteger,
	speed As UShort,
	fogdiffusion As UShort,
	intensity As UShort
)
```

**C++**<br />
``` C++
public:
virtual void SendWeather(
	unsigned int x, 
	unsigned int width, 
	unsigned short speed, 
	unsigned short fogdiffusion, 
	unsigned short intensity
) sealed
```

**F#**<br />
``` F#
abstract SendWeather : 
        x : uint32 * 
        width : uint32 * 
        speed : uint16 * 
        fogdiffusion : uint16 * 
        intensity : uint16 -> unit 
override SendWeather : 
        x : uint32 * 
        width : uint32 * 
        speed : uint16 * 
        fogdiffusion : uint16 * 
        intensity : uint16 -> unit 
```


#### Parameters
&nbsp;<dl><dt>x</dt><dd>Type: System.UInt32<br />\[Missing <param name="x"/> documentation for "M:DOLGameServerConsole.ConsolePacketLib.SendWeather(System.UInt32,System.UInt32,System.UInt16,System.UInt16,System.UInt16)"\]</dd><dt>width</dt><dd>Type: System.UInt32<br />\[Missing <param name="width"/> documentation for "M:DOLGameServerConsole.ConsolePacketLib.SendWeather(System.UInt32,System.UInt32,System.UInt16,System.UInt16,System.UInt16)"\]</dd><dt>speed</dt><dd>Type: System.UInt16<br />\[Missing <param name="speed"/> documentation for "M:DOLGameServerConsole.ConsolePacketLib.SendWeather(System.UInt32,System.UInt32,System.UInt16,System.UInt16,System.UInt16)"\]</dd><dt>fogdiffusion</dt><dd>Type: System.UInt16<br />\[Missing <param name="fogdiffusion"/> documentation for "M:DOLGameServerConsole.ConsolePacketLib.SendWeather(System.UInt32,System.UInt32,System.UInt16,System.UInt16,System.UInt16)"\]</dd><dt>intensity</dt><dd>Type: System.UInt16<br />\[Missing <param name="intensity"/> documentation for "M:DOLGameServerConsole.ConsolePacketLib.SendWeather(System.UInt32,System.UInt32,System.UInt16,System.UInt16,System.UInt16)"\]</dd></dl>

#### Implements
<a href="M_DOL_GS_PacketHandler_IPacketLib_SendWeather">IPacketLib.SendWeather(UInt32, UInt32, UInt16, UInt16, UInt16)</a><br />

## See Also


#### Reference
<a href="T_DOLGameServerConsole_ConsolePacketLib">ConsolePacketLib Class</a><br /><a href="N_DOLGameServerConsole">DOLGameServerConsole Namespace</a><br />
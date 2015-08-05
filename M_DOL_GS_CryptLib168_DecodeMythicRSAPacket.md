# CryptLib168.DecodeMythicRSAPacket Method 
 

\[Missing <summary> documentation for "M:DOL.GS.CryptLib168.DecodeMythicRSAPacket(System.Byte[],System.UInt32,System.Byte[],System.UInt32)"\]

**Namespace:**&nbsp;<a href="N_DOL_GS">DOL.GS</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
[DllImportAttribute("CryptLib168.dll", CharSet = CharSet.Ansi)]
public static uint DecodeMythicRSAPacket(
	byte[] inMessage,
	uint inMessageLen,
	byte[] outMessage,
	uint outMessageLen
)
```

**VB**<br />
``` VB
<DllImportAttribute("CryptLib168.dll", CharSet := CharSet.Ansi>]
Public Shared Function DecodeMythicRSAPacket ( 
	inMessage As Byte(),
	inMessageLen As UInteger,
	outMessage As Byte(),
	outMessageLen As UInteger
) As UInteger
```

**C++**<br />
``` C++
public:
[DllImportAttribute(L"CryptLib168.dll", CharSet = CharSet::Ansi)]
static unsigned int DecodeMythicRSAPacket(
	array<unsigned char>^ inMessage, 
	unsigned int inMessageLen, 
	array<unsigned char>^ outMessage, 
	unsigned int outMessageLen
)
```

**F#**<br />
``` F#
[<DllImportAttribute("CryptLib168.dll", CharSet = CharSet.Ansi)>]
static member DecodeMythicRSAPacket : 
        inMessage : byte[] * 
        inMessageLen : uint32 * 
        outMessage : byte[] * 
        outMessageLen : uint32 -> uint32 

```


#### Parameters
&nbsp;<dl><dt>inMessage</dt><dd>Type: System.Byte[]<br />\[Missing <param name="inMessage"/> documentation for "M:DOL.GS.CryptLib168.DecodeMythicRSAPacket(System.Byte[],System.UInt32,System.Byte[],System.UInt32)"\]</dd><dt>inMessageLen</dt><dd>Type: System.UInt32<br />\[Missing <param name="inMessageLen"/> documentation for "M:DOL.GS.CryptLib168.DecodeMythicRSAPacket(System.Byte[],System.UInt32,System.Byte[],System.UInt32)"\]</dd><dt>outMessage</dt><dd>Type: System.Byte[]<br />\[Missing <param name="outMessage"/> documentation for "M:DOL.GS.CryptLib168.DecodeMythicRSAPacket(System.Byte[],System.UInt32,System.Byte[],System.UInt32)"\]</dd><dt>outMessageLen</dt><dd>Type: System.UInt32<br />\[Missing <param name="outMessageLen"/> documentation for "M:DOL.GS.CryptLib168.DecodeMythicRSAPacket(System.Byte[],System.UInt32,System.Byte[],System.UInt32)"\]</dd></dl>

#### Return Value
Type: UInt32<br />\[Missing <returns> documentation for "M:DOL.GS.CryptLib168.DecodeMythicRSAPacket(System.Byte[],System.UInt32,System.Byte[],System.UInt32)"\]

## See Also


#### Reference
<a href="T_DOL_GS_CryptLib168">CryptLib168 Class</a><br /><a href="N_DOL_GS">DOL.GS Namespace</a><br />
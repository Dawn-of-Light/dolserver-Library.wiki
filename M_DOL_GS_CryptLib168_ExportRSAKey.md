# CryptLib168.ExportRSAKey Method 
 

\[Missing <summary> documentation for "M:DOL.GS.CryptLib168.ExportRSAKey(System.Byte[],System.UInt32,System.Boolean)"\]

**Namespace:**&nbsp;<a href="N_DOL_GS">DOL.GS</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
[DllImportAttribute("CryptLib168.dll", CharSet = CharSet.Ansi)]
public static uint ExportRSAKey(
	byte[] key,
	uint maxKeySize,
	bool withPrivateKey
)
```

**VB**<br />
``` VB
<DllImportAttribute("CryptLib168.dll", CharSet := CharSet.Ansi>]
Public Shared Function ExportRSAKey ( 
	key As Byte(),
	maxKeySize As UInteger,
	withPrivateKey As Boolean
) As UInteger
```

**C++**<br />
``` C++
public:
[DllImportAttribute(L"CryptLib168.dll", CharSet = CharSet::Ansi)]
static unsigned int ExportRSAKey(
	array<unsigned char>^ key, 
	unsigned int maxKeySize, 
	bool withPrivateKey
)
```

**F#**<br />
``` F#
[<DllImportAttribute("CryptLib168.dll", CharSet = CharSet.Ansi)>]
static member ExportRSAKey : 
        key : byte[] * 
        maxKeySize : uint32 * 
        withPrivateKey : bool -> uint32 

```


#### Parameters
&nbsp;<dl><dt>key</dt><dd>Type: System.Byte[]<br />\[Missing <param name="key"/> documentation for "M:DOL.GS.CryptLib168.ExportRSAKey(System.Byte[],System.UInt32,System.Boolean)"\]</dd><dt>maxKeySize</dt><dd>Type: System.UInt32<br />\[Missing <param name="maxKeySize"/> documentation for "M:DOL.GS.CryptLib168.ExportRSAKey(System.Byte[],System.UInt32,System.Boolean)"\]</dd><dt>withPrivateKey</dt><dd>Type: System.Boolean<br />\[Missing <param name="withPrivateKey"/> documentation for "M:DOL.GS.CryptLib168.ExportRSAKey(System.Byte[],System.UInt32,System.Boolean)"\]</dd></dl>

#### Return Value
Type: UInt32<br />\[Missing <returns> documentation for "M:DOL.GS.CryptLib168.ExportRSAKey(System.Byte[],System.UInt32,System.Boolean)"\]

## See Also


#### Reference
<a href="T_DOL_GS_CryptLib168">CryptLib168 Class</a><br /><a href="N_DOL_GS">DOL.GS Namespace</a><br />
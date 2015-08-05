# CryptLib168.ImportRSAKey Method 
 

\[Missing <summary> documentation for "M:DOL.GS.CryptLib168.ImportRSAKey(System.Byte[],System.UInt32)"\]

**Namespace:**&nbsp;<a href="N_DOL_GS">DOL.GS</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
[DllImportAttribute("CryptLib168.dll", CharSet = CharSet.Ansi)]
public static bool ImportRSAKey(
	byte[] externalKey,
	uint keyLen
)
```

**VB**<br />
``` VB
<DllImportAttribute("CryptLib168.dll", CharSet := CharSet.Ansi>]
Public Shared Function ImportRSAKey ( 
	externalKey As Byte(),
	keyLen As UInteger
) As Boolean
```

**C++**<br />
``` C++
public:
[DllImportAttribute(L"CryptLib168.dll", CharSet = CharSet::Ansi)]
static bool ImportRSAKey(
	array<unsigned char>^ externalKey, 
	unsigned int keyLen
)
```

**F#**<br />
``` F#
[<DllImportAttribute("CryptLib168.dll", CharSet = CharSet.Ansi)>]
static member ImportRSAKey : 
        externalKey : byte[] * 
        keyLen : uint32 -> bool 

```


#### Parameters
&nbsp;<dl><dt>externalKey</dt><dd>Type: System.Byte[]<br />\[Missing <param name="externalKey"/> documentation for "M:DOL.GS.CryptLib168.ImportRSAKey(System.Byte[],System.UInt32)"\]</dd><dt>keyLen</dt><dd>Type: System.UInt32<br />\[Missing <param name="keyLen"/> documentation for "M:DOL.GS.CryptLib168.ImportRSAKey(System.Byte[],System.UInt32)"\]</dd></dl>

#### Return Value
Type: Boolean<br />\[Missing <returns> documentation for "M:DOL.GS.CryptLib168.ImportRSAKey(System.Byte[],System.UInt32)"\]

## See Also


#### Reference
<a href="T_DOL_GS_CryptLib168">CryptLib168 Class</a><br /><a href="N_DOL_GS">DOL.GS Namespace</a><br />
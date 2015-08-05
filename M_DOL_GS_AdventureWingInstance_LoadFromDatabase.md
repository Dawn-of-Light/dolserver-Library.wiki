# AdventureWingInstance.LoadFromDatabase Method 
 

\[Missing <summary> documentation for "M:DOL.GS.AdventureWingInstance.LoadFromDatabase(DOL.Database.Mob[],System.Int64@,System.Int64@,System.Int64@,System.Int64@)"\]

**Namespace:**&nbsp;<a href="N_DOL_GS">DOL.GS</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public override void LoadFromDatabase(
	Mob[] mobObjs,
	ref long mobCount,
	ref long merchantCount,
	ref long itemCount,
	ref long bindCount
)
```

**VB**<br />
``` VB
Public Overrides Sub LoadFromDatabase ( 
	mobObjs As Mob(),
	ByRef mobCount As Long,
	ByRef merchantCount As Long,
	ByRef itemCount As Long,
	ByRef bindCount As Long
)
```

**C++**<br />
``` C++
public:
virtual void LoadFromDatabase(
	array<Mob^>^ mobObjs, 
	long long% mobCount, 
	long long% merchantCount, 
	long long% itemCount, 
	long long% bindCount
) override
```

**F#**<br />
``` F#
abstract LoadFromDatabase : 
        mobObjs : Mob[] * 
        mobCount : int64 byref * 
        merchantCount : int64 byref * 
        itemCount : int64 byref * 
        bindCount : int64 byref -> unit 
override LoadFromDatabase : 
        mobObjs : Mob[] * 
        mobCount : int64 byref * 
        merchantCount : int64 byref * 
        itemCount : int64 byref * 
        bindCount : int64 byref -> unit 
```


#### Parameters
&nbsp;<dl><dt>mobObjs</dt><dd>Type: <a href="T_DOL_Database_Mob">DOL.Database.Mob</a>[]<br />\[Missing <param name="mobObjs"/> documentation for "M:DOL.GS.AdventureWingInstance.LoadFromDatabase(DOL.Database.Mob[],System.Int64@,System.Int64@,System.Int64@,System.Int64@)"\]</dd><dt>mobCount</dt><dd>Type: System.Int64<br />\[Missing <param name="mobCount"/> documentation for "M:DOL.GS.AdventureWingInstance.LoadFromDatabase(DOL.Database.Mob[],System.Int64@,System.Int64@,System.Int64@,System.Int64@)"\]</dd><dt>merchantCount</dt><dd>Type: System.Int64<br />\[Missing <param name="merchantCount"/> documentation for "M:DOL.GS.AdventureWingInstance.LoadFromDatabase(DOL.Database.Mob[],System.Int64@,System.Int64@,System.Int64@,System.Int64@)"\]</dd><dt>itemCount</dt><dd>Type: System.Int64<br />\[Missing <param name="itemCount"/> documentation for "M:DOL.GS.AdventureWingInstance.LoadFromDatabase(DOL.Database.Mob[],System.Int64@,System.Int64@,System.Int64@,System.Int64@)"\]</dd><dt>bindCount</dt><dd>Type: System.Int64<br />\[Missing <param name="bindCount"/> documentation for "M:DOL.GS.AdventureWingInstance.LoadFromDatabase(DOL.Database.Mob[],System.Int64@,System.Int64@,System.Int64@,System.Int64@)"\]</dd></dl>

## See Also


#### Reference
<a href="T_DOL_GS_AdventureWingInstance">AdventureWingInstance Class</a><br /><a href="N_DOL_GS">DOL.GS Namespace</a><br />
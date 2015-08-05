# LootOTD.MobName Property 
 

\[Missing <summary> documentation for "P:DOL.Database.LootOTD.MobName"\]

**Namespace:**&nbsp;<a href="N_DOL_Database">DOL.Database</a><br />**Assembly:**&nbsp;DOLDatabase (in DOLDatabase.dll) Version: 1.9.7.18691

## Syntax

**C#**<br />
``` C#
[DataElement(AllowDbNull = false, Varchar = 100, Index = true)]
public string MobName { get; set; }
```

**VB**<br />
``` VB
<DataElement(AllowDbNull := false, Varchar := 100, Index := true)>
Public Property MobName As String
	Get
	Set
```

**C++**<br />
``` C++
public:
[DataElement(AllowDbNull = false, Varchar = 100, Index = true)]
property String^ MobName {
	String^ get ();
	void set (String^ value);
}
```

**F#**<br />
``` F#
[<DataElement(AllowDbNull = false, Varchar = 100, Index = true)>]
member MobName : string with get, set

```


#### Property Value
Type: String

## See Also


#### Reference
<a href="T_DOL_Database_LootOTD">LootOTD Class</a><br /><a href="N_DOL_Database">DOL.Database Namespace</a><br />
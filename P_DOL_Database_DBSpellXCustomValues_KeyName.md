# DBSpellXCustomValues.KeyName Property 
 

\[Missing <summary> documentation for "P:DOL.Database.DBSpellXCustomValues.KeyName"\]

**Namespace:**&nbsp;<a href="N_DOL_Database">DOL.Database</a><br />**Assembly:**&nbsp;DOLDatabase (in DOLDatabase.dll) Version: 1.9.7.18691

## Syntax

**C#**<br />
``` C#
[DataElement(AllowDbNull = false, Varchar = 100, Index = true)]
public string KeyName { get; set; }
```

**VB**<br />
``` VB
<DataElement(AllowDbNull := false, Varchar := 100, Index := true)>
Public Property KeyName As String
	Get
	Set
```

**C++**<br />
``` C++
public:
[DataElement(AllowDbNull = false, Varchar = 100, Index = true)]
property String^ KeyName {
	String^ get ();
	void set (String^ value);
}
```

**F#**<br />
``` F#
[<DataElement(AllowDbNull = false, Varchar = 100, Index = true)>]
member KeyName : string with get, set

```


#### Property Value
Type: String

## See Also


#### Reference
<a href="T_DOL_Database_DBSpellXCustomValues">DBSpellXCustomValues Class</a><br /><a href="N_DOL_Database">DOL.Database Namespace</a><br />
# DBSpecialization.KeyName Property 
 

\[Missing <summary> documentation for "P:DOL.Database.DBSpecialization.KeyName"\]

**Namespace:**&nbsp;<a href="N_DOL_Database">DOL.Database</a><br />**Assembly:**&nbsp;DOLDatabase (in DOLDatabase.dll) Version: 1.9.7.18691

## Syntax

**C#**<br />
``` C#
[DataElement(AllowDbNull = false, Unique = true, Varchar = 100)]
public string KeyName { get; set; }
```

**VB**<br />
``` VB
<DataElement(AllowDbNull := false, Unique := true, Varchar := 100)>
Public Property KeyName As String
	Get
	Set
```

**C++**<br />
``` C++
public:
[DataElement(AllowDbNull = false, Unique = true, Varchar = 100)]
property String^ KeyName {
	String^ get ();
	void set (String^ value);
}
```

**F#**<br />
``` F#
[<DataElement(AllowDbNull = false, Unique = true, Varchar = 100)>]
member KeyName : string with get, set

```


#### Property Value
Type: String

## See Also


#### Reference
<a href="T_DOL_Database_DBSpecialization">DBSpecialization Class</a><br /><a href="N_DOL_Database">DOL.Database Namespace</a><br />
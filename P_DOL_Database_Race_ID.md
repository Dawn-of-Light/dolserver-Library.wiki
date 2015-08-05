# Race.ID Property 
 

\[Missing <summary> documentation for "P:DOL.Database.Race.ID"\]

**Namespace:**&nbsp;<a href="N_DOL_Database">DOL.Database</a><br />**Assembly:**&nbsp;DOLDatabase (in DOLDatabase.dll) Version: 1.9.7.18691

## Syntax

**C#**<br />
``` C#
[DataElement(AllowDbNull = false, Index = true, Unique = true)]
public int ID { get; set; }
```

**VB**<br />
``` VB
<DataElement(AllowDbNull := false, Index := true, Unique := true)>
Public Property ID As Integer
	Get
	Set
```

**C++**<br />
``` C++
public:
[DataElement(AllowDbNull = false, Index = true, Unique = true)]
property int ID {
	int get ();
	void set (int value);
}
```

**F#**<br />
``` F#
[<DataElement(AllowDbNull = false, Index = true, Unique = true)>]
member ID : int with get, set

```


#### Property Value
Type: Int32

## See Also


#### Reference
<a href="T_DOL_Database_Race">Race Class</a><br /><a href="N_DOL_Database">DOL.Database Namespace</a><br />
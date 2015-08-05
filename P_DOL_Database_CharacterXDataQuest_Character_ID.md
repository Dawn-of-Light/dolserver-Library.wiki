# CharacterXDataQuest.Character_ID Property 
 

\[Missing <summary> documentation for "P:DOL.Database.CharacterXDataQuest.Character_ID"\]

**Namespace:**&nbsp;<a href="N_DOL_Database">DOL.Database</a><br />**Assembly:**&nbsp;DOLDatabase (in DOLDatabase.dll) Version: 1.9.7.18691

## Syntax

**C#**<br />
``` C#
[DataElement(Varchar = 100, AllowDbNull = false, IndexColumns = "DataQuestID")]
public string Character_ID { get; set; }
```

**VB**<br />
``` VB
<DataElement(Varchar := 100, AllowDbNull := false, IndexColumns := "DataQuestID")>
Public Property Character_ID As String
	Get
	Set
```

**C++**<br />
``` C++
public:
[DataElement(Varchar = 100, AllowDbNull = false, IndexColumns = L"DataQuestID")]
property String^ Character_ID {
	String^ get ();
	void set (String^ value);
}
```

**F#**<br />
``` F#
[<DataElement(Varchar = 100, AllowDbNull = false, IndexColumns = "DataQuestID")>]
member Character_ID : string with get, set

```


#### Property Value
Type: String

## See Also


#### Reference
<a href="T_DOL_Database_CharacterXDataQuest">CharacterXDataQuest Class</a><br /><a href="N_DOL_Database">DOL.Database Namespace</a><br />
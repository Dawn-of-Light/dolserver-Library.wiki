# AutoXMLUpdateRecord.FileHash Property 
 

\[Missing <summary> documentation for "P:DOL.GS.DatabaseUpdate.AutoXMLUpdateRecord.FileHash"\]

**Namespace:**&nbsp;<a href="N_DOL_GS_DatabaseUpdate">DOL.GS.DatabaseUpdate</a><br />**Assembly:**&nbsp;GameServerScripts (in GameServerScripts.dll) Version: 1.9.7.18698

## Syntax

**C#**<br />
``` C#
[DataElement(Varchar = 255, AllowDbNull = false, Index = true)]
public string FileHash { get; set; }
```

**VB**<br />
``` VB
<DataElement(Varchar := 255, AllowDbNull := false, Index := true)>
Public Property FileHash As String
	Get
	Set
```

**C++**<br />
``` C++
public:
[DataElement(Varchar = 255, AllowDbNull = false, Index = true)]
property String^ FileHash {
	String^ get ();
	void set (String^ value);
}
```

**F#**<br />
``` F#
[<DataElement(Varchar = 255, AllowDbNull = false, Index = true)>]
member FileHash : string with get, set

```


#### Property Value
Type: String

## See Also


#### Reference
<a href="T_DOL_GS_DatabaseUpdate_AutoXMLUpdateRecord">AutoXMLUpdateRecord Class</a><br /><a href="N_DOL_GS_DatabaseUpdate">DOL.GS.DatabaseUpdate Namespace</a><br />
# ScriptMgr.ParseDirectory Method 
 

\[Missing <summary> documentation for "M:DOL.GS.ScriptMgr.ParseDirectory(System.IO.DirectoryInfo,System.String,System.Boolean)"\]

**Namespace:**&nbsp;<a href="N_DOL_GS">DOL.GS</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
private static IList<FileInfo> ParseDirectory(
	DirectoryInfo path,
	string filter,
	bool deep
)
```

**VB**<br />
``` VB
Private Shared Function ParseDirectory ( 
	path As DirectoryInfo,
	filter As String,
	deep As Boolean
) As IList(Of FileInfo)
```

**C++**<br />
``` C++
private:
static IList<FileInfo^>^ ParseDirectory(
	DirectoryInfo^ path, 
	String^ filter, 
	bool deep
)
```

**F#**<br />
``` F#
private static member ParseDirectory : 
        path : DirectoryInfo * 
        filter : string * 
        deep : bool -> IList<FileInfo> 

```


#### Parameters
&nbsp;<dl><dt>path</dt><dd>Type: System.IO.DirectoryInfo<br />\[Missing <param name="path"/> documentation for "M:DOL.GS.ScriptMgr.ParseDirectory(System.IO.DirectoryInfo,System.String,System.Boolean)"\]</dd><dt>filter</dt><dd>Type: System.String<br />\[Missing <param name="filter"/> documentation for "M:DOL.GS.ScriptMgr.ParseDirectory(System.IO.DirectoryInfo,System.String,System.Boolean)"\]</dd><dt>deep</dt><dd>Type: System.Boolean<br />\[Missing <param name="deep"/> documentation for "M:DOL.GS.ScriptMgr.ParseDirectory(System.IO.DirectoryInfo,System.String,System.Boolean)"\]</dd></dl>

#### Return Value
Type: IList(FileInfo)<br />\[Missing <returns> documentation for "M:DOL.GS.ScriptMgr.ParseDirectory(System.IO.DirectoryInfo,System.String,System.Boolean)"\]

## See Also


#### Reference
<a href="T_DOL_GS_ScriptMgr">ScriptMgr Class</a><br /><a href="N_DOL_GS">DOL.GS Namespace</a><br />
# Properties.BUG_REPORT_EMAIL_ADDRESSES Field
 

\[Missing <summary> documentation for "F:DOL.GS.ServerProperties.Properties.BUG_REPORT_EMAIL_ADDRESSES"\]

**Namespace:**&nbsp;<a href="N_DOL_GS_ServerProperties">DOL.GS.ServerProperties</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
[ServerPropertyAttribute("system", "bug_report_email_addresses", "set to the email addresses you want bug reports sent to (bug reports will only send if the user has set an email address for his account, multiple addresses seperate with ;", 
	"")]
public static string BUG_REPORT_EMAIL_ADDRESSES
```

**VB**<br />
``` VB
<ServerPropertyAttribute("system", "bug_report_email_addresses", "set to the email addresses you want bug reports sent to (bug reports will only send if the user has set an email address for his account, multiple addresses seperate with ;", 
	"")>
Public Shared BUG_REPORT_EMAIL_ADDRESSES As String
```

**C++**<br />
``` C++
public:
[ServerPropertyAttribute(L"system", L"bug_report_email_addresses", L"set to the email addresses you want bug reports sent to (bug reports will only send if the user has set an email address for his account, multiple addresses seperate with ;", 
	L"")]
static String^ BUG_REPORT_EMAIL_ADDRESSES
```

**F#**<br />
``` F#
[<ServerPropertyAttribute("system", "bug_report_email_addresses", "set to the email addresses you want bug reports sent to (bug reports will only send if the user has set an email address for his account, multiple addresses seperate with ;", 
	"")>]
static val mutable BUG_REPORT_EMAIL_ADDRESSES: string
```


#### Field Value
Type: String

## See Also


#### Reference
<a href="T_DOL_GS_ServerProperties_Properties">Properties Class</a><br /><a href="N_DOL_GS_ServerProperties">DOL.GS.ServerProperties Namespace</a><br />
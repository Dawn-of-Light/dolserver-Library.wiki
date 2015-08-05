# FTPAsynchronousConnection Class
 

\[Missing <summary> documentation for "T:DOL.FTP.FTPAsynchronousConnection"\]


## Inheritance Hierarchy
System.Object<br />&nbsp;&nbsp;<a href="T_DOL_FTP_FTPConnection">DOL.FTP.FTPConnection</a><br />&nbsp;&nbsp;&nbsp;&nbsp;DOL.FTP.FTPAsynchronousConnection<br />
**Namespace:**&nbsp;<a href="N_DOL_FTP">DOL.FTP</a><br />**Assembly:**&nbsp;DOLBase (in DOLBase.dll) Version: 1.9.7.18691

## Syntax

**C#**<br />
``` C#
public class FTPAsynchronousConnection : FTPConnection
```

**VB**<br />
``` VB
Public Class FTPAsynchronousConnection
	Inherits FTPConnection
```

**C++**<br />
``` C++
public ref class FTPAsynchronousConnection : public FTPConnection
```

**F#**<br />
``` F#
type FTPAsynchronousConnection =  
    class
        inherit FTPConnection
    end
```

The FTPAsynchronousConnection type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_FTP_FTPAsynchronousConnection__ctor">FTPAsynchronousConnection</a></td><td>
Initializes a new instance of the FTPAsynchronousConnection class</td></tr></table>&nbsp;
<a href="#ftpasynchronousconnection-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_FTP_FTPConnection_LogMessages">LogMessages</a></td><td> (Inherited from <a href="T_DOL_FTP_FTPConnection">FTPConnection</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_FTP_FTPConnection_MessageList">MessageList</a></td><td> (Inherited from <a href="T_DOL_FTP_FTPConnection">FTPConnection</a>.)</td></tr></table>&nbsp;
<a href="#ftpasynchronousconnection-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Private method](media/privmethod.gif "Private method")</td><td><a href="M_DOL_FTP_FTPConnection_AddMessagesToMessageList">AddMessagesToMessageList</a></td><td> (Inherited from <a href="T_DOL_FTP_FTPConnection">FTPConnection</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_FTP_FTPConnection_Close">Close</a></td><td> (Inherited from <a href="T_DOL_FTP_FTPConnection">FTPConnection</a>.)</td></tr><tr><td>![Private method](media/privmethod.gif "Private method")</td><td><a href="M_DOL_FTP_FTPConnection_CreateDataClient">CreateDataClient</a></td><td> (Inherited from <a href="T_DOL_FTP_FTPConnection">FTPConnection</a>.)</td></tr><tr><td>![Private method](media/privmethod.gif "Private method")</td><td><a href="M_DOL_FTP_FTPConnection_CreateDataListener">CreateDataListener</a></td><td> (Inherited from <a href="T_DOL_FTP_FTPConnection">FTPConnection</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_FTP_FTPAsynchronousConnection_CreateDirectory">CreateDirectory</a></td><td> (Overrides <a href="M_DOL_FTP_FTPConnection_CreateDirectory">FTPConnection.CreateDirectory(String)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_FTP_FTPAsynchronousConnection_DeleteFile">DeleteFile</a></td><td> (Overrides <a href="M_DOL_FTP_FTPConnection_DeleteFile">FTPConnection.DeleteFile(String)</a>.)</td></tr><tr><td>![Private method](media/privmethod.gif "Private method")</td><td><a href="M_DOL_FTP_FTPAsynchronousConnection_DeleteFileFromQueue">DeleteFileFromQueue</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>Equals</td><td> (Inherited from Object.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>Finalize</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_FTP_FTPConnection_GetDirectories">GetDirectories()</a></td><td> (Inherited from <a href="T_DOL_FTP_FTPConnection">FTPConnection</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_FTP_FTPConnection_GetDirectories_1">GetDirectories(String)</a></td><td> (Inherited from <a href="T_DOL_FTP_FTPConnection">FTPConnection</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_FTP_FTPAsynchronousConnection_GetFile">GetFile(String, FTPFileTransferType)</a></td><td> (Overrides <a href="M_DOL_FTP_FTPConnection_GetFile">FTPConnection.GetFile(String, FTPFileTransferType)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_FTP_FTPAsynchronousConnection_GetFile_1">GetFile(String, String, FTPFileTransferType)</a></td><td> (Overrides <a href="M_DOL_FTP_FTPConnection_GetFile_1">FTPConnection.GetFile(String, String, FTPFileTransferType)</a>.)</td></tr><tr><td>![Private method](media/privmethod.gif "Private method")</td><td><a href="M_DOL_FTP_FTPAsynchronousConnection_GetFileFromQueue">GetFileFromQueue</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetHashCode</td><td> (Inherited from Object.)</td></tr><tr><td>![Private method](media/privmethod.gif "Private method")</td><td><a href="M_DOL_FTP_FTPConnection_GetPortNumber">GetPortNumber</a></td><td> (Inherited from <a href="T_DOL_FTP_FTPConnection">FTPConnection</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_FTP_FTPConnection_GetStream">GetStream</a></td><td> (Inherited from <a href="T_DOL_FTP_FTPConnection">FTPConnection</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetType</td><td> (Inherited from Object.)</td></tr><tr><td>![Private method](media/privmethod.gif "Private method")</td><td><a href="M_DOL_FTP_FTPAsynchronousConnection_MakeDirFromQueue">MakeDirFromQueue</a></td><td /></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>MemberwiseClone</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_FTP_FTPConnection_Open_2">Open(String, String, String)</a></td><td> (Inherited from <a href="T_DOL_FTP_FTPConnection">FTPConnection</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_FTP_FTPConnection_Open">Open(String, Int32, String, String)</a></td><td> (Inherited from <a href="T_DOL_FTP_FTPConnection">FTPConnection</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_FTP_FTPConnection_Open_3">Open(String, String, String, FTPMode)</a></td><td> (Inherited from <a href="T_DOL_FTP_FTPConnection">FTPConnection</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_FTP_FTPConnection_Open_1">Open(String, Int32, String, String, FTPMode)</a></td><td> (Inherited from <a href="T_DOL_FTP_FTPConnection">FTPConnection</a>.)</td></tr><tr><td>![Private method](media/privmethod.gif "Private method")</td><td><a href="M_DOL_FTP_FTPConnection_Read">Read</a></td><td> (Inherited from <a href="T_DOL_FTP_FTPConnection">FTPConnection</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_FTP_FTPAsynchronousConnection_RemoveDirectory">RemoveDirectory</a></td><td> (Overrides <a href="M_DOL_FTP_FTPConnection_RemoveDirectory">FTPConnection.RemoveDirectory(String)</a>.)</td></tr><tr><td>![Private method](media/privmethod.gif "Private method")</td><td><a href="M_DOL_FTP_FTPAsynchronousConnection_RemoveDirFromQueue">RemoveDirFromQueue</a></td><td /></tr><tr><td>![Private method](media/privmethod.gif "Private method")</td><td><a href="M_DOL_FTP_FTPConnection_SendCommand">SendCommand</a></td><td> (Inherited from <a href="T_DOL_FTP_FTPConnection">FTPConnection</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_FTP_FTPAsynchronousConnection_SendFile">SendFile(String, FTPFileTransferType)</a></td><td> (Overrides <a href="M_DOL_FTP_FTPConnection_SendFile">FTPConnection.SendFile(String, FTPFileTransferType)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_FTP_FTPAsynchronousConnection_SendFile_1">SendFile(String, String, FTPFileTransferType)</a></td><td> (Overrides <a href="M_DOL_FTP_FTPConnection_SendFile_1">FTPConnection.SendFile(String, String, FTPFileTransferType)</a>.)</td></tr><tr><td>![Private method](media/privmethod.gif "Private method")</td><td><a href="M_DOL_FTP_FTPAsynchronousConnection_SendFileFromQueue">SendFileFromQueue</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_FTP_FTPConnection_SendStream">SendStream</a></td><td> (Inherited from <a href="T_DOL_FTP_FTPConnection">FTPConnection</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_FTP_FTPAsynchronousConnection_SetCurrentDirectory">SetCurrentDirectory</a></td><td> (Overrides <a href="M_DOL_FTP_FTPConnection_SetCurrentDirectory">FTPConnection.SetCurrentDirectory(String)</a>.)</td></tr><tr><td>![Private method](media/privmethod.gif "Private method")</td><td><a href="M_DOL_FTP_FTPAsynchronousConnection_SetCurrentDirectoryFromQueue">SetCurrentDirectoryFromQueue</a></td><td /></tr><tr><td>![Private method](media/privmethod.gif "Private method")</td><td><a href="M_DOL_FTP_FTPConnection_SetDataPort">SetDataPort</a></td><td> (Inherited from <a href="T_DOL_FTP_FTPConnection">FTPConnection</a>.)</td></tr><tr><td>![Private method](media/privmethod.gif "Private method")</td><td><a href="M_DOL_FTP_FTPConnection_SetMode">SetMode</a></td><td> (Inherited from <a href="T_DOL_FTP_FTPConnection">FTPConnection</a>.)</td></tr><tr><td>![Private method](media/privmethod.gif "Private method")</td><td><a href="M_DOL_FTP_FTPConnection_SetTransferType">SetTransferType</a></td><td> (Inherited from <a href="T_DOL_FTP_FTPConnection">FTPConnection</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>ToString</td><td> (Inherited from Object.)</td></tr></table>&nbsp;
<a href="#ftpasynchronousconnection-class">Back to Top</a>

## See Also


#### Reference
<a href="N_DOL_FTP">DOL.FTP Namespace</a><br />
# Account Class
 

\[Missing <summary> documentation for "T:DOL.Database.Account"\]


## Inheritance Hierarchy
System.Object<br />&nbsp;&nbsp;<a href="T_DOL_Database_DataObject">DOL.Database.DataObject</a><br />&nbsp;&nbsp;&nbsp;&nbsp;DOL.Database.Account<br />
**Namespace:**&nbsp;<a href="N_DOL_Database">DOL.Database</a><br />**Assembly:**&nbsp;DOLDatabase (in DOLDatabase.dll) Version: 1.9.7.18691

## Syntax

**C#**<br />
``` C#
[DataTable(TableName = "Account")]
public class Account : DataObject
```

**VB**<br />
``` VB
<DataTable(TableName := "Account")>
Public Class Account
	Inherits DataObject
```

**C++**<br />
``` C++
[DataTable(TableName = L"Account")]
public ref class Account : public DataObject
```

**F#**<br />
``` F#
[<DataTable(TableName = "Account")>]
type Account =  
    class
        inherit DataObject
    end
```

The Account type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_Database_Account__ctor">Account</a></td><td>
Initializes a new instance of the Account class</td></tr></table>&nbsp;
<a href="#account-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_Database_DataObject_AllowAdd">AllowAdd</a></td><td> (Inherited from <a href="T_DOL_Database_DataObject">DataObject</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_Database_DataObject_AllowDelete">AllowDelete</a></td><td> (Inherited from <a href="T_DOL_Database_DataObject">DataObject</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_Database_Account_CreationDate">CreationDate</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_Database_DataObject_Dirty">Dirty</a></td><td> (Inherited from <a href="T_DOL_Database_DataObject">DataObject</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_Database_DataObject_IsDeleted">IsDeleted</a></td><td> (Inherited from <a href="T_DOL_Database_DataObject">DataObject</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_Database_Account_IsMuted">IsMuted</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_Database_DataObject_IsPersisted">IsPersisted</a></td><td> (Inherited from <a href="T_DOL_Database_DataObject">DataObject</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_Database_Account_Language">Language</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_Database_Account_LastClientVersion">LastClientVersion</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_Database_Account_LastLogin">LastLogin</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_Database_Account_LastLoginIP">LastLoginIP</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_Database_DataObject_LastTimeRowUpdated">LastTimeRowUpdated</a></td><td> (Inherited from <a href="T_DOL_Database_DataObject">DataObject</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_Database_Account_Mail">Mail</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_Database_Account_Name">Name</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_Database_DataObject_ObjectId">ObjectId</a></td><td> (Inherited from <a href="T_DOL_Database_DataObject">DataObject</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_Database_Account_Password">Password</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_Database_Account_PrivLevel">PrivLevel</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_Database_Account_Realm">Realm</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_Database_Account_Status">Status</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_Database_DataObject_TableName">TableName</a></td><td> (Inherited from <a href="T_DOL_Database_DataObject">DataObject</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_Database_DataObject_UsesPreCaching">UsesPreCaching</a></td><td> (Inherited from <a href="T_DOL_Database_DataObject">DataObject</a>.)</td></tr></table>&nbsp;
<a href="#account-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_Database_DataObject_Clone">Clone</a></td><td> (Inherited from <a href="T_DOL_Database_DataObject">DataObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>Equals</td><td> (Inherited from Object.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>Finalize</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetHashCode</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetType</td><td> (Inherited from Object.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>MemberwiseClone</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_Database_DataObject_ToString">ToString</a></td><td> (Inherited from <a href="T_DOL_Database_DataObject">DataObject</a>.)</td></tr></table>&nbsp;
<a href="#account-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_DOL_Database_Account_BannedAccount">BannedAccount</a></td><td /></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_DOL_Database_Account_Characters">Characters</a></td><td /></tr></table>&nbsp;
<a href="#account-class">Back to Top</a>

## See Also


#### Reference
<a href="N_DOL_Database">DOL.Database Namespace</a><br />
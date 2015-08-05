# CacheException Class
 

\[Missing <summary> documentation for "T:DOL.Database.Cache.CacheException"\]


## Inheritance Hierarchy
System.Object<br />&nbsp;&nbsp;System.Exception<br />&nbsp;&nbsp;&nbsp;&nbsp;System.ApplicationException<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_Database_DatabaseException">DOL.Database.DatabaseException</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;DOL.Database.Cache.CacheException<br />
**Namespace:**&nbsp;<a href="N_DOL_Database_Cache">DOL.Database.Cache</a><br />**Assembly:**&nbsp;DOLDatabase (in DOLDatabase.dll) Version: 1.9.7.18691

## Syntax

**C#**<br />
``` C#
public class CacheException : DatabaseException
```

**VB**<br />
``` VB
Public Class CacheException
	Inherits DatabaseException
```

**C++**<br />
``` C++
public ref class CacheException : public DatabaseException
```

**F#**<br />
``` F#
type CacheException =  
    class
        inherit DatabaseException
    end
```

The CacheException type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_Database_Cache_CacheException__ctor">CacheException(Exception)</a></td><td>
Initializes a new instance of the CacheException class</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_Database_Cache_CacheException__ctor_1">CacheException(String)</a></td><td>
Initializes a new instance of the CacheException class</td></tr></table>&nbsp;
<a href="#cacheexception-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td>Data</td><td> (Inherited from Exception.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td>HelpLink</td><td> (Inherited from Exception.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td>HResult</td><td> (Inherited from Exception.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td>InnerException</td><td> (Inherited from Exception.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td>IPForWatsonBuckets</td><td> (Inherited from Exception.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td>IsTransient</td><td> (Inherited from Exception.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td>Message</td><td> (Inherited from Exception.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td>RemoteStackTrace</td><td> (Inherited from Exception.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td>Source</td><td> (Inherited from Exception.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td>StackTrace</td><td> (Inherited from Exception.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td>TargetSite</td><td> (Inherited from Exception.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td>WatsonBuckets</td><td> (Inherited from Exception.)</td></tr></table>&nbsp;
<a href="#cacheexception-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>AddExceptionDataForRestrictedErrorInfo</td><td> (Inherited from Exception.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>DeepCopyDynamicMethods</td><td> (Inherited from Exception.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>DeepCopyStackTrace</td><td> (Inherited from Exception.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>Equals</td><td> (Inherited from Object.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>Finalize</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetBaseException</td><td> (Inherited from Exception.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetHashCode</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetObjectData</td><td> (Inherited from Exception.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>GetStackTracesDeepCopy</td><td> (Inherited from Exception.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetType</td><td> (Inherited from Exception.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>InternalPreserveStackTrace</td><td> (Inherited from Exception.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>InternalToString</td><td> (Inherited from Exception.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>MemberwiseClone</td><td> (Inherited from Object.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>PrepForRemoting</td><td> (Inherited from Exception.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>RestoreExceptionDispatchInfo</td><td> (Inherited from Exception.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>SetErrorCode</td><td> (Inherited from Exception.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>ToString</td><td> (Inherited from Exception.)</td></tr></table>&nbsp;
<a href="#cacheexception-class">Back to Top</a>

## Events
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected event](media/protevent.gif "Protected event")</td><td>SerializeObjectState</td><td> (Inherited from Exception.)</td></tr></table>&nbsp;
<a href="#cacheexception-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td>_HResult</td><td> (Inherited from Exception.)</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td>_message</td><td> (Inherited from Exception.)</td></tr></table>&nbsp;
<a href="#cacheexception-class">Back to Top</a>

## See Also


#### Reference
<a href="N_DOL_Database_Cache">DOL.Database.Cache Namespace</a><br />
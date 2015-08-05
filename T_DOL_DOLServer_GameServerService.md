# GameServerService Class
 

\[Missing <summary> documentation for "T:DOL.DOLServer.GameServerService"\]


## Inheritance Hierarchy
System.Object<br />&nbsp;&nbsp;System.MarshalByRefObject<br />&nbsp;&nbsp;&nbsp;&nbsp;System.ComponentModel.Component<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;System.ServiceProcess.ServiceBase<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;DOL.DOLServer.GameServerService<br />
**Namespace:**&nbsp;<a href="N_DOL_DOLServer">DOL.DOLServer</a><br />**Assembly:**&nbsp;DOLServer (in DOLServer.exe) Version: 1.9.7.18698

## Syntax

**C#**<br />
``` C#
public class GameServerService : ServiceBase
```

**VB**<br />
``` VB
Public Class GameServerService
	Inherits ServiceBase
```

**C++**<br />
``` C++
public ref class GameServerService : public ServiceBase
```

**F#**<br />
``` F#
type GameServerService =  
    class
        inherit ServiceBase
    end
```

The GameServerService type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_DOLServer_GameServerService__ctor">GameServerService</a></td><td>
Initializes a new instance of the GameServerService class</td></tr></table>&nbsp;
<a href="#gameserverservice-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td>AutoLog</td><td> (Inherited from ServiceBase.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td>CanHandlePowerEvent</td><td> (Inherited from ServiceBase.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td>CanHandleSessionChangeEvent</td><td> (Inherited from ServiceBase.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td>CanPauseAndContinue</td><td> (Inherited from ServiceBase.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td>CanRaiseEvents</td><td> (Inherited from Component.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td>CanRaiseEventsInternal</td><td> (Inherited from Component.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td>CanShutdown</td><td> (Inherited from ServiceBase.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td>CanStop</td><td> (Inherited from ServiceBase.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td>Container</td><td> (Inherited from Component.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td>DesignMode</td><td> (Inherited from Component.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td>EventLog</td><td> (Inherited from ServiceBase.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td>Events</td><td> (Inherited from Component.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td>ExitCode</td><td> (Inherited from ServiceBase.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td>ServiceHandle</td><td> (Inherited from ServiceBase.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td>ServiceName</td><td> (Inherited from ServiceBase.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td>Site</td><td> (Inherited from Component.)</td></tr></table>&nbsp;
<a href="#gameserverservice-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>__RaceSetServerIdentity</td><td> (Inherited from MarshalByRefObject.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>__ResetServerIdentity</td><td> (Inherited from MarshalByRefObject.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>CanCastToXmlType</td><td> (Inherited from MarshalByRefObject.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>CreateObjRef</td><td> (Inherited from MarshalByRefObject.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>Dispose()</td><td> (Inherited from Component.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>Dispose(Boolean)</td><td> (Inherited from ServiceBase.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>Equals</td><td> (Inherited from Object.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>Finalize</td><td> (Inherited from Component.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>GetComIUnknown</td><td> (Inherited from MarshalByRefObject.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DOL_DOLServer_GameServerService_GetDOLService">GetDOLService</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetHashCode</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetLifetimeService</td><td> (Inherited from MarshalByRefObject.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>GetService</td><td> (Inherited from Component.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetType</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>InitializeLifetimeService</td><td> (Inherited from MarshalByRefObject.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>InvokeMember</td><td> (Inherited from MarshalByRefObject.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>IsInstanceOfType</td><td> (Inherited from MarshalByRefObject.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>MemberwiseClone()</td><td> (Inherited from Object.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>MemberwiseClone(Boolean)</td><td> (Inherited from MarshalByRefObject.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>OnContinue</td><td> (Inherited from ServiceBase.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>OnCustomCommand</td><td> (Inherited from ServiceBase.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>OnPause</td><td> (Inherited from ServiceBase.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>OnPowerEvent</td><td> (Inherited from ServiceBase.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>OnSessionChange</td><td> (Inherited from ServiceBase.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_DOL_DOLServer_GameServerService_OnShutdown">OnShutdown</a></td><td> (Overrides ServiceBase.OnShutdown().)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_DOL_DOLServer_GameServerService_OnStart">OnStart</a></td><td> (Overrides ServiceBase.OnStart(String[]).)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_DOL_DOLServer_GameServerService_OnStop">OnStop</a></td><td> (Overrides ServiceBase.OnStop().)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>RequestAdditionalTime</td><td> (Inherited from ServiceBase.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>ServiceMainCallback</td><td> (Inherited from ServiceBase.)</td></tr><tr><td>![Private method](media/privmethod.gif "Private method")![Static member](media/static.gif "Static member")</td><td><a href="M_DOL_DOLServer_GameServerService_StartServer">StartServer</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>Stop</td><td> (Inherited from ServiceBase.)</td></tr><tr><td>![Private method](media/privmethod.gif "Private method")![Static member](media/static.gif "Static member")</td><td><a href="M_DOL_DOLServer_GameServerService_StopServer">StopServer</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>ToString</td><td> (Inherited from Component.)</td></tr></table>&nbsp;
<a href="#gameserverservice-class">Back to Top</a>

## Events
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td>Disposed</td><td> (Inherited from Component.)</td></tr></table>&nbsp;
<a href="#gameserverservice-class">Back to Top</a>

## See Also


#### Reference
<a href="N_DOL_DOLServer">DOL.DOLServer Namespace</a><br />
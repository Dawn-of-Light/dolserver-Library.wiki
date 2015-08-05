# PacketHandlerAttribute Class
 

\[Missing <summary> documentation for "T:DOL.GS.PacketHandler.PacketHandlerAttribute"\]


## Inheritance Hierarchy
System.Object<br />&nbsp;&nbsp;System.Attribute<br />&nbsp;&nbsp;&nbsp;&nbsp;DOL.GS.PacketHandler.PacketHandlerAttribute<br />
**Namespace:**&nbsp;<a href="N_DOL_GS_PacketHandler">DOL.GS.PacketHandler</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
[AttributeUsageAttribute(AttributeTargets.Class)]
public class PacketHandlerAttribute : Attribute
```

**VB**<br />
``` VB
<AttributeUsageAttribute(AttributeTargets.Class)>
Public Class PacketHandlerAttribute
	Inherits Attribute
```

**C++**<br />
``` C++
[AttributeUsageAttribute(AttributeTargets::Class)]
public ref class PacketHandlerAttribute : public Attribute
```

**F#**<br />
``` F#
[<AttributeUsageAttribute(AttributeTargets.Class)>]
type PacketHandlerAttribute =  
    class
        inherit Attribute
    end
```

The PacketHandlerAttribute type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_PacketHandler_PacketHandlerAttribute__ctor">PacketHandlerAttribute(PacketHandlerType, eClientPackets, eClientStatus)</a></td><td>
Initializes a new instance of the PacketHandlerAttribute class</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_PacketHandler_PacketHandlerAttribute__ctor_2">PacketHandlerAttribute(PacketHandlerType, Int32, String)</a></td><td>
Initializes a new instance of the PacketHandlerAttribute class</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_PacketHandler_PacketHandlerAttribute__ctor_1">PacketHandlerAttribute(PacketHandlerType, eClientPackets, String, eClientStatus)</a></td><td>
Initializes a new instance of the PacketHandlerAttribute class</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_PacketHandler_PacketHandlerAttribute__ctor_3">PacketHandlerAttribute(PacketHandlerType, Int32, String, eClientStatus)</a></td><td>
Initializes a new instance of the PacketHandlerAttribute class</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_PacketHandler_PacketHandlerAttribute__ctor_4">PacketHandlerAttribute(PacketHandlerType, Int32, String, Int32)</a></td><td>
Initializes a new instance of the PacketHandlerAttribute class</td></tr></table>&nbsp;
<a href="#packethandlerattribute-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_PacketHandler_PacketHandlerAttribute_Code">Code</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_PacketHandler_PacketHandlerAttribute_Description">Description</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_PacketHandler_PacketHandlerAttribute_PreprocessorID">PreprocessorID</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_PacketHandler_PacketHandlerAttribute_Type">Type</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td>TypeId</td><td> (Inherited from Attribute.)</td></tr></table>&nbsp;
<a href="#packethandlerattribute-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>Equals</td><td> (Inherited from Attribute.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>Finalize</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetHashCode</td><td> (Inherited from Attribute.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetType</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>IsDefaultAttribute</td><td> (Inherited from Attribute.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>Match</td><td> (Inherited from Attribute.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>MemberwiseClone</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>ToString</td><td> (Inherited from Object.)</td></tr></table>&nbsp;
<a href="#packethandlerattribute-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_DOL_GS_PacketHandler_PacketHandlerAttribute_m_code">m_code</a></td><td /></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_DOL_GS_PacketHandler_PacketHandlerAttribute_m_desc">m_desc</a></td><td /></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_DOL_GS_PacketHandler_PacketHandlerAttribute_m_preprocessorId">m_preprocessorId</a></td><td /></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_DOL_GS_PacketHandler_PacketHandlerAttribute_m_type">m_type</a></td><td /></tr></table>&nbsp;
<a href="#packethandlerattribute-class">Back to Top</a>

## Explicit Interface Implementations
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Explicit interface implementation](media/pubinterface.gif "Explicit interface implementation")![Private method](media/privmethod.gif "Private method")</td><td>_Attribute.GetIDsOfNames</td><td> (Inherited from Attribute.)</td></tr><tr><td>![Explicit interface implementation](media/pubinterface.gif "Explicit interface implementation")![Private method](media/privmethod.gif "Private method")</td><td>_Attribute.GetTypeInfo</td><td> (Inherited from Attribute.)</td></tr><tr><td>![Explicit interface implementation](media/pubinterface.gif "Explicit interface implementation")![Private method](media/privmethod.gif "Private method")</td><td>_Attribute.GetTypeInfoCount</td><td> (Inherited from Attribute.)</td></tr><tr><td>![Explicit interface implementation](media/pubinterface.gif "Explicit interface implementation")![Private method](media/privmethod.gif "Private method")</td><td>_Attribute.Invoke</td><td> (Inherited from Attribute.)</td></tr></table>&nbsp;
<a href="#packethandlerattribute-class">Back to Top</a>

## See Also


#### Reference
<a href="N_DOL_GS_PacketHandler">DOL.GS.PacketHandler Namespace</a><br />
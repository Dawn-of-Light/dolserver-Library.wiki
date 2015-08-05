# ResistCalculator Class
 

\[Missing <summary> documentation for "T:DOL.GS.PropertyCalc.ResistCalculator"\]


## Inheritance Hierarchy
System.Object<br />&nbsp;&nbsp;<a href="T_DOL_GS_PropertyCalc_PropertyCalculator">DOL.GS.PropertyCalc.PropertyCalculator</a><br />&nbsp;&nbsp;&nbsp;&nbsp;DOL.GS.PropertyCalc.ResistCalculator<br />
**Namespace:**&nbsp;<a href="N_DOL_GS_PropertyCalc">DOL.GS.PropertyCalc</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
[PropertyCalculatorAttribute(eProperty.Resist_First, eProperty.Resist_Thrust)]
public class ResistCalculator : PropertyCalculator
```

**VB**<br />
``` VB
<PropertyCalculatorAttribute(eProperty.Resist_First, eProperty.Resist_Thrust)>
Public Class ResistCalculator
	Inherits PropertyCalculator
```

**C++**<br />
``` C++
[PropertyCalculatorAttribute(eProperty::Resist_First, eProperty::Resist_Thrust)]
public ref class ResistCalculator : public PropertyCalculator
```

**F#**<br />
``` F#
[<PropertyCalculatorAttribute(eProperty.Resist_First, eProperty.Resist_Thrust)>]
type ResistCalculator =  
    class
        inherit PropertyCalculator
    end
```

The ResistCalculator type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_PropertyCalc_ResistCalculator__ctor">ResistCalculator</a></td><td>
Initializes a new instance of the ResistCalculator class</td></tr></table>&nbsp;
<a href="#resistcalculator-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_DOL_GS_PropertyCalc_ResistCalculator_BuffBonusCap">BuffBonusCap</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_DOL_GS_PropertyCalc_ResistCalculator_HardCap">HardCap</a></td><td /></tr></table>&nbsp;
<a href="#resistcalculator-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_PropertyCalc_ResistCalculator_CalcValue">CalcValue</a></td><td> (Overrides <a href="M_DOL_GS_PropertyCalc_PropertyCalculator_CalcValue">PropertyCalculator.CalcValue(GameLiving, eProperty)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_PropertyCalc_ResistCalculator_CalcValueBase">CalcValueBase</a></td><td> (Overrides <a href="M_DOL_GS_PropertyCalc_PropertyCalculator_CalcValueBase">PropertyCalculator.CalcValueBase(GameLiving, eProperty)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_PropertyCalc_ResistCalculator_CalcValueFromBuffs">CalcValueFromBuffs</a></td><td> (Overrides <a href="M_DOL_GS_PropertyCalc_PropertyCalculator_CalcValueFromBuffs">PropertyCalculator.CalcValueFromBuffs(GameLiving, eProperty)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_PropertyCalc_ResistCalculator_CalcValueFromItems">CalcValueFromItems</a></td><td> (Overrides <a href="M_DOL_GS_PropertyCalc_PropertyCalculator_CalcValueFromItems">PropertyCalculator.CalcValueFromItems(GameLiving, eProperty)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>Equals</td><td> (Inherited from Object.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>Finalize</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetHashCode</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DOL_GS_PropertyCalc_ResistCalculator_GetItemBonusCapIncrease">GetItemBonusCapIncrease</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetType</td><td> (Inherited from Object.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>MemberwiseClone</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>ToString</td><td> (Inherited from Object.)</td></tr></table>&nbsp;
<a href="#resistcalculator-class">Back to Top</a>

## See Also


#### Reference
<a href="N_DOL_GS_PropertyCalc">DOL.GS.PropertyCalc Namespace</a><br />
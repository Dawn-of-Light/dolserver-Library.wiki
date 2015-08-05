# StatCalculator Class
 

\[Missing <summary> documentation for "T:DOL.GS.PropertyCalc.StatCalculator"\]


## Inheritance Hierarchy
System.Object<br />&nbsp;&nbsp;<a href="T_DOL_GS_PropertyCalc_PropertyCalculator">DOL.GS.PropertyCalc.PropertyCalculator</a><br />&nbsp;&nbsp;&nbsp;&nbsp;DOL.GS.PropertyCalc.StatCalculator<br />
**Namespace:**&nbsp;<a href="N_DOL_GS_PropertyCalc">DOL.GS.PropertyCalc</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
[PropertyCalculatorAttribute(eProperty.Stat_First, eProperty.Charisma)]
public class StatCalculator : PropertyCalculator
```

**VB**<br />
``` VB
<PropertyCalculatorAttribute(eProperty.Stat_First, eProperty.Charisma)>
Public Class StatCalculator
	Inherits PropertyCalculator
```

**C++**<br />
``` C++
[PropertyCalculatorAttribute(eProperty::Stat_First, eProperty::Charisma)]
public ref class StatCalculator : public PropertyCalculator
```

**F#**<br />
``` F#
[<PropertyCalculatorAttribute(eProperty.Stat_First, eProperty.Charisma)>]
type StatCalculator =  
    class
        inherit PropertyCalculator
    end
```

The StatCalculator type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_PropertyCalc_StatCalculator__ctor">StatCalculator</a></td><td>
Initializes a new instance of the StatCalculator class</td></tr></table>&nbsp;
<a href="#statcalculator-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_PropertyCalc_StatCalculator_CalcValue">CalcValue</a></td><td> (Overrides <a href="M_DOL_GS_PropertyCalc_PropertyCalculator_CalcValue">PropertyCalculator.CalcValue(GameLiving, eProperty)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_PropertyCalc_PropertyCalculator_CalcValueBase">CalcValueBase</a></td><td> (Inherited from <a href="T_DOL_GS_PropertyCalc_PropertyCalculator">PropertyCalculator</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_PropertyCalc_StatCalculator_CalcValueFromBuffs">CalcValueFromBuffs</a></td><td> (Overrides <a href="M_DOL_GS_PropertyCalc_PropertyCalculator_CalcValueFromBuffs">PropertyCalculator.CalcValueFromBuffs(GameLiving, eProperty)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_PropertyCalc_StatCalculator_CalcValueFromItems">CalcValueFromItems</a></td><td> (Overrides <a href="M_DOL_GS_PropertyCalc_PropertyCalculator_CalcValueFromItems">PropertyCalculator.CalcValueFromItems(GameLiving, eProperty)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>Equals</td><td> (Inherited from Object.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>Finalize</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetHashCode</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DOL_GS_PropertyCalc_StatCalculator_GetItemBonusCap">GetItemBonusCap</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DOL_GS_PropertyCalc_StatCalculator_GetItemBonusCapIncrease">GetItemBonusCapIncrease</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DOL_GS_PropertyCalc_StatCalculator_GetItemBonusCapIncreaseCap">GetItemBonusCapIncreaseCap</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetType</td><td> (Inherited from Object.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>MemberwiseClone</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>ToString</td><td> (Inherited from Object.)</td></tr></table>&nbsp;
<a href="#statcalculator-class">Back to Top</a>

## See Also


#### Reference
<a href="N_DOL_GS_PropertyCalc">DOL.GS.PropertyCalc Namespace</a><br />
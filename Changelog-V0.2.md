## Free Effects
### V0.1

**Input: Effects as part of the rule object**

	 let rule = {
		...
		effects:{
		  environmental: 0,
		  professional: -5,
		  social: 5,
		  personal: 0,
		}
	};


**Function**

	jurisdictionContract..ruleAdd(rule, confirmation);

**Event**

	emit RuleEffects(id, rule.effects.environmental, rule.effects.personal, rule.effects.social, rule.effects.professional);	
	
### V0.2

**Input: Effects as a Separate Array**


	let effects = [
		{name:'environmental', value:10, direction:false},
		{name:'personal', value:4, direction:true},
	];

**Function:**

	jurisdictionContract.ruleAdd(rule, confirmation, effects);

**Event For Each Rule**

	RuleEffect(uint256 indexed id, bool direction, int8 value, string name)


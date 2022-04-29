## Avatar Address Lookup

    /// Get Token ID by Address
    function tokenByAddress(address owner) external view returns (uint256);

## Map Multiple Addresses to an Avatar 
    
    /// Map Account to Existing Token
    function tokenOwnerAdd(address owner, uint256 tokenId) external onlyOwner;


## Get Members By Role

Returns an array of Unique Members for a specified Role

    /// Unique Members Addresses
    function uniqueRoleMembers(string memory role) external view returns (address[] memory);

    /// Unique Members Count (w/Token)
    function uniqueRoleMembersCount(string memory role) external view returns (uint256);    


## Support for Custom Effects
### in V0.1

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
	
### in V0.2

**Input: Effects as a Separate Array**


	let effects = [
		{name:'environmental', value:10, direction:false},
		{name:'personal', value:4, direction:true},
	];

**Function:**

	jurisdictionContract.ruleAdd(rule, confirmation, effects);

**Event For Each Rule**

	RuleEffect(uint256 indexed id, bool direction, int8 value, string name)


## Support for Custom Reputation Domains

**Event For Opinion Changes w/Crosschain Support**

	event OpinionChange(uint256 chainId, address indexed contractAddr, uint256 indexed tokenId, string domain, DataTypes.Rating rating, uint256 score);

 * Implemented in Avatar & Jurisdiction Contracts
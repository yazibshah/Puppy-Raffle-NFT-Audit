## Q&Answers
##### enterRaffle()
- what resets the palyer array --> got answered selectWinner() will set the players Array.
##### selectWinner()
- does this follow CEI? --> no --> selectWinner()
- where do we incrament the tokenId/totalSupply --> got Answer safeMint() handle it.
- can we enter somwhere --> never
##### states vars & selectWinner() 
- are the duration and start time set correctly --> yes

##### withdrawFess()
- if the protocol has players so someone cannot withdraw fees --> yes
- if the feeAddress is a contract with a fallback that will fail? --> Not a big issue owner can just changed the address.
## FollowUp
- followup/audit q if it's an empty array we still emit an event --> emit RaffleEnter(newPlayers);
- gas war... // @followup

## Audit 
##### getActivePlayerIndex()
- what if the player is at index 0?
- @audit if the player is at index 0, it'll return 0 and player might think they are not active
        // @audit this is a potential issue, but it is not a critical one, as
        return 0;
##### selectWinner()
- if the winner is smart contract with a falback that will fail -->  @audit the winner would not get the money if their fallback was messed up. @audit mishandling eth !!!
##### withdrawFess()
- @audit is it difficult to withdraw fees if there are players (MEV)
- @audit mishandling Eth!!!.

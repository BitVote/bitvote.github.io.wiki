[Here is a reddit post by Dennis McKinnon about it](https://www.reddit.com/r/ethereum/comments/241hup/actions_and_positions/). I hope what is written here is aligned with that. (TODO read and compare again.) These terms are up for discussion.

**Ethereum contract**, basically, one address, either of a private-public keypair, or a contract.

### Relations between accounts (contracts, pubkeys)

**Position of a contract:** An Ethereum account that the contract, and gives abilities other accounts dont get. In a sense it is simular to
positions in human organizations, but it differs in that the account can be an Ethereum
contract itself, so how it decides to do things can be provably according to some rule.

There are some kinds of them, with suggested names. Note that a position can be multiple at a time. They're not well thought-through yet:

**Sole position**: I.e. if there is *one* such position. For instance the contract that controls changing Sole positions are sole positions. The 'Dictator', 'Factfinder' and 'Function' positions are likely sole.

**Dictator position** this one can potentially-completely tell the other contract does. If a person controls what this position says, he has a lot of power. A contract holding this position also has a lot of power, however, it can only act according to its code, and that may not actually give any person power over it. ("Democracy can dictate")

**FactFinder position**: a position that establishes 'truths' for the contract.
  The OnePerID is a 'decider' note that it is a gray area OnePerID decides to register
  a person, or whether it says which are one person. The OnePerID changer is
  also one.(*todo* term suggests doing research too much, it just computes consequences)

**Function position**: an ethereum *contract* that does computation for another
  contract, possibly as a way to affect rules.
  (but could also just for convenience or even efficiency)

**Stakeholder position**: for instance in a assurance contract('kickstarter'),
  one is the recipient, and the funders. Similar for escrow, which has a customer,
  seller, and (likely) a intermediary. This one is probably one where it is most 
  likely that the accounts involved correspond directly to persons.
  
  Here decisions/communications typically relate to itself.

**Asset position**: a position that is 'like an asset'. It contains the logic
  inside it to serve as an asset, and to contain logic as needed for parties to deal
  with the asset.
  
  Here again, communications relate to self.

**Action**; sort-of temporary special position(s) towards some goal that is was created for.
  Likely these will have logic creating limitations towards that goal.

### (Kinds of)Things

[**DOUG**](http://projectdouglas.org/#doughttpsgithubcomproject-douglaseristreemastercontractsgeneral) Distributed Organization Upgrade Guy is a system to create a cluster of contracts. Each contract could be replacable(if the rules allow it.

**Wallet contract** any contract that serves to help a person manage his Ethereum accounts.

### Concepts
**Open functionality**. Is functionality that any account can access. For
instance, anyone can create new topics in Bitvote. It may be that such
interaction immediately creates some reputation etcetera in the system,
and it is resilient enough to accept random people.

**Correctness by challengability**: Probably poorly named. Idea to avoid
computation and have clients suggest the result of said computation. Then
others can pay for the gas to challenge the result if incorrect computation
was performed.
Typically it makes sense to allow anyone to do it.(Open functionality)

For instance if there is some list and `f(x,e)` with `e` an
element of the list has to return false for all. Instead of checking, 
anyone can send a message challenging an `e`, and then the contract
just checks that one.(Note that the incentives have to be aligned.)
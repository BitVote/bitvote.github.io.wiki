[Here is a reddit post by Dennis McKinnon about it](https://www.reddit.com/r/ethereum/comments/241hup/actions_and_positions/). I hope what is written here is aligned with that. (TODO read and compare again.)


**(Special)Position of a contract:** An Ethereum account that the contract especially
identifies, and gives abilities other accounts dont get. In a sense it is simular to
positions in human organizations, but it differs in that the account can be an Ethereum
contract itself, so how it decides to do things can be provably according to some rule.

There are some kinds of them, with suggested names:

* **Decider position**: a position that establishes 'truths' for the contract.
  The OnePerID is a 'decider' note that it is a gray area OnePerID decides to register
  a person, or whether it says which are one person. The OnePerID changer is
  also one.

* **Function position**: an ethereum contract that does computation for another
  contract, affecting its rules are.

* **Stakeholder position**: for instance in a assurance contract(kickstarter),
  one is the recipient, and the funders. Similar for escrow, which has a customer,
  seller, and (likely) a intermediary.
  
  Here decisions/communications typically relate to itself.

* **Asset position:** is a position that is 'like an asset'. It contains the logic
  inside it to serve as an asset, and to contain logic as needed for parties to deal
  with the asset.
  
  Here again, communications relate to self.

**Open functionality**. Is functionality that any account can access. For
instance, anyone can create new topics in Bitvote. It may be that such
interaction immediately creates some reputation etcetera in the system.

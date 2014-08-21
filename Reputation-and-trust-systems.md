### Approach
One approach is to create systems that have a wide range of ability to set functions, and then try figure out what parameters/functions actually do well.

#### Ideas

1. [Vlads Reputation System](https://docs.google.com/file/d/0B5ir3iQlolAhdkU4Y0VEa1ZOcmc/edit)

2. [myself(Jasper) have two ideas](https://github.com/o-jasper/pp-rep) 
    Using client-side pathing and showing those paths of reputation to contracts.. not very far along though, just some pathing!

### On-blockchain vs off-blockchain
Reputation systems dont necessarily require consensus system, and Ethereum contract execution carries a cost. For this reason it might be useful to have an off-blockchain version. For instance assume reputation system consists of pubkey-signed statements regarding opinions of other entities. In that case you basically find those signed statements in the system, this means you depend on what you find. If you find a statement by Y 'i love X', you cannot necessarily exclude that there is on that says 'i hate X' aswel.

So off-blockchain reputation systems like that have to figure out how to ensure people can get the statements relevant to them.

#### Hybrid
Hybrid versions are possible too. For instance, to participate you put some asset or ethers at stake in a contract. Then you make those signed statements. The contract can *try* enforce rules about statements, like 'cant add to repute more than 1 person per day', by punishing taking away of the stake in the case two statements are submitted that imply that you violated the rules.

### Testing these
It might be good to have some way to simulate which methods might work, or have [criteriums/metrics](https://github.com/BitVote/bitvote.github.io/wiki/Reputation-Criteria) that can be applied. It is preferable if these can be generally be applied to compare approaches apples to apples.

Trustlet.org has [suggested data sets](http://www.trustlet.org/wiki/Repositories_of_datasets).

#### Hanging block kindah approach that doesnt work
Each person puts up a list of trust, and people can submit a merkle root with deposit, the merkle root contains _all_ other people with their trust. Or at least, a deterministic selection. The idea is that you can use merkle paths to show someone is in there, and anyone can can challenge by:
* Getting merkle paths to the incorrect nodes and 
* To deal with data availabilty, putting _another_ deposit and merkle root on there, and having that one go unchallenged.

Unfortunately it is completely flawed on the data availability, because the second challenge might not have data available either. The challenges are all indistinguishable, because of uniqueness, only one can be correct. However there seems no way to figure out which, so the approach doesnt seem to work.

A vote isnt suitable like in a 'real' hanging block, but there has to be a list of voters, and it is just about a single persons reputation.

The approach is probably not useless, could take this idea and just strip off all the 'implied reputation' stuff, and have the merkle path just be a 'statement' that the user or others he trusts makes.

**(future expansion?)**
Firstly there quite a few things that would benefit Ethereum in general.

#### Edit the wiki/create new pages
Link your idea/summarize.

##### [1 person 1 Identity system](https://github.com/BitVote/bitvote.github.io/wiki/1perID)
  
An approach by me is to go via
[a reputation system](https://github.com/o-jasper/pp-rep) where each
participant indicates how much they repute some others. Replace 'repute' with
'consider it to have one ID'. It will likely need other mechanisms to 
reinforce it.

Theoretical work and comparing different creating systems for effectivity
might be useful too. [Here is a starting point](http://www.trustlet.org/wiki/),
for instance.

##### Deal with [scalability](https://github.com/BitVote/bitvote.github.io/wiki/Scalabilty).
Ethereum seems to have made a lot of progress. [Hanging blocks](http://o-jasper.github.io/blog/2014/06/03/hanging_blocks.html) are independently useful, though some security is limit.(not implemented yet)

##### Figure out [anonymity](https://github.com/BitVote/bitvote.github.io/wiki/Anonymity)
Preferably also making bribes/threats/peer pressure unenforcable.
This is the main reason elections are anonymous, it is quite important.

##### Ethereum contracts in general
Contracts in general could be useful for us, because the voting system
could talk to any other contract, and general-public contracts might want general-public
votes to have some effect. (Although it maybe just be part of decision making)

#### Security of computers
It is no secret that computers out there are not secure
enough. Ethereum contracts, hard wallets, secondary security-oriented computers
can help.

### We also need:
We have a [bitvote project](https://github.com/BitVote/bitvote/), it has an PoC6 JS/HTML interface, some testing and the contracts. 

* Contracts needs to be in better language(version), that can pick apart slots easier. Possibly a rewrite. Also deeper testing(static, fuzz-testing), but rewrite using a better language(version) file.

* JS api could be better, particularly the organization of how the gui is created.
  
  Perhaps testing could be through 'simulated inputs' of the gui.

* Could be made clearer how the gui is put together, so people can make just the CSS/HTML with correct `id="..."`, and the javascript figures it out. Largely it should be nice already, but needs some documentation to be used like that.

Feel free to leave [an issue](https://github.com/arkbg1/BitVote/) if you
have good ideas or are working on one of them.

Other:

* **Figure out if we can create constituancies**, so that local issues dont get
  affected by people with no connection.

Firstly there quite a few things that would benefit Ethereum in general.

* We need a 1 person 1 Identity system.
  
  An approach by me is to go via
  [a reputation system](https://github.com/o-jasper/pp-rep) where each
  participant indicates how much they repute some others. Replace 'repute' with
  'consider it to have one ID'. It will likely need other mechanisms to 
  reinforce it.

  Theoretical work and comparing different creating systems for effectivity
  might be useful too. [Here is a starting point](http://www.trustlet.org/wiki/),
  for instance.

* Security of computers. It is no secret that computers out there are not secure
  enough. Ethereum contracts, hard wallets, secondary security-oriented computers
  can help.

* Deal with scalability. The numbers of potential voters are staggering. We're
  potentially aiming foe everyone, and Ethereum as current cannot deal with it.
  [It is one of the problems of cryptonomics](https://github.com/ethereum/wiki/wiki/Problems).

* Ethereum contracts in general could be useful to us, because the voting system
  could talk to any other contract, and general-public contracts might want general-public
  votes to have some effect. (Although it maybe just be part of decision making)

* Figure out some measures to make votes anonymous, and make bribes/threats/peer pressure unenforcable.
  This is the main reason elections are anonymous, it is quite important.

We also need:

* The contracts themselves. These consist of:
   + The bitvote contract itself, which keeps track of voting power.
   + 'Recipient' contracts, could be as simple as just a counter and a page
     stating a desire, or as complex as giving each voter a maximum, and doing
     all sorts of Ethereum stuff based on votes.

* The JS api to it. Preferably simple, and with a way to create a page for it
  with putting things with the right `id` in places.

* Different and nice html+css guis, catering to different crowds, and a way
  that it is clear what it is.

* Figure out if we can create constituancies, so that local issues dont get
  affected by people with no connection.

Feel free to leave [an issue](https://github.com/arkbg1/BitVote/issues) if you
have good ideas or are working on one of them.

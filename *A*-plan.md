**NOTE** written recently, still rough.

## Goal
The idea is a voting system, that can make the desires and stake of the people
heard, and that can help plan action toward such desires.

It may also be usable to represent the stake of the general public in Ethereum
contracts, or even launch said contracts.

### Voting system

There will be a voting system. It will be implemented on Ethereum, although
measures may be needed for scalability and anonymity.
([like hanging blocks](http://o-jasper.github.io/blog/2014/06/03/hanging_blocks.html),
but mind that it isnt worked out)
Likely it will go the DOUG way and add some modifiabilty to the system itself,
although the security implications are great.

The system will probably also have a delegation feature.

The current idea is that vote topics will control some of the aspects. In essence
voting for a topic implies you agree with how that vote topic operates. However,
this may sort-of have unforeseen consequences, so it is left open a bit.

### Popularization

Success depends on popularization. Aaron Bale may be able to help this, i do not
have that deep knowledge about how to do it, at least, beyond the people who can
be technically convinced.

Another thing to help popularization, is to start early with a smaller
community. For instance by 'starting early' 'fake versions' that allows people
to interact with it early, test that a bit by implication. It may also help
attract developers.
     
However in the initial versions, security will not be very well tested(though 
learned from), and if a breach is suspected, the resulting votes may be ignored.
Will attempt to account for them. 

One important thing is how voters connect to the information out there. Voters
cannot learn about everything, but they can know people who know people who
have, and discussion can sort-of have a 'signature' from which some of them can
smell bullshit to varying degrees. Their opinions in essence have to follow
those lines, not via the television of MSM. As Aaron said 'grandmas trust Bobby,
he knows computers'.

### 1 human 1 ID
We will eventually need an '1 human &asymp;1 ID' system. *Of course* many things
on Ethereum may be interested in that! So likely, this part of the project will
be very shared.

I suspect the best approaches to this relates very closely to reputation and
trust systems, as humans are best at identifying other humans, and using tools
to do so. I imagine some kind trust network system where people indicate other
people as having some ID, and there is incentive for 'detectives' for
identifying people with multiple identities.(and the system will work out a lot
of consequences.)

#### Some initial ideas (may want to skip section)

I personally have an idea of making a reputation system in which every person
indicates his opinion, and in order to look at the implications, 'paths' from
person to person are reported to the Ethereum contract, which can then check
them. This will give a lower bound on reputation whenever ommision of edges
is never beneficial.

Note that in such reputation system, bitvote inherently has its own 'opinion'
about who has unique IDs. Really though this is just the estimate of the system,
it is *always* that way, even with a 'global reputation' system.

The bitvote 'opinion' of unique IDs has roots in initial people creating it.
However, maybe it may 'change the roots' over time spreading it out so there
are fewer weak spots.. Any system when IDs point out IDs, the system will likely
be incontrovertably corrupted once it is beyond some point with regard to fake 
accounts. A challenge is to make this unlikely to happen and detectable
(w/o false positive), so that people can simply start up a new version.

### Other thoughts

* Constituencies? If some vote is about something local, it may make sense to
  allow people from that constituancy are accepted. (Note: i suppose currently,
  vote recipient contracts can reject votes, choosing a constituancy)

* How to get anonymity of votes is not yet solved.

* Scalability might be an issue. ([hanging blocks](http://o-jasper.github.io/blog/2014/06/03/hanging_blocks.html) may be able to help, not worked out)

* Security of computers of participants is an issue in everything.

[&rarr; how you can help](https://github.com/arkbg1/BitVote/wiki/How-you-can-help)
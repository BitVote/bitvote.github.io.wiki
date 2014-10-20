NOTE: edit this agressively?! feel like i am writing some of this a bit too definitely to encourage discussion/interaction.

Topics?
* Core architecture
* Use cases.
* Additional tools. Interpreting Bitvote state. Some provided, independent ones encouraged)
  + I.e. interfaces to it, buttons.(html+js) (Careful! Phishing)
  + Analysing behaviors/potential attacks/OnePerID performance.
  + The users information is largely their concern. I.e. journalism, organizing, discussion, etcetera.
    *However*, we should probably discuss it if it comes up.

### Subtopics

* Scalability issues
  + Been assured they're working it in Ethereum itself.
  + Hanging blocks.('auditable blocks') Has data availability issue, but because
    Bitvote is about voting, votes might be amenable way for the contract to know whether data is available.

    Also has advantage that you could do things more gas-expensively, and use binaries especially for it.

* Anonymity? Probably [ring signatures](https://en.wikipedia.org/wiki/Ring_signatures).

  Ring signatures *largely prevent* people from figuring out statistics like the
  size of single contributors!

  Anonymity can help make sale of vote-time difficult.

* [OneperID](1perID): by far most difficult bit.
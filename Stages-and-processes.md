**NOTE** recently created, still rough!

## Stages in developing

A lot of these points are in fact simultanious.

#### 1: explore how to create it
This is a matter of figuring out fitting into scalability problems of ethereum, how to get the
desired features, like anonymity, delegation, (voted upon)self-modification,
and interaction with contracts the receive the votes.

It may also involve 'theoretical work'.

Before finalizing [how it will work](https://github.com/BitVote/bitvote.github.io/wiki/How-it-works%28technical%29#top) in the live versions, PoC versions
*should be* live. Although they possibly wont use the Ethereum backend yet.
As said, votes on non-serious systems may not be taken seriously. Hopefully we will
mostly follow the system.

Point 4, the '1person &asymp; 1 Identity' this is very important here too.

#### 2: create guis (continuous)
JS Ethereum API calls will be wrapped up into some functions that do stuff for
you, and there will be a default one that used the `document.getElementByID`
thing so you can just write html with the `id=..` in the right places, making
writing an interface easy for people who know html+css well.

Different guis may also be created to suit different people, and perhaps vote
topics may have a gui that votes on itself.

One important point for Ethereum *in general* is that GUIs should not fool
people into sending transactions they do not want to send.

#### 3: popularize (continuous)
This is continuous and comes with the gui creation and getting people to help,
work on it. Initially we probably want:

* Developer types, and people who can *properly* theorize... Game theory, math,
  physics style.

* People with ties to different communities.

* We do not want an overly male-dominated group. Unfortunately, it seems plainly a
  fact that it is overwhelmingly men attracted to new stuff like Ethereum. But it is not like
  women do not care, or do not have useful input, and we do need them.
  
  We do not want it to be 'for nerds'.

Perhaps we could become 'a victim of our own success' we should perhaps avoid
popularizing beyond what a server can handle, if we're still in the stage of
testing that way.

#### 4: figure out '1 person &asymp; 1 Identity'
As said, *many* projects need this. (above i wrote about it)

#### 5: improve security
Again, *many* projects need this. This is about stuff like private keys on
separate devices,('hard wallet') secondary computers aimed as security,
brain/paper wallets, and ethereum contracts that attempt help this.

#### 6: Living system (continuously, 'afterward')
As it is on Ethereum, it should in essence operate itself.

However, if there is still a worry something needs fixing with us in particular,
at maximum, for six months we could have bitvote developers need fewer votes to
get changes through. The intention is that this is not used. 
How long depends on how sure we feel, and how much we have tested in a similar
environment as the release Ethereum, how many people reviewed it.

Otherwise, votes to self-change should need widespread acceptance,
and it may even come with two voting rounds, where the vote only passes or the
change is reverted if the second one doesnt pass aswel. This, because
self-change could potentially harm the thing if it goes wrong.

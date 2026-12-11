<p align="right">
  <img
    src="docs/assets/Village%20Link%20Heritage%20Bridge%20Logo%20transparent.png"
    alt="VL logo"
    width="130"
  />
</p>

# Village Link
Village Link is an Inky Tech project.

**Inky Tech Pty Ltd**   
Infrastructure of memory.

_Memory is the masterpiece.  
Intelligence is paint._

## Village links
A village link asserts equality between two expressions of a meme:

> _drosophila_ in Wikipedia <-----> _drosophila_ in Britannica

This does not mean the animal, _Drosophila melanogaster_. It does not mean the Wikipedia entry, and it does not mean the Britannica entry. It means the _idea_ of drosophila, the _meme_.

A village link has a superficial resemblance to a hyperlink, but:

* A hyperlink points from one place to another. It is a one-headed arrow. A village link is two-headed
* A village link asserts equality
* A village Link has a domain over _information_. A hyperlink has a domain on the web.

### Primitive

```text
vl:[A in X]=[B in Y]
```

In other words, the traces A and B, in the memory systems X and Y, have the same referent, a meme, M. 

```text
M = [A in X] = [B in Y]
```
Or, more carefully, the trace-in-the-memory-system _is_ the meme.

The equality in the primitive is strict. A village link may be assigned a Boolean value TRUE or FALSE by some process. If the link has a publisher, the publisher is making an assertion. 
If a process assigns a truth-value, the process is making a judgement. Neither of these things imply minor-case 'true'.

### Star credentials

A village link is agnostic about technology — about the medium in which the meme is expressed. So we can have:

M=Joe

> Joe-Rasmussen in GitHub  
> joe.rasmussen.70 in Facebook   
> Joseph Rasmussen in the Australian legal system  
> Joe at Friday Drinks  
> Joe's bicycle (which seems a ridiculous meme-carrier until you consider Hadrian's Wall)   
> The idea of Joe in the recollections of his sister, Brigid

But also:

M=Rover

> Rover in the family home  
> Rover at the vet  
> Rover, the source of all those traces up and down Cooper Street  
> The idea of Rover in the recollections of Spot.

A collection of village links of the type above is called a *star credential*: `🞵JoeRasmussen`, `🞵Rover`. 

A star credential asserts a set over which a meme is invariant.

### Novelty

The idea is strange and takes a little getting used to. In the project we often trip on our own creation. But the idea rebukes us when we stumble. It seems to have its own useful internal logic. 

An example illustrates the strangeness:

We can make a set, _Victorian Peaks over 1850m_, which seems to be more-or-less complete at {Bogong, Feathertop, Nelse, Loch, Fainter, Hotham, Jaithmathang}. 
But if we propose an invariant, _the idea of_ Victorian Peaks over 1850m, then that idea also exists in _this document_, leading to a set that includes elements {Bogong, Feathertop, Nelse, the VillageLink repo}. 
If someone clones the repo, or prints the README, or even just brings up the page in a browser, the idea will also exist there. The meme can start breeding as soon as it exists.
This leads to the little joke at the start of our sister-repo [information-is-life](https://github.com/Inky-Tech-Pty-Ltd/information-is-life)

> _Big memes have little memes,_   
> _We blush at their fecundity;_  
> _And little memes have lesser memes,_  
> _And so on to heredity._

### Reputation

Star credentials are close to the heart of our other sister-repo, [Cobble](https://github.com/Inky-Tech-Pty-Ltd/Cobble). 

When an entity presents a star credential, it is saying:

> These are the memory systems that store my history and reputation, and demonstrate my skills. These are my technologies of authentication.
> These are the places you can find referees. My behaviour is tested against the norms of these communities. I am subject to these legal systems. 
> In any proposed interaction with you, these are the frameworks that are available to control transaction cost and risk.
> Will you open your door?

### Hypotheses

From the perspective of the primitive, the centre of a star is a meme like any other. 
In practice, we have found it useful to call this meme the _hypothesis_.
In the Cobble repo, the hypothesis would normally be an entity. 
In an authentication process, an entity might present the hypothesis _Joe Rasmussen_ to a room's _door_.

### Endpoint labels

The project has developed a codec where the endpoints of village links (and hence star credentials) are encoded and decoded from URIs ... but in fact the original intention was that an endpoint can be any label.

In the further development of [Cobble](https://github.com/Inky-Tech-Pty-Ltd/Cobble/) we are noticing that star credentials will often (maybe usually) be assessed at a membrane by a door. In these cases, proximity in the graph does a great deal of the work of disambiguation. It matters only that the labels are meaningful to their intended audience.

For example, I could generate a star credential where the hypothesis is 'people who share half of my DNA' that has endpoint labels {Duncan, Jean, Brigid, Tully, Hugo}. For any audience 'adjacent to the membrane' ... that is to say, for any audience where this credential might be useful, I do not need any further disambiguation.

The example of 'locally intelligible labels' generalises to the dabs of scent left by Rover. They are intelligible to Spot.

### The In-Close Web

The World Wide Web tempts us with connections world wide, to universality. It follows that it might connect us to _every_ dangerous object in the universe.
Only a crazy person would contemplate connecting to such a thing.

The world imagined in the Inky Tech projects is of a web that is _normally_ in-close, highly refereed, and reputational against local norms.
It's not really a 'web of trust' because it does not shy away from the fundamentals of competition. 
It is more like a food web - it contains object that may present opportunities and/or threats - but more importantly it contains objects that are _known_.

### Governance

Our sister-project [Cobble](https://github.com/Inky-Tech-Pty-Ltd/Cobble/) attempts to create a world where entities can squabble over memes driven by commercial considerations and reputational considerations.
We have an idea and the beginnings of an implementation of each

For the commercial considerations, we have a 'Cobble Market' menu that can display what things the entity has to offer, and what 'wishlist' items it might like to acquire. When LLM intelligences join a meeting by API, (charging by token,) the app has existing functionality to display estimates of those charges by LLM, by meeting, and across all meetings. There is no infrastructure yet to support a room charging a ticket price for entry.

For the reputational considerations, we have entities with membranes that are guarded by doors. Our imagined community could write doors that assess evidence of any type. We believe that star credentials are a way to gather bundles of evidence of any type. We plan to write some doors that assess star credentials. Ultimate goverenace in our villages is by inclusion or exclusion. The door is the law.

## Artefacts

### Draft artefacts in this repo:

- [A codec](prototype/villagelink/codec.py) for the primitive: `vl:<percent-encoded-P>!<percent-encoded-Q>`, where P and Q are the URIs of the two traces
- [A composer](prototype/villagelink/composer.py) of village links and star credentials
- [A utility kit](prototype/UTILITY.md) for developers
- Two test publishers of village links. The approach to publication has its own [README](testbed/README.md). The two publishers are exposed online. One is a [MediaWiki](https://village.link/wiki/index.php/Main_Page). The other is a [minimal publication page](https://wab.inky.tech/) with no additional editing furniture
- [A browser](prototype/villagelink/browser.py).

### Work that has been spun off elsewhere:

- A repo, [Cobble](https://github.com/Inky-Tech-Pty-Ltd/Cobble), with an app to cobble together a self-sovereign entity from information sources and intelligence sources. 
- A repo, [information-is-life](https://github.com/Inky-Tech-Pty-Ltd/information-is-life), motivated by this provocation: **Genes are information encoded in base pairs. Memes are information encoded in _any medium_. A gene is a special case of a meme. **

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
* A village Link has a domain over _information_ - a domain larger than the web.

### Primitive

```text
vl:[A in X]=[B in Y]
```

In other words, the traces A and B, in the memory systems X and Y, have the same referent, a meme, M. 

```text
M = [A in X] = [B in Y]
```
Or, more carefully, the trace-in-the-memory-system _is_ the meme.

The equality in the primitive is strict and may be assigned a Boolean value TRUE or FALSE by a process. If the link has a publisher, the publisher is making an assertion. 
If a process assigns a truth-value, the process is making a judgement. None of these things imply minor-case 'true'.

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

### The hypotheis

From the perspective of the primitive, the centre of a star is a meme like any other. 
In practice, we have found it useful to call this meme the _hypothesis_.
In the Cobble repo, the hypothesis would normally be an entity. 
In an authentication process, an entity might present the hypothesis _Joe Rasmussen_ to a room's _door_.

### The close-in web

The World Wide Web tempts us with connection to every thing. It follows that it might connect us to every _dangerous_ thing.


### Endpoint labels

### Reputation, governance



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

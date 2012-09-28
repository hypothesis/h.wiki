This is a page for discussion about Matching Metamoderators, starting with a discussion between dwhly and pirroh most recently.

I think there are some fundamental principles that might be good to frame the design requirements, and perhaps your discussions:

(Your thoughts solicited here).

### It is metamoderation that determines reputation
Moderation is where reputation is leveraged in a specific discussion.  But being metamoderated is how reputation is accumulated.

### The model is 100% emergent.  
i.e The contributions and interactions between individuals within the system, over many transactions and iterations, are the only inputs that guide matching metamoderation.  we don't pre-seed individuals by importing external judgements about them (published papers, biographies, linkedin profiles, degrees, external ratings, etc).

### Matching metmoderators automatically works in different languages, and in mixed language contexts 
(particularly academic ones, where for instance, technical terms in English might be mixed with another language).

### New domains are immediately, automatically emergent.  
When a new area of knowledge, or a new subdomain of knowledge emerges, the model immediately tunes for it-- in fact, one can imagine that properly done, metamoderation opportunities that are pushed to you could be an interesting signal about how your domain is evolving.

### The goal of matching metamoderators is making efficient use of knowledge.  
We want to direct individuals with strong expertise in an area to metamoderate discussions in an area.

### Peers of an *approximately* similar level metamoderate each other.  
In other words, we want to make sure that we don't irritate experts by wasting their expertise reviewing simplistic contributions.   Similarly, we don't want to ask novices to review expert contributions over which they may have little perspective.  The tilt should probably be that contributions are metamoderated by individuals that are *somewhat* more reputable, but not *substantially* more reputable in a given area. 

### We should be able to measure the quality of metamoderator matching, in terms of how precise it is.  
1) in matching contexts (my background vs the specific context of an opportunity).  2) my expertise (reputation) vs. the reputation of the person i'm metamoderating.  Perhaps in practice these are actually 2 dimensional continuums.

### Matching metamoderators is done through the power of suggestion.  
We can't *force* people to metamoderate anything (particularly experts).  Therefore the algorithm needs to present a prioritized list of where we think a person's expertise can be best applied.  If we do a good job, an "opportunity" at or near the top of the list will intrigue them, and they'll help us by clicking through and evaluating.  "High priority" opportunities that don't get accepted will roll to the next person.  We should probably have a numeric value that shows how good of a match we think any opportunity is for an individual.  It's probably beneficial that they know how we rate it.  

### The more time, and the more interactions that happen, the better the matching gets.
After many years and many matches, the algorithm should get very good.  How do we design for this and measure against it.

### Part of a persons overall reputation is determined by whether they participate in metamoderation or not.  

### We may occasionally ask multiple people to metamoderate the same contribution, and compare the results, to adjust our algorithms, and as a final check on whether we're doing a good job.  
If one person is continually an outlier, in many different contexts, then perhaps they slipped by our first order screen somehow (not that outliers specifically are bad, but against many iterations/contexts, probably so).
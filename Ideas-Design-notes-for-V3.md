#Rationale for V3

A lot has changed in Java since I first coded JSend NSCA. Back then Java 6 was still fresh but things have moved on. I also want to use V3 as an opportunity to put things I've learnt since in practice and hopefully this leads to a more modern API design.

Also since moving to GitHub from Google Code, I want to take the opportunity to learn Git and the GitHub ecosystem.

#Non-negotiables

* Java 8 - V2.1.X will be the last release pre Java 8 compatible
* 90% min code coverage - coverage does not mean bug free, well tested code but is a pre-requisite towards that end.
* Support PerfData as implemented in the fork <https://github.com/Berico-Technologies/jsendnsca>
* Quality documentation
* A JUnit Rule which can be used for testing and and can be easily asserted against (e.g. assertReceivedCheck().withMessage(...)) using [AssertJ](http://joel-costigliola.github.io/assertj/) style fluent API. This should be available as a separate jsendnsca-test dependency.

#Design

This is very much work in progress but my thoughts thus far. Overriding theme is make things obvious. The API essentially should the following

* Provide sane means of configuration - take the convention of configuration approach where possible to minimize what a developer needs to specify e.g. default port to 5667. Also provide alternative means, e.g. a builder, a factory interface etc.
* A NSCAClient. After all, this is about client/server request/reply interactions with the NSCA Server/Daemon so I expect a client to be there.
* A PassiveCheck. This is what we send so this is what it should be called. 
* Unchecked exceptions everywhere, but document what could be thrown.

So putting this all together envisage following

```java

NSCAConfiguration configuration = ...some means of configuring, builder/factory etc
NSCAClient client = new NSCAClient(configuration);

PassiveCheck passiveCheck = new PassiveCheckBuilder()... 

client.send(passiveCheck);
```









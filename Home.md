# JAX 2016 Mainz

![](http://anypack.xf.cz/jax2016/IMG_2164.JPG)

# Wednesday 20.4.2016: #

### 10:00 Wie sieht ein Microservices-Technologiestack aus? ###

![](http://anypack.xf.cz/jax2016/IMG_2137.JPG)

This presentation described which technologies are required and helpfull to create microservices.
Hashicorp, Hateos;
resilience: 
Hystrix, 
Ribbon load balancing at client,
service discovery,
JSON web token,
single sign on for all microservices,
consumer driven contract test 
* => https://github.com/realestate-com-au/pact
* => https://github.com/thoughtworks/pacto

wiremock,

ELK stack: 
Logstash,
Elastic search,
Kibana,
Greylog

### 11:45 Ten awesome Tips for Enterprise JavaScript ###

This presentation was about open source product from Oracle. This is first opensource developed from beginning by Oracle, not bought from some other company.
Oracle JavaScript Extension Toolkit (Oracle JET)
![](http://anypack.xf.cz/jax2016/IMG_2141.JPG)

modular javascript tool,
modules are loaded when are required,
two way data binding,

![](http://anypack.xf.cz/jax2016/IMG_2144.JPG)

### 15:00 Building low Latency Microservices and Monoliths in Java using high Performance Serialization and Messaging ###

![](http://anypack.xf.cz/jax2016/IMG_2188.JPG)

transparency of microservices,
must be testable in isolation,
* http://vanilla-java.github.io/

JMS,
Aeron,
Chronicle-Queue,
JMH Java latency benchmark harness tool, (JMH is a Java harness for building, running, and analysing nano/micro/milli/macro benchmarks written in Java and other languages targetting the JVM.),
timings in asychronous threads,
timings from any point in process to another,

* openHFT => https://github.com/OpenHFT

![](http://anypack.xf.cz/jax2016/IMG_2138.JPG)

### 16:45 HTTP/2 and Java 9 ###

HTTP2 is binary protocol,
efficient to parse and generate,
based on frames- they are carrying semantic data,
TLS everywhere,
caching proxies do not work anymore,
no more spriting hacks,
multiplexed,
fetching in paralels,
resources can have priorities,
possible priority change by client,
header compression,
HTTP2 do the push,

Java 9 will contain API for HTTP2:
CompletableFuture<HttpResponse> asyncResp = req.sendAsync(),
Java9 http client still under revision,

frameworks will be able to leverage http push, for example JSF,

I asked the presenter if the websockets will be still needed with HTTP2. And he answered me that they will be required, because when we receive first time all data from server and then something on server side changes we will do not receive that new information from HTTP2 without websockets.



### 18:00 Isomorphe JavaScript-Web-Apps auf der JVM mit React und Java EE MVC ###

* https://github.com/sdeleuze/spring-react-isomorphic
* https://github.com/winterbe/spring-react-example

Isomorphic and universal javascript are the same.
NASHORN engine;
React.js is not thread safe, use ThreadLocal then;
React.js represents server side rendering,

JSX - extended javascript
Webpack and Babel transform JXS to Js,
Flux is architecture for React,
immutable data structures,
lifecycle: action ->dispatcher -> store -> view
* ozark-react (MVC 1.0 , Java EE 8) => https://github.com/dasniko/ozark-react ,

Javascript change will not appearin browser DOM , it is hold in virtual DOM and show to current browser,
When we open new browser window with that page new request will be created, data will be persisted and eventually shown in another browser with DOM changed,
CONS: slow initialization of NASHORN engine due to non thread safety of React.



# Thursday 21.4.2016: #

![](http://anypack.xf.cz/jax2016/IMG_2246.JPG)

### 8:00 Jenseits von Flux - Skalierbare Frontned-Architekturen mit Publish/Subscribe ###

This presentation showed Flux, Redux and PubSub and compare them.
* https://github.com/x1b/jenseits-von-flux-jax2016

* https://github.com/voronianski/flux-comparison

Flux constant communication between server and client,
lifecycle: (in circle) ... -> action -> state -> view -> ... ,
PROS: 
testability,
dataflow,
CONS:
every store sees all potential actions,
heavy dependency between stores,

Redux:
Redux is using new Ecmascript 2016,
advantage of Redux to Flux:
performance,
composition,
snapshot/reply,
disadvantages:
container components knows whole data modelm
harder to learn due to functional paradigm,

Boilerplate is relative high with Flux, not with Redux or PubSub;
Flux does not have reactivity or message orienting, Redux is better for that;
Flux nor Redux have good scalability,
the best seems to be PubSub.


### 10:45 Flux architektur mit JavaFX ###

I did not plan to visit this presentation but the one I choosed was cancelled.
https://github.com/lestard/FluxFX

every component has render function with piece of "page",
every change will rerender whole component and all subcomponents,
JavaFX has no virtual DOM, is state oriented,
JavaFX is suited for reactive programming,
databindings,
reactive streams(rxJava, ReactFX),
CQRS+Eventsourcing


### 12:00 Resilient Microservices ###

JSON Webtoken,
ClientID

### 15:30 Infrastruktur fuer Microservices: Docker Orchestration ###

* https://blog.docker.com/2016/04/docker-engine-1-11-runc/

Docker for microservices:
Docker engine,
Project Container D,
Docker Swarm - scheduling docker container on multiple machines,
Kubernetes - cluster scheduler,
container health management,
group your containers,
group share storage, net etc.,
Kubernetes replication controller,
Kubernetes service,
* => https://github.com/infrabricks/kubernetes-standalone



### 17:00 Herausforderung "Multi-Channel"-Architektur ###

single-channel (past),
multi-channel (present),
cross-channel (future),
omni-channel (far future),

Monolith multichannel:
deployment is complicated,
scalability reached its limits,
refactoring is expensive,
implementing features tooks long,

versioning services:
major.minor.patch,
best practice: 
version number in URL,
version request header,

# Friday 22.4.2016: #

### 9:00 - 17:00 Resilient software Design applied ###

In Friday we actually programmed.
We should made our application resilient.
We get core project and failing test which we should make green by implementing mentioned thing.
It was very interesting and great approach how to teach this.

REPO: https://github.com/ufried/resilience-tutorial.git

Whole event was well organized and I am glad that i get an opportunity to participate.




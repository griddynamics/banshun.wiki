* [Motivation](wiki#whats-banshun) 
 * Banshun [vs Spring's \<import\>](wiki#isnt-springs-import-enough)
 * Banshun [vs EJB, OSGi](wiki#arent-ejb-osgi-enough)
 * [Slide Deck](https://docs.google.com/a/griddynamics.com/presentation/d/15_yZcqMW1qSMpDpihs5-emBnpCaYdIgZHd-Km3lDEh8/embed?start=false&amp;loop=false&amp;delayms=3000#slide=id.i0) & [Blog](http://blog.griddynamics.com//search/label/Spring); [conference video](https://video.yandex.ru/users/xpinjection/view/335/) in Russian, [Screencast](https://youtu.be/1t6-A2ZWTBc) in English.
* [User guide](wiki#banshun-hello-world)
 * [[Banshun Hello World]]
 * [Sample App](wiki#sample-app) - PetClinic!
 * [Maven](wiki#maven)
 * [[Configuration Reference]]
  * [[Runtime Customization]]
  * [[References Verification]]
  * [[Failure Tolerance Mode]]
  * [[Modularity Patterns: Testability]]
 * [[Spring Web MVC support]] 
* [[Additional Features]]
 * [Components Discovery](wiki/Additional-Features#star-import) aka build time customization
 * [Run Only Services](wiki/Additional-Features#run-only-services)  aka run time customization
 * [Fault Tolerance Mode](wiki/Additional-Features#fault-tolerance-mode) aka skip-failed
 * [Charting](wiki/Additional-Features#charting)
* [Contacts](wiki#contacts)

###  What's Banshun?
Banshun is a framework based on [Spring](http://www.springsource.org/spring-framework) introduces the notion of modularity, but still relies on single classloader. It provides:
* isolated children contexts. _I tell you it's [better than \<import\>](wiki#isnt-springs-import-enough)_  
* singletons can be exported and imported across the children contexts, _almost like in [Spring DM](http://www.springsource.org/dmserver)_  

### Isn't Spring's [\<import\>](http://static.springsource.org/spring/docs/3.2.x/spring-framework-reference/html/beans.html#beans-factory-xml-import) enough? 
Sure, it is, but for single team only. The bigger the team or number of modules, the more you care about
* bean name clashes
* spreading aspects and context settings across all module contexts
* zero tolerance for module failure
overall, \<import \> is kind of \#include "..." in C

### Aren't EJB, OSGi enough?
You can approach them, but quite often price is unreasonably high, due to 
* efforts for supporting multiple classloaders (and module hot redeploy), but most times single one is fair enough;
* module descriptors and additional build steps;
* overwhelming machinery, long learning curve;
* surprisingly Spring DM resolves dependencies quite [inefficiently](http://static.springsource.org/osgi/docs/2.0.0.M1/reference/html/bnd-app-ctx.html#bnd-app-ctx:app-creation:mandatory-deps)

Just google [OSGI pain](https://www.google.ru/search?q=OSGI+pain) and you've got most of the arguments.
Ok. it's enough to kick poodle. 
### [[Banshun Hello World]]...

### Sample App

I've moved Spring PetClinic to Banshun. Have a look at https://github.com/mkhludnev/banshun-petclinic

### Maven
```xml
<repository>
    <id>banshun-repo</id>
    <name>Banshun GridDynamics Repository</name>
    <url>https://nexus.griddynamics.net/nexus/content/repositories/banshun-releases</url>
</repository>
...
<dependency>
   <groupId>com.griddynamics.banshun</groupId>
   <artifactId>banshun-core</artifactId>
   <version>1.0.0-RC1</version>
</dependency>

<dependency>
   <groupId>com.griddynamics.banshun</groupId>
   <artifactId>banshun-web</artifactId>
   <version>1.0.0-RC1</version>
</dependency>
```
### [[References Checks]]...
### [[TypicalUsage]]
### [[Additional Features]]
### Contacts
https://groups.google.com/forum/#!forum/banshun

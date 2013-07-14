###  What's Banshun?
Banshun is a framework based on [Spring](http://www.springsource.org/spring-framework) introduces the notion of modularity, but still relies on single classloader. It provides:
* isolated children contexts. _I tell you it's better than \<import\>_ *TODO anchor* 
* singletons can be exported and imported across the children contexts. _almost like in Spring DM_ *TODO anchor*  

### Isn't [\<import\>](http://static.springsource.org/spring/docs/3.2.x/spring-framework-reference/html/beans.html#beans-factory-xml-import) enough? 
Sure, it is, but for single team only. The bigger the team or number of modules, the more you care about
* bean name clashes
* spreading aspects and context settings across all module contexts
* zero tolerance for module failure
* overall, \<import \> is kind of \#include "..." in C

* [[EssentialValidation]]
* [[Why not EJB or OSGI]]

Usage
* [[DeclaringBanshunDependency]]
* [[TypicalUsage]]
* [[Additional Features]]
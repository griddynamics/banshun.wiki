Here is a list of some special features of banshun.

# Star import
```xml
<config ...>
    <bean id="root" class="com.griddynamics.banshun.StrictContextParentBean">
        <property name="configLocation" value="*-context.xml" />
        ...
    </bean>
</config>
```
Will load all contexts from classpath which end with "-context.xml"

# Run only Services
```xml
<config ...>
    <bean id="root" class="com.griddynamics.banshun.StrictContextParentBean">        
        ...
        <property name="runOnlyServices" value="basketService
                                                profileService">
    </bean>
</config>
```
Instantiates only those contexts which exports these particular beans and those which they are dependent from.

# Fault tolerance mode
```xml
<config ...>
    <bean id="root" class="com.griddynamics.banshun.StrictContextParentBean">        
        ...
        ??????????????
    </bean>
</config>
```
#Charting
* configure [logger](https://github.com/mkhludnev/banshun-petclinic/blame/4b66c23c9741044f5b92bd6fe99b8f561e4f4469/src/main/resources/logback.xml#L32) be aware it can be changed due to https://github.com/griddynamics/banshun/issues/10 
* obtain [digraph dump](https://github.com/mkhludnev/banshun-petclinic/blob/banshun/dependencies.txt)
* run ```dot -Tpng dependencies.txt > dependencies.png``` www.graphviz.org
* got the [pic](https://raw.github.com/mkhludnev/banshun-petclinic/banshun/dependencies.png)

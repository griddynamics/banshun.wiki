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

# Run only specified services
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

# Fault tolerance mode (skip failed)
```xml
<config ...>
    <bean id="root" class="com.griddynamics.banshun.StrictContextParentBean">        
        ...
        ??????????????
    </bean>
</config>
```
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
Will load all contexts from classpath which ends with "-context.xml"

# Skip some exports/imports
```xml
<config ...>
    <bean id="root" class="com.griddynamics.banshun.StrictContextParentBean">        
        ...
        <property name="runOnlyServices" value="basketService
                                                profileService">
    </bean>
</config>
```

# Fault tolerance mode (skip failed)
```xml
<config ...>
    <bean id="root" class="com.griddynamics.banshun.StrictContextParentBean">        
        ...
        ??????????????
    </bean>
</config>
```
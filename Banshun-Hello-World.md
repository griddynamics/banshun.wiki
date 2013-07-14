Consider the following application structure:

* application.war - which has root spring application context. This war depends on several separate modules.
* module1.jar - has module1.context.xml
* module2.jar - has module2.context.xml

Module 2 also have to use bean from Module 1. 

This is how it is done with banshun:
application.root.context.xml
```xml
<config ...>
    <bean id="root" class="com.griddynamics.banshun.StrictContextParentBean">
        <property name="configLocation"
              value="classpath:META-INF/spring/module1.context.xml
                     classpath:META-INF/spring/module2.context.xml"></property>
        <property name="strictErrorHandling" value="true"/>
    </bean>
</config>
```

module1.context.xml
```xml
<config ...
        xmlns:banshun="http://www.griddynamics.com/schema/banshun"
        xsi:schemaLocation="...
http://www.griddynamics.com/schema/banshun http://www.griddynamics.com/schema/banshun/banshun-schema.xsd"
    >

    ...

    <bean id="module1Service" class="..." />
    <banshun:export ref="module1Service" interface="..."/>
</config>
```

module2.context.xml
```xml
<config ...
        xmlns:banshun="http://www.griddynamics.com/schema/banshun"
        xsi:schemaLocation="...
http://www.griddynamics.com/schema/banshun http://www.griddynamics.com/schema/banshun/banshun-schema.xsd"
    >

    ...
    <banshun:import id="module1Service" interface="..."/>

    <bean id="module2Service" class="...">
        <property name="innerServie" ref="module1Service"/>
    </bean>
</config>
```

That's it.
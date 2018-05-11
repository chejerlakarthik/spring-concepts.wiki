1. Annotation injection is performed before XML injection, thus the latter configuration will override the former for properties wired through both approaches.

2. @Required Annotation when used on the Bean setter methods tells spring to validate the dependency has been met.
If Spring could not wire the dependency due to the object being unavailable, it will raise an exception.

3. @Autowired Annotation automatically wires the object dependency: the default match is by byType. If more than one bean exists then Spring Container intelligently tries to match by Name.

4. The use of <context:component-scan> implicitly enables the functionality of <context:annotation-config>. There is usually no need to include the <context:annotation-config> element when using <context:component-scan>.

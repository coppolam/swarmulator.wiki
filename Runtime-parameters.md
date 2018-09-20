It is possible to easily add your own runtime parameter to Swarmulator.
This can be done into three quick steps.
1. Open `conf/parameters.xsd`. Here you declare the new parameter as an additional XSD element.
        ```<xs:element name="parameter_name" type="xs:parameter_type"/>```
2. Open `conf/parameters.xml`. Here you define the value of the parameter to be read at runtime.
       ```<new_parameter_name>default value</new_parameter_name>```
That's it! Now you use the parameter anywhere in the code by calling `param->new_parameter_name()`.
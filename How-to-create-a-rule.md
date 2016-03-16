Each rule must have two different component: a factory class, used to configure and create the effective rule instance used to rename files, and a GUI element used to allow users to set its parameters.

# Create the factory class
Each factory must extends the class _AbstractRuleFactory_, which has the following abstract methods to implement:
* checkConfiguration: performs a check of the configuration and throws a [RuntimeException](https://docs.oracle.com/javase/6/docs/api/java/lang/RuntimeException.html) if one or more parameters have invalid values;
* createConfiguredRule: that creates the configured rule starting from factory object's parameters;
* getRuleSpecificParameters: that returns a string array with all the configuration's parameter;
* parseRuleSpecificParameters: in which parse string parameters and configure the factory object.

The factory class must have a getter and a setter method for each parameter.
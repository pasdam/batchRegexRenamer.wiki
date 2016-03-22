Each rule must have two different component: a factory class, used to configure and create the effective rule instance used to rename files, and a GUI element used to allow users to set its parameters.

## Rule type
In order to allow the other application components to distinguish between rule type, there is an [enumeration](https://pasdam.github.io/batchRegexRenamer/javadoc/com/pasdam/regexren/model/RuleType.html) with all types, so the first thing to do is to insert a new value in such class.

For instance, for the "Change case" rule, we have:
```java
    /**	Rule that allows to change the case */
	CHANGE_CASE (0),`
```
Please note that the numeric value between parenthesis is the unique id of that particular rule type, and it is used in the static method of the enum to parse an integer value and create a [RuleType](https://pasdam.github.io/batchRegexRenamer/javadoc/com/pasdam/regexren/model/RuleType.html) object.


## Create the factory class
Each factory must extends the class [AbstractRuleFactory](https://pasdam.github.io/batchRegexRenamer/javadoc/com/pasdam/regexren/gui/rules/AbstractRuleFactory.html), which has the following abstract methods to implement:
* [checkConfiguration](https://pasdam.github.io/batchRegexRenamer/javadoc/com/pasdam/regexren/gui/rules/AbstractRuleFactory.html#checkConfiguration--): performs a check of the configuration and throws a [RuntimeException](https://docs.oracle.com/javase/6/docs/api/java/lang/RuntimeException.html) if one or more parameters have invalid values;
* [createConfiguredRule](https://pasdam.github.io/batchRegexRenamer/javadoc/com/pasdam/regexren/gui/rules/AbstractRuleFactory.html#createConfiguredRule--): that creates the configured rule starting from factory object's parameters;
* [getRuleSpecificParameters](https://pasdam.github.io/batchRegexRenamer/javadoc/com/pasdam/regexren/gui/rules/AbstractRuleFactory.html#getRuleSpecificParameters--): that returns a string array with all the configuration's parameter;
* [parseRuleSpecificParameters](https://pasdam.github.io/batchRegexRenamer/javadoc/com/pasdam/regexren/gui/rules/AbstractRuleFactory.html#parseRuleSpecificParameters-java.lang.String:A-): in which parse string parameters and configure the factory object.

In the constructor, it is necessary to call the one of the base class, in order to set the rule type.
For instance:
```java
    /**	Creates a {@link ChangeCaseFactory} */
    public ChangeCaseFactory() {
        super(RuleType.CHANGE_CASE);
    }
```
### Parameters
The factory class must have a getter and a setter method for each parameter. It is important, in each setter method, to call `super.configurationChanged()`, in order to notify changes to any listener.

For instance, for the "Change case" rule we have a parameter to indicate the sentence separator, so there are the following methods:
```java
    public void setSentenceSeparator(String sentenceSeparator) throws PatternSyntaxException, NullPointerException {
        this.sentenceSeparator = sentenceSeparator;
        super.configurationChanged();
    }

    public String getSentenceSeparator() {
        return sentenceSeparator;
    }
```
In setter methods of parameters that can assume invalid value, it is necessary to call `checkConfiguration()` in order to validate the current configuration. To notify the validity it is used `setValid(boolean)`, as follows:
```java
    @Override
    protected void checkConfiguration() throws InvalidParametersException {
        List<Integer> invalidParameters = new ArrayList<Integer>(PARAMETERS_COUNT);
        
        if (this.textToMove == null || this.textToMove.isEmpty()) {
            invalidParameters.add(PARAMETER_TEXT_TO_MOVE);

        } else if (this.regex) {
            try {
                Pattern.compile(this.textToMove);
            } catch (PatternSyntaxException exception) {
                invalidParameters.add(PARAMETER_TEXT_TO_MOVE);
            }
        }
        
        if (this.textToSearch == null || this.textToSearch.isEmpty()) {
            invalidParameters.add(PARAMETER_TEXT_TO_SEARCH);

        } else if (this.regex) {
            try {
                Pattern.compile(this.textToSearch);
            } catch (Exception exception) {
                invalidParameters.add(PARAMETER_TEXT_TO_SEARCH);
            }
        }
        
        if (invalidParameters.size() > 0) {
            super.setValid(false);
            throw new InvalidParametersException(invalidParameters, "One or more paramters are invalid");
            
        } else {
            super.setValid(true);
        }
    }
```
Note that, in order to notify error on multiple parameters (so it is possible to highlight related fields), an [InvalidParametersException](https://pasdam.github.io/batchRegexRenamer/javadoc/com/pasdam/regexren/gui/rules/InvalidParametersException.html) is used.

### Saving/restore rule
In order to allow the application to save and restore script file, each rule must implements the methods:
* [getRuleSpecificParameters](https://pasdam.github.io/batchRegexRenamer/javadoc/com/pasdam/regexren/gui/rules/AbstractRuleFactory.html#getRuleSpecificParameters--);
* [parseRuleSpecificParameters](https://pasdam.github.io/batchRegexRenamer/javadoc/com/pasdam/regexren/gui/rules/AbstractRuleFactory.html#parseRuleSpecificParameters-java.lang.String:A-).

The first method is called by superclass, whenever the application needs to save a script file, so the rule factory needs be serialized. The concrete factory should create an array of string parameters.
To convert boolean values to string, and viceversa, the concrete class could use the utility methods [AbstractRuleFactory.boolToInt(boolean)](https://pasdam.github.io/batchRegexRenamer/javadoc/com/pasdam/regexren/gui/rules/AbstractRuleFactory.html#boolToInt-boolean-) and [AbstractRuleFactory.intToBool(int)](https://pasdam.github.io/batchRegexRenamer/javadoc/com/pasdam/regexren/gui/rules/AbstractRuleFactory.html#intToBool-int-).

An example is:
```java
	@Override
	public String[] getRuleSpecificParameters() {
		String[] parameters = new String[PARAMETERS_COUNT];
		parameters[PARAMETER_TARGET]    = ""+this.target;
		parameters[PARAMETER_OPERATION] = ""+this.operation;
		parameters[PARAMETER_SEPARATOR] = this.sentenceSeparator;
		parameters[PARAMETER_REGEX]     = ""+boolToInt(this.regex);
		return parameters;
	}
```
By convention, the array indexes are indicates as static final fields, since the same order is used when parsing serialized rules. For instance:
```java
	@Override
	public void parseRuleSpecificParameters(String[] parameters) throws IllegalArgumentException {
		if (parameters.length == PARAMETERS_COUNT) {
			this.target            = Integer.parseInt(parameters[PARAMETER_TARGET]);
			this.operation         = Integer.parseInt(parameters[PARAMETER_OPERATION]);
			this.sentenceSeparator = parameters[PARAMETER_SEPARATOR];
			this.regex             = intToBool(Integer.parseInt(parameters[PARAMETER_REGEX]));
		} else {
			throw new IllegalArgumentException("Invalid parameter's array length: " + parameters.length);
		}
	}
```

### Create configured rule
The configured rule creation is performed by the abstract class calling the [createConfiguredRule](https://pasdam.github.io/batchRegexRenamer/javadoc/com/pasdam/regexren/gui/rules/AbstractRuleFactory.html#createConfiguredRule--) method. The concrete factory class, based on the current parameters configuration, create the right rule object.
By convention, the rule creation is performed in a static method, that has the same parameters as the factory class. In since [ChangeCaseFactory](https://pasdam.github.io/batchRegexRenamer/javadoc/com/pasdam/regexren/gui/rules/ChangeCaseFactory.html) has 4 parameters (target, operation, sentenceSeparator, regex) we have:
```java
	@Override
	protected Rule createConfiguredRule() {
		return getRule(this.target, this.operation, this.sentenceSeparator, this.regex);
	}
	
	public static Rule getRule(int target, int operation, String sentenceSeparator, boolean regex) throws IllegalArgumentException {
		switch (target) {
			case TARGET_NAME:
				switch (operation) {
					case OPERATION_TO_LOWERCASE:
						return new LowerCaseName();
						
					case OPERATION_TO_UPPERCASE:
						return new UpperCaseName();
					
					case OPERATION_CAPITALIZE_WORDS:
						return new CapitalizeWordsName();
					
					case OPERATION_CAPITALIZE_SENTENCES:
						return new CapitalizeSentencesName(sentenceSeparator, regex);

					default:
						throw new IllegalArgumentException("Invalid operation: " + operation + ". Use ChangeCaseFactory constraints to set this.");
				}
				
			case TARGET_EXTENSION:
				switch (operation) {
					case OPERATION_TO_LOWERCASE:
						return new LowerCaseExtension();
					
					case OPERATION_TO_UPPERCASE:
						return new UpperCaseExtension();
					
					case OPERATION_CAPITALIZE_WORDS:
						return new CapitalizeWordsExtension();
					
					case OPERATION_CAPITALIZE_SENTENCES:
						return new CapitalizeWordsExtension();
					
					default:
						throw new IllegalArgumentException("Invalid operation: " + operation + ". Use ChangeCaseFactory constraints to set this.");
				}
				
			default:
				throw new IllegalArgumentException("Invalid target: " + target + ". Use ChangeCaseFactory constraints to set this.");
		}
	}
```
This approach aims to create the most specialized rules, in order to avoid useless calculation while apply them.

## Rule's panel
The rule's panel must extends [RuleContentPanel](https://pasdam.github.io/batchRegexRenamer/javadoc/com/pasdam/regexren/gui/RuleContentPanel.html).

In the constructor it is necessary to call the one of the base class, in order to set the rule's factory associated with the panel, the panel's height, and the layout's axis. After that it is possible to add configuration fields to it.

Once defined panel's components, the fields should be initialized with the factory parameters values. As final step, it is possible to set internal events handler.

Following, there is an example:
```java
    /** Create the panel */
    public ChangeCasePanel(ChangeCaseFactory ruleFactory) {
        super(ruleFactory, ONE_ROW_PANEL_HEIGHT, BoxLayout.X_AXIS);
        
        // create and add target label
        this.targetLabel = new JLabel();
        this.targetLabel.setAlignmentX(CENTER_ALIGNMENT);
        add(this.targetLabel);
        
        // ... create and add other components
        
        // set parameters from ruleFactory
        this.separatorText.setText(ruleFactory.getSentenceSeparator());
        this.regexCheckbox.setSelected(ruleFactory.isRegex());

        // set values listener
        this.eventHandler = new InternalEventHandler();
        this.regexCheckbox.addItemListener(this.eventHandler);
        this.separatorText.getDocument().addDocumentListener(this.eventHandler);
    }
```
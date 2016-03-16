Each rule must have two different component: a factory class, used to configure and create the effective rule instance used to rename files, and a GUI element used to allow users to set its parameters.

## Rule type
In order to allow the other application components to distinguish between rule type, there is an [enumeration](https://pasdam.github.io/batchRegexRenamer/javadoc/com/pasdam/regexren/model/RuleType.html) with all types, so the first thing to do is to insert a new value in such class.

For instance, for the "Change case" rule, we have:

    /**	Rule that allows to change the case */
	CHANGE_CASE (0),`

Please note that the numeric value between parenthesis is the unique id of that particular rule type, and it is used in the static method of the enum to parse an integer value and create a [RuleType](https://pasdam.github.io/batchRegexRenamer/javadoc/com/pasdam/regexren/model/RuleType.html) object.


## Create the factory class
Each factory must extends the class [AbstractRuleFactory](https://pasdam.github.io/batchRegexRenamer/javadoc/com/pasdam/regexren/gui/rules/AbstractRuleFactory.html), which has the following abstract methods to implement:
* checkConfiguration: performs a check of the configuration and throws a [RuntimeException](https://docs.oracle.com/javase/6/docs/api/java/lang/RuntimeException.html) if one or more parameters have invalid values;
* createConfiguredRule: that creates the configured rule starting from factory object's parameters;
* getRuleSpecificParameters: that returns a string array with all the configuration's parameter;
* parseRuleSpecificParameters: in which parse string parameters and configure the factory object.

In the constructor, it is necessary to call the one of the base class, in order to set the rule type.
For instance:

    /**	Creates a {@link ChangeCaseFactory} */
    public ChangeCaseFactory() {
        super(RuleType.CHANGE_CASE);
    }

The factory class must have a getter and a setter method for each parameter. It is important, in each setter method, to call `super.configurationChanged()`, in order to notify changes to any listener.

For instance, for the "Change case" rule we have a parameter to indicate the sentence separator, so there are the following methods:

    public void setSentenceSeparator(String sentenceSeparator) throws PatternSyntaxException, NullPointerException {
        this.sentenceSeparator = sentenceSeparator;
        super.configurationChanged();
    }

    public String getSentenceSeparator() {
        return sentenceSeparator;
    }

In setter methods of parameters that can assume invalid value, it is necessary to call `checkConfiguration()` in order to validate the current configuration. To notify the validity it is used `setValid(boolean)`, as follows:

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

Note that, in order to notify error on multiple parameters (so it is possible to highlight related fields), an [InvalidParametersException](https://pasdam.github.io/batchRegexRenamer/javadoc/com/pasdam/regexren/gui/rules/InvalidParametersException.html) is used.

TODO: get/parse rule's specific parameters, create configured rule

## Rule's panel
The rule's panel must extends [RuleContentPanel](https://pasdam.github.io/batchRegexRenamer/javadoc/com/pasdam/regexren/gui/RuleContentPanel.html).

In the constructor it is necessary to call the one of the base class, in order to set the rule's factory associated with the panel, the panel's height, and the layout's axis. After that it is possible to add configuration fields to it.

Once defined panel's components, the fields should be initialized with the factory parameters values. As final step, it is possible to set internal events handler.

Following, there is an example:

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
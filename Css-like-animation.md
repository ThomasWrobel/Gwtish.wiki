As well as normal static styling, all widgets can have animated CSS-ish effects applied.
To do this you need to specify two or more states to animate between. 

The format for this is as follows: 
.addTransitionState(StyleParam.color,0.0f,Color.RED);

Where the first parameter is the type of state, the second is when that state should happen (0.0 = start of animation, 1.0=end), and the last parameter is the value of the state you're setting at that time.

For example:

    Label examplelab = new Label("Hello World");

    examplelab.getStyle().addTransitionState(StyleParam.color,0.0f,Color.RED);
    examplelab.getStyle().addTransitionState(StyleParam.color,0.2f,Color.ORANGE);
    examplelab.getStyle().addTransitionState(StyleParam.color,0.4f,Color.YELLOW);
    examplelab.getStyle().addTransitionState(StyleParam.color,0.6f,Color.GREEN);
    examplelab.getStyle().addTransitionState(StyleParam.color,0.8f,Color.BLUE);
    examplelab.getStyle().addTransitionState(StyleParam.color,0.9f,Color.PURPLE);
    //set transition time
    examplelab.getStyle().setTransitionLength(5000);

Style Parameters currently animatable:
		
* color
* backcolor
* glowSize
* glowColour
* textShadowColour
* textShadowXDisplacement
* textShadowYDisplacement
* borderColor
* borderWidth
* borderRadius
* brightnessFilter
* contrastFilter
* hueFilter
* saturationFilter
* valueFilter
* translate	
* rotate			
* scale

Note: Text effects like 'color' or 'shadow' will obviously only work on widgets with text.


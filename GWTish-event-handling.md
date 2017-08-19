The GWTish event handling system allows clicks and other events to easily be detected on the widgets.
An example of how to add a click handler is given below;


		Label clickExample = new Label("This could be any widget type");
		clickExample.addClickHandler(new ClickHandler() {			
			@Override
			public void onClick() {
				//Do something when clicked on
			}
		});

The Label would then be interact-able provided a few conditions are met;

1. The Label is added to the scene and has not been hidden with the built in hide/show functions (clickExample.hide())
2. The updateTouchState and getHitables function is being fired each frame.
	GWTishModelManagement.updateTouchState();		
        GWTishModelManagement.updateObjectMovementAndFrames(delta);



Notes;

If you need it, you can get the current touchstate from;

GWTishModelManagement.currentTouchState

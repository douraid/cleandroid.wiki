> On Android, there's more than one way to intercept the events from a user's interaction with your application. When considering events within your user interface, the approach is to capture the events from the specific View object that the user interacts with. The View class provides the means to do so. (source: http://developer.android.com/guide/topics/ui/ui-events.html)

Android SDK provides various event listeners, such as OnClickListener, OnTouchListener, OnFocusChangeListener,...etc. The classic way to set a view listener is to use the setXListener method, where X will be replaced with the suitable listener name as shown in the following example:

    Button btn = (Button) findViewById(...);
    btn.setOnClickListener(new OnClickListener(){
        @Override
        public void onClick(View view){
           // some actions here
       }
    });

A cleaner way to do this, is by using the Cleandroid input events annotations such as @OnClick on your own defined method. Take a look at the following:

    import org.cleandroid.inevent.annotation.OnClick;
    
    //...
    
    @OnClick(view=R.id.btn)
    public void myMethod(){
        // some actions here
    }

Using the input events annotations:

1. Will make your code cleaner
2. You don't have to recuperate the view object to attach the listener
3. Allow you to use the method-level dependency injection

The available input events annotations are located in org.cleandroid.inputevent.annotation package, which are:

* @OnClick
* @OnLongClick
* @OnTouch
* @OnKey
* @OnFocusChange

If needed, you can inject the view object as a parameter

    import org.cleandroid.inevent.annotation.OnClick;
    
    //...
    
    @OnClick(view=R.id.btn)
    public void myMethod(View myButton){
        // some actions here
    }

For the @OnFocusChange annotation, you can add a boolean parameter to your method which will hold the focus state (true if the view has a focus, false if it lost it):

    @OnFocusChange(view=R.id.myedittext)
    public void focusHandling(boolean hasFocus){
        if(hasFocus){
            //...
        }
    }

 
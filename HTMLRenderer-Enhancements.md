This is a list of the enhancements that Dyalog needs to make to the HTMLRenderer object, to make it truly useful:

1. **Easy Updates** We should not have to wait for releases of the interpreter to get new versions of the underlying CEF. A new HTMLRenderer.dll should be enough. 

1. **Synchronous Version of ExecuteJavaScript** Apparently this is not trivial. But there must be some way we can query the state of the DOM and get back the innerHTML of an element, etc.  **UPDATE:** On further reflection and experience, I'm not sure how important this is, or if it is even necessary at all. 

1.  **Multiple Modal Instances** Currently there is no way to have a _cross-platform_ modal instance. If we wrap the HTMLRenderer windows (Using the AsChild=1 property) in ⎕WC forms, and ⎕DQ these, we can get a proper stack of dialog boxes. When we use naked HTMLRenderer forms and run a wait on a second instance of the HTMLRenderer, the first instance is still accessible. It appears that events on all forms in the stack are processed by the most recent ⎕DQ. There is also no **Active** property of an HTMLRenderer instance.

1. **Something Analogous to ⎕NQ for Testing** To properly test an app, we need to be able, under program control, to fire a click event on element in the browser, have it call back to APL (if that is what the event does) and immediately run the APL callback attached to the event, and then continue to run code to see if what should happen actually happened. This is currently impossible.  
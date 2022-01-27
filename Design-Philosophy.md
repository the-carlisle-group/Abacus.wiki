Random thoughts as they come up on designing a cross-platform desktop UI using HTMLRenderer.

## No HTTP
There is a temptation to design an HTML based desktop UI so that we can put it out on the web too. That is, the browser and the HTML/Javascript should not know if we are tightly connected to APL on the client machine, or if we are working over the internet.  This seems like a good idea, we should write our code to be as general as possible. I think this is a mistake. First of all, it is very hard to do, and it puts severe restriction on what one can do. It defeats a lot of the purpose of having the HTMLRenderer in the first place. Once we have rejected this, all sorts of design options open up. PUT vs GET vs POST, none of that matters. Caching - doesn't matter. The semantics of HTTP - doesn't matter. The HTMLRenderer is simply a GUI object that fires events while APL listens and does things. For all intents and purposes, HTMLRenderer is built in to the interpreter, and has little or nothing to do with the web. We are not doing HTTP.

UPDATE: I think I may be wrong here (or somewhat ignorant or both). No matter how we code this up, the HTMLRenderer does not know if it is tightly coupled to APL, and the APL code can wait on an HTTP message from the HTMLRenderer or a conga based server of some sort.  It is only APL that knows it is tightly coupled to the HTMLRenderer through the use of the ExecuteJavaScript method.  If we use a websocket to send snippets of JavaScript from APL back to the client instead... The only question is latency. Will something like autocomplete, where every keystroke is processed by a remote server, ever actually work? 

## No Frameworks
No frameworks or tools other than this one. Pure HTML + CSS + APL. There is no need for heavy duty third party frameworks. HTML and CSS are very advanced as is, and APL is the most powerful programming language in the universe. What more do we need? No need for compatibility across browsers, we are all in, for better or worse, with CEF. Regardless, even if we switch browser engines, the result will be consistent, if not identical, as the whole point of HTMLRenderer is distributing the browser with APL.     

## No Hidden Content
There is no need to create complex pages a priori that hide and expose content based on user interaction (simple things like summary/details excepted). It can all be done live. When a user clicks a button, APL can respond and change as much of the page/screen as necessary by manipulating the DOM.

## No HTML Dialog Elements
Related to "No Hidden Content", there is no need for HTML Dialog elements that are hidden and exposed as needed. A dialog box is implemented as a new HTMLRenderer window, with a complete HTML document, generated at runtime and disposed of immediately upon completing. 

## No HTML Form Elements
There is no need for HTML forms excerpt perhaps as a semantic element. We don't need submit buttons that package up and post the name/value pairs. This can all be done very differently and more directly.  

## No Javascript
Abacus puts a very small amount of JavaScript into the HTML. This JavaScript responds to specific events and calls into APL. There is no result or action taken back in the HTMLRenderer to this call. APL then handles the call, doing whatever it needs to do in APL, and (often) updating the APLDOM which automatically updates the HTMLRenderer (using ExecuteJavaScript) to keep the APL session and the browser in sync. Virtually everything is done in APL.

## Know HTML and CSS
There is no escaping a good understanding of HTML, CSS and the DOM. If, in the past,  we wanted to want write GUI in APL using the Win32 API, we needed to know `⎕WC`. If now we want to write GUI in APL using the browser, we must know HTML. HTML with CSS _**is**_ ⎕WC. There is no useful way to hide the HTML. For example, just as we must understand the Attach property in `⎕WC`, we must know about the flexbox layout in CSS.  Arguably HTML and CSS are much higher level concepts than `⎕WC`. It does not make sense to re-create ⎕WC with HTML. 

## Know Events in the DOM.
We need to know about event bubbling, etc.
   
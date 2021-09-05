To create custom UI component is as easy as you can think. You can create 3 types of custom components
* DOM Component: Support xpath on HTML document
* Image Component: Support image matching concept 
* Hybrid Component: if your component is HTML + Image then you can use DOM and Image validators to create your custom UI component.

You can just check the implementation of any of the standard DOM and Image Component and accordingly you can create your own components.

In this framework,
* Standard DOM component classes are suffixed with SD. Example TextBoxSD, TextBoxValidatorSD etc.
  Package: org/uitnet/testing/smartfwk/ui/standard/domobj/
* Standard Image component classes are suffixed with SI. Example ButtonSI, ButtonValidatorSI etc.
  Package: org/uitnet/testing/smartfwk/ui/standard/imgobj/

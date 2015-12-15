This processor allows a field to get a value from its nearest set ancestor. This is very common in "Header" or "Section Header" type text on a page as well as META keywords or description text.

Demo
----
In the screen shot below, notice how the `DemoEmptyField` field of the `NoValues2` item is showing the value from the `AncestorDemo` item. Also notice that we have fallback "validators" next to the field and in the gutter showing a yellow square indicating that there are fallback values in place.

![Ancestor Field Fallback Demo](https://raw.githubusercontent.com/wiki/HedgehogDevelopment/sitecore-field-fallback/Demo-AncestorFallback.PNG)

Configuration
----
1. Make sure that the `AncestorFallbackProcessor` is enabled in your configuration file.
2. Each field that requires Ancestor Fallback needs to have the `EnableAncestorFallback` field checked.  
*By default, 'EnableAncestorFallback' is NOT a shared field. You can set it to shared on the 'Template Field' item(/sitecore/templates/System/Templates/Template field)*

![Ancestor Field Fallback Configuration](https://raw.githubusercontent.com/wiki/HedgehogDevelopment/sitecore-field-fallback/Configuration-AncestorFallback.PNG)
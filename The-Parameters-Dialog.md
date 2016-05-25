###The parameters dialog allows the user to set up global variables that are set when an experiment instance is launched.

To add a parameter to your experiment:

1. Open the Parameters dialog
2. Enter a valid name for the parameter (identifiers can start with a letter, dollar sign, or underscore)
3. Select the type of the parameter
  * Integer -> [Integer](https://docs.oracle.com/javase/7/docs/api/java/lang/Integer.html)
  * Decimal -> [Double](https://docs.oracle.com/javase/7/docs/api/java/lang/Double.html)
  * Text -> [String](https://docs.oracle.com/javase/7/docs/api/java/lang/String.html)
  * Boolean -> [Boolean](https://docs.oracle.com/javase/7/docs/api/java/lang/Boolean.html) 
4. If you choose Integer/Decimal, you can set a minimum and maximum value (*Note: Although stored with the parameter, these limits are not currently enforced*)
5. Set the default value for the parameter (for a Boolean type, this should be ```true``` or ```false```)
6. Enter a short description, this will be displayed beside the parameter in the launch dialog
7. Click the ```+``` button to add the parameter

![The Parameters Dialog](https://github.com/human-nature-lab/breadboard/wiki/images/the-parameters-dialog.png)

**Video:**

[![Parameters Video](http://img.youtube.com/vi/BdRtck9qQ6w/0.jpg)](http://www.youtube.com/watch?v=BdRtck9qQ6w)

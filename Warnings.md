During writing this API, I found out that the [Domoticz API/JSON URL's](https://www.domoticz.com/wiki/Domoticz_API/JSON_URL%27s) are not consequent. This page is to summarize these pitfalls for other developers.

## Hardware
Eg. add hardware of the type `Dummy` in Domoticz. The interface will ask you for:

| Prompt       | Value
| :---         | :---
| Enabled      | Leave it `enabled`
| Name         | Fill in `Dummy`
| Type         | Select `Dummy (Does nothing, use for virtual switches only)`
| Data Timeout | Leave it `Disabled`

Now call `/json.htm?type=hardware`. You will get something like:
```
{
   "result" : [
      {
         "Address" : "",
         "DataTimeout" : 0,
         "Enabled" : "true",
         "Extra" : "",
         "Mode1" : 0,
         "Mode2" : 0,
         "Mode3" : 0,
         "Mode4" : 0,
         "Mode5" : 0,
         "Mode6" : 0,
         "Name" : "Dummy",
         "Password" : "",
         "Port" : 0,
         "SerialPort" : "",
         "Type" : 15,
         "Username" : "",
         "idx" : "2"
      }
   ],
   "status" : "OK",
   "title" : "Hardware"
}
```
The following name/values are remarkable:

| Name      | Comment
| :---      | :---
| Enabled   | Will have the string values `"true"` or `"false"` instead of the json boolean values `true` or `false`.
| Mode[n]   | These values are by default filled with `0`, not `null`! And you can also assign strings to these values!
| idx       | Is returned as a string value, but in fact it should be an integer.
| ...       | Also `Address`, `Extra`, `Password`, `Port`, `SerialPort` and `Username` have unexpected or incorrect default values. 

In fact only `DataTimeout`, `Extra`([?](#unknown-functionality)), and `Type` return the expected values.

## Unknown functionality
In the above example(s), the following values are not described in the Domoticz Wiki:

| Class      | Attribute
| :---       | :---
| Hardware   | Extra
| Device     | ActTime



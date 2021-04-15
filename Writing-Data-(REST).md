You write data to the HTTP REST endpoint with a GET or POST request to /write

You write one data point per line of text.

The line is in the form of *Channel Name*=*value*.

If you wish to specify the exact time, you use *Channel Name*=*value*@*timestamp*

Timestamps are written as Unix epoch time.

For example...

`City\Shellharbour\Temp=25` \
`City\Wollongong\Temp=26`

will record two data points (the temperature for Shellharbour at 25, and Wollongong at 26) with the current timestamp.

## Creating New Channels During a Write

You can also create new channels inline if required.

To do this, use a '+' character. Then provide the channel information in a semicolon delimited string, containing at least the **name** keyword.

`+name=Testing\Temp;min=0;max=100;units=Deg C`

This example creates a channel named **Testing\Temp** with a minimum value of **0**, a maximum of **100** and units of **Deg C*

## Auto-Create

Channels are *automatically* created if you use the [[Auto-Create]] option.
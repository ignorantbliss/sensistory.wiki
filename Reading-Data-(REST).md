## Request

You read data from the HTTP REST endpoint with a GET request to /read

Your request is will be across several lines.

The first line specifies properties of your query - start time, end time, windowing and aggregation options, filters etc, in a comma-delimited list. For example, 

`from=0,to=9999999999` asks for all data.

Then you list each of the channels you want to query, each on their own line.

`City\Shellharbour\Temp` \
`City\Wollongong\Temp` \
`Vehicle\*`

This will request **all** history for the Shellharbour City temperature, Wollongong City temperature, and all Vehicle points.

## Response

The first line of your response is a comma-delimited list of the channels being returned.

The remaining lines are time-series information, comprising of...

*Channel ID*,*Value*,*Timestamp*

The channel ID is an integer, referring to the list of channels returned in the 1st line of response. For example, in the following results...

`City\Shellharbour\Temp,City\Wollongong\Temp` \
`0,25,20025299529` \
`0,27,20399395933` \
`1,24,,20025299529` \
`1,26,20399395933` 

The '0' refers to the first channel (City\Shellharbour\Temp) while the '1' refers to the second (City\Wollongong\Temp).
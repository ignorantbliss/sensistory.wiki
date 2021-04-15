## Incomplete

The command REST endpoint is not yet enabled.

You access it using the **/command** endpoint.

## Renaming Channels

The **RENAME** command allows you to rename an existing channel.

`RENAME 'My Channel Name' 'My New Channel Name'`

## Deleting Channels

The **DELETE** command allows you to delete an existing channel

`DELETE 'My Channel Name'`

## Update Channels

The **UPDATE** command allows you to make changes to existing channels.

`UPDATE 'My Channel Name' units='Deg C' min=0 max=200`

## Truncate Channels

The **TRUNCATE** command allows you to remove all data before a given date. This also eliminates any shards from before that time.

`TRUNCATE '*' '2021-01-01 00:00:00'` removes all data on all channels from before the 1st of Jan, 2021.
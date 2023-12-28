The TrainCartsTransit plugin adds 3 extra sign actions that can be used with TrainCarts trains.

# `stop` signs

The *stop* sign is used exactly the same as the built-in [Station sign](https://wiki.traincarts.net/p/TrainCarts/Signs/Station), the difference is in its behaviour. Trains will only stop when one of the following conditions is met:
* A player is standing near the stop.
* The train's [[bell is rung|bell]], either by a player, or a `bell` sign

Upon stopping at the stop, the train will play its set route announcement sound. When the train leaves the stop, whether it stopped there or not, it will announce the next stop, with the configured audio announcement, and by changing the information shown in the [[passenger information display|passenger-information-display]]. 

# `bell` signs

The *bell* sign can be used to have a train always stop at its next stop by ringing the bell automatically. When the bell is rung this way, a tick will display in the passenger information display, but the chime will not be played, and the title will not be shown.

# `nextstopalert` signs

The *nextstopalert* sign will play the announcement for the upcoming destination. You cannot specify a different announcement to be played when passing this sign, it will always play the announcement for the upcoming destination.
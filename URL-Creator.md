# URL Creator

Each replay supports an additional two functions that you can support on the API side.
They add to the URL of the replay:
1. `t={?int}` by passing the number of seconds, you can indicate to the user from when to watch a particular replay. The default is 0.
2. `start={?boolean}` by specifying start to false by default the replay will be stopped. The default is true.

Example: https://replay.thehax.pl/d39a7b92b7c11d293736684bd6734c1f?t=1452&start=false

The replay in this case will start at 24 minutes and 12 seconds and is stopped.
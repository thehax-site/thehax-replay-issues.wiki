# URL Creator

Every replay supports two additional parameters that you can support on the API side. They can be added to the replay's URL:
1. `t={?int}` specifies the number of seconds elapsed. With this parameter, you can choose a specific time that the replay will start from after accessing the link. The default value is 0.
2. `autoplay={?boolean}` specifies the "autoplay" status of the replay. If it is false, the replay will not be started automatically after opening the link. The default value is true.

Example: https://replay.thehax.pl/d39a7b92b7c11d293736684bd6734c1f?t=1452&autoplay=false

The example replay starts at the 1452 second mark (which is 24 minutes and 12 seconds), and is not started automatically upon being clicked. 
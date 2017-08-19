Welcome to the FeedGoo wiki!

Next on my roadmap is to upload some schematics and pictures of the build process. I will also upload a parts list.

# Twitter Integration via Twython
Shout-out to the super easy to use Twitter API Python library [Twython](https://github.com/ryanmcgrath/twython), which I use to tweet status updates with images once food has been dispensed. Follow through its documentation to register your application with Twitter; I also found [this link](http://www.makeuseof.com/tag/how-to-build-a-raspberry-pi-twitter-bot/) helpful with the details of registering my app and getting my keys with Twitter, of which Twython's documentation is a little light.

I leverage the PyGame library to take a picture 2 seconds after food is dispensed, and then upload this alongside the tweet for visual proof that the feeder is working. This has been implemented for the automated/scheduled feedgoo.py and the manually activated man_feedgoo.py.

# Future Versions
1. Hook into the python Astral library to identify sunrise and sunset to feed your cat at that time.
2. Use a rudimentary machine learning image processing algo to "see" whether there is food left. If so, adjust amount of food to be dispensed.
3. Integrate with IFTTT to use voice commands with Google Home, Amazon Echo, Apple HomePod, etc. to trigger a manual feeding, or to "check" on the status of the food.
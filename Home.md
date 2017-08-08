Welcome to the FeedGoo wiki!

Next on my roadmap is to upload some schematics and pictures of the build process. I will also upload a parts list.

# Twitter Integration via Twython
Shout-out to the super easy to use Twitter API Python library [Twython](https://github.com/ryanmcgrath/twython), which I use to tweet status updates once food has been dispensed. Follow through its documentation to register your application with Twitter; I also found [this link](http://www.makeuseof.com/tag/how-to-build-a-raspberry-pi-twitter-bot/) helpful with the details of registering my app and getting my keys with Twitter, of which Twython's documentation is a little light.

Per my notes below, I will be expanding the text-only status update to include an image soon [details](https://twython.readthedocs.io/en/latest/usage/advanced_usage.html#updating-status-with-image).

# Future Versions
1. Hook into the python Astral library to identify sunrise and sunset to feed your cat at that time.
2. Take a picture once the servo has dispensed food and tweet this alongside the status update.
3. Use a rudimentary machine learning image processing algo to "see" whether there is food left. If so, adjust amount of food to be dispensed.
4. Integrate with IFTTT to use voice commands with Google Home, Amazon Echo, Apple HomePod, etc. to trigger a manual feeding, or to "check" on the status of the food.
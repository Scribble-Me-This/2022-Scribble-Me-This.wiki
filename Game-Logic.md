**Instance.js**

- instance is everything that loads for an individual user
- contains a local neural net that runs on each browser so each player is operating it locally
  -line 14 - instance creates a new, empty neural net that we will load our data into
  -line 22 - nn.load loads in modelDetails object (lines 16-20) which references the 3 files we saved earlier (which should now be in the public folder)
  -when nn.load runs, it looks for those 3 files, loads them in and sets the neural net (line 22) to equal the one we trained
  -neural net is now loaded and we have it in our new program
  -line 24 - get request to load in data that we can use for testing
  line 36 - nn.classify - what we use to test the neural net (we use it as our input)
  -handleResults gives us our result (whatever the neural net has guessed that the input is)
  -e.g. if our line 36 input was a drawing of a banana (784 pixels), then handleResults will (hopefully) put out result banana
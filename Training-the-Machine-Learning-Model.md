## How the Machine Learning Works

- A 28x28 picture is taken as input; specifically, the pixel data from 0-255 RBG and opacity values.
- these 784 pixel values are placed into an array, which we will refer to as the raw data.
- the raw data is compared to the AI brain, and the AI guesses via percentage confidence rates

-when you want to train up neural net, checkout branch neural-net

**NeuralNet.js**
-when it starts up, it imports ML5, creates a neural network (line 18) using lines 13-16
-task: 'classification' means it will be a convoluted neural net (good for image guessing)
-line 20 runs get request which pulls the data downloaded from api data (all the drawings from quickdraw)
-line 23 takes 10,000 items from the dataset at random (there are ~110,000 items in the full dataset)
-each slice of data is 784 pixels and a label
-lines 25-34 splits that into input and output
-input would be an array from 0-783 with the pixel values between 0-1 (white, black)
-output is the label (picture of banana = 784 pixels, banana) -> gets added to the data
-this is done for every single piece of data
-this is loaded into the neural net
-line 41 - run neural net.train - trains the neural net with all data loaded into it using the training options defined on lines 8-11

- epochs are the # of generations it trains (i.e. it will train with every drawing 128 times)
  -batchsize = how many pieces of data it's training with at a given time
  -line 41 - callback function finishedTraining console logs 'finished training' and then runs nn.save(nn = neural net)
  (many ML5 functions require callback functions)
  -line 46 - nn.save() saves the trained neural net and its data
  -when you run the program and inspect the browser console, you can see ML5 start running
  -after about 30 seconds you will see training data messages in the console
  -once it starts you will get a graph in the browser that will show the training data as it trains (will do this on its own)
  -for every generation/epoch that it trains you will see new 'loss' value (the lower the loss, the more accurate)
  -when the training is finished, 3 files will be generated:
  • model.json & model_meta.json -> info about the structure of the neural net (this is how many layers, type, etc)
  • model.weights.bin -> actual values that train the neural net (values/weights that are changing for each training generation)
  -once we have those files, checkout main branch
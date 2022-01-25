Making a good `FrameConfiguration` is essential in order to reliably obtain the in-game state to the backend.

In this topic I would like give a few handy tips how to create a good one. These steps attempts to give some guides about how create the best `DataFrames`.

1. Make sure the in-game camera is still.
1. The background at the top left corner of the screen is still, there are no movement.

### Here's a good example
* ![Good background](https://user-images.githubusercontent.com/367101/150934501-29b0c7d3-b509-4bc1-b95f-06fccdf81685.png)
* There are no meaningful color difference.
* In my experience darker background color around the top left corner yields better result.

### Here's a bad example
* ![Bad background](https://user-images.githubusercontent.com/367101/150934815-371850a6-7ba4-4ce4-ba10-33e33d612caf.png)
* There are at least two different colors, the skybox and the tree leaves
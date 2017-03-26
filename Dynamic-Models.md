```TODO: Make this readable for general audience. At present, this is where I'll be writing updates too big for the project cards.```

## Architecture Goals

```TODO: Write past goals that have been completed already and describe them.```

### Fast Weights

Links:
* [Paper](https://arxiv.org/pdf/1610.06258.pdf)
* [Blog post](https://theneuralperspective.com/2016/12/04/implementation-of-using-fast-weights-to-attend-to-the-recent-past/)

## Hyperparameters

The following seem to provide the best performance:
* Cornell:
    * Optimizer: Adam. 
    * Learning rate: 0.002. 
    * State size: 512. Constrained by GPU memory capacity.
    * Number of layers: 2. 
    * Dropout rate: 0.1.
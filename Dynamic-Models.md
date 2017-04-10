__Table of Contents__
* [TODOS](#todos)
* [Misc. Plots](#misc-plots)
* [Old Plots](#old-plots)

## TODOs

Roughly ordered by priority. 
* Attention mechanism for dynamic models (completed for legacy). 
    * Bahdanau (additive) seems like best choice.
    * Update: fixed compilation issue (reverted to tf r.1.1 branch while they figure out the issue I posted). 
* Make it easier to group evaluation plots (e.g. gradients of encoder only). Right now they are only partitioned into a few groups, which can get quite large for complicated models.

* [_IMPROVED_] Generalize structural issues related to different RNNCell outputs.
  
* [__COMPLETED__] Loading pretrained models should be a lot easier. Currently, the user needs to be careful to specify the hyperparameters of the pretrained model (so it matches with the loaded pretrained model), but that shouldn't be necessary. It should be as easy as something like 
```
./main.py --load_pretrained reddit
```
* Deploy a bot on website. 
    * [__COMPLETED__] Create a bot in the same way I currently load a pretrained model. 
    * [__COMPLETED__]  Restructure (or just create a new) method(s) for conversation such that the ideal interface of `response = bot(sentence)` is realized. 
    * [__COMPLETED__] Implement this within the chat files for the website.
*  [__COMPLETED__(!!!!)] Freeze a couple models to protobufs for website use.
    * Ideal interface/sequence for doing this:
        1. Train a newly created bot. 
        2. It is saved such that, after training, user can just do something like:
        `python3 main.py --unfreeze_previous`
    * Challenges:
        1. Decoder graph structure is different for chat sessions. There is no way to get around this in a static graph computation framework like tensorflow. First idea is to just rebuild the structure when freezing to be appropriate for chatting. Although, in _general_ that's not the most desirable design approach, I'm a bit constrained by the static nature of TF; might be the best (or only) way.
        2. Input pipeline currently handles decoding from raw user input, which is hard to freeze. Under the hood, it just passes the raw input to a feed dict though. Should be easy to work with.
* [__COMPLETED__] Bidirectional encoders (not decoders) in dynamic model components.
    * Need to make output shapes play nice with unidirectional encoders. Apparently not as simple as just calling concat.
* Make it easier to customize underlying RNNCell for encoder/decoder (and separately) in a config.
    * [__COMPLETED__] Low prio for now because e.g. LSTMCell and GRUCell don't output the same types of objects, which is . . . saddening. 
    * Add support for a larger variety of cells other than the current: multi-layer uni-/bi-directional LSTM/GRU cells. 
* Beam search. Good values:
    * Beam size: 10. 
    * Length penalty: 1.0.
* Fix bugs in candidate sampling loss from scratch function. 
* [__COMPLETED__ (abstracted from user)] Remove redundancies in data name (data\_dir, name, ckpt\_dir, Constructor name). In theory, only one of these is needed in order to create all the others, so long as a strict naming convention is established.
* Residual skip connections. 
* Look into preprocessing techniques inside [Moses repository](https://github.com/moses-smt/mosesdecoder).
* Implement PyTorch seq2seq models, since they look way easier (bc dynamic computation). 


## Misc. Plots 

![bidi_vs_uni](http://i.imgur.com/UiwaAtS.png)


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

### Massive Exploration of Neural Machine Translation Architectures

Source:
* [Paper](https://arxiv.org/abs/1703.03906)
* [Repo](https://github.com/google/seq2seq)


--------------------------------------------------------------------------------------------------------


# Old Plots

### Check 2: Random & Grid Search Plots

I recently did a small random search and grid search over the following hyperparameters: learning rate, embed size, state size. The plots below show some of the findings. These are simply exploratory, I understand their limitations and I'm not drawing strong conclusions from them. They are meant to give a rough sense of the energy landscape in hyperparameter space. Oh and, plots make me happy. Enjoy. For all below, the y-axis is validation loss and the x-axis is global (training) step. The colors distinguish between model hyperparameters defined in the legends.

<img alt="state_size" src="http://i.imgur.com/w479tSo.png" width="400" align="left">
<img alt="embed_size" src="http://i.imgur.com/2Tj3vmA.png" width="400">
<br/>
<br/>


The only takeaway I saw from these two plots (after seeing the learning rate plots below) is that the __learning rate__, not the embed size, is overwhelmingly for responsible for any patterns here. It also looks like models with certain emed sizes (like 30) were underrepresented in the sampling, we see less points for them than others. The plots below illustrate the learning rate dependence.

<img alt="learning_subs" src="http://i.imgur.com/bD8MFrV.png" width="900">

**General conclusion: the learning rate influences the validation loss far more than state size or embed size.** This was basically known before making these plots, as it is a well known property of such networks (Ng). It was nice to verify this for myself.


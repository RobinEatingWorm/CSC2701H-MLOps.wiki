# Model

## Architecture

### Overview

It seems like a transformer should do nicely, specifically a decoder-only transformer, although PyTorch calls it a TransformerEncoder for some reason. This seems to be the most modern version of an RNN. The model will probably be an embedding layer, then possibly a [positional encoding](https://d2l.ai/chapter_attention-mechanisms-and-transformers/self-attention-and-positional-encoding.html#positional-encoding) layer (more on this later), then several transformer layers, then an output layer. The embedding and output layers are just fully connected layers.

### Inputs

The model will take as input a sequence of "rows," where each row describes a person's info for one year and contain things like their salary, job title, company, and sector for that year. We may also want to include the year in question, and possibly how many years of experience (or how many years at that position) that person has in the rows of information inputted to the model. By including year data as input, we may be able to forego the [positional encoding](https://d2l.ai/chapter_attention-mechanisms-and-transformers/self-attention-and-positional-encoding.html#positional-encoding), but it depends somewhat on how we want to handle missing data.

#### Embedding String Fields

We will need some way to turn string fields like job title into vectors. I see two primary ways of doing this, we use a general embedding like word2vec, or we treat it as categorical data and encode them as one-hot vectors. It will be much simpler to do the latter, but our model will only be able to handle a predefined list for that field. Nevertheless, I think that is what we should try first given the complication in trying to do something more general.

It looks like we can use a pretrained model from [SentenceTransformers](https://sbert.net/) to embed sequences of words to a fixed length vector. The available models are listed [here](https://sbert.net/docs/sentence_transformer/pretrained_models.html#original-models), I think we should start with `all-MiniLM-L6-v2`, and if it doesn't work try `all-mpnet-base-v2`.

### Outputs

The model will output a single value for each row in the sequence. This value will be the model's prediction for this person's salary for next year, based on all rows in the sequence up to and including (but not any ahead of) the corresponding row in the input.

## Implementation

We can use [torch.nn.TransformerEncoder](https://docs.pytorch.org/docs/stable/generated/torch.nn.TransformerEncoder.html#torch.nn.TransformerEncoder) for the transformer layers, and the other pieces should be relatively straight forward. If needed, we could do something more advanced, probably either a custom transformer or to speed up training/inference, and for that the [xformers](https://github.com/facebookresearch/xformers) library may be helpful.

## Training

Training should also be relatively straightforward, we just need to extract people's career path from our data, use that as the sequence of rows for input to our model, and use their salaries shifted by 1 as the output. I think it would be helpful to use a framework like [PyTorch-Lightning](https://github.com/Lightning-AI/pytorch-lightning) to help make training easier to implement. After looking into it, I think [PyTorch-Ignite](https://pytorch-ignite.ai/) has a better and simpler interface, so I'd like to use that instead, but PyTorch-Lightning is the more popular framework, so I could be convinced to use that instead.

## Interpretation

To actually use the model, a person can give one or more years of their career as the input sequence of the model, then model will predict their salary for the next year, which can be used to create a new element in the sequence to input to the model if you want to predict more years into the future.

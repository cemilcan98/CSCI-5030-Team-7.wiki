For English Grammar Error Correction:

* Loss:
We use masked sparse categorical cross-entropy loss as the loss function.

* Metrics:
Fbeta score (with beta = 0.5) is used as a training metric and BLEU scores to judge the final performance. The Bilingual Evaluation Understudy Score is a metric for evaluating a generated sentence to a reference sentence. A perfect match results in a score of 1.0, whereas a perfect mismatch results in a score of 0.0.

* Baseline Model:
For the baseline model, we trained a vanilla Encoder-Decoder model. An encoder-decoder model, widely used for the sequence to sequence mapping, basically consists of two blocks, the encoder, and the decoder, where the encoder encodes the input vector into a context vector, while the decoder decodes this context vector into the output. The context vector is expected to capture the essence of the input, which is basically the output of the encoder. RNNs have been used widely as the encoder and decoder since they capture sequential information extremely well.


# Attention Is All You Need

## Abstract

The dominant sequence transduction models are based on complex recurrent or convolutional neural networks that include an encoder and a decoder.
> 대다수의 시퀀스 변환 모델들은 encoder와 decoder를 포함한 복잡한 RNN 이나 CNN 네트워크에 기반을 두고 있다.

The best performing models also connect the encoder and decoder through an attention mechanism.
> 가장 성능이 좋은 모델들 또한 attention 메커니즘을 통한 encoder, decoder를 사용한다.

We propose a new simple network architecture, the Transformer, based solely on attention mechanisms, dispensing with recurrence and convolutions entirely.
> 본 논문은 새롭고 단순한 네트워크 아키텍처인 "Transformer"를 제안한다. 트랜스포머는 rnn이나 cnn 구조를 아예 사용하지 않고 오직 attention 메커니즘만을 사용한다.
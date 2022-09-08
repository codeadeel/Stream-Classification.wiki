The whole system is based on server-client architecture. This allows easy usablity and integration without multi accelaration devices and extra resource consumption.

## Macro Architecture
The macro architecture is shown below:

![Stream Classification Macro Architecture][macro architecture]

The above macro architecture is based on following pointers:

* Everything is containerized.
* Stream Object can be processed for training data by using either:
  * Single stream object file processor ***(Recommended)***
  * Annotation based file processor
* Training pipeline with fetch data, process it and save trained model onto persistent storage.
* Output resources will be loaded by **Stream Classification Inference Server**, and server will be ready for inference.
* Multiple clients can connect to a single server for inference in ***batched mode***, using GRPC.

## Micro Architecture
The micro architecture is also shown below:

![Stream Classification Micro Architecture][micro architecture]

The above micro architecture is based on follwoing pointer:

* Everything is containerized.
* Input images will be converted to batches using batch handler.
* Batched of images will be sent to AI inference server using request handler.
* AI inference server handles batched inputs using GRPC with client identification.
* Input batch will be processed to CUDA tensor.
* Inference will be done on ***GPU / CPU*** in Pytorch.
* Classification results will be computed on the basis of temporal probabilities.
* Results are returned to respective client using request handler.
* Request handler on the client side, processes results and make it ready for utilization.

[macro architecture]: https://github.com/codeadeel/Stream-Classification/raw/main/MarkDown-Data/macro_architecture.jpg
[micro architecture]: https://github.com/codeadeel/Stream-Classification/raw/main/MarkDown-Data/micro_architecture.jpg
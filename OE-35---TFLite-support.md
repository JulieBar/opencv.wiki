## The template for each new OpenCV Evolution Request (put some more verbose title of the evolution proposal here)

* Author: Julia Bareeva
* Link: [#13918](https://github.com/opencv/opencv/issues/13918)
* Status: **WIP**
* Platforms: **All**
* Complexity: 1-2 man-months

## Introduction and Rationale

put some description of what is proposed, why it should be done, and what impact will it make on the library, community, world etc.

Impact
- Imported networks could be used on small devices
- There is request from China OpenCV team and community
- TFLite supports quantized network and could be good platform for quantization support experiments in OpenCV

The downsize is that model file size is usually very large thus not very mobile-friendly.
TensorFlow now provides tools to convert ".pb" to ".tflite", which makes model files more usable on mobile platforms. https://www.tensorflow.org/lite/convert/python_api

## Proposed solution

put any details of the implementation plan, proposed API etc.

Technical details
- Flatbuffer should be built from sources with OpenCV
- A lot of layers already implemented and can be reused
- Additional layers to support: TFLite_Detection_PostProcess
- Supported operating systems: Android, Windows, MacOS X, Linux
- Schema file should be generated during build (via CMake)


## Impact on existing code, compatibility

describe what effect will it have, how much changes we and our users will need to make, if any.

## Possible alternatives
TFLite models can be converted to a frozen TensorFlow graphs:

```bazel run --config=opt //tensorflow/lite/toco:toco -- --input_file=model.tflite --output_file=graph.pb --input_format=TFLITE --output_format=TENSORFLOW_GRAPHDEF```

But this doesn't work for all. For example, there are several known problems for mediapipe models: https://github.com/google/mediapipe/issues/2770

## References

Related feature requests from OpenCV forum:

[Does readNetFromTensorflow support ".tflite" format?](https://answers.opencv.org/question/209280/does-readnetfromtensorflow-support-tflite-format/)

[Include .tflite or .pb files](https://forum.opencv.org/t/include-tflite-or-pb-files/3966)

[Tensorflow lite Graph with OpenCV DNN](https://answers.opencv.org/question/213204/tensorflow-lite-graph-with-opencv-dnn/)

Every component of architecture is containerized, so container building container and respective execution requires certain set of commands. Following commands can be used for respective container builds:

## Build Server

### Single File Processor
Single file processor is used to convert video file into training data, against given label. To build the container, following command can be used:

```bash
docker build -t stream_classification:single_processor -f Single_Processor .
```
Also, to execute container, following command can be used:

```bash
docker run --rm -it \
    -v [ Required: Your Path to Video File ]:/Video.mp4 \
    -v [ Required: Your Directory Path to Save Generated / Updated Processed Data ]:/Output \
    stream_classification:single_processor [ Your Arguments ]
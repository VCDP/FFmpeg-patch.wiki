Publish inference results obtained from filter `metaconvert` to json file, Kafka etc.

```sh
Muxer metapublish [DNN inference metadata publisher]:
    Common extensions: json.
    Default video codec: wrapped_avframe.
metapublish_muxer AVOptions:
  -method            <flags>      E........ Publishing method. Set to one of: 'file:0', 'kafka:1' (default 0)
  -output_format     <string>     E........ [method= file] Output format of published file. Set to one of: 'stream' (raw inference per line) or 'batch' (each file holds array of JSON inferences) (default "batch")
```

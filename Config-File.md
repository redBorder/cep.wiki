Currently, you will need a file called "config.yml" from which the config properties will be read.
This file follows a YAML format. You can find more information about YAML on [its official specification](http://www.yaml.org/spec/1.2/spec.html).

The following code is an example of a config file written in YAML.
```yaml
rest_uri: http://127.0.0.1:8888
zk_connect: zknode:2181
kafka_brokers: kafkanode:9092
state_file: /home/rbcep/state.json
topics:
 topicName:
   parser: net.redborder.cep.kafka.parsers.JsonParser
   attributes:
     attributeOne: string
     attributeTwo: string
     attributeThree: int
```

The following properties are available:

| Property name | value |
|------|-------|
| rest_uri | The URI from which the REST API will listen |
| zk_connect | A comma-separated list of zookeeper hosts with their ports |
| kafka_brokers | A comma-separated list of kafka brokers with their ports |
| state_file | A file path that will be served as an state file (more about that below). |
| topics | A hash with every topic that could be used as input and its attributes |

## State file

The state file is an snapshot of the current list of rules that are active on the system. Every time you add or remove a rule, the state file is updated. When the system starts, the state file is read and the rules that are present on it are automatically loaded and started.

## Topics

If you want to use a topic from kafka as an input on your rules, first you have to declare it as a topic on the config file. You should specify two important properties: the parser and the attributes

### Parser

The parser tells the system the kind of events that are going to arrive from that topic. Currently the only parser implemented is the Json parser, but more parser will be implemented in the future, like a XML parser or a binary parser.

Current parsers:

| parser | value |
|--------|-------|
| Json   | net.redborder.cep.kafka.parsers.JsonParser |

You can implement your own parser if you wish. To do so, you only have to implement [the Parser interface](https://github.com/redBorder/cep/blob/master/src/main/java/net/redborder/cep/kafka/parsers/Parser.java). It only has one method, which receives an string (which is the raw event from kafka) and returns a map, where the key are strings and the value are objects.

### Attributes

Siddhi needs to know which attributes are present on each one of your streams to execute your execution plans. The attributes property lets you specify just that: the attributes (or fields) on your events and its types.

The allowed attributes types are the following:
- string
- str
- integer
- int
- long
- float
- double
- bool
- object

As an example, if you want to add a kafka topic called "clicks" as an input and this topic receive events like this one:
```json
{ "clicks": 34, "from": "mywebsite.com" }
```

You will need to declare it in the config file as following:
```yaml
topics:
  clicks:
    parser: net.redborder.cep.kafka.parsers.JsonParser
    attributes:
      clicks: integer
      from: string
```
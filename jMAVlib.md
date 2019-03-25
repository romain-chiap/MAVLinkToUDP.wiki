# How to use jMAVlib

MAVLink is a communication protocol, it is therefore independent of the connection used. MAVLink can be used on top of a serial or UDP connection for instance. The serial connection is described here.

MAVLink needs a [schema](https://mavlink.io/en/guide/xml_schema.html) in order to work. The schema is defined as an XML file. It allows both ends of the connection to speak the "same language".

jMAVlib is a Java library to use MAVLink, but it is independent of the connection.

The first thing to use jMAVlib is to include it as a Java package.

`import me.drton.jmavlib.mavlink.*;`

Two classes are needed to initialize jMAVlib: MAVLinkSchema and MAVLinkStream. 
- The schema can be instantiated using its constructor [MAVLinkSchema( String xmlFileName )](https://github.com/romain-chiap/MAVLinkToUDP/blob/master/MAVLinkToUDP/jMAVlib/me/drton/jmavlib/mavlink/MAVLinkSchema.java#L34) that expects the name of the XML schema file (like "[common.xml](https://github.com/romain-chiap/MAVLinkToUDP/blob/master/MAVLinkToUDP/jMAVlib/common.xml)" for instance), such as in [MAVLinkToUDP.java](https://github.com/romain-chiap/MAVLinkToUDP/blob/master/MAVLinkToUDP/src/coriolis/MAVLinkToUDP.java#L166).
- The stream can be instantiated using its constructor [MAVLinkStream( MAVLinkSchema schema, ByteChannel channel )](https://github.com/romain-chiap/MAVLinkToUDP/blob/master/MAVLinkToUDP/jMAVlib/me/drton/jmavlib/mavlink/MAVLinkStream.java#L19) that expects the newly created schema and a ByteChannel interface, such as in [SerialMAVLinkPort.java](https://github.com/romain-chiap/MAVLinkToUDP/blob/master/MAVLinkToUDP/src/coriolis/SerialMAVLinkPort.java#L105). 
  - The trick is that the ByteChannel represents the physical connection (i.e. the Serial or UDP connection). In SerialMAVLinkPort.java, to redirect the serial connection to the ByteChannel, the ByteChannel interface is derived into an [anonymous inner class](https://github.com/romain-chiap/MAVLinkToUDP/blob/master/MAVLinkToUDP/src/coriolis/SerialMAVLinkPort.java#L58), which redefines the methods to include the serial port.

To read and write through the created stream, the methods [MAVLinkMessage read()](https://github.com/romain-chiap/MAVLinkToUDP/blob/master/MAVLinkToUDP/jMAVlib/me/drton/jmavlib/mavlink/MAVLinkStream.java#L45) and [write( MAVLinkMessage msg )](https://github.com/romain-chiap/MAVLinkToUDP/blob/master/MAVLinkToUDP/jMAVlib/me/drton/jmavlib/mavlink/MAVLinkStream.java#L35) can be used.

The class [MAVLinkMessage](https://github.com/romain-chiap/MAVLinkToUDP/blob/master/MAVLinkToUDP/jMAVlib/me/drton/jmavlib/mavlink/MAVLinkMessage.java) provides some high-level tools to encode and decode the messages.
- `String getMsgName()` will return the name of the message, as defined by the schema ("HIL_STATE_QUATERNION" for instance). This can be useful to filter the received messages.
- `getFloat(String fieldName)` will return the float value of the field defined by the schema. The field of HIL_STATE_QUATERNION will be "rollspeed", "pitchspeed", and "yawspeed" for instance. MAVLinkMessage provides getter for all the common types: getInt(), getLong(), getFloat(), getDouble(), getString().
- The MAVLinkMessage [constructor](https://github.com/romain-chiap/MAVLinkToUDP/blob/master/MAVLinkToUDP/jMAVlib/me/drton/jmavlib/mavlink/MAVLinkMessage.java#L56) can be used to create a message.
- `set(String fieldName, Object value)` can be used to assign values to the fields defined by the schema.



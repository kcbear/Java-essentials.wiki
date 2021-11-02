decimal 4j

https://github.com/tools 4j/e lara
E lara makes uses direct buffers as defined by the agrona library. For this reason e lara applications are perfectly suited to integrate with SBE and aeron UDP/IPC messaging.

https://mechanical-sympathy.blogspot.com/2014/05/simple-binary-encoding.html
...applications that spend significantly more CPU time parsing and transforming XML and JSON than executing business logic. 
...
The design principles drive the implementation of a codec that ensures messages are streamed through memory without backtracking, copying, or unnecessary allocation. Memory access patterns should not be underestimated in the design of a high-performance application. Low-latency systems in any language especially need to consider all allocation to avoid the resulting issues in reclamation. This applies for both managed runtime and native languages. SBE is totally allocation free in all three language implementations.

The end result of applying these design principles is a codec that has ~16-25 times greater throughput than Google Protocol Buffers (GPB) with very low and predictable latency. This has been observed in micro-benchmarks and real-world application use. A typical market data message can be encoded, or decoded, in ~25ns compared to ~1000ns for the same message with GPB on the same hardware. XML and FIX tag value messages are orders of magnitude slower again.

---
Read from buffer from variable length:

SBE definition:

        <data name="manufacturer" id="18" type="varStringEncoding"/>
        <data name="model" id="19" type="varStringEncoding"/>

    <composite name="varStringEncoding" description="Variable length UTF-8 String.">
        <type name="length" primitiveType="uint32" maxValue="1073741824"/>
        <type name="varData" primitiveType="uint8" length="0" characterEncoding="UTF-8"/>
    </composite>

Encode/Write to SBE:

        // An exception will be raised if the string length is larger than can be encoded in the varDataEncoding field
        // Please use a suitable schema type for varDataEncoding.length: uint8 <= 254, uint16 <= 65534

        car.manufacturer(new String(MANUFACTURER, StandardCharsets.UTF_8))
            .putModel(MODEL, 0, MODEL.length)

Decode/Read from SBE:


        sb.append("\ncar.manufacturer=").append(car.manufacturer());
        sb.append("\ncar.model=").append(
            new String(buffer, 0, car.getModel(buffer, 0, buffer.length), CarEncoder.modelCharacterEncoding()));

---
Definition:

        <composite name="Engine">
            ...
            <type name="manufacturerCode" primitiveType="char" length="3"/>

Encode SBE:

     car.engine()
            .capacity(2000)
            .numCylinders((short)4)
            .putManufacturerCode(MANUFACTURER_CODE, 0)

Decode SBE:

        sb.append("\ncar.engine.manufacturerCode=");
        for (int i = 0, size = EngineEncoder.manufacturerCodeLength(); i < size; i++)
        {
            sb.append((char)engine.manufacturerCode(i));
        }
---
Definition:

        <group name="fuelFigures" id="10" dimensionType="groupSizeEncoding">
            <field name="speed" id="11" type="uint16"/>
            <field name="mpg" id="12" type="float"/>
            <data name="usageDescription" id="200" type="varAsciiEncoding"/>
        </group>

Encode:

        car.fuelFiguresCount(3)
            .next().speed(30).mpg(35.9f).usageDescription("Urban Cycle")
            .next().speed(55).mpg(49.0f).usageDescription("Combined Cycle")
            .next().speed(75).mpg(40.0f).usageDescription("Highway Cycle");

Decode:

            for (final CarDecoder.FuelFiguresDecoder fuelFigures : car.fuelFigures())
        {
            sb.append("\ncar.fuelFigures.speed=").append(fuelFigures.speed());
            sb.append("\ncar.fuelFigures.mpg=").append(fuelFigures.mpg());
            sb.append("\ncar.fuelFigures.usageDescription=").append(fuelFigures.usageDescription());
        }
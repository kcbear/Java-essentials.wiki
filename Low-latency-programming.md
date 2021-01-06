## Box types and Object
in logging, use log4j Unbox.box() to append in logline to avoid boxing primitives create object


## transport
Aeron stream
publication: shared memory - colocation/UDP - multi destination invocation/multicast - 1 shot but might overwhelm network ring

AeronStreamConfig:
aeron:
  channel:
    default: 'aeron:ipc'
    DEST1_MULTICAST: 'aeron:udp?endpoint=<ip>:<port>'

AeronConfig.LowLatency/CpuFriendly

ReconnectSessionFactory.create + sessionstatuslistener(implement stuff with your own logger) -> session

warmup aeron stream

## numerical operations
t o o l s 4 j/org.decimal 4 j

fromDoubleToLong()



## telemetry
nanosecond
agora - Clock interface
Msg seq genertor - long supplier --> sys.currentMS



## data structure
init capacity


## chronicle
roll-cycle
command-log/event-log



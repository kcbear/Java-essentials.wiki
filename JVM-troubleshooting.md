1. head dump: jmap -dump:format=b,file=cheap.bin <pid> / then open in jvisualvm
2. thread dump into JVM standard output, kill -3 <pid> (won't kill the process but signal it yielding a thread dump
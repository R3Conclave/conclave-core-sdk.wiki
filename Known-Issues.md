## Gramine

The Gramine enclave runtime is a beta feature and does not offer all the features that the GraalVM runtime does. This includes:
1. The persistent encrypted enclave filesystem
2. Development on MacOS
3. Enclave can only be deployed on Ubuntu 20.04

## General

1. Opening network sockets doesn't work. We plan to support opening *outbound* sockets in the future, but running
   socket-based *servers* inside an enclave is probably not the best way to use enclave technology. Please read
   about [Conclave Mail](https://github.com/R3Conclave/conclave-core-sdk/wiki/Conclave-Mail) to learn how to send messages to and from an enclave.
2. Mail is limited in size by the size of the enclave heap, and the size of a Java array (2 gigabytes).
3. Enclaves built using GraalVM runtime do not have a stable measurement, meaning that each time you build your
   enclave you will end up with a different MRENCLAVE value. Use the Gramine as the [runtime](https://github.com/R3Conclave/conclave-core-sdk/wiki/Enclave-Configuration#runtime) to enable reproducible builds. Note, Gramine support is beta.
4. Conclave works *only* in [mock mode](https://github.com/R3Conclave/conclave-core-sdk/wiki/Enclave-Modes#mock-mode) on
   [new Mac computers with Apple silicon](https://support.apple.com/en-in/HT211814) due to the reliance on x64 binaries.

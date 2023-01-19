# Known issues

The Conclave API is stable. However, we may update Conclave Mail to support streaming access.
You should expect to spend a few minutes updating your code between releases..

This release ships with the following known issues that we plan to address in future versions:

1. Some system-level exceptions like dividing by zero or using a null reference may crash the enclave/host process.
2. Opening network sockets doesn't work. We plan to support opening *outbound* sockets in the future, but running
   socket-based *servers* inside an enclave is probably not the best way to use enclave technology. Please read
   about [Conclave Mail](https://github.com/R3Conclave/conclave-core-sdk/wiki/Conclave-Mail) to learn how to send messages to and from an enclave.
3. Mail is limited in size by the size of the enclave heap, and the size of a Java array (2 gigabytes).
4. Enclaves built using Conclave currently do not have a stable measurement, meaning that each time you build your
   enclave you will end up with a different MRSIGNER value.
5. JavaDocs don't integrate with IntelliJ properly. This is due to a bug in IntelliJ when loading modules from on-disk repositories.
6. On Windows and macOS, serialization and reflection configuration files configured as described on
   [enclave configuration](https://github.com/R3Conclave/conclave-core-sdk/wiki/Enclave-Configuration) must use non-relative paths. Additionally, on Windows, the paths must use forward slashes rather than Windows-standard backslashes.
7. Conclave works *only* in [mock mode](https://github.com/R3Conclave/conclave-core-sdk/wiki/Enclave-Modes#mock-mode) on
   [new Mac computers with Apple silicon](https://support.apple.com/en-in/HT211814) due to the reliance on x64 binaries.

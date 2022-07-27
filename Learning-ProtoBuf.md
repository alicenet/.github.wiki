# Getting Started

AliceNet relies on [Protocol Buffers](https://developers.google.com/protocol-buffers) and [GRPC](https://grpc.io) to describe and implement services. This page provides resources for getting started with them.

There are good [Protocol Buffers Basics: Go](https://developers.google.com/protocol-buffers/docs/gotutorial) and [GRPC Go Basics](https://grpc.io/docs/languages/go/) tutorials available.

# Tooling

- [Visual Studio Code](https://code.visualstudio.com) is a great free editor with ProtoBuf support.
- [Buf](https://buf.build) has a lot of tooling around helping out with protobufs and GRPC, including formatting, linting and breaking change detection.

# References

- [Google Cloud API Design](https://cloud.google.com/apis/design) contains extensive guidance for how to structure/name/version APIs in ProtoBuf/GRPC.
- [Awesome GRPC](https://github.com/grpc-ecosystem/awesome-grpc) contains a lot of links to extensions for GRPC and ProtoBuf.
- [Protocol Buffers Reference](https://developers.google.com/protocol-buffers/docs/reference/overview) has lots of details on the syntax and data encoding of the standard.
- [GRPC Error Handling](https://grpc.io/docs/guides/error/) will help you make better services for consumers.
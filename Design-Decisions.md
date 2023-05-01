Learn about the motivations and design choices behind Tempo.

# Why We Created Tempo

A few years ago, the team at Rainway needed a fast, memory-efficient, and low-latency way to serialize data. Existing solutions like Protocol Buffers couldn't meet their performance requirements (especially in the browser), so they created [Bebop](https://github.com/betwixt-labs/bebop).

Before Tempo, the only way to utilize Bebop for communication between apps and services was to build a custom RPC around it. This pattern was so common among Bebop users that some runtimes included special functionality to facilitate it, like [Bebop Mirroring](https://github.com/betwixt-labs/bebop/wiki/Getting-Started-with-.NET#using-bebop-mirroring).

Forcing users of a technology, which should ideally be their go-to choice, to implement complex systems results in a poor developer experience (DX) and doesn't scale well. With an ever-growing demand among Bebop users for a formalized RPC mechanism, we created Tempo to address this need, while providing clear and immediate performance gains for your applications, APIs, and services. 🚀
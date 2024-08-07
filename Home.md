![skynet logo](https://github.com/cloudwu/skynet/wiki/image/skynet_metro.jpg)

Welcome to the skynet wiki!

Skynet is a lightweight framework designed for online game servers. Although from the feedback of the [[Community]] , it's not limited as a game server framework. On the [[Uses]] page, it shows a few projects that have used or currently using Skynet, but there are way more projects than listed. And welcome to be the next user.

If you are new to Skynet, the best way to start is GettingStarted. And because the implementation of Skynet is not complicated, I would recommend you read source code as well. There are reference [[Blogs]] helping you understand the thoughts, design and version changes. There is also an unofficial doc [[ThirdPartyDocument]] .

To [[Build]] Skynet is very simple, you can try it from downloading one and compiling it. Some examples can be found in examples and test directories. If you'd like to customize Skynet based on your own project, it's better to start from understanding [[Bootstrap]] , I would not recommend beginning with [[Cluster]] .

Although the core of Skynet is developed in c, you are not required to know c if you just want to use the functionalities of Skynet. What you need is to understand how Actor mode works, which breaks up your project into services and they collaborate with each other. Lua is required to develop Skynet applications, you'll need to learn how to use [[LuaAPI]] to manage the collaboration of services. In addition,  [[Snax]] is an even simpler solution. Regarding the data sharing between services,  besides using message queue, you can also take a look at [[ShareData]]. Skynet has offered a bunch of functionalities that can be found in [[APIList]].

With the above modules I mentioned, skynet can make internal services work. To provide services to the client, you'll need to use [[Socket]] API or use [[GateServer]] to resolve high concurrent users' problems. Maybe you can make your own C/S protocol, Skynet doesn't force a specific protocol, you can come up with your own design. An example can be found at [[Sproto]].

With [[Socket]] API and [[SocketChannel]] , which makes it easier to implement socket pool and reconnect, you can use Skynet to call socket even asynchronously. It's best to use this API for external independent services. If using external lib to call system socket, it's very possible to be blocked on the worker threads of Skynet and couldn't make best use of Skynet. If you'd like to access [[ExternalService]] like databases, you'd better implement it by yourself.
If you could not find the external components you need, you can develop your own extension and you are always welcome to contribute. You can also develop your own application as a middle layer to communicate with external components and talk to Skynet. Feel free to choose your own protocol, [[Http]] or WebSocket.

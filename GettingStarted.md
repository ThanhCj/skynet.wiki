# Nhập môn Skynet

Skynet là một framework nhẹ được thiết kế cho các máy chủ trò chơi trực tuyến. Tuy nhiên, nó không chỉ dành cho các trò chơi trực tuyến, bạn có thể sử dụng nó miễn phí trong bất kỳ lĩnh vực nào.

Skynet không phải là một công cụ được xây dựng sẵn. Để sử dụng nó thì bạn trước tiên cần hiểu cấu trúc của framework này và hiểu được những vấn đề nào mà framework này có thể giúp bạn giải quyết, bạn cần có những ý tưởng cơ bản trước khi sử dụng Skynet. Skynet ở đây sẽ không chỉ dạy bạn cách xây dựng một máy chủ trò chơi. Nó giống một bộ công cụ hơn và chỉ khi bạn biết mình cần gì thì skynet mới có thể giúp bạn đạt được mục tiêu một cách hiệu quả.

Skynet không khó để có thể hiểu được, tôi hy vọng rằng bạn sẽ biết cách làm thế nào để sử dụng nó sau khi đọc qua tài liệu này. Bài viết này không đề cập đến cách sử dụng cụ thể của bất kỳ API nào, cách thiết lập môi trường phát triển skynet, cũng như không cung cấp hướng dẫn từng bước về cách viết một máy chủ trò chơi đơn giản mà chỉ giới thiệu các khái niệm cơ bản về skynet. Vì vậy, khi thực sự sử dụng skynet để phát triển, bạn cần tham khảo thêm các tài liệu khác trong wiki.

## Framework

Một máy chủ trực tuyến thường sẽ cần xử lý nhiều dịch vụ cùng một lúc. Ví dụ, trong trò chơi trực tuyến, bạn cần cung cấp dịch vụ cho hàng nghìn người dùng cùng lúc; chạy hàng trăm bản sao cùng lúc, tính toán các trận chiến trong các bản sao, để NPC hoạt động thông qua AI, v.v. Trước đây, ở thời kỳ các lõi xử lý đơn nhân (single-core processor), chúng ta thường lần lượt xử lý các dịch vụ này trên CPU, để cho người dùng có ảo tưởng về sự song song. Ngày nay, các máy tính hiện đại có thể được cấu hình với tối đa hàng chục lõi. Làm thế nào để tận dụng tối đa chúng để chúng làm việc hiệu quả cùng nhau, với các tác vụ độc lập chạy song song là mục đích ban đầu của việc thiết kế skynet.

Đối với các ứng dụng web đơn giản, việc đọc ghi các dữ liệu người dùng (với cấu trúc dữ liệu được xác định trước) vào cơ sở dữ liệu database khá là phổ biến. Sau khi nhận được yêu cầu xử lý của người dùng từ phía máy khách, ứng dụng máy chủ sẽ tải dữ liệu của người dùng, xử lý chúng và ghi lại vào trong cơ sở dữ liệu database.
Đối với các dịch vụ trò chơi trực tuyến, sẽ có nhiều trạng thái ngữ cảnh và các tương tác phức tạp hơn giữa dữ liệu và các dịch vụ. Nếu sử dụng mô hình giống như cho ứng dụng web ở trên thì vấn đề nghẽn cổ chai rất dễ dàng xảy ra trong cơ sở dữ liệu database và các mô-đun xử lý tính năng. Nút cổ chai này thậm chí không thể giải quyết được ngay cả khi thêm lớp bộ nhớ đệm (memory cache).

Trong Skynet, khái niệm dịch vụ (Service) được sử dụng để nói về hoạt động xử lý một số loại tác vụ ứng dụng, bao gồm xử lý logic ứng dụng và trạng thái dữ liệu liên quan. Với Skynet là máy chủ trò chơi, bạn không nên đồng bộ dữ liệu của dịch vụ với cơ sở dữ liệu database, tốt nhất nên đặt nó như là một cấu trúc dữ liệu lưu trong bộ nhớ. Dịch vụ, mã logic ứng dụng và dữ liệu trò chơi được lưu trong bộ nhớ cục bộ. Nếu cơ sở dữ liệu là một phần của framework máy chủ trò chơi, thì trong hầu hết các trường hợp, nó được sử dụng làm bản sao lưu dữ liệu trò chơi. Bạn có thể sao lưu dữ liệu trò chơi vào cơ sở dữ liệu database khi trạng thái thay đổi hoặc khi sao lưu dữ liệu định kỳ. Ứng dụng sẽ sử dụng dữ liệu trò chơi trực tiếp từ bộ nhớ.

Vì Skynet không phải là một tiến trình độc lập nên việc giao tiếp giữa các Dịch vụ khác nhau sẽ mang lại nhiều hiệu quả hơn. Nói cách khác, vì các Dịch vụ này đang chạy trong cùng một tiến trình của Skynet nên chúng sẽ cùng sống và chết cùng nhau. Khi phát triển một ứng dụng yêu cầu sự cộng tác giữa các Dịch vụ, chúng ta không cần quan tâm liệu dịch vụ kia có còn hoạt động hay kết nối vẫn còn đáng tin cậy hay không. Hầu hết các dịch vụ Skynet đều được viết bằng Lua, máy ảo của nó giúp cách ly từng dịch vụ. Mặc dù framework cơ bản của skynet không được thiết kế để giới hạn hình thức triển khai dịch vụ, nhưng về lý thuyết, dịch vụ skynet có thể được triển khai bằng các ngôn ngữ khác, nhưng với tư cách là nhà phát triển mới làm quen với skynet, bạn có thể bỏ qua những chi tiết này và chỉ sử dụng Lua để phát triển.

Nói một cách đơn giản, skynet có thể hiểu là một hệ điều hành đơn giản, có thể dùng để lên lịch cho hàng nghìn máy ảo Lua (Lua VM) để chúng có thể hoạt động song song. Mỗi máy ảo Lua có thể nhận và xử lý tin nhắn được gửi hoặc gửi tin nhắn đến các máy ảo khác. Mỗi máy ảo Lua có thể được coi là một tiến trình độc lập trong hệ điều hành Skynet. Bạn có thể bắt đầu các tiến trình mới trong khi Skynet đang hoạt động, hủy các tiến trình không còn được sử dụng và giám sát chúng thông qua bảng điều khiển gỡ lỗi (debugging tools). Skynet cũng quản lý dữ liệu đầu vào và bộ đếm thời gian từ mạng bên ngoài; nó sẽ chuyển đổi những thông tin này thành các gói tin tiêu chuẩn (tương tự như các gói tin giữa các tiến trình của hệ điều hành) để làm đầu vào cho các tiến trình.

Ví dụ:

Trong trò chơi trực tuyến, bạn có thể tạo một máy ảo Lua (được gọi là Lua Service trong Skynet) cho mỗi người chơi trực tuyến, hãy gọi nó là một tác nhân Agent. Khi người chơi không tương tác với người chơi khác mà chỉ giải trí đơn thuần cho mình thì một Agent hoàn toàn có thể đáp ứng được tất cả các yêu cầu. Khi người chơi trực tuyến, một Agent sẽ tải tất cả dữ liệu của người chơi đó vào máy ảo Lua (Lua VM) đồng thời xử lý và phản hồi những yêu cầu của người chơi. Tất nhiên, bạn cũng có thể để một Lua Service quản lý nhiều người chơi trực tuyến và khi đó, mỗi người chơi sẽ là một đối tượng (object) trong máy ảo Lua.

Bạn cũng có thể sử dụng một Service đơn khác để xử lý cho một màn chơi (hoặc trận chiến), sự tương tác giữa các người chơi, hoặc các trận chiến AI giữa nhiều người chơi khác nhau. Một Agent có thể giao tiếp với đối tượng màn chơi với các gói tin và phía máy khách không cần phải giao tiếp trực tiếp với đối tượng màn chơi này.

Đây là những thiết kế kiến trúc máy chủ trò chơi rất chi tiết, Skynet sẽ không đưa ra bất kỳ quyết định hay gợi ý nào cho bạn. Mọi việc sẽ đều tùy thuộc vào bạn.

## Mạng lưới

As an online server framework, it needs an encapsulation of the network layer of course, Skynet has this as well. Because Skynet simulates a simple OS, one of the most important functionalities is to manage thousands of Services and to provide smooth services when a Service is suspended. It's not recommended to use any system network API or other network modules if you are using Skynet, the reason is if these modules have network blocking IO, it may not just affect itself but Skynet worker threads as well. Skynet is configured with a fixed number of worker threads, the amount of which is usually related to the number of physical cores, but the amount of Services that Skynet can manage is dynamic and way more than the number of worker threads. The network layer of Skynet will work with its coordinator, using Skynet network API can make the best use of CPU processing when it has network blocking IO.

Skynet provides the functionalities of listening TCP connection, creating TCP connection, send/recv UDP packages. You only need one line of code to start listening on a port, accepting TCP connection. When there is a new connection, you can use a callback function to gain the handler of the new connection. After that, you can read/write this handler just like other network applications. The difference compared to other network applications is that you can also pass this handler to other Service of Skynet in order to achieve paralleling processing. This is similar to the traditional POSIX system when a new connection is coming, a child process will be forked to inherit this handler to do the real work. The difference here is that there is no inheritance between Services.

We recommend using a gateway Service for port listening and receiving connections. Once a user's identity has been confirmed, pass user data to a specific Service for processing. At the same time, a gateway is also responsible for unpacking the data into small packages with pre-defined data protocol, Services don't need to handle the data unpacking. Application Service doesn't need to handle socket directly, just use Skynet interface for internal messaging. You can find a gateway server in Skynet code base, however, as I said it's optional not required, you can make your own based on your application requirements.

In addition, the WebSocket extension in Skynet is still in an experimental stage, switch to WebSocket branch if needed.

## 客户端 Client

Skynet doesn't care how the client is implemented. A Skynet server can work with web-based client (using HTTP or WebSocket protocols), or client applications written with C / C++ / Flash / Unity3D. You can also use TCP socket for persistent connections, short connections like HTTP, or event UDP connections. It's all free choices, Skynet doesn't provide persistent connections module, you'll need to write your own extension.

In Skynet main branch, there is a very simple client demo written in C + Lua, just for reference. It's based on TCP persistent connection, and the protocol is defined as using 2 bytes big-endian as the size of the package, Skynet gateway service splits data into application packages based on the protocol and sends it over to internal Service. If you want to use Skynet internal gateway module, just follow the rule to unpack data packages.

For each application protocol, it's using a self-defined protocol called Sproto in this demo, which is also included in the main branch of Skynet. The demo shows how to pack/unpack data. However, it's your own decision to use Sproto protocol or not. You can use json, google protocol buffers etc, as far as you know how to integrate your own protocol interpreting module into Lua. It's recommended to use Skynet gateway or a separate Service to convert network message to Skynet internal message and then forward them to each Service, internal Services should not care about the detail of data transit in the network layer. 

## 服务 Service

Skynet Service is written in Lua 5.4. As far as you put .lua files that meet specifications in the directories where Skynet can find, it will be run by other Services. In the Skynet config file, there is a path configuration about where the Service is, also the path of the starting Service, all the other Services are running on demand. Each Service has a unique 32bit id, that is assigned by the Skynet framework and used as Service address in Skynet. Even if a Service quits, this address will be maintained for as long as it can to avoid wrong message delivery when a new Service reuses an address of an old Service.

Each Service has 3 stages:

The first stage is the Services Loading. When the Service source code is loaded, it will be executed with Lua rule. In this stage, it's not allowed to call any Skynet API that might block this Service, because, at this stage, Skynet configurations related to this Service have not been initialized yet.

The next stage is called Service Initialization, it runs all init functions registered with skynet.start API. In these init function, you can call any Skynet API in theory, however skynet.newservice API that runs this Service only returns when all init functions are done.

The last stage is Service Serving. If you have registered message handler function in init function, it will trigger the corresponding function when there is a message coming. All these messages are a type of Skynet internal messages, external messages and one-shot timer also work as internal messages.

From the view of the Skynet framework infrastructure, each Service is a message processor. But that's not true from the application level. It's implemented with Lua Coroutine. When a Service sends a request (a message with session info) to another Service, that means the message has been processed, Skynet will suspend the Service(Sender). The corresponding Service(Receiver) will receive the message and reply with a response( by sending a response message type), Service (Sender) will find the suspended coroutine, deliver the message and finishes the remaining flow. From a user's perspective, it works more like a single thread that's processing a task, each task has its own context, which is not the same strategy as the callback mode used by nodejs and other frameworks.

Not like Erlang, Skynet can still process other messages even if a request has been suspended with no responding message. So for the same Skynet Service, it can run multiple tasks. That means you can let Skynet process as many messages as possible, they look parallel from outside. The difference from processing on a difference Service is that it's not running paralleling on a physical level, it's simulated parallel processing which executes in turns in the back. A task will run to the next point of IO blocking and switches to another task. To utilize this, you can run multiple tasks with shared data within the same Lua VM, it's cheaper to use shared data compared to read/write using messages.

The problem of this is once your task is suspended and waiting for revoke after receiving a response, the internal state might be modified by other running tasks, so be careful about this. In the doc of Skynet API, all API that might cause blocking have been notated. The call between two blocking API is atomic, it's easier to develop using this feature compared to tradition multi-threading developing.

Within the same Service, there can be multiple user threads, which can be generated with skynet.fork call, you can also start it with Skynet one-shot timer callback.  The message processing I mentioned above is also an independent user thread (it can be interpreted as: it starts a new user thread for any request). Not like the thread of operating systems, which can run on multiple cores, the user threads of the same Service are always running in order on the same core, each thread will give the control of executing by suspending on a blocking operation and will continue to execute when other threads release their control.

If a user thread never releases the control with blocking API, it will occupy the system worker thread forever. Skynet is not a preemptive coordinator, it doesn't include a strategy for running time control, and will not force suspending even if a task uses thread for too long. That means developers must be very careful of an infinite loop. However, Skynet framework offers some level of monitoring, which can detect if a thread in a Service is running too long and it will error out in log to remind developers to fix the infinite bug. For the infinite loop caused by Lua script (not the one caused by calling c module from Lua), there is a way to terminate it with the Skynet framework. You'll find more details in developing.

## 消息 Message

Each Skynet message contains 6 parts: message type, session, address of request Service, address of respond Service, the message C pointer, length of a message.

Each Skynet Service can process different types of messages. In Skynet, we are using "type" to tell different types of messages. However, this type more like the concept of a network port instead of a message type. Each Service can support 255 ports. Message branching function can customize message processing based on different ports.


Skynet predefined a set of message types, the ones developers care about are: Respond Message, Network Message, Debug Message, Text Message, Lua Message, Error Message.

Respond Message usually doesn't require special handling, it's managed by Skynet lib and manages the coroutine of internal Service.  Once you send a request, the receiver will respond with a message, that is called Respond Message. When the caller receives a Respond message, it will find the original coroutine based on the Session of the message and revoke it.

Same for Network Message, Skynet provides socket lib to manages this type of message, and it has more friendly soket API.

Debug Message has a default handler from Skynet lib. It provides some common functionalities of all Services. For example, it offers the metrics of current Lua VM on memory usage, the number of suspended tasks, you can even put Lua script for debugging purposes, etc. Yep, Skynet doesn't have centralized control over each Lua VM, debugging controller only sends debugging messages related to Service, Service needs to customize metrics on what needs to be sent. 

The real application logic is driven by Text Message and Lua Message. The difference between them is just the encoding, Text Message is good for underlying C modules, it's a simple text string, but Lua Message can be serialized to a more complicated data structure. In most cases, we only use Lua Message.

To accept some message type, it's required to register to serialize/de-serialize functions, callback functions in Service initialization. Lua serialization function has been registered as default, and it will convert C Pointer and Message Length to Lua data, to develop an application you just need to add your callback function. This callback function will receive Lua data from other Service, and the sender's address, session-id (a unique 31 bit unsigned int). We usually don't care about the address and session because API skynet.ret and skynet.response will help you pass it to the original sender. Besides, there is an unwritten rule, if you don't need a response from the receiver, you can set Session to 0.

Skynet also has some rules of Error Message in application level, developers don't need to process it unless necessary. These type of messages usually don't have real content, it just contains the sender's address and session-id. It shows some exceptions of some requests, or some Services has terminated or about to quit and will no longer process requests. These type of Error Messages are converted to low-level Lua error by Skynet lib and raises an exception to the caller. You can see it as an RPC exception.

## 外部服务  External Service

We should finish all the application logic within the same Skynet process in order to make the best use of hardware functionalities, however, sometimes you have to use necessary external processes. For example, you may have an SQLite Service for other internal Services, but you may also want to use independent External Services like MySQL, Redis, MongoDB for database services.

Skynet main branch provides an extension module for MySQL, Redis, MongoDB so you don't need to write your own abstraction layer. This extension module is implemented with Skynet socket API and it works pretty well. If you want to use other external databases, you'll need to develop your own extensions. Please keep in mind that, most external databases have their own network module, they use system socket API which can be conflicted with the Skynet network layer. A compatible solution is to add a middle process using socket channel as the bridge of external database socket and Skynet socket.

You may also want to use Skynet as an Http Web Server, or use HTTP protocol to talk with external Service. Skynet includes an Http module, it's not more work to develop an HTTP Server than other network frameworks. It can also be used as a high-performance web server. However, to simplify the compiling process, Skynet does not include OpenSSL by default in the build script, which is required by HTTPS. If you want to support HTTPS, you need to add  TLS_MODULE=ltls. In addition, you can use Nginx as a reverse proxy server instead of using HTTPS in Skynet.

It's not recommended to use gateway service, which manages connections, as an External Service, because Skynet is very optimized in managing TCP connections. It's better to make it a Skynet Internal Service to reduce the data transit between OS processes.

## 集群 Cluster

At the beginning of Skynet design, I was hoping to make Cluster embedded infrastructure. So 8 bit in the Service address was reserved for Cluster node. A cluster can contain at most 255 machines, a message can be transmitted over Services of different nodes just like the Service within one node.

In the developing of Skynet and real-live practicing, we find that it's not a good idea to hide the fact that the messaging within the same node is different than two nodes of different machines. Within the same process, we think the communications between Services are more reliable, we can assume that if my current Service is working normally so do other Services within the same physical environments. However, when it's distributed on different processes of different machines, it's not guaranteed. In addition, memory can be shared within the same process will become unsharable as well, these cannot be ignored by developers either.

So, although Skynet is configured working as multiple nodes, it's not recommended to use.

For now, we recommend treating Services from different Skynet instances as external Service, in the main branch of Skynet there is a Cluster module for quick development.

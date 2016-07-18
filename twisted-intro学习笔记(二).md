## Twisted版本的诗歌

### transport
Transports抽象是通过Twisted中interfaces模块中ITransport接口定义的。一个Twisted的Transport代表一个可以收发字节的单条连接。对于我们的诗歌下载客户端而言，就是对一条TCP连接的抽象。但是Twisted也支持诸如Unix中管道和UDP。Transport抽象可以代表任何这样的连接并为其代表的连接处理具体的异步I/O操作细节。

如果你浏览一下ITransport中的方法，可能找不到任何接收数据的方法。这是因为Transports总是在低层完成从连接中异步读取数据的许多细节工作，然后通过回调将数据发给我们。相似的原理，Transport对象的写相关的方法为避免阻塞也不会选择立即写我们要发送的数据。告诉一个Transport要发送数据，只是意味着：尽快将这些数据发送出去，别产生阻塞就行。当然，数据会按照我们提交的顺序发送。

通常我们不会自己实现一个Transport。我们会去实现Twisted提供的类，即在传递给reactor时会为我们创建一个对象实例。

### protocol
Twisted的Protocols抽象由interfaces模块中的IProtocol定义。也许你已经想到，Protocol对象实现协议内容。也就是说，一个具体的Twisted的Protocol的实现应该对应一个具体网络协议的实现，像FTP、IMAP或其它我们自己规定的协议。我们的诗歌下载协议，正如它表现的那样，就是在连接建立后将所有的诗歌内容全部发送出去并且在发送完毕后关闭连接。

严格意义上讲，每一个Twisted的Protocols类实例都为一个具体的连接提供协议解析。因此我们的程序每建立一条连接（对于服务方就是每接受一条连接），都需要一个协议实例。这就意味着，Protocol实例是存储协议状态与间断性（由于我们是通过异步I/O方式以任意大小来接收数据的）接收并累积数据的地方。

因此，Protocol实例如何得知它为哪条连接服务呢？如果你阅读IProtocol定义会发现一个makeConnection函数。这是一个回调函数，Twisted会在调用它时传递给其一个也是仅有的一个参数，即就是Transport实例。这个Transport实例就代表Protocol将要使用的连接。

Twisted包含很多内置可以实现很多通用协议的Protocol。你可以在twisted.protocols.basic中找到一些稍微简单点的。在你尝试写新Protocol时，最好是看看Twisted源码是不是已经有现成的存在。如果没有，那实现一个自己的协议是非常好的，正如我们为诗歌下载客户端做的那样。

### protocol factory
因此每个连接需要一个自己的Portocol，而且这个Protocol是我们自己定义类的实例。由于我们会将创建连接的工作交给Twisted来完成，Twisted需要一种方式来为一个新的连接制定一个合适的协议。制定协议就是Protocol Factories的 工作了。

也许你已经猜到了，Protocol Factory的API由IProtocolFactory来定义，同样在interfaces模块中。Protocol Factory就是Factory模式的一个具体实现。buildProtocol方法在每次被调用时返回一个新Protocol实例。它就是Twisted用来为新连接创建新Protocol实例的方法。

### client使用步骤(代码在twist-client-2中)
- 建立与服务器的连接
	```python
    factory = PoetryClientFactory(len(addresses))

    from twisted.internet import reactor

    for address in addresses:
        host, port = address
        reactor.connectTCP(host, port, factory)
	```

- 自定义ProtocolFactory, 并实现buildProtocol方法
	```python
	class PoetryClientFactory(ClientFactory):
	
	    task_num = 1
	
	    protocol = PoetryProtocol # tell base class what proto to build
	
	    def __init__(self, poetry_count):
	        self.poetry_count = poetry_count
	        self.poems = {} # task num -> poem
	
	    def buildProtocol(self, address):
	        proto = ClientFactory.buildProtocol(self, address)
	        proto.task_num = self.task_num
	        self.task_num += 1
	        return proto
	
	    def poem_finished(self, task_num=None, poem=None):
	        if task_num is not None:
	            self.poems[task_num] = poem
	
	        self.poetry_count -= 1
	
	        if self.poetry_count == 0:
	            self.report()
	            from twisted.internet import reactor
	            reactor.stop()
	
	    def report(self):
	        for i in self.poems:
	            print('Task %d: %d bytes of poetry' % (i, len(self.poems[i])))
	
	    def clientConnectionFailed(self, connector, reason):
	        print('Failed to connect to:', connector.getDestination())
	        self.poem_finished()
	```

	![Protocol生成过程](attachment/img/2/protocol-gen-procedure.png)

	值得注意的是，虽然在Protocol中有一个属性指向生成其的Protocol Factory，在Factory中也有一个变量指向一个Protocol类，但通常来说，一个Factory可以生成多个Protocol。
	在Protocol创立的第二步便是通过makeConnection与一个Transport联系起来。我们无需自己来实现这个函数而使用Twisted提供的默认实现。默认情况是，makeConnection将Transport的一个引用赋给（Protocol的）transport属性，同时置（同样是Protocol的）connected属性为True

	![Protocol-Transport关联](attachment/img/2/protocol-transport-correlation.png)

- protocol实现, 数据处理
	```python
	class PoetryProtocol(Protocol):
	
	    poem = b''
	    task_num = 0
	
	    def dataReceived(self, data):
	        self.poem += data
	        msg = 'Task %d: got %d bytes of poetry from %s'
	        print(msg % (self.task_num, len(data), self.transport.getPeer()))
	
	    def connectionLost(self, reason):
	        self.poemReceived(self.poem)
	
	    def poemReceived(self, poem):
	        self.factory.poem_finished(self.task_num, poem)
	```

### 改进(代码在twisted-client-3中)
上述的代码有个问题: PoetryClientFactory只是针对诗歌下载, 不能复用, 我们将进行改进. 改进的方法可采用callback回调函数的形式. 同时, 我们需要考虑到失败抛异常的的情况
```python
class PoetryClientFactory(ClientFactory):

    protocol = PoetryProtocol

    def __init__(self, callback, errback):
        self.callback = callback
        self.errback = errback

    def poem_finished(self, poem):
        self.callback(poem)

    def clientConnectionFailed(self, connector, reason):
        self.errback(reason)


def get_poetry(host, port, callback, errback):
    """
    Download a poem from the given host and port and invoke

      callback(poem)

    when the poem is complete. If there is a failure, invoke:

      errback(err)

    instead, where err is a twisted.python.failure.Failure instance.
    """
    from twisted.internet import reactor
    factory = PoetryClientFactory(callback, errback)
    reactor.connectTCP(host, port, factory)


def poetry_main():
    addresses = parse_args()

    from twisted.internet import reactor

    poems = []
    errors = []

    def got_poem(poem):
        poems.append(poem)
        poem_done()

    def poem_failed(err):
        print('Poem failed:', err, file=sys.stderr)
        errors.append(err)
        poem_done()

    def poem_done():
        if len(poems) + len(errors) == len(addresses):
            reactor.stop()

    for address in addresses:
        host, port = address
        get_poetry(host, port, got_poem, poem_failed)

    reactor.run()

    for poem in poems:
        print(poem)


if __name__ == '__main__':
    poetry_main()
```
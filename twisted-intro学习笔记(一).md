## 理论基础

### 模型
- 同步模型:
	![同步模型](attachment/img/1/sync-model.png)

- 线程模型:
	![线程模型](attachment/img/1/thread-model.png)

- 异步模型:
	![异步模型](attachment/img/1/async-model.png)

在异步编程模型与多线程模型之间还有一个不同：在多线程程序中，对于停止某个线程启动另外一个线程，其决定权并不在程序员手里而在操作系统那里，因此，程序员在编写程序过程中必须要假设在任何时候一个线程都有可能被停止而启动另外一个线程。相反，在异步模型中，一个任务要想运行必须显式放弃当前运行的任务的控制权。这也是相比多线程模型来说，最简洁的地方。

与同步模型相比，异步模型的优势在如下情况下会得到发挥：
- 有大量的任务，因此在一个时刻至少有一个任务要运行
- 任务执行大量的I/O操作，这样同步模型就会在因为任务阻塞而浪费大量的时间
- 任务之间相互独立，以至于任务内部的交互很少。

## 异步编程初探和reactor模式
异步模式和同步模式的差别:
- 异步模式客户端一次性与全部服务器完成连接，而不像同步模式那样一次只连接一个
- 用来进行通信的Socket方法是非阻塞模的，这是通过调用setblocking(0)来实现的
- select模块中的select方法是用来识别是其监视的socket是否有完成数据接收的，如果没有它就处于阻塞状态
- 当从服务器中读取数据时，会尽量多地从Sockt读取数据直到它阻塞为止，然后读下一个Sockt接收的数据（如果有数据接收的话）。这意味着我们需要跟踪记录从不同服务器传送过来诗歌的接收情况

### reactor模式
![Reactor Loop](attachment/img/1/reactor-loop.png)

这个循环就是个”reactor“（反应堆），因为它等待事件的发生然对其作为相应的反应。正因为如此，它也被称作事件循环。由于交互式系统都要进行I/O操作，因此这种循环也有时被称作select loop,这是由于select调用被用来等待I/O操作。因此，在本程序中的select循环中，一个事件的发生意味着一个socket端处有数据来到。值得注意的是，select并不是唯一的等待I/O操作的函数，它仅仅是一个比较古老的函数而已（因此才被用的如此广泛）。现在有一些新API可以完成select的工作而且性能更优，它们已经在不同的系统上实现了。不考虑性能上的因素，它们都完成同样的工作：监视一系列sockets（文件描述符）并阻塞程序，直到至少有一个准备好时行I/O操作。

## 初识twisted
```python
from twisted.internet import reactor
reactor.run()
```

说明:
- Twisted的reactor只有通过调用reactor.run()来启动。
- reactor循环是在其开始的进程中运行，也就是运行在主进程中。
- 一旦启动，就会一直运行下去。reactor就会在程序的控制下（或者具体在一个启动它的线程的控制下）。
- reactor循环并不会消耗任何CPU的资源。
- 并不需要显式的创建reactor，只需要引入就OK了。

### hello, Twisted
```python
def hello():
    print('Hello from the reactor loop!')
    print('Lately I feel like I\'m stuck in a rut.')

from twisted.internet import reactor

reactor.callWhenRunning(hello)

print('Starting the reactor.')
reactor.run()

# 输出
Starting the reactor.
Hello from the reactor loop!
Lately I feel like I'm stuck in a rut.
```

一些说明:
- reactor模式是单线程的
- 像Twisted这种交互式模型已经实现了reactor循环，意味无需我们亲自去实现它
- 我们仍然需要框架来调用我们自己的代码来完成业务逻辑
- 因为在单线程中运行，要想跑我们自己的代码，必须在reactor循环中调用它们
- reactor事先并不知道调用我们代码的哪个函数
这样的话，回调并不仅仅是一个可选项，而是游戏规则的一部分

![Reactor Callback](attachment/img/1/reactor-callback.png)

我们的代码和reactor框架的代码在同一进程中, 当我们的代码运行时，Twisted代码是处于暂停状态的;同样，当Twisted代码处于运行状态时，我们的代码处于暂停状态.reactor事件循环会在我们的回调函数返回后恢复运行. **<font color='red'>因此,我们应该确保回调函数不要浪费时间（尽快返回）</font>** 值得注意的是，很多标准的Python方法没有办法转换为非阻塞方式。例如，os.system中的很多方法会在子进程完成前一直处于阻塞状态。这也就是它工作的方式。所以当你使用Twisted时，避开使用os.system

### 退出twisted
```python
class Countdown(object):

    counter = 5

    def count(self):
        if self.counter == 0:
            reactor.stop()
        else:
            print(self.counter, '...')
            self.counter -= 1
            reactor.callLater(1, self.count)

from twisted.internet import reactor

reactor.callWhenRunning(Countdown().count)

print('Start!')
reactor.run()
print('Stop!')
```

### 异常
twisted并不会因为应用程序的异常而终止reactor的事件循环.看下面的代码
```python

def falldown():
    raise Exception('I fall down.')

def upagain():
    print('But I get up again.')
    reactor.stop()

from twisted.internet import reactor

reactor.callWhenRunning(falldown)
reactor.callWhenRunning(upagain)

print('Starting the reactor.')
reactor.run()
```

falldown()抛出的异常并不会阻止upagain()方法的继续运行. 



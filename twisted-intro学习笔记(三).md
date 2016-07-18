## Deferred

 由于架设在异步程序中大量被使用，并且我们也看到了，正确的使用这一机制需要一些技巧。因此，Twisted开发者设计了一种抽象机制-Deferred-以让程序员在使用回调时更简便。

一个Deferred有一对回调链，一个是为针对正确结果，另一个针对错误结果。新创建的Deferred的这两条链是空的。我们可以向两条链里分别添加callback与errback。其后，就可以用正确的结果或异常来激活Deferred。激活Deferred意味着以我们添加的顺序激活callback或errback。下图展示了一个拥有callback/errback链的Deferred对象：

![Deferred](attachment/img/3/deferred.png)

正常情况
```python
from twisted.internet.defer import Deferred

def got_poem(res):
    print('Your poem is served:')
    print(res)

def poem_failed(err):
    print('No poetry for you.')

d = Deferred()

# add a callback/errback pair to the chain
d.addCallbacks(got_poem, poem_failed)

# fire the chain with a normal result
d.callback('This poem is short.')		#正常情况

# fire the chain with an error result
d.errback(Failure(Exception('I have failed.')))	#异常情况

d.errback(Exception('I have failed.'))	#异常被自动转换为Failure对象

print("Finished")

# 输出
Your poem is served:
This poem is short.
Finished
```

注意, deferred不允许被激活两次
```python
d = Deferred()
d.addCallbacks(out, out)
d.callback('First result')
d.callback('Second result')	#会抛出异常
```

### 改造poemtry
```python
import sys
from twisted.internet.defer import Deferred

def got_poem(poem):
    print(poem)

def poem_failed(err):
    print(sys.stderr, 'poem download failed')
    print(sys.stderr, 'I am terribly sorry')
    print(sys.stderr, 'try again later?')

def poem_done(_):
    from twisted.internet import reactor
    reactor.stop()

d = Deferred()

d.addCallbacks(got_poem, poem_failed)
d.addBoth(poem_done)

from twisted.internet import reactor
reactor.callWhenRunning(d.callback, 'Another short poem.')
reactor.run()
```

deferred的常用方法有:
- addCallbacks: 同时添加callback和errback方法
- addCallback: 添加一个callback方法和一个隐式的"pass-through"errback方法
- addErrback: 添加一个errback方法和一个隐式的"pass-through"callback方法
- addBoth: 将参数作为callback和errback同时添加

### 调用链
- 一个deferred有一个callback/errback对链，它们以添加到deferred中的顺序依次排列
- stage 0，即第一对errback/callbac，会在deferred激活时调用，具体调用那个看激活deferred的方式，若是通过.errback激活，则调用errback；同样若是通过.callback激活则调用callback。（这里的errback/callback实际是指通过addBoth添加的函数）
- 如果stage N执行出现异常，则stage N+1的errback被调用，并且其参数即为stage N出现的异常
- 同样，如果stage N成功，即没有抛出异常，则N+1的callback被调用，其第一个参数为stage N的返回值。

![Deferred调用链](attachment/img/3/deferred-chain.png)

### server端改造
```python
class PoetryProtocol(Protocol):

    def connectionMade(self):
        self.transport.write(self.factory.poem)
        self.transport.loseConnection()


class PoetryFactory(ServerFactory):

    protocol = PoetryProtocol

    def __init__(self, poem):
        self.poem = poem


def main():
    options, poetry_file = parse_args()

    poem = open(poetry_file,'rb').read()

    factory = PoetryFactory(poem)

    from twisted.internet import reactor

    port = reactor.listenTCP(options.port or 0, factory,
                             interface=options.iface)

    print('Serving %s on %s.' % (poetry_file, port.getHost()))

    reactor.run()


if __name__ == '__main__':
    main()
```

![Server端网络连接](attachment/img/3/server-connection.png)


### 嵌套deferred
如果在一个deferred的回调链中的一个回函数又返回了一个 deferred会发生什么现象呢？我们规定前一个deferred为外层deferred，而后者则为内层deferred。假设回调N在外层deferred中返回一个内层的deferred。意味着这个回调宣称“我是一个异步函数，结果不会立即出现！”。由于外层的deferred需要调用回调链中下一个callback或errback并将回调N的结果传下去，因此，其必须等待直到内层deferred被激活。当然了，外层的deferred不可能处于阻塞状态，因为控制权此时已经转交给了reactor并且阻塞了。

那么外层的deferred如何知晓何时恢复执行呢？很简单，在内层deferred上添加callback或errback即可（即激活内层的deferred）。因此，当内层deferrd被激活时，外层的deferred恢复其回调链的执行。当内层deferred回调执行成功，那么外层deferred会调用第N+1个callback回调。相反，如果内层deferred执行失败，那么外层deferred会调用第N+1个errback回调。

![嵌套deferred](attachment/img/3/nested-deferred.png)

### 动态添加回调函数
Deferred还有个特性: 可以在将Deferred返回前就激活这个Deferred。之所以可以这样做，是因为你可以在一个已经激活的deferred上添加回调处理函数。一个非常值得注意的是：已经被激活的deferred可以立即激活新添加的回调处理函数
```python
def callback_1(res):
    print('callback_1 got', res)
    return 1

def callback_2(res):
    print('callback_2 got', res)
    return 2

def callback_3(res):
    print('callback_3 got', res)
    return 3

# We create a deferred and fire it immediately:
d = Deferred()

print('Firing empty deferred.')
d.callback(0)					#先激活

# Now we add the callbacks to the deferred.
# Notice how each callback fires immediately.

print('Adding first callback.')
d.addCallback(callback_1)		#动态添加回调

print('Adding second callback.')
d.addCallback(callback_2)		#动态添加回调

print('Adding third callback.')
d.addCallback(callback_3)		#动态添加回调
```

同时, 我们还可以通过deferred.pause()/unpause()方法来暂停/回复deferred
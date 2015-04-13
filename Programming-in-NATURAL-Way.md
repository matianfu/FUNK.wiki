@holly_lee 要求我把FUNK的Motivation写出来。

你无法回避这个问题，编程方法论的最重要原则是要清晰定义问题，你能定义问题，你才能解决问题；

代码没有高级低级之分；所谓高级语言，或者底层开发；低级或底层的科学定义是：

> 开发者需要关注越多和编程逻辑无关的事情，具体的说是你要了解越多你依赖的外部环境的实现，包括编译器、操作系统、库，你的编程工具越低级，你的编程工作越底层；

仅此而已，和程序本身的功能逻辑无关（What to provide），但是和设计有关（How to provide），底层或依赖性是设计的一部分，但不是功能的一部分；理解这个What和How的区别对任何编程工作都是重要的，policy vs mechanism, interface vs implementation。

上面说的是题外话，让我们来正视问题，尤其是对问题要有数学上或者计算科学上的定义；问题要易于理解；范围不大不小刚刚好；fit。

FUNK要解决的问题可以这样表述：

> 让书写有态函数的代码形式简单、让调用有态函数的代码形式简单；

语言假定是C/C++，不依赖第三方库；可以依赖编译器；运行的上下文是MCU领域常见的组合状态机或者消息/事件驱动框架；

这里有态函数，之前一直用Blocking Function这个词来表述，但这个表述是不准确的；准确的说法是这个函数可以Yield；这是合作式多任务模型里的术语；Yield表示这个函数主动放弃CPU资源；但Yield之后函数的功能并未完成，还需要继续调用，直到函数Exit，是真正的功能结束（当然它可以永不结束）。

除非你在讨论Generator、Coroutine、Continuation等流程控制方式，否则Yield这个词现在不流行了；但不意味着这个做法不流行，实际上无论在MCU领域最常见的组合状态机，还是消息事件驱动，本质上都是在Yield；他们的区别是：组合状态机是Polling逻辑（主动轮循），消息事件驱动是中断逻辑（被动响应）；

组合状态机不需要额外的系统级Facility，但While Loop对功耗不友好，如果要友好需要有专门的Scheduler，显式启动和停止循环调用Task，但这样做就引入了系统级Facility；包括Compile Time和Run time。

消息事件驱动需要一个事件队列和分发器作为系统级Facility；对功耗友好，如果事件队列空了，Dispatcher可以让CPU进入睡眠状态，等待下一个事件到来，例如硬件中断或者定时器；组合状态机加上Scheduler/显式Task，也能做到同样的事情，两者是等价的。

这个话题还可以继续展开到详细的流程控制技术，讨论Generator，Coroutine等概念；前面说的Yield函数组合状态机或者事件驱动都是Generator的特例；Generator是Coroutine的特例；但是和本文章的主题无关，绕太远了，我们回到文章主题上来；

这里放两个链接提供一些关于流程控制，轻量级伪线程的讨论：

一个来自Python社区，是Python的开发者解释Python的Generator/Coroutine实现的，很清楚的解释了这两个概念和实现问题：

https://mail.python.org/pipermail/python-dev/1999-July/000467.html

另一个来自C#核心开发者Eric Lippert的技术博客，关于Continuation Passing Style和Coroutine的系列文章：

http://blogs.msdn.com/b/ericlippert/archive/2010/10/26/continuation-passing-style-revisited-part-four-turning-yourself-inside-out.aspx

# What is the meaning of "NATURAL", in terms of code？

如果你对Coroutine有过了解，Well，所有文章都在高度赞扬Coroutine；所有的高级语言都支持了Coroutine；但是在实际的代码工程中，使用Coroutine不能说是凤毛麟角，但确实非常少；这是一个非常危险的信号，是技术价值取向和市场工程取向矛盾的地方。

基于Yield函数的组合状态机不是Coroutine吗？Wrong！它是退化的Coroutine，一个Yield函数退回到While Loop的执行原点然后调用下一个Yield函数；效率上，它不如硬件支持的Coroutine；但逻辑上，是一样的；

基于消息事件驱动的代码不是Coroutine吗？Wrong！它也是退化的Coroutine，层层的Event Handler在处理完Event之后交出CPU，用Event来把执行流程导向到下一段代码，逻辑上还是一样的；

> 无论基于Yield函数的组合状态还是事件驱动逻辑上都是Coroutine；它们只是用简单的While Loop，或者显式的Scheduler/Task，或者消息事件分发队列，充当了两个Coroutine转移CPU运行资源的中介，Mediator Pattern。

这可以解释Coroutine为什么不流行，它不该流行，因为执行代码之间交换CPU资源，Coroutine显示调用，由开发者自己处理，它在复杂应用中太麻烦了；

你作为Caller，你在写Caller代码的时候，你怎么知道Callee是谁？有还是没有？有几个？程序可以看作很多代码的Block，每个Block处理一点小功能；流程是把他们Wire起来顺序执行；裸写Coroutine Transfer逻辑意味着你在如何Wire所有的代码Block的问题上没有框架可用，Chaos；

Task Scheduler就是这个Wire的模型；Event Dispatcher也是；它们为控制流建模，可以成为框架，可以线性增长；如果你用Coroutine，你还是得用Coroutine形式实现上述逻辑；用Coroutine写调度器，用Coroutine写Event Dispatcher。

这就是为什么你去看Coroutine的介绍文章，举的例子全是Consumer/Producer Pattern，或者Pipe，或者图形游戏；那是Coroutine最合适的地方，不需要费劲的依赖于系统级Task Scheduler或者Event Dispatcher作为控制流转移的工具；优点是：第一，在代码层面上你需要写Code定义Task，显式调用启动和停止Task，或者写Message定义Message类型，在handler里写Message处理代码；第二，这个Mediator很可能大大降低执行效率。

批判完了裸的Coroutine不够Practical的地方之后，我们回头来看Coroutine一致获得好评的地方：

> they're an **achingly natural way** to model independent objects that interact with feedback.

What'd you mean by **achingly natural way**? 

形式简洁？Right。在状态机或者消息时间驱动下写一个Yield函数需要执行两次，多几行代码；但是代码看着不清晰吗？Not quite so；你可以把代码写成一个状态或者消息处理序列，代码的逻辑连续性尚可，只是形式繁琐；但是这足以让我们去寻求更好的书写方式吗？还有更强的理由吗？

有。

# Where State Machine/Event Driven Code Sucks and Threading/Function Code Rocks?

我在很长一段时间里迷信State Machine；因为它是代码行为的数学定义，它是Formal的，它是可测试的，它是完备的；在MCU领域开发中，State Diagram加Sequence Diagram几乎可以包打天下，State Machine定义了代码单元的内部；Sequence Diagram展示了代码单元的协作，完美；Activity Diagram（流程图）是Shit；是一切错误的起源，是恶魔和噩梦的发源地；因为它对状态和行为的定义不是完备的。

Right？数学上Right；工程上，No。

我们问一个简单问题：为什么要书写子程序。子程序意味着什么？

子程序让大段代码看起来更简洁，简洁意味着逻辑清晰，不容易出错误；但是从State Machine角度看，它有更强的含义在。

> 子程序让一些状态更Local；

> 子程序可以让你用最快捷的速度和最简洁的形式建立一个子状态机；

如果你使用有态模型编程（区别于Functional Programming）；事实上你不可能把所有State都用State Machine Pattern表达，那样源码体积会几何基数增长；最Natural的对状态的表示是变量，而不是显式定义的State，OO语言的State Machine Pattern，或者Message结构体；

我们的程序永远不是完美的；设计可能是错的，代码可能写错了，功能定义可能变化了；

基于Yield函数的组合状态机，消息事件驱动，他们在数学上没有问题，但是在工程上，在代码形式上，它让快速书写创建一个组合状态机的子状态机变得困难；在这种代码形式下，增加新的子状态机，对大部分实际开发工作而言，程序员会选择在父状态机里线性增加一个State，或者增加一个Message定义，而不是创建一个新的子状态机函数或者Event Handler；

> 为代码快速新增sub-state machine是Function容易做到的，是基于Yield函数的组合状态机或者消息时间驱动框架很繁复实现的；Where STATEFUL Function is more practical and rocks。

一个代码单元，只该有一层状态机，只该有互斥、完备、和行为UNIQUE的状态（正宗CS大拿请给我一个更专业的术语描述这个意思），行为UNIQUE的意思是：

> 对同样的事件的处理方式，不同的状态应该是不同的；如果有多个状态对同一事件的处理方式是部分相同的，那意味着什么？那意味着这些状态该Group成一个状态，再拆分成子状态；

很可惜，在现实的代码中这纯粹是一个理想；因为代码修改起来太繁琐了；现有的两种代码Pattern，线性增加状态机的状态或者消息内容是容易的，但是增加状态机的深度（Hierarchy）是困难的和不切实际的；

题外话：OO不仅仅在动态特性上是编程技术的一大进步；在让状态更加Local上也是很棒的工程方法；但是同样的，创建一个新的类没那么快捷；类里面的很多状态也不够Local。

事实上这个问题的思考让我改变了对程序本质的看法；在数学层面上，State Machine，Event Driven，OO都OK；但他们无论怎样都是High Level State Machine；Low level state，最细粒度的持久性都在变量里，必须正视这个问题而不是Blame程序员不愿意多写一个State Machine，一个Event Handler，或者一个Class；

That's Why we need STATEFUL functions；在顶层、粗粒度、不易修改的High Level状态机和另一极端Pure Function之间，做一个妥协，一个最细粒度的状态机层，便于变更整个行为状态机的Hierachy。

这就是FUNK想做的。
















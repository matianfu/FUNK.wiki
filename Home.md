首先要鸣谢：

1. Duff's Device
2. Simon Tatham's C Coroutine
3. Adam Dunkels' ProtoThread

Dunkels先生是物联网领域赫赫有名的Contiki OS的核心开发者，也是著名的lwIP的前作者和uIP的作者；他的ProtoThread有很多Paper可以在网上找到；

# What is FUNK?

FUNK是我在使用STM32开发时对官方代码采用的State Machine Pattern不满，想写出更为简洁的代码模式的一个尝试，目前还没打算马上就用，但我会在有时间的时候尝试重写部分模块；FUNK没有考虑铲掉底层式的重写，它希望的是一点点的添加功能，能一点点的和原有代码Merge，即使用FUNK的模块和原有代码框架可以混合工作，这是开发目标之一。

FUNK类似ProtoThread，首先是实现一个伪的Continuation定义；基于这个定义可以把Blocking Function对象化；它一方面会让代码具有更好的可读性和可写性；另一方面会提升状态机定义的粒度；这些都是设计目标。

最初的设计里我想写纯C的，也实际写了C和C++两个版本；但最终决定选择C++，因为形式上简洁很多。

# 概念





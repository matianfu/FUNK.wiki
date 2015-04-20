# v0.08

1. 增加KILL机制
2. 增加了两个宏
3. 增加了EP值的宏定义
4. 更新了VA_END宏
5. 更新了例子代码，增加Signal Handler。

0.08版的进化稍有曲折；

当我准备用0.07版实际开始写实际项目代码时发现，当上层状态机发生状态迁移时，FUNK没有取消的机制；所以0.08版最重要的更新是增加了该机制；因此增加了两个宏：

`KILL_FUNK()`
`KILL_SIGNALLED()`

同时给开发者增加了一项负担，即必须为每个FUNK提供KILL Signal Handler。

0.08版的过程代码中曾经尝试过取消CALL_FUNK宏，但最终决定沿用下来，这个宏是一个估值，非0表示YIELD，0表示EXIT；如果FUNK需要支持其他Pattern，这个承诺会保留下来，但宏定义可能发生变化；

CALL_FUNK的另一种定义方式是把while和YIELD一起定义进来，形式上看起来简单一些，但是如果这样做，如果只实现Generator模式且调用不可中断的话是可以的，如果需要在调用时Polling其他状态就不行了；如果不定义在一起，Polling状态变化的代码可以写在while loop内，是Coroutine的基本代码Pattern；

0.08版的过程代码中尝试过支持一次性初始化，即FUNK从上之下先调用一次并都停留在内存分配完成的状态，这样可以保证不会在后面的使用中因为malloc的内存碎片问题分配失败，在MCU上应该说这是一个需要的特性，但实际的代码实践中发现会强制开发者多写不少代码，虽然和C++代码相比并不会更多，但是基于FUNK的设计初衷，在没有找到更好的办法之前这个功能先取消了；目前还是沿用malloc方式。

0.08版的过程代码中尝试过使用GCC Nested Function；最终发现这个功能的实现是使用trampoline实现的，Nested Function代码被放在栈上，当Containing Function退出后，Nested Function不可用，即使函数内没有使用栈变量也不行；
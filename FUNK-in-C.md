# 简介

FUNK函数，或FUNK对象，是一个有态函数，运行于合作式多任务场景（MCU上常见的While Loop组合状态机）；

FUNK函数返回时返回Exit/0或者Yield/1两种状态；Exit/0表示函数执行结束；Yield/1表示FUNK函数交出CPU资源；

FUNK库提供了7个C Macro封装复杂代码；其中`VAR_BEGIN`和`VAR_END`是结构性的，必须放在函数体的固定位置；

`YIELD()`和`EXIT()`是没有参数的C Function-like macro，形式上使其看起来象一个函数调用，强调其行为特性；

`CALL_FUNK()`宏用于在父FUNK函数中调用子FUNK函数，使其形式上看起来友好一些；

`KILL_FUNK()`宏用于在父FUNK函数中取消子FUNK函数的操作，这对上层状态机的迁移是必须的；

`KILL_SIGNANLED()`宏用于在FUNK内部处理父FUNK函数（或者非FUNK函数）发来的KILL信号；

FUNK仅提供了一个结构体定义，`Continuation`，任何FUNK函数用于保存状态的数据结构体都必须在第一成员变量位置内嵌该结构体，相当于OO的继承概念；但书写代码时无需显式书写这些代码和了解结构体内部变量含义，只需使用上述的宏定义即可；

# 版权

Apache License

# 版本

代码版本 0.08

语言: C语言

编译器：仅支持GCC，需要GCC Labels as Values扩展；

# FUNK函数的接口形式：

FUNK函数没有统一的type意义上的函数原型约定；但有统一的形式要求：

```C
Continuation* func_name(Continuation* co,...)
```

形式约定：

0. func_name是FUNK函数的名称；
1. 第一个参数必须为`Continuation`结构体指针，名字必须为`co`；
2. 返回类型为`Continuation`结构体指针；

返回空值(0)意味着该函数结束，返回非空值意味着该函数返回了Yield；返回值事实上是这个FUNK函数（内嵌和隐含的）结构体指针，相当于这个FUNK函数的句柄，调用者必须在下次调用时将该指针作为FUNK函数的第一个参数送入；

首次调用可以使用`Continuation`类型的空指针变量（值为0，非`NULL`常数）；

# FUNK函数实现的代码块

FUNK函数只有上述一个调用接口，不需要在函数体外部定义struct结构体；

`VAR_BEGIN`和`VAR_END`宏定义会自动在函数内创建一个外部不可见的struct类型；

`VAR_END`宏和`EXIT()`宏会自动处理结构体创建和销毁的过程，respectively；

调用者（Caller）需维护被调（Callee）的FUNK函数指针的生命周期；如果在被调函数结束之前抛弃该指针，则会产生内存泄漏无法收回；

调用者不该使用该指针主动访问被调FUNK函数结构体内嵌的`Continuation`对象的内部状态，尤其不能修改，除非Debug用；

开发者需要按照FUNK约定的函数行为书写代码，应使用上述宏定义；也可以充分理解宏定义和FUNK函数的约定，写标准C代码，但会比较繁琐。

`this`变量名在C里面没有定义，FUNK在函数体内部使用该变量名作为结构体指针。

```C
Continuation* func_name(Continuation* co,...)
{
  // 这里可以声明栈上的变量，栈上的变量在每次Yield时都会销毁，所以
  // 要确定这些变量确实是可以这样使用的；
  VAR_BEGIN
  // 这里用于声明需要在Yield之后持久保存的变量
  VAR_END
  // 这里书写第一次调用时的代码；
  if (!this || ...) {
    // 这里必须检查this指针，this指针为空意味着在VA_END宏里使用malloc
    // 分配func的数据结构体失败；开发者必须在这里调用EXIT()退出；
    // FUNK不提供统一的报告内存分配错误的机制，开发者自己约定错误返回机制；
    // 如果还有其他原因导致当前FUNK无法继续执行，例如参数非法，也在这里处理；
    EXIT(); 
  }

  if (KILL_SIGNALLED()) {
    // 父FUNK函数显式调用KILL_FUNK中止此FUNK操作，如果此FUNK函数有
    // 调用子FUNK函数，这里应该调用KILL_FUNK中止子FUNK操作；
    // 这里的代码相当于C++的析构函数
    EXIT();
  }
  ...
  ...
  // 这里是代码部分，使用EXIT()退出，使用YIELD()交出CPU资源；
  ...
  ...
}
```

第一个例子：

`add`是一个实现加法的FUNK函数；增加了一个等待超时的特性模拟Blocking Function；对参数的约定是所有参数必须为0或者正整数，否则视为非法参数；内存失败或者非法参数时，通过ret参数返回-1；

```C
Continuation* add(Continuation* co,
    int a, int b, int * ret)
{
  struct timespec now;
  VAR_BEGIN
    struct timespec start;
  VAR_END

  if (!this || a < 0 || b < 0) { *ret = -1; EXIT(); }
  if (KILL_SIGNALLED()) EXIT();

  clock_gettime(CLOCK_REALTIME, &this->start);
  while(1)
  {
    clock_gettime(CLOCK_REALTIME, &now);
    if ((now.tv_sec - this->start.tv_sec) > 1)
      break;
    YIELD();
  }
  *ret = a + b;
  EXIT();
}
```
`add`函数需要两个变量，`start`用于首次调用时保存时间；`now`用于之后的每次重新调用时获取当前系统时间；

`start`必须是persistent变量，必须放在`VAR_BEGIN`和`VAR_END`宏之间声明；`now`是可以分配在栈上的临时变量，可以放在`VAR_BEGIN`之前声明；

如果不是寸土必争的节省内存，建议只把变量写在`VAR_BEGIN`和`VAR_END`之间，这样保证不会出错；

注意`YIELD()`和`while()`配合的写法；常见的状态机或消息事件驱动代码框架里，对应的Pattern是`break/return`与`if`配合使用；`YIELD()`控制流程会稍稍改变程序员的思维习惯，但很快就会发现这个写法非常方便；

声明在`VAR_BEGIN`之前的栈上的变量，可以直接写初始化语句，和通常的C Function一样；

写在`VAR_BEGIN`和`VAR_END`之间的变量，实际上宏展开后是结构体的声明；所以不能直接写初始化或赋值语句；这些语句应该写在`VAR_END`之后；

VAR_END之后的两段代码，第一段用于处理内存或参数或其他初始化错误；如果出现错误必须调用`EXIT()`返回，即该FUNK初始化失败；

第二段用于处理KILL信号，这是个异步调用，类似与Unix编程中进程的signal；任何FUNK函数必须处理该信号，并释放全部资源，调用`EXIT()`销毁自己，否则会导致内存泄漏；目前没有全局的缺省方法free FUNK对象的内存（除非全部FUNK对象都在全局注册且建立父子关系）；

第二个例子

`sum`函数，这个函数是计算3个整数的和，通过调用前面的`add`函数两次完成；对参数的约定是所有参数必须为0或者正整数，否则视为非法参数；内存失败或者非法参数时，通过ret参数返回-1；

```C
Continuation * sum(Continuation * co,
    int a, int b, int c, int * ret)
{
  VAR_BEGIN
    int sum;
    Continuation* sub;
  VAR_END

  if (!this || a < 0 || b < 0 || c < 0) { *ret = -1; EXIT(); }
  if (KILL_SIGNALLED()) {
    KILL_FUNC(this->sub, add, 0, 0, 0);
    EXIT();
  }

  while (CALL_FUNK(this->sub, add, a, b, &this->sum))
    YIELD();

  if (this->sum == -1) // mem fail
  {
    *ret = -1;
    EXIT();
  }

  while (CALL_FUNK(this->sub, add, this->sum, c, ret))
    YIELD();

  EXIT();
}
```
这个例子里的`sum`变量不是必须的，可以直接使用参数`*ret`来保存中间结果；

为了书写简介，FUNK函数设计不保存全部参数列表里的变量；这意味着对FUNK函数而言，参数可能是volatile的；但是FUNK函数不需要主动处理这个问题；由调用者来保证，如果它确实理解子程序的逻辑，它也可以故意修改参数；FUNK对此不做约定；

这个例子主要展示另一个宏`CALL_FUNK()`的用法，这是一个很简单的宏展开，定义是：

```C
#define CALL_FUNK(co, name,...)         \
    (co = name(co, __VA_ARGS__))        \
```

`co`是一个`Continuation`指针，首次调用时必须为0，调用结束后也会被sub-FUNK赋值为0；

`name`是被调用的FUNK函数名称，后面是参数列表；从函数角度理解，这个宏的返回如果是NULL，意味着被调FUNK函数结束，可能功能已经完成，也可能初始化错误，包括内存分配错误；

这个宏定义非常简单，因此手写代码不用宏也是可以的；但是推荐使用宏，因为这个宏的估值非零表示FUNK YIELD，估值为零表示FUNK EXIT；这个约定在未来版本中是不会变更的，但是具体表达式形式有可能发生变化；

第三个例子：

这个例子展示一下在`main`函数里直接调用一个FUNK函数的方法；调用者需要创建一个`Continuation*`类型指针并初始化为0；然后就可以使用这个指针同时作为参数和返回值反复调用FUNK函数；最终函数完成时会返回0值；内存分配和销毁都在FUNK内部完成，调用函数不需要做任何处理；

```C
  int ret;
  Continuation* co;

  /* case 1: call sum FUNK
   * notice that you can put other jobs in while-loop
   * this is important pattern for polling event
   */
  ret = 0;
  co = 0; // be sure to null the pointer before using it.
  while (CALL_FUNK(co, sum, 1, 2, 4, &ret))
  {
    sleep(1);
    printf("wake up\n");
  }
  printf("sum 1, 2, 4 is %d\n", ret);
```

# 结构体与宏说明

**`struct Continuation`**

内部只有一个ep成员，用于保存FUNK函数Yield时的执行地址；它的状态变化过程见YIELD()宏说明，YIELD()宏是唯一修改该值的地方；

所有函数结构体的第一个成员必须是Continuation结构体；名称必须是co，使用`VA_BEGIN`宏可以自动展开该代码定义；

```C
typedef struct Continuation {
  void* ep;                   /** entry point **/
} Continuation;
```

**`VAR_BEGIN`**

`VAR_BEGIN`是FUNK内部数据结构体定义的开始，并直接定义了第一个成员；

```C
#define VAR_BEGIN                       \
  struct _func_data {                   \
    Continuation co;
```

**`VAR_END`**

`VAR_END`结束了内嵌结构体的声明同时定义了一个this指针，把传入函数的co指针强制转成函数结构体指针；

```C
#define VAR_END                             \
  }* this = (struct _func_data *) co;       \
  if (this)                                 \
  {                                         \
    if ((uintptr_t) (this->co.ep) > FUNK_RESUMED) \
      goto *this->co.ep;                    \
  }                                         \
  else if ((this = malloc(sizeof(*this))))  \
  {                                         \
    memset(this, 0, sizeof(*this));         \
    this->co.ep = (void*) FUNK_ALLOCED;     \
  }
```

`goto`跳转语句将流程跳转到`co`成员的`ep`地址，该地址是由上一次`YIELD()`执行return时记录的；

第一次调用该函数，`this`指针为空，则代码为函数结构体分配一段内存并把内部成员全部置0，然后把内嵌的`Continuation`结构体的`ep`成员的值置为FUNK_ALLOCED；这个值只在内部使用，用户开发者不应该在FUNK代码中直接引用该值；

在这段代码后面开发者自己书写的代码必须处理`this`指针为空的情况，即内存分配失败，且必须调用`EXIT()`结束FUNK函数；

如果非第一次运行；且EP保存地址为YIELD产生的合法值，则跳转到YIELD处继续运行；

如果EP值是保留值（见下述），则表示有异步调用发生；在当前版本中仅支持KILL_SIGNAL，开发者必须书写相应的Handler代码；

**`CALL_FUNK()`**

前面说过了，不赘述。

**`KILL_FUNK()`**

```C
#define KILL_FUNC(co, name,...)             \
    do { if (co) {                          \
      co->ep = FUNK_SIG_KILL;               \
      co = name(co, __VA_ARGS__);           \
    }} while(0)
```

0.08版加入的重要特性；

KILL_FUNC向被调的FUNK发出KILL信号，要求该FUNK立刻中止执行；KILL_FUNC接受NULL参数，如果FUNK句柄为空则不做任何操作；


**`KILL_SIGNALLED()`**

```C
#define KILL_SIGNALLED()                    \
  (this->co.ep == (void*)FUNK_SIG_KILL)
```

`KILL_SIGNALLED()`用于当前FUNK接受来自上层的KILL信号，任何FUNK函数必须实现该Handler并停止当前操作，销毁自己；该操作为异步操作，当前函数的代码不应假设参数列表中除了句柄之外的参数有效，包括返回值；


**`EXIT()`**

`EXIT()`是唯一返回0值的地方；表示FUNK函数结束；如果`this`指针不为空，释放内存；

```C
#define EXIT()                          \
  do {                                  \
    if (this) free(this);               \
    return 0;                           \
  } while(0)
```

**`YIELD()`**

`YIELD()`是唯一返回非零值的`return`；实际返回值是FUNK函数结构体指针；`YIELD()`在退出时保存当前运行位置到内嵌`Continuation`结构体的`ep`成员内；

`YIELD()`是唯一修改`ep`值的地方，因此它的执行位置也是唯一会被goto语句跳转到的地方；

```C
#define YIELD()                         \
  CONCAT02(ENTRY, __LINE__):            \
  do {                                  \
    if (this->co.ep ==                  \
        && CONCAT02(ENTRY, __LINE__))   \
    {                                   \
      this->co.ep = 0;                  \
    }                                   \
    else                                \
    {                                   \
      this->co.ep =                     \
        && CONCAT02(ENTRY, __LINE__);   \
      return (Continuation*)this;       \
    }                                   \
  } while (0)
```

来考虑一下`ep`的状态变化；

首次函数调用，`goto`语句不生效；`malloc`之后，`VAR_END`宏保证它的初值为`FUNK_ALLOCED`；该值在函数`Yield()`时会被改写；

如果执行到`EXIT()`，整个结构体被`free`，`ep`的值不重要；

如果执行到`YIELD()`，`ep`被赋予`YIELD()`处的执行地址；函数退出，再次进入时，`goto`直接跳转到该地址；此时`YIELD()`宏可以比较`ep`地址和当前执行地址判定这是`goto`语句跳转进来的，应该继续执行而不是`return`，但是它必须把`ep`值改写成非当前执行地址的值，否则如果`Yield()`处于一个循环体内，它下次执行到同一位置时，前述比较表达式仍然成立，就会一直循环下去；

所以在`YIELD()`宏里，若比较`ep`地址和当前地址一致，则改写`ep`为零值；若继续执行到同一地址，`YIELD()`就根据`ep`值与当前地址不同判定这是顺序执行过来而不是goto跳过来的，继而执行`return`，同时保存当前地址给下一次进入时`goto`使用；

运行过程中`ep`值的变化过程如下：

1. 首次进入，创建结构体之后，值为FUNK_ALLOCED；
2. 第一次`YIELD()`之前均为FUNK_ALLOCED，之后为执行地址；
3. 再次进入，`goto`到`YIELD()`之前，为有效的目标地址；之后就被改写为FUNK_RESUMED；直到下一次`YIELD()`；

所以只要代码正确，`ep`的值在函数执行时都是FUNK_ALLOCED或者FUNK_RESUMED；只有`YIELD()`之后被设置；理解这一点对debug有帮助；

## SIGNAL

0.08版加入了取消FUNK函数的操作；

它是一个必须实现的功能；适用的场景是：上层状态机决定状态迁移，当前的FUNK状态机需要销毁，销毁从顶层开始执行KILL_FUNC动作，向下一层发送KILL signal，每一层FUNK，如果有当前执行的sub-FUNK，都应在Handler中调用KILL_FUNK，这样就实现了组合状态机（或者说FUNK stack）的销毁过程；

FUNK实现该功能的方法是使用了特殊的EP值表示SIGNAL；0.08版本唯一提供的SIGNAL是KILL，值为0；但开发者不应该直接访问该值；

0.08版本代码中定义的全部保留EP值如下：

```C
#define FUNK_SIG_KILL                       0
#define FUNK_SIG_STOP                       1 // not used yet

#define FUNK_ALLOCED                        2
#define FUNK_STOPPED                        3 // not used yet
#define FUNK_RESUMED                        4
```

That's all, nothing magic. No spaghetti code.

# 总结

## `YIELD()`

在三个类函数宏定义中，`EXIT()`和普通的`return`没什么分别，`CALL_FUNK()`也只是一个形式展开；但`YIELD()`不同；

`YIELD()`承诺在何处退出，下次调用就会跳转到何处继续执行；在`VAR_END`宏展开的第一句就是跳转`goto`跳转语句；

```C
#define VAR_END                         \
  }* this = (struct _func_data *) co;   \
  if (this) goto *this->co.ep;          \
  if ((this = malloc(sizeof(*this))))   \
    memset(this, 0, sizeof(*this));
```

`YIELD()`是实现Generator/Coroutine形式的核心；它会带来代码书写上的思维方式变化；

你不但可以在调用子FUNK函数时使用`YIELD()`，也可以用`YIELD()`轮循状态，或者把工作分成很多份；例如要处理1000个数据，每次处理10个的倍数就`YIELD()`，然后下次继续处理，这样相当于实现了低优先级，在处理大量数据时也不担心影响系统性能；

## 第一次调用会提供参数，但是后续的每次调用都提供参数，不怕影响性能吗？

是的；如果每个函数都在独立的编译单元，这样做是可能会产生性能上的问题；但是对于MCU编程而言，最好的办法是Single Compilation Unit编译，让编译器尽可能把函数都inline掉；这个问题留给编译器来解决，目前还是认为获得这种形式上的简洁（而不是写一个Init函数，写一个Run函数），更为重要；

## FUNK没有在第一次调用时保存所有参数，这样做没问题吗？参数不是看起来变成了volatile的吗？

起初我认为这是个问题，但写了几个版本之后我现在认为这是一个Feature，而且是很重要的Feature；

第一，自动化保存任意变量的宏是没戏的，写不出来；如果每次都让开发者自己手写，那也很累；目前这样最简单；

第二，如果确实有这个需要，开发者可以自己写代码；FUNK没有禁止这样做；

第三，每次可以给不同参数的一个巨大好处是你可以在内部写一个比函数流程略微复杂一点的状态机，比如提供不同的OpCode，提供一些新的事件、或者要求Cancel操作、等等；这比从外部做统一框架处理事件灵活得多；

## 为什么只使用动态内存？在MCU上这样做不是很危险吗？

在前面一两个版本我曾经认为这是个很严重的问题，也曾经有一个版本支持静态分配的数据结构；但是后来我改变了主意，删除了这个特性；

现在我觉得这是一个很棒的设计决定，因为它让FUNK内部的对象变得local；local是pure function最美妙的特性，它没有side-effect；虽然FUNK函数仍然是有态的，但这比把对象结构体放在外部静态变量里好得多；

你可以在另一篇Wiki中看到FUNK的Motivation；

[[Programming in NATURAL WAY | https://github.com/matianfu/FUNK/wiki/Programming-in-NATURAL-Way]]

它的设计目的就是要让states更local，如果支持使用static变量，不可避免的会让开发者在初始化的时候写初始化代码或者designated initialiser；

另外现在的设计可以让FUNK函数对状态的封装粒度非常细，如果允许static变量，那么这意味着要层层叠叠的组装结构和初始化结构，非常麻烦，那样开发者就会拒绝写细粒度的FUNK函数；

这就和FUNK的设计目的相反了。

那么使用动态内存的危险性如何解决呢？我目前考虑的办法是：

很简单。因为FUNK的参数是volatile的（It's a FEATURE!），完全可以在初始化时把FUNK需要的sub-FUNK全部调用下来，让所有FUNK都把需要的内存分配掉，然后`YIELD()`，进入某种“休眠”状态；

之后High level的FUNK再使用其他OpCode参数让sub-FUNK执行功能；通过参数传递状态信息和执行结果；但是永远不`EXIT()`；

这样就相当于在系统初始化时只做一次`malloc`，不用担心内存碎片问题了，不会有任何MCU编程大师反对这样使用`malloc`的。

## FUNK看起来过于简陋了，是追求minimalist吗？

NO

FUNK提供了一种机制：Continuation；

FUNK实现了一个目标：让书写Generator/Coroutine代码非常简洁、自然；

FUNK应该提供更多的机制性和框架性的约定吗？有可能，而且肯定在代码实践中还会发现新的问题；但是增加功能之前必须明确定义问题，找出最佳实践；

FUNK没有约定错误返回机制，没有强制首次保存变量禁止变量改动，目前还没有考虑做一个全局的Scheduler，因为Coroutine本来就是协作式多任务，由FUNK代码自己决定占用多久CPU资源而不是让Scheduler来决定；做一个独立的Scheduler，如果就分配CPU资源这个目的而言，与Coroutine设计本身就是向左的；如果处于系统休眠和功耗考虑，可能需要一个这样的facility，但不一定是Scheduler；

FUNK需要在全局提供全部FUNK函数的管理吗？为了Debug，可能会添加这个功能；但是为了应用，现在还没想出会有什么收益；

调用sub-FUNK的句柄在0.06版中放在Continuation结构中，这意味着任何时候，FUNK调用构成一个栈，在顶层看如果有多个并发的任务都在使用FUNK，那就构成了多个Thread，FUNK句柄之间构成了链表；

在0.07版更新后，这个sub-FUNK句柄放在了FUNK自己的结构体内；考虑到一个FUNK可能同时需要维护多个FUNK句柄，就像前面说的，初始化之后握着多个sub-FUNK句柄根据逻辑选择性调用；

在全局为所有FUNK句柄建立关系、构建FUNK对象树可能会有好处，但目前还不够具体；所以索性把决定权完全交给FUNK自己；实际的代码实践会告诉我们是否需要如此；

FUNK还提供了另外一个想起来更加有趣的事情，既然FUNK有句柄，它不就可以传递了吗？是的，有这种可能；但我并不熟悉Javascript那样传递Function对象和支持Closure的编程范式；目前也不清楚这样做能解决什么问题；

All in all，FUNK定义了一个问题，解决了它，目前看起来还不错；它没想成为一个Full Fledged的OS，没想把OS教科书上的各种概念都拿来实现一遍，你做得越多，限制越多，使用起来越不灵活；复杂不是美，简单有序才是；

Up to now, **FUNK is a mechanism, not a policy.**

## FUNK和ProtoThread比，你更推荐哪个呢？

ProtoThread是在Contiki中是经过实践验证的；我个人在几个项目中小范围用过ProtoThread库；在必须快速返回的Event Driven环境中，它很好的解决了和外部模块通讯时不断的使用Message定时器和Self-Message来完成一个Transaction的代码；

代码的问题还不是不连续，就像另一篇Wiki里陈述的那样，如果线性流程、设计确定、一次写成代码Event Driven并无问题，但是如果流程有分支，设计经常变动，那就是噩梦了；Where Thread Rocks。

ProtoThread是基于Static变量的；这是直接阻止开发者写大面积代码的原因；你需要为每个Function建立结构体，赋值，然后调用，就太繁琐了，这是FUNK解决的；

另外我还想强调FUNK让state更加local的问题，这非常重要；动态语言受欢迎（也开发效率高）的一个原因是它的Constructor/Destructor封装，易于重用，不易出错；这是FUNK提供的；

实际上，如果从OO角度说，FUNK就是一个Class的Static方法，集创建、初始化和销毁对象于一个接口，书写极其简单，比任何OO语言都更简单，而且最棒的，它是C语言；

FUNK没有在任何有规模的项目中使用过，这是我下面的工作；希望它能经过实践的检验，是可行的；

## FUNK现在的代码稳定吗？

NO.

我只能说上面提到的设计决策，基本确定了；

FUNK一共就100行代码，一点儿也不难；你可以随意的玩儿、改动和尝试；也许你能写出我完全没有想到的可能性；Everything is possible，这是编程的艺术之美。

---

> If at first, the idea is not absurd, then there is no hope for it. - Albert Einstein

---

# 代码

### funk.h v0.08

```C
#ifndef FUNK_C_H
#define FUNK_C_H

#include <stdint.h>
#include <string.h>

/** in dynamic mode
 *
 *  FUNK don't yield right after malloc.
 *  FUNK is destroyed after exit
 *
 *  FUNK ep:
 *  1. 0 is used for destroy (caller set this value)
 *  2. alloced is set after malloc but won't yield at this state
 *  3. resumed is set after yield resumed but won't yield at this state
 *  4. other values are valid entry point values;
 *
 */

#define CONCAT01(a, b)                      a##b
#define CONCAT02(a, b)                      CONCAT01(a, b)

/* externally set */
#define FUNK_SIG_KILL                       0
#define FUNK_SIG_STOP                       1 // not used yet

#define FUNK_ALLOCED                        2
#define FUNK_STOPPED                        3 // not used yet
#define FUNK_RESUMED                        4

#define KILL_SIGNALLED()                    (this->co.ep == (void*)FUNK_SIG_KILL)

#define EXIT()                              \
  do                                        \
  {                                         \
    if (this) free(this);                   \
    return 0;                               \
  } while (0)

#define YIELD()                             \
  CONCAT02(ENTRY, __LINE__):                \
  do {                                      \
    if (this->co.ep ==                      \
        && CONCAT02(ENTRY, __LINE__))       \
    {                                       \
      this->co.ep =                         \
        (void*)(FUNK_RESUMED);              \
    }                                       \
    else                                    \
    {                                       \
      this->co.ep =                         \
        && CONCAT02(ENTRY, __LINE__);       \
      return (Continuation*)this;           \
    }                                       \
  } while (0)

#define CALL_FUNK(co, name,...)             \
    (co = name(co, __VA_ARGS__))

#define KILL_FUNC(co, name,...)             \
    do { if (co) {                          \
      co->ep = FUNK_SIG_KILL;               \
      co = name(co, __VA_ARGS__);           \
    }} while(0)

#define VAR_BEGIN                           \
  struct _func_data {                       \
    Continuation co;

/*
 * After VAR_END code, there are 3 possibilities:
 *
 * 1. this is set, ep is SIGNAL.
 * 2. this is set, ep is FUNK_ALLOCED, first time malloc succeed
 * 3. this is not set, first time mem alloc fail
 */
#define VAR_END                             \
  }* this = (struct _func_data *) co;       \
  if (this)                                 \
  {                                         \
    if ((uintptr_t) (this->co.ep) > FUNK_RESUMED) \
      goto *this->co.ep;                    \
  }                                         \
  else if ((this = malloc(sizeof(*this))))  \
  {                                         \
    memset(this, 0, sizeof(*this));         \
    this->co.ep = (void*) FUNK_ALLOCED;     \
  }

typedef struct Continuation {
  void* ep;                   /** entry point **/
} Continuation;

#endif

```

### main.c v0.08（用例）

```C
/*
 *  Created on: Apr 10, 2015
 *      Author: ma (matianfu@gmail.com)
 *      Apache License
 */

#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>
#include <time.h>
#include "funk.h"

/*
 * This function simulate adding two positive numbers
 * and wait for 1 second before returning result.
 *
 * The code deals with memory failure and invalid arguments.
 * The code responds to KILL signal.
 * The code calls YIELD but does not call sub-FUNK
 */
Continuation* add(Continuation* co,
    int a, int b, int * ret)
{
  struct timespec now;
  VAR_BEGIN
    struct timespec start;
  VAR_END

  if (!this || a < 0 || b < 0) { *ret = -1; EXIT(); }
  if (KILL_SIGNALLED()) EXIT();

  clock_gettime(CLOCK_REALTIME, &this->start);
  while(1)
  {
    clock_gettime(CLOCK_REALTIME, &now);
    if ((now.tv_sec - this->start.tv_sec) > 1)
      break;
    YIELD();
  }
  *ret = a + b;
  EXIT();
}

/*
 * This function simulate summing up three positive numbers
 * using add function.
 *
 * The code deals with memory failure and invalid arguments.
 * The code responds to KILL signal and kill sub-FUNK accordingly.
 * The code calls sub-FUNK and YIELD.
 */
Continuation * sum(Continuation * co,
    int a, int b, int c, int * ret)
{
  VAR_BEGIN
    int sum;
    Continuation* sub;
  VAR_END

  if (!this || a < 0 || b < 0 || c < 0) { *ret = -1; EXIT(); }
  if (KILL_SIGNALLED()) {
    KILL_FUNC(this->sub, add, 0, 0, 0);
    EXIT();
  }

  while (CALL_FUNK(this->sub, add, a, b, &this->sum))
    YIELD();

  if (this->sum == -1) // mem fail
  {
    *ret = -1;
    EXIT();
  }

  while (CALL_FUNK(this->sub, add, this->sum, c, ret))
    YIELD();

  EXIT();
}

int main(void)
{
  int ret;
  int counter;
  Continuation* co;

  setbuf(stdout, NULL);


  /* case 1: call sum FUNK
   * notice that you can put other jobs in while-loop
   * this is important pattern for polling event
   */
  ret = 0;
  co = 0; // be sure to null the pointer before using it.
  while (CALL_FUNK(co, sum, 1, 2, 4, &ret))
  {
    sleep(1);
    printf("wake up\n");
  }
  printf("sum 1, 2, 4 is %d\n", ret);

  /* case 2: call sum FUNK
   * this time we cancel the job after sleep twice
   * this is also EXTREMELY important when high level
   * state machine transit to new state, and you need
   * to destroy the current one.
   */
  ret = 0;
  co = 0;
  while (CALL_FUNK(co, sum, 1, 2, 4, &ret))
  {
    sleep(1);
    printf("wake up\n");
    counter++;
    if (counter > 1)
    {
      KILL_FUNC(co, sum, 0, 0, 0, 0);
      printf("funk cancelled");
      break;
    }
  }
  printf("sum 3, 5, 7 is %d\n", ret);

  return 0;
}

```
FUNK依赖于GCC的扩展特性：Labels as Values，只能在GCC上使用。

FUNK唯一目的是写出Blocking Function；力图让Blocking Function的调用和书写都尽可能简单。

# 调用

FUNK函数的外部运行假定如下：

1 它是一个C++对象；可以在栈上直接使用，也可以分配在堆上显式创建和销毁；

2 FUNK函数没有统一的函数原型，但有统一的形式：

```CPP
Co* Do(int a, int b, int c, int * ret);
```

FUNK函数的方法名必须是Do；不同的FUNK函数通过类名区分，不通过函数名区分；返回值必须是Co类指针；实际返回值只能是两种，空指针，或这个FUNK函数对象自己的指针。Co类是所有FUNK函数的基类，所有FUNK函数都从Co类继承。

3 返回值约定如下：在函数被Block时返回0，除此之外返回其他值；

4 使用时调用者需创建FUNK函数，然后反复调用直到函数返回非0值，如果需要超时机制，开发者自己实现；

返回非0值有可能是FUNK函数在反复调用过程中正常的成功或错误返回，也有可能是第一次初始化就失败，例如参数检查错误或者系统资源不足；但FUNK不提供统一的错误代码定义区分错误，由开发者自己设计，通过指针参数返回，包括区分是函数运行后的错误还是首次初始化错误；

有一种错误是FUNK函数自己检查不到的，即在使用定义的DoCall宏时如果内存分配失败，通过何种方式让调用者知道这个错误，目前还没有设计决策。

5 在FUNK函数反复调用时，每次调用的参数可以是不同的（！）；FUNK函数对象并不强制要求必须保存首次调用的副本；由开发者自己决定是否要这样实现；

一个调用的例子，在栈上分配对象，采用Busy-Waiting的方式调用：

```CPP
int ret;
Sum sum;
while (0 == sum.Do(1, 2, 3, &ret));
```

如果是在状态机或者事件驱动模式下，和传统代码不会有什么分别；因为异步调用必然会被分割成初始化和等待两个状态：

```CPP
void task2()
{
  static int state = 0;
  static Sum * s;

  int ret;

  switch (state)
  {
  case 0:
    cout << "Task2 begins" << endl;
    s = new Sum();
    if (s)
      state = 1;
    else
      cout << "  Error Code: " << ret << endl;
    break;

  case 1:
    if (s->Do(4, 5, 6, &ret))
    {
      cout << "Task2 ends :  4 + 5 + 6 = " << ret << endl;
      state = 0;
    }
    break;

  default:
    break;
  }
}
```

如果是在FUNK函数里调用FUNK函数，书写会简化：

```CPP
    Adder * add = new Adder();
    if (add) {

ENTRY1:
      if (0 == add->Do(a, b, ret))
      {
        this->co->EP = && ENTRY1;
      }
      else 
      {
        delete add;
      }
    }
```

其中将Label赋值给变量的语句就是GCC的Labels as Values扩展；这句用于保存了当前函数（父函数，也是FUNK函数）的执行位置，用于下一次函数运行时Goto到这里继续执行；

当然这样的调用语句复杂度仍然是不能让开发者满意，而且容易犯错的；所以FUNK提供了一个DoCall宏来简化这个调用过程，使用形式如下：

```CPP
DoCall(co, Adder, a, b, &sum);
```

其中co是一个Co类指针，它必须保存在父函数的持久变量列表内，即是该对象成员；Adder是子函数的名称，是类名称；后面的a, b, &sum是参数列表，没有特别约定；DoCall宏函数的原型如下：

```CPP
#define DoCall(co, name, ...)
```

当前版本中对DoCall宏函数的使用约定如下：

1. co必须是一个持久的Co类指针；
2. co在调用DoCall之前的值必须为0；DoCall保证在调用之后它的值也是0；DoCall宏用这个变量引用创建的FUNK对象。

DoCall宏的完整展开比前面看到的代码要复杂，效率也低些，主要原因是必须把Label放在new之前；完整宏定义如下：

```CPP

#define CONCAT01(s1, s2)    s1##s2
#define CONCAT02(s1, s2)    CONCAT01(s1, s2)

/**
 * This spaghetti code is intended for do FUNK call in just one line.
 * Leave the optimization to GCC compiler.
 */
#define DoCall(co, name, ...)   CONCAT02(ENTRY, __LINE__) :                 \
                                do                                          \
                                {                                           \
                                  if (co)                                   \
                                  {                                         \
                                    if (0 == ((name*)co)->Do(__VA_ARGS__))  \
                                    {                                       \
                                      EP =                                  \
                                      && CONCAT02(ENTRY, __LINE__);         \
                                      return Yield();                       \
                                    }                                       \
                                    else                                    \
                                    {                                       \
                                      delete co;                            \
                                      co = 0;                               \
                                    }                                       \
                                  }                                         \
                                  else                                      \
                                  {                                         \
                                    co = (new name());                      \
                                    if (co)                                 \
                                    {                                       \
                                      goto CONCAT02(ENTRY, __LINE__);       \
                                    }                                       \
                                  }                                         \
                                } while (0)
```

DoCall宏内利用`__LINE__`预定义宏自动生成了唯一Label名；CONCAT宏强制预编译器展开两次，否则只能得到`ENTRY__LINE__`，而不是`ENTRY158`这样的Label。

一段实例代码如下：

```CPP
  Co* Do(int a, int b, int c, int * ret)
  {
    if (EP) goto *EP;

    DoCall(co, Adder, a, b, &sum);
    DoCall(co, Adder, sum, c, ret);

    return Exit();
  }
```

这段代码是Sum函数对象的Do方法实现，调用两次Adder函数，两者都是Blocking Function，是相当可读、易写、也易调试的Thread代码，和状态机代码相比大大简化。

# 实现

为一个有态Function建模包含三个要素：

1. 需要一个持久结构体保存状态；
2. 需要一个可以是任意接口形式的函数提供初始化参数；
3. 需要一个方法可以反复调用，并约定一种返回结果表示RUNNING状态，或者用Coroutine的术语说，该函数调用了Yield返回。

用C实现是可能的，需要写一个结构体和两个Function；用C++更为简洁一些；

用C++实现也有两种选择，第一种是使用构造函数作为初始化参数设置，用一个无参数函数作为反复调用的函数，这个函数可以是Virtual的；

仔细比较之后我采用了另一个设计决策，不使用Virtual方法也不使用构造函数传递参数，而是仅使用一个函数作为唯一调用函数；

1. 一个函数在实现上比写两个函数要方便；
2. Virtual函数效率问题；
3. 合并两个函数会有一个副作用是反复调用时所有参数每次都可能产生栈操作，降低效率；对这个问题的解决办法是，最好把这个函数的定义写到Header文件的类结构中，让编译器把这个函数做inline处理；同时把类定义和函数定义写在一起也更为紧凑，毕竟我们要实现的是只有一个方法的类；

这里给两个例子，第一个例子，全手工代码，没有使用DoCall宏；

```CPP
class Adder: public Co
{

  struct timespec start;
  struct timespec now;

public:
  Co* Do(int a, int b, int *ret)
  {
    if (state == RESET)
    {
      clock_gettime(CLOCK_REALTIME_COARSE, &start);
      return Yield();
    }

    clock_gettime(CLOCK_REALTIME_COARSE, &now);

    if ((now.tv_sec - start.tv_sec) > 1)
    {
      *ret = a+b;
      return Exit();
    }
    return Yield();
  }
};
```

在简洁性上，这是我能做到的最接近写一个简单C函数的形式了；Adder函数是一个用定时器制造Blocking的加法函数；第一次调用，保存时间之后即返回，调用了Co基类的Yield方法返回；该方法提供返回值和修改当前FUNK函数对象的状态；

由于该函数是直接可以再次调用无须跳转的，所以没有跳转或保存执行位置的语句；因为它没有调用其他FUNK函数，所以也没有DoCall宏；就是普通的C/C++代码，区别只有返回时不是return 0, return 1，而是return Yield(), return Exit()。

第二个例子，还是前面的Sum函数代码：


```CPP
class Sum: public Co
{
  Co* co;
  int sum;
public:
  Co* Do(int a, int b, int c, int * ret)
  {
    if (state == RESET)
    {
      co = 0;
      sum = 0;
      return Yield();
    }

    if (EP) goto *EP;

    DoCall(co, Adder, a, b, &sum);
    DoCall(co, Adder, sum, c, ret);

    return Exit();
  }
};
```

Sum函数调用了DoCall，所以它需要在成员里有一个Co类指针co；EP是Co基类的成员，是保存的执行位置，用Goto跳转；没有其他的要求了；和真正的线程或者Coroutine代码相比：

1. 多写了一个类结构；
2. 把需要持久性的变量放到类里去而不是函数里；
3. 有一段初始化的if block；
4. 需要写一行goto语句；
5. 使用Yield()和Exit()返回；
6. 使用DoCall宏；

大部分都符合C++设计；代码看起来没有什么怪异的地方；流程简单，逻辑连续，不象状态机或者事件驱动一样支离破碎；这就是Funk提供的。

# Co类

这个类非常简单；EP变量是调用时的跳转地址；state记录了这个FUNK函数的状态，仿照Lua的非对称Coroutine设计，提供了RESET，RUNNING，和DEAD三个状态；对象刚刚被创建时是RESET状态；RUNNING结束或者初始化失败是DEAD状态，RUNNING状态意味着它被Blocking，需要继续调用。目前就这么原始，还没有考虑外部调度器或者实现真正的Coroutine怎么做。Anyway，它工作了，解决了一个实际问题，形式上还算简洁，至少是可用的。

```CPP
class Co
{
public:

  /**
   * RESET:   not initialized
   * RUNNING: can be called
   * DEAD:    finished, either initialization fail, or function returned,
   *          success or failed.
   */
  enum State
  {
    RESET = 0, RUNNING, DEAD,
  };

  void* EP;
  State state;

  Co() :
      EP(0), state(RESET)
  {
  }

  /**
   * return 0 for "BUSY"
   */
  Co* Yield()
  {
    state = RUNNING;
    return 0;
  }

  /**
   * return this for exit or init failure.
   */
  Co* Exit()
  {
    state = DEAD;
    return this;
  }
};
```

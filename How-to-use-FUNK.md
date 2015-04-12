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

DoCall宏内利用__LINE__预定义宏自动生成了唯一Label名；CONCAT宏强制预编译器展开两次，否则只能得到ENTRY__LINE__，而不是ENTRY158这样的Label。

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




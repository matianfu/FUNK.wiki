FUNK依赖于GCC的扩展特性：Labels as Values，只能在GCC上使用。

FUNK唯一目的是写出Blocking Function；力图让Blocking Function的调用和书写都尽可能简单。

# 调用

FUNK函数的外部运行假定如下：

1 它是一个C++对象；可以在栈上直接使用，也可以分配在堆上显式创建和销毁；

2 FUNK函数没有统一的函数原型，但有统一的形式：

```CPP
Co* Do(int a, int b, int c, int * ret)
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

如果是在状态机或者事件驱动模式下，和传统代码不会有什么分别；以为异步调用必然会被分割成初始化和等待两个状态：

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
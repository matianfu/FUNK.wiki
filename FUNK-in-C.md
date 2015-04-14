# 简介

FUNK函数，或FUNK对象，是一个有态函数，运行于合作式多任务场景；

FUNK函数返回时返回Exit或者Yield两种状态；

FUNK库提供了4个C Macro封装复杂代码；其中VAR_BEGIN和VAR_END是结构性的，必须放在函数体的固定位置；

YIELD()和EXIT()是没有参数的C Function-like macro，形式上使其看起来象一个函数调用，强调其行为特性；

FUNK仅提供了一个结构体定义，`Continuation`，任何FUNK函数用于保存状态的数据结构体都必须在第一成员变量位置内嵌该结构体，相当于OO的继承概念；但书写代码时无需显式书写这些代码和了解结构体内部变量含义，只需使用上述的宏定义即可；

# 版本

代码版本 0.06
语言: C语言
编译器：仅支持GCC

# FUNK函数的接口形式：

FUNK函数没有统一的type意义上的函数原型约定；但有统一的形式要求：

```C
Continuation* func_name(Continuation* co,...)
```

形式约定：

0. func_name是FUNK函数的名称；
1. 第一个参数必须为Continuation结构体指针，名字必须为co；
2. 返回类型为Continuation结构体指针；

返回空值（0）意味着该函数结束，返回非空值意味着该函数返回了Yield；返回值相当于这个函数的句柄，调用者必须在下一次调用时将该返回值作为函数的第一个参数送入；首次调用可以使用Continuation类型的空指针变量（而非NULL常数）；

# FUNK函数实现的代码块

FUNK函数只有上述一个调用接口，不需要在函数体外部定义struct结构体；

VAR_BEGIN和VAR_END宏定义会自动在函数内创建一个外部不可见的struct类型，VAR_END宏和EXIT()宏会自动处理结构体创建和销毁的过程，respectively；开发者自己维护结构体指针生命周期；也不该主动访问结构体内内嵌的Continuation对象的内部状态，除非是Debug用。

开发者需要按照FUNK约定的函数行为书写代码，推荐使用上述宏定义；也可以充分理解宏定义和FUNK函数的约定，写标准C代码，但会比较繁琐。

this变量名在C里面是没有定义的，FUNK在函数体内部使用该变量名作为结构体指针。

```C
Continuation* func_name(Continuation* co,...)
{
  // 这里可以声明栈上的变量，栈上的变量在每次Yield时都会销毁，所以
  // 要确定这些变量确实是可以这样使用的；
  VAR_BEGIN
  // 这里用于声明需要在Yield之后持久保存的变量
  VAR_END
  // 这里书写第一次调用时的代码；
  if (!this) {
    // 这里必须检查this指针，this指针为空意味着该函数的func结构体内存分配失败；
    // 此处代码必须调用EXIT返回，FUNK不提供同意的报告内存分配错误的机制，
    // 开发者自己通过参数传递的自己选择的内存错误返回值
    EXIT(); 
  }
  ...
  ...
  // 这里是代码部分，使用EXIT()退出，使用YIELD()交出CPU资源；
  ...
  ...
}
```

一个例子：
```C
Continuation* add(Continuation* co,
    int a, int b, int * ret)
{
  VAR_BEGIN
  struct timespec start;
  struct timespec now;
  VAR_END

  if (!this) { *ret = 1; EXIT(); }

  clock_gettime(CLOCK_REALTIME_COARSE, &this->start);

  while(1)
  {
    clock_gettime(CLOCK_REALTIME, &this->now);
    if ((this->now.tv_sec - this->start.tv_sec) > 1)
    {
      break;
    }
    YIELD();
  }

  *ret = a + b;
  EXIT();
}
```


功能约定：

1. 第一次调用；如果co为NULL；则FUNK函数应该malloc一个函数需要使用的结构体；且在函数完成时销毁；（由宏自动完成）
2. 在任何时候如果co不为NULL；它都是FUNK函数的结构体指针，调用者负责保证这一点；FUNK函数需自己cast指针类型使用；（由宏自动完成）
4. FUNK函数返回自己的结构体指针，表示函数尚未完成，需要继续调用；
5. FUNK函数返回NULL，表示函数完成，成功或者失败，包括首次调用可能的内存分配失败；失败原因和返回值由FUNK函数自己在参数列表中实现，FUNK函数框架不提供该定义；

# FUNK函数的形式
3. FUNK函数体内部使用了this变量名，是FUNK函数结构体指针；不可以有其他同名变量；
FUNK函数没有
```C
Continuation* add(Continuation* co, int a, int b, int * ret)
{
  VAR_BEGIN
  struct timespec start;
  struct timespec now;
  VAR_END

  if (!this) { *ret = 1; EXIT; }
  clock_gettime(CLOCK_REALTIME_COARSE,
      &this->start);

  INIT_END

  clock_gettime(CLOCK_REALTIME,
      &this->now);
  if ((this->now.tv_sec -
      this->start.tv_sec) > 1) {
    *ret = a + b;
    EXIT;   }

  YIELD;
}
```



### Continuation结构

Continuation结构必须在每个FUNK函数结构体中内嵌且位于第一个成员位置；相当于所有FUNK函数的“基类”。

ep用于保存执行地址，entry point的意思；

malloc用于表示该FUNK函数结构体是分配在堆上的，在FUNK函数完成或取消时需要回收内存；

```C
typedef struct
{
  void* ep;             /** entry point **/
  int malloc;           /** 1 for malloced, 0 for stack/static **/
} Continuation;
```

### FUNK函数结构体

每个FUNK函数需要定义一个对应的结构体，用于保存函数Yield之后需具有持久性的状态数据；

第一个成员必须为Continuation结构体，成员名称必须为co；推荐结构体类型名称为`funcname_data`的形式，但这不是必须的；

```C
typedef struct
{
  Continuation co;
  struct timespec start;
  struct timespec now;
} add_data;
```



### 第一个例子

`_add`函数，代码中没有使用宏定义简化代码形式；该函数没有调用其他FUNK函数；

```C
typedef struct
{
  Continuation co;  // **Continuation结构成员，名称必须为co**
  struct timespec start;
  struct timespec now;
} _add_data;

Continuation* _add(Continuation* co, int a, int b, int * ret)
{
  // 强制cast指针类型
  _add_data * this = (_add_data *) co;

  if (this == 0)
  {
    // 如果指针为空，动态创建一个结构体
    this = malloc(sizeof(_add_data));
    if (this == 0)
    {
      // 在这里书写内存分配的错误处理代码，例如设置*ret返回-1
      /* process mem error */
      /* for example: *ret = -1 */
      return 0;
    }
    memset(this, 0, sizeof(*this)); //重要，这可以设置this->co.ep为0
    this->co.malloc = 1;  //重要，标记该结构体为动态分配的
  }

  // 这行代码首次调用会继续执行，因为this->co.ep估值为0，之后会跳转
  if (this->co.ep) goto *this->co.ep;

  // 在这里书写仅首次调用的代码
  // put first time init code here
  clock_gettime(CLOCK_REALTIME_COARSE, &this->start);

  // 如果象这个例子一样，内部不调用其他FUNK函数，需要显式用代码强制下次函数进入时跳入下一行执行；
  this->co.ep = &&INITED;

  INITED: clock_gettime(CLOCK_REALTIME, &this->now);

  if ((this->now.tv_sec - this->start.tv_sec) > 1)
  {
    *ret = a + b;
    // put clean up code here if needed
    // 函数即将退出，如果有其他需要Clean的工作，代码写在这里
    if (this->co.malloc)
    {
      free(this); // 如果是malloc分配的内存，回收它
    }
    else
    {
      this->co.ep = 0; // 否则需要设置this->co.ep为0，该结构体之后可以重新使用；
    }
    return 0; // 返回0表示函数完成
  }

  return (Continuation*)this; // 返回指针表示Yield
}
```

使用FUNK定义的宏可以大大简化上述代码，结果如下：

```C
Continuation* add(Continuation* co, int a, int b, int * ret)
{
  HEAD_BEGIN(add_data, co) // 这个宏的参数为 
                           // 1 函数对应的结构体类型 
                           // 2 第一个Continuation*类型的参数名称
  // put mem error code here // 这里可以添加内存分配失败时的处理代码
                             // 宏定义中有do {} while (0)保护这段代码
  HEAD_END                 // 必须于HEAD_BEGIN配对使用

  // put first time init code here
  clock_gettime(CLOCK_REALTIME_COARSE, &this->start);

  this->co.ep = &&INITED;

  INITED: clock_gettime(CLOCK_REALTIME, &this->now);

  if ((this->now.tv_sec - this->start.tv_sec) > 1)
  {
    *ret = a + b;
    // put clean up code here if needed
    EXIT; // 封装了内存回收和co.ep重置的代码；
  }
  YIELD; 
}
```

### 第二个例子

```C
typedef struct
{
  Continuation co;
  Continuation* sub;  // 用于保存子FUNK函数结构体指针，必须是Persistent的；
                      // 如果使用动态内存，无论调用多少个子FUNK函数，一个指针就够了
                      // 但如果是静态分配，需要为每个子FUNK函数创建一个成员
                      // 取决于设计需要
  int sum;
} _sum_data;

Continuation * _sum(Continuation * co, int a, int b, int c, int * ret)
{
  _sum_data * this = (_sum_data *) co;
  if (this == 0)
  {
    this = malloc(sizeof(_sum_data));
    if (this == 0)
    {
      do
      {
        // put error code here
      } while (0);
      return 0;
    }
    memset(this, 0, sizeof(*this));
    this->co.malloc = 1;
  }
  if (this->co.ep)
    goto *this->co.ep;

  // 这是调用子FUNK函数时遇到Yield返回时的处理，在this->co.ep中保存
  // 当前代码执行位置。下次调用时可以跳转
  ENTRY1: if ((this->sub = add(this->sub, a, b, &this->sum)))
  {
    this->co.ep = &&ENTRY1;
    return (Continuation*) this;
  }

  // 同上
  ENTRY2: if ((this->sub = add(this->sub, this->sum, c, ret)))
  {
    this->co.ep = &&ENTRY2;
    return (Continuation*) this;
  }

  if (this->co.malloc)
  {
    free(this);
  }
  else
  {
    this->co.ep = 0;
  }
  return 0;
}
```

同样的，如果使用FUNK宏这个函数形式也可以大大简化：

```C
Continuation * sum(Continuation * co, int a, int b, int c, int * ret)
{
  HEAD_BEGIN(sum_data, co)
  // put mem error code here
  HEAD_END
  // put first time init code here
  CALL_FUNK(sub, add, a, b, &this->sum);
  CALL_FUNK(sub, add, this->sum, c, ret);

  EXIT;
}
```

### 用例

这是动态分配内存的代码用例，只需临时声明一个Continuation指针初始化为0即可；sum和add都会自己创建结构体并在完成后销毁；

```C
  Continuation* co = 0;
  while ((co = sum(co, 1, 2, 4, &ret)))
  {
    sleep(1);
    printf("wake up\n");
  }
  printf("sum 1, 2, 4 is %d\n", ret);
```

这是静态分配FUNK函数对象的使用方法；在栈上分配也是类似的方式。

```C
add_data add_d;
sum_data sum_d =
{ .sub = (Continuation*) &add_d, };

void main()
{
  /** Second example, use static FUNK object **/
  while ((co = sum((Continuation*) &sum_d, 1, 3, 5, &ret)))
  {
    sleep(1);
    printf("wake up\n");
  }
  printf("sum 1, 3, 5 is %d\n", ret);
}
```

### FAQ：

1. 为什么不使用两个函数，一个用于初始化参数另一个用于后续执行？

一个函数书写快捷；只写一个函数的一个副作用是编译器可能会在再次调用时产生参数压栈指令；解决这个问题的办法是强制编译器进行Single Compilation Unit编译，充分优化；实现SCU的最简单办法是手写一个Makefile，只调用一次gcc编译命令，在MCU上这是可行的。

2. 为什么不用函数内嵌的结构体？

如果不会静态分配FUNK对象或者在栈上分配FUNK对象，这样做是可能的，而且代码更紧凑一些；但是如果需要静态分配就不可能了。写在函数体内的结构定义外部是不可见的。

使用动态方法在内存充裕时是推荐的，毕竟对MCU的状态机而言，同时运行的FUNK数量不会很多；但这个决策还是需要实际写了测试了再说。

3. 下一步的开发计划？

先用FUNK实际写一些代码试试；另外FUNK目前没有取消的机制；而FUNK对Continuation结构体的约定是，如果ep不为0这个FUNK是运行中，在顶层状态机出现事件抛弃当前FUNK栈时，需要有一个重置所有FUNK的方式，而且需要回收内存。
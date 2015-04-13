## Continuation结构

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

## FUNK函数结构体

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

## FUNK函数形式：

```C
Continuation* func_name(Continuation* co,...)
```

0. func_name是FUNK函数的名称；
1. 返回类型必须为Continuation结构体指针；
2. 第一个参数必须为Continuation结构体指针；

功能约定：

1. 第一次调用；如果co为NULL；则FUNK函数应该malloc一个函数需要使用的结构体；且在函数完成时销毁；
2. 第一次调用，如果co不为NULL；则FUNK函数在完成时不得销毁该结构体；它有可能分配在栈上或者是静态分配的；
3. 在任何时候如果co不为NULL；它都是FUNK函数的结构体指针，调用者负责保证这一点；FUNK函数需自己cast指针类型使用；
4. FUNK函数返回自己的结构体指针，表示函数尚未完成，需要继续调用；
5. FUNK函数返回NULL，表示函数完成，成功或者失败，包括首次调用可能的内存分配失败；失败原因和返回值由FUNK函数自己在参数列表中实现，FUNK函数框架不提供该定义；

一个例子，`_add`函数，代码中没有使用宏定义简化代码形式；该函数没有调用其他FUNK函数；

```C
typedef struct
{
  Continuation co;
  struct timespec start;
  struct timespec now;
} _add_data;

Continuation* _add(Continuation* co, int a, int b, int * ret)
{
  _add_data * this = (_add_data *) co;

  if (this == 0)
  {
    this = malloc(sizeof(_add_data));
    if (this == 0)
    {
      /* process mem error */
      /* for example: *ret = -1 */
      return 0;
    }
    memset(this, 0, sizeof(*this));
    this->co.malloc = 1;
  }

  if (this->co.ep)
    goto *this->co.ep;

  // put first time init code here
  clock_gettime(CLOCK_REALTIME_COARSE, &this->start);

  this->co.ep = &&INITED;

  INITED: clock_gettime(CLOCK_REALTIME, &this->now);

  if ((this->now.tv_sec - this->start.tv_sec) > 1)
  {
    *ret = a + b;
    // put clean up code here if needed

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

  return (Continuation*)this;
}
```

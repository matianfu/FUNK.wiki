0.08版本的规划是加入Event处理能力。

一个完全展开的例子如下：

```c
struct Continuation;

typedef struct Continuation* (*FUNK_HANDLER)(struct Continuation* co, void * e);

typedef struct Continuation {
  FUNK_HANDLER handle;
  void* ep;                   /** entry point **/
} Continuation;

Continuation* add2(Continuation* co, int a, int b, int * ret)
{
  struct _funk_data
  {
    Continuation co;
    struct timespec now;
    struct timespec start;
  } * this = (struct _funk_data *)co;

  struct Continuation* Handle(Continuation* co, void* e)
  {
    struct _funk_data * this = (struct _funk_data *)co;
    if (!this)
    {
      // first time allocation error
      return 0;
    }
    else if (!e)
    {
      // destroy
      free(this);
      return 0;
    }

    // do custom logic
    return this;
  }

  if (this) {
    if (this->co.ep) goto *this->co.ep;
    return Handle((Continuation *)this, 0);
  }
  this = malloc(sizeof(*this));
  if (!this) return Handle(0, 0);

  memset(this, 0, sizeof(*this));
  this->co.ep = 0;
  this->co.handle = Handle;

  clock_gettime(CLOCK_REALTIME, &this->start);
  while(1)
  {
    clock_gettime(CLOCK_REALTIME, &this->now);
    if ((this->now.tv_sec - this->start.tv_sec) > 1)
      break;
    YIELD();
  }
  *ret = a + b;

  EXIT();
}
```

利用GCC扩展nested function，写一个handler函数在内部；

handler的原型和FUNK原型很象，不同之处是：

1. handler有统一原型，可以外部调用；
2. handler有两个参数，一个仍然是FUNK对象指针，另一个目前设计为void*的任意类型，e代表event；

handler参数约定如下：
1. 如果FUNK对象指针为空，意味着首次创建内存分配失败；必须返回0，可以使用FUNK函数的参数列表；
2. 如果FUNK对象不为空，但是事件指针为空，意味着析构过程；必须返回0，必须回收FUNK对象内存；
FUNK can be implemented in C++11 lambda/closure.

It doesn't look much cleaner than that of C Macro version, but it eliminates the `this->` for accessing persistent variables.

The following code compiles and works as expected on STM32, using GNU ARM Toolchain, GCC version 4.9.

```C
#include <iostream>
#include <functional>
#include <cstdarg>
#include "stm32f4xx_hal.h"

using namespace std;

#define CONCAT01(a, b)                      a##b
#define CONCAT02(a, b)                      CONCAT01(a, b)
#define yield                               \
  do {                                      \
    CONCAT02(ENTRY, __LINE__):              \
    if (EP == && CONCAT02(ENTRY, __LINE__)) \
      EP = 0;                               \
    else                                    \
    {                                       \
      EP = && CONCAT02(ENTRY, __LINE__);    \
      return true;                          \
    }                                       \
  } while (0)

#define exit                                \
  do { return false; } while (0)

typedef std::function<bool(int)> coroutine;

coroutine add(int a, int b, int * ret)
{
  void* EP = 0;
  uint32_t start = HAL_GetTick();

  if (a < 0 || b < 0) return NULL;

  return [=](int sig) mutable -> bool
  {
    uint32_t now;

    if (sig) exit;
    if (EP) goto *EP;

    while(1)
    {
      now = HAL_GetTick();
      if (now - start > 2000) break;
      yield;
    }
    * ret = a + b;
    exit;
  };
}

coroutine sum(int a, int b, int c, int * ret)
{
  void* EP = 0;
  int tmp = 0;
  coroutine co;

  if (a < 0 || b < 0 || c < 0) return NULL;

  return [=] (int sig) mutable -> bool
  {
    if (sig && co != NULL) return co(sig);
    if (EP) goto *EP;

    co = add(a, b, &tmp);
    while(co(0)) yield;

    co = add(tmp, c, ret);
    while(co(0)) yield;

    return false;
  };
}

int state = 0;
int finished = 0;
int ret = 0;

coroutine co = NULL;

// timer
uint32_t start = 0;

extern "C"
{
void test_closure();
}

void test_closure()
{
  if (state == 0)
  {
    co = sum(1, 2, 3, &ret);
    state = 1;
  }
  else if (state == 1)
  {
    if (co(0)) return;
    cout << "sum is " << ret << NEW_LINE;

    start = HAL_GetTick();
    co = sum(4, 5, 6, &ret);
    state = 2;
  }
  else if (state == 2)
  {
    // change timeout value to see if
    // procedure are cancelled or success
    if (HAL_GetTick() - start > 3000)
    {
      co(1);
      cout << "sum operation cancelled " << ret << NEW_LINE;
      state = 0;
      return;
    }
    else if (co(0))
      return;

    cout << "sum is " << ret << NEW_LINE;
    state = 0;
  }
}

```
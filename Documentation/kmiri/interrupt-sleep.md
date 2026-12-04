# Linux 内核中的中断与睡眠

## 基本原则

Linux 内核区分进程上下文与中断等原子上下文。进程上下文可以在条件不满足时睡眠，让出 CPU，之后由事件唤醒；硬中断处理程序、软中断等原子上下文不能睡眠。持有自旋锁、关闭中断或处于其他原子区间时，也不能调用可能阻塞的操作。

驱动通常让硬中断处理程序只做必要的快速工作，例如确认中断来源、读取必要状态、清除设备中断标志。较长或可能阻塞的工作交给合适的延后机制：线程化中断和工作队列运行在内核线程上下文，可执行允许睡眠的操作；软中断等机制仍处于原子上下文，不能睡眠。

典型的等待流程是：进程上下文检查条件；条件尚未满足时，把任务放到等待队列并睡眠；中断处理程序更新状态并唤醒任务；任务恢复运行后再次检查条件。唤醒只是提示条件可能已变化，不保证资源仍可用，因此等待通常要循环检查条件。

## 运行时检测

内核通过 API 约定、调试断言和锁依赖检查帮助发现上下文错误，但通常没有给每个函数都定义编译器强制执行的“可睡眠”类型。

启用 `CONFIG_DEBUG_ATOMIC_SLEEP` 后，`might_sleep()` 等检查可在不允许睡眠的上下文中报告警告和调用栈。实现定义可见 `include/linux/kernel.h`，检查逻辑位于 `kernel/sched/core.c`。检查只覆盖实际运行到的检查点；没有警告不能证明所有代码路径都安全。

`CONFIG_PROVE_LOCKING` 等配置会启用 lockdep 的锁依赖检查，可帮助发现锁顺序死锁及锁使用错误。它也不能证明所有路径都没有睡眠上下文问题。

## 常用标注与示例

### `might_sleep()`：此处可能睡眠

把它放在可能阻塞的函数入口，可以在调试配置下检查调用者是否处于允许睡眠的上下文：

```c
static int read_device_data(struct device *dev)
{
	might_sleep();

	mutex_lock(&dev->lock);
	/* 等待或读取数据 */
	mutex_unlock(&dev->lock);
	return 0;
}
```

若只有特定条件下可能阻塞，可使用 `might_sleep_if(condition)`。很多等待类接口本身也会调用 `might_sleep()`。这些是运行时检查点，不是编译器强制执行的函数属性。

### `cant_sleep()`：此处要求不可睡眠

在要求保持原子性的代码入口可以加 `cant_sleep()`，帮助发现意外进入可睡眠上下文的调用：

```c
static irqreturn_t device_irq(int irq, void *data)
{
	cant_sleep();

	/* 快速处理中断状态 */
	return IRQ_HANDLED;
}
```

它是调试辅助，不会禁止函数后续代码睡眠；仍需确保调用链不使用可阻塞接口。

### 锁约束标注：`lockdep_assert_held()` 和 `__must_hold()`

锁标注表达函数对锁的前提或效果，不直接声明函数能否睡眠：

```c
static void update_state(struct device *dev)
{
	lockdep_assert_held(&dev->state_lock);
	/* 依赖调用者已经持有 state_lock */
}

void update_state(struct device *dev) __must_hold(&dev->state_lock);
```

相关注解还包括 `__must_not_hold()`、`__acquires()` 和 `__releases()`。声明可供锁上下文分析使用；`lockdep_assert_held()` 则可在启用 lockdep 时检查运行时锁状态。

### `GFP_KERNEL` 和 `GFP_ATOMIC`：分配时选择上下文约束

分配标志也会体现调用上下文：

```c
buf = kmalloc(size, GFP_KERNEL); /* 允许直接回收，可能睡眠 */
buf = kmalloc(size, GFP_ATOMIC); /* 不睡眠，适用于原子上下文 */
```

这不是函数注解，而是传给分配器的约束。选用 `GFP_ATOMIC` 只保证这次分配不会睡眠，不能使调用路径上的其他阻塞操作变得安全。

## 实践建议

- 把可能睡眠的工作放在进程上下文、线程化中断或工作队列中。
- 可能阻塞的公共函数可在入口处调用 `might_sleep()`；要求原子性的代码可用 `cant_sleep()` 作为调试断言。
- 用 `mutex`、等待队列和 completion 等机制处理可睡眠路径；在中断等原子上下文中使用适合该上下文的自旋锁和原子操作。
- 检查分配标志及所调用函数的上下文要求。`GFP_KERNEL` 和阻塞 API 不能随意用于中断处理程序或持有自旋锁的路径。
- 将运行时告警视为发现问题的手段，而不是安全证明；还要审查调用链和所有可能路径。

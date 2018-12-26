如果任务无法用一个简单的函数来表达或者任务的结果可能来自多个不同的地方，我们就需要借助另外一种处理std::future的方法，即std::promise显式的设置值。
一个典型的例子：数据等待线程阻塞于某个future， 数据提供线程通过std::promise设置需要的数据使得future ready，从而数据等待线程被唤醒，读出promise设置的值。

如果多个线程访问同一个std::future,可能会导致竞争和不确定的行为，而且只有其中一个线程能得到结果，因为std::future调用get()之后就没有值可以返回了。这种情况下可以使用std::shared_future, 每个线程拥有一份std::shared_future的拷贝。
std::future只能move不能copy，std::shared_future是可以copy的。

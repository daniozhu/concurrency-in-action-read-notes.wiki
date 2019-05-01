std::lock_guard和std::unique_lock都可以实现RAII风格的机制，即构造函数lock，析构函数unlock。
std::lock_guard比std::unique_lock更轻量级，它只提供构造和析构函数，std::unique_lock更为灵活但是开销也相应要大，它提供多种方法：
try_lock, try_lock_until，延时锁std::unique_lock<std::mutex> lock1(from.m, std::defer_lock)等等。
std::lock_guard不可以复制，std::unique_lock不可复制但是可移动(move)。
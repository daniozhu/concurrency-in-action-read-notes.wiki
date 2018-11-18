如果某个动作需要lock多个不同的mutex， 有可能会导致死锁, 例如在f1中， m1被锁住之后，尝试去锁定m2的时候，m2可能已经在f2被锁住了，并且继续尝试去锁m1， 但是m1已经在f1被锁了，由此形成死锁。
<pre><code>
void f1()
{
  m1.lock();
  m2.lock();
...
}

void f2()
{
   m2.lock();
   m1.lock();
...
}
</code></pre>
如果我们能保证m1， m2被锁的顺序相同，那么死锁就不会发生。
当然标准库提供了 std::lock(m1, m2...)来保证多个mutex被锁住， 如果在锁其中某个的时候发生异常，那么前面被锁的mutex会被自动释放，所以它提供了一种all-or-nothing的语义.

下面提供了一种std::lock常用的方式, lock1, lock2的引入是为了更好的管理m1, m2，在构造的时候adopt_lock表示m1, m2已经lock了, 只adopt其ownership不需要调用其lock函数, 在lock1, lock2析构的时候会调用m1, m2的unlock，这样不管是在f1中有异常发生，或者return都能确保m1，m2被unlock。
<pre><code>
void f1()
{
   std::lock(m1, m2);
   std::lock_guard<std::mutex> lock1(m1, std::adopt_lock);
   std::lock_guard<std::mutex> lock2(m2, std::adopt_lock);
   ...
}
</code></pre>
或者可以利用unique_lock的defer lock特性,先构造两个unique_lock但不lock，然后同时传入std::lock让其去调用两个unique_lock的lock方法，这样也可以保证m1， m2始终能被正确unlock。
<pre><code>
void f2()：：
{
   std::unique_lock<std::mutex> lock_a(m1, std::defer_lock);
   std::unique_lock<std::mutex> lock_b(m2, std::defer_lock);

   // std::unique_lock has the 3 members functions that std::lock required
   // i.e. lock, unlock, try_lock.
   std::lock(lock_a, lock_b);
   
  //more other logics
}
</code></pre>
如果我们不能同时lock m1， m2，那也要确保在所有的线程中，它们被lock的次序相同，这样才能避免死锁, 例如， 所有的线程必须先lock m1，然后lock m2。如何让这个次序变得有意义，我们可以定义lock层次结构（lock hierarchey），相当于将应用程序分层， 我们将m1所在的代码作为上层，层次号100，m2作为下层，层次号10。当一个线程已经lock了一个底层的mutex，再尝试去lock一个上层的mutex时会失败。

下面是一个简单的hierarchy lock的例子：

注意static thread_local  int s_this_thread_current_layerNum; 它在HierarchyLock class中申明为一个线程相关的静态变量，这个变量在不同的线程中有自己独立的一份，但是因为是静态的，所以不同的HierarchyLock 实例在同一个线程中共享此变量，例如下面的g_LowLayerLock, g_TopLayerLock两个HierarchyLock 实例， 对于线程t1来说g_TopLayerLock::s_this_thread_current_layerNum 和 g_LowLayerLock::s_this_thread_current_layerNum是共享的。

<pre><code>
class HierarchyLock
{
public:
    explicit HierarchyLock(int layerNum) : m_layerNum(layerNum) 
    {}

    void CheckViolatingHierarchy() 
    {
        if (s_this_thread_current_layerNum <= m_layerNum)
        {
            printf("Hierarchy is violated!\n");
            throw std::logic_error("Hierarchy is violated!");
        }
    }

    void UpdateHierarchy()
    {
        m_previousLayerNum = s_this_thread_current_layerNum;
        s_this_thread_current_layerNum = m_layerNum;
    }

    void lock()
    {
        CheckViolatingHierarchy();
        m_mutex.lock();
        UpdateHierarchy();

        printf("hierarchy %d lock in thread %d\n", m_layerNum, std::this_thread::get_id());
    }

    void unlock()
    {
        // restore before unlock, otherwise the lock might be aquired by other thread
        // and the m_previousLayerNum gets changed.
        s_this_thread_current_layerNum = m_previousLayerNum;
        printf("hierarchy %d unlock in thread %d\n", m_layerNum, std::this_thread::get_id());
        m_mutex.unlock();
    }

    bool try_lock()
    {
        CheckViolatingHierarchy();
        if (m_mutex.try_lock())
        {
            UpdateHierarchy();
            return true;
        }

        return false;
    }

private:
    std::mutex        m_mutex;
    int                     m_layerNum;
    int                     m_previousLayerNum;

    static thread_local   int    s_this_thread_current_layerNum;
};

thread_local int HierarchyLock::s_this_thread_current_layerNum{ INT_MAX };

HierarchyLock   g_TopLayerLock(100);
HierarchyLock   g_LowLayerLock(10);

void TopLayerFunc()
{
    std::lock_guard<HierarchyLock> lk(g_TopLayerLock);
    printf("TopLayerFunc in thread %d\n", std::this_thread::get_id());
}

void LowLayerFunc()
{
    std::lock_guard<HierarchyLock> lk(g_LowLayerLock);
    printf("LowLayerFunc in thread %d\n", std::this_thread::get_id());
}

// should be OK
void ThreadTL()
{
    TopLayerFunc();
    LowLayerFunc();
}

// Violate  hierarchy? 
// NO, each func only acquire one mutex which is unlocked when return.
// 这其实不是我们所说的一个动作需要同时lock 两个不同的mutex, 每个xxxLayerFunc调用
// 需要lock不同的mutex，但不是同时，e.g. LowLayerFunc调用完成后g_LowLayerLock就被释放了.

void ThreadLT()
{
    LowLayerFunc();
    TopLayerFunc();
}

void ThreadViolate()
{
    std::lock_guard<HierarchyLock> lk(g_LowLayerLock);
    TopLayerFunc(); // to acquire higher layer lock.
}

int main()
{
    std::thread t1{ThreadTL};
    std::thread t2{ ThreadLT };
    std::thread t3{ ThreadViolate };

    if (t1.joinable()) t1.join();
    if (t2.joinable()) t2.join();
    if (t3.joinable()) t3.join();
}
输出结果在我机器上是**=t1, *=t2, the other is t3.
**hierarchy 100 lock in thread 15172**
**TopLayerFunc in thread 15172**
*hierarchy 10 lock in thread 16376*
**hierarchy 100 unlock in thread 15172**
*LowLayerFunc in thread 16376*
*hierarchy 10 unlock in thread 16376*
*hierarchy 100 lock in thread 16376*
*TopLayerFunc in thread 16376*
**hierarchy 10 lock in thread 15172**
*hierarchy 100 unlock in thread 16376*
**LowLayerFunc in thread 15172**
**hierarchy 10 unlock in thread 15172**
hierarchy 10 lock in thread 14408
Hierarchy is violated!
</code></pre>


---

#### **Thread Synchronization in Java**
Thread synchronization is a mechanism to ensure that multiple threads can access shared resources without causing data inconsistencies or race conditions. Java provides several synchronization techniques, such as `synchronized` blocks and explicit locks.

#### **Key Concepts**
1. **Monitor and Intrinsic Locks**:
   - A monitor is an internal construct that synchronizes access to an object.
   - The `synchronized` keyword in Java uses an intrinsic lock on the object to ensure mutual exclusion.

2. **Wait and Notify**:
   - `wait()`: Pauses the current thread until another thread signals it using `notify()` or `notifyAll()`.
   - `notify()`: Wakes up one waiting thread.
   - `notifyAll()`: Wakes up all waiting threads.

3. **Explicit Locks**:
   - The `ReentrantLock` class provides more flexibility compared to `synchronized`.
   - It allows fairness (first-come, first-serve) and explicit signaling using `Condition`.

#### **TrafficController Implementations**
1. **`TrafficControllerSimple`**:
   - Relies on the intrinsic lock of the object using `synchronized`.
   - Uses `wait()` to block threads when the bridge is occupied and `notifyAll()` to signal waiting threads when the bridge becomes free.

2. **`TrafficControllerFair`**:
   - Uses `ReentrantLock` with `fair=true` to ensure vehicles cross the bridge in the order they arrive.
   - A `Condition` variable manages threads waiting for the bridge to become free, providing explicit control over thread signaling.

#### **Fairness in Thread Synchronization**
- Fairness ensures that threads are served in the order they attempt to access a resource.
- In `TrafficControllerFair`, fairness is achieved by:
  - Using `ReentrantLock` with fairness enabled.
  - Blocking threads with `Condition.await()` until the bridge is free.

#### **Simulation Overview**
- Vehicles enter the bridge from the left or right, and only one vehicle is allowed on the bridge at a time.
- The GUI visualizes the behavior of the traffic controller, demonstrating the difference between the `Simple` and `Fair` implementations.

#### **Challenges**
- Handling multiple threads efficiently without causing deadlocks.
- Balancing fairness and performance in thread scheduling.

---


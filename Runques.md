Runque represents queue of items ready to be served to consumers for processing. Order in which ready items are consumed can be configured by the user. Three options are available:
1) *FIFO* - the first item made available gets served first
2) *LIFO* - the last item made available gets served first
3) *Prioroty* - available item with highest user-defined priority gets served first

`frq::make_runque_t` type alias template offers a way to configure desired runque:

```
template<typename Order,
         typename Mtm,
         typename Ty,
         typename Alloc,
         typename... Rest>
using make_runque_t = /* ... */;
```

1) `Order` defines in which order ready items are consumed. One of the following options are available: `fifo_order`, `lifo_order` and `priority_order`.
2) `Mtm` defines multithreading model. Only `coro_thread_model` is implemented.
3) `Ty` is type of items stored in runqueue
4) `Alloc` is obviously allocator used by queue itself
5) `Rest` can be used for passing additional parameters to desired runqueue type. In case of `priority_order`, it defines `LessThen` operation passed to underlying priority queue.

`Ty` parameter is not the same as user type on which forque operates. It is wrapping type that allows consumer control user’s item lifetime and way to notify forque that item has been processed so the forque can ready next related item, if available.

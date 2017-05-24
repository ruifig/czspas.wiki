# API

## Guarantees and expectations

Since czspas is inspired by Asio, and the API is somewhat similar, it provides a similar set of guarantees.

The API guarantees the following:

* Completion handlers will only be called from the thread running ```Service::run()```
	* This is the same as Asio
* Calls to ```Service::post``` and ```Service::stop``` are thread safe, but ```Service::run``` is NOT.
	* This it not the same as Asio. On Asio you can call ```io_service::run()``` from multiple threads.
	* This is an intentional design decision to keep czspas as simple as possible. It might change in the future to make ```Service``` fully thread safe.

Also, similar to Asio, the API expects the following from the user code:

* ```Socket``` and ```Acceptor``` instances are NOT thread safe.
	* This is the same as Asio.
	* Calls to any member functions should be posted with ```Service::post```.
* Is the responsability of the user code to manage the lifetime of objects used in the completion handlers (e.g: Sockets, Acceptor, buffers)
	* This is the same as Asio.
	* For example, a given ```Socket``` instance must stay alive while there are pending asynchronous operations using it.
	* A common solution to this lifetime problem is to put all the relevant objects and buffers in a class/struct and bind a shared_ptr to any completion handler that needs it. This effectively keeps the relevant objects alive for the duration of the asynchronous operation.


## Service

FILL ME

### <a name="service-post">Service::post</a>

FILL ME

### <a name="service-stop">Service::stop</a>

FILL ME

### <a name="service-run">Service::run</a>

FILL ME

### <a name="service-isstopped">Service::isStopped</a>

FILL ME

### <a name="service-reset">Service::reset</a>

FILL ME

### <a name="service-run">Service::run</a>

FILL ME

## Acceptor

FILL ME

## Socket

FILL ME

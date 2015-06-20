# Functions
Followings are the functions available in `tcp::server` and `tcp::client`.


## read
Read up to `n` bytes and store in `buf`, returning the size of data in bytes.
* `buf` is a buffer to store data.
* `n` is the maximum amount of data to be read.

~~~c++
const int
read(void* buf, const int n);
template <class T>
const int
read(T* buf, const int n);
~~~

## partial_read
Read up to `n` bytes and store in `buf`, returning the size of data in bytes. This function does not block the program. If the readout buffer is not ready, this function returns `-1`.
* `buf` is a buffer to store data.
* `n` is the maximum amount of data to be read.

~~~c++
template <class T>
const int
partial_read(T* buf, const int n);
~~~

## write
Send 'n' bytes of `data` via TCP/IP connection, returning the size of sent data in bytes.
* `data` is a buffer which contains data.
* `n` is a size of data to be sent.

~~~c++
const int
write(const void* data, const int n);
template <class T>
const int
write(const T* data, const int n);
~~~

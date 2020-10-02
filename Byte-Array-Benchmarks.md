# Motivation
The benchmarks were done to improve performance of getting values for keys via Java API of RocksDB database.
# Environment
Benchmarks were run on Windows 10 Home with Intel(R) Core(™) i7-6700K CPU with 4 cores and clock speed of 4GHz. The JVM version was as follows:

> openjdk version "11.0.8" 2020-07-14<br />
> OpenJDK Runtime Environment (build 11.0.8+10-post-Ubuntu-0ubuntu118.04.1)<br />
> OpenJDK 64-Bit Server VM (build 11.0.8+10-post-Ubuntu-0ubuntu118.04.1, mixed mode)

# Methodology
JMH Java harness was used to run the benchmarks. The benchmarks were running in SampleTime mode with a time unit set to nanosecond. There were 100 warm up iterations and 500 measurement iterations.
The process of running all the benchmarks with above settings was repeated separately 10 times, which produced 10 CSV result files. The files were processed and the results were visualized using Python script with Pandas and Matplotlib libraries.
# Implementation
There were two benchmark classes implemented: ByteArrayFromNativeBenchmark - to compare different options for writing byte arrays on native side and returning it to Java and ByteArrayToNativeBenchmark - to compare different options for passing byte array.
There is a common part of code for all the benchmarks, which mocks getting data for the returned byte array:

`std::string value = GetByteArrayInternal(key);`

The function GetByteArrayInternal() copies the first 38 bytes of the input byte array and finds the return byte array in an std::unordered_map structure. Depending on the key, one of 6 different values can be returned with sizes as follows: 10, 50, 512, 1024, 4096 or 16384 bytes.

## ByteArrayFromNativeBenchmark
This part presents performance of writing byte array data in native methods and returning it. There were 9 approaches compared, in each of them key is passed as Java byte array (byte[]) and read using JNI function GetByteArrayRegion unless otherwise stated:

* **basicGetByteArray** - Java byte array for value is allocated and written using JNI functions: NewByteArray and SetByteArrayRegion
* **preallocatedGetByteArray** - byte array for value is allocated in Java and then passed to native method for writing using SetByteArrayRegion JNI function
* **bufferGetByteArray** - ByteBuffer is instantiated in native method, its array() method is called to get its underlying byte array, finally GetPrimitiveArrayCritical and memcpy is used to write
* **directBufferGetByteArray** - direct ByteBuffer is instantiated with value using JNI function NewDirectByteBuffer and returned
* **directKeyAndValueBuffersPreallocatedGetByteArray** - there is a direct ByteBuffer allocated for key and a direct ByteBuffer allocated for value on Java side; in native method GetDirectBufferAddress JNI function is used to get native pointer to array and memcpy is used to write to it
* **directValueBufferOnlyPreallocatedGetByteArray** - there is a direct ByteBuffer allocated for value on Java side; in native method GetDirectBufferAddress JNI function is used to get native pointer to array and memcpy is used to write to it
* **bufferValueOnlyPreallocatedGetByteArray** -  there is a ByteBuffer allocated for value on Java side; in native method ByteArray.array() is called to get underlying byte array and then GetPrimitiveArrayCritical and memcpy are called to write to it 
* **preallocatedGetByteArrayWithGetPrimitiveArrayCritical** - similar to preallocatedGetByteArray, but GetPrimitiveArrayCritical and memcpy are used for writing
* **unsafeAllocatedGetByteArray** - byte array is allocated using sun.misc.Unsafe class in Java, then the memory address is passed to native method as long primitive data type

## ByteArrayToNativeBenchmark
This part presents the performance of passing byte array data to native method for reading. There were 6 approaches compared, in each of them value is written to Java byte array, which is allocated in native method via JNI:
* **passKeyAsByteArray** - Java byte array is passed to native method
* **passKeyAsByteArrayCritical** - Java byte array is passed to native method and read using GetPrimitiveArrayCritical JNI function
* **passKeyAsDirectByteBuffer** - direct ByteBuffer is passed to native method for reading
* **passKeyAsDirectByteBufferWithAllocate** - direct ByteBuffer is allocated in Java and passed to native method for reading
* **passKeyAsUnsafe** - byte buffer is passed as address to off-heap memory allocated with sun.misc.Unsafe outside of the benchmark
* **passKeyAsUnsafeWithAllocate** - byte buffer is allocated using sun.misc.Unsafe and passed as address to memory

# Results

## ByteArrayFromNativeBenchmark

### Byte array with 10 bytes

[[images/ByteArrayFromNativeBenchmark/fig10.png]]
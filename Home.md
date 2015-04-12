## What is win32-nio ?

The win32-nio library provides a Ruby interface to native Windows functions for the IO.read and IO.readlines methods. While the interface is similar to the core MRI methods, the underlying implementation is quite different. In addition, the win32-nio methods accept blocks that act as callbacks, as well as Win32::Event objects that become signaled, upon completion of the method.

## Why use win32-nio ?

The win32-nio library offers a couple of advantages over Ruby's regular IO methods.

#### Speed

In my tests, the NIO.read method is about 5x faster than the IO.read method. The difference between NIO.readlines and IO.readlines was not nearly as dramatic, but I still see about a 25% performance increase.

#### Events and Callbacks

If you have the win32-event gem installed you can attach Win32::Event objects to the NIO.read and NIO.readlines calls. The event object will be signaled once the read operation is complete.

    require 'win32/nio'
    require 'win32/event'

    event = Win32::Event.new
    read  = Win32::NIO.read(file, nil, nil, event)
    p event.signaled? # => true

You can also include a block to the NIO.read or NIO.readlines methods, which acts as a callback when the read operation is complete.

    require 'win32/nio'
    read = Win32::NIO.read(file){ puts "Finished!" }
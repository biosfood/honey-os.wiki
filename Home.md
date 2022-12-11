# Honey-os

This is the wiki page for honey-os

## primary design principles

Honey-os is designed to be as easy to understand as possible and give applications lots of flexibility. Primarily, the main goal consists of user mode programs as easy as possible.

To implement a micro-kernel-like approach, I decided to have (nearly) all subsystems and drivers be individual programs. To let these programs interact with each other, there is a 'request system'. This request system allows certain services to call methods located in other services.

## system calls

all system calls used for communication with the kernel are initialized using the  [sysenter](https://c9x.me/x86/html/file_module_x86_id_313.html) x86 instruction. There are a total of 4 parameters which can be passed to the system call handler in the kernel and these parameters will then be used to pass data to the handler.  Information about the system call is communicated using the cpu according to the following table:

| Register | Useage | description |
| --- | --- | --- |
| STACK | return address | before calling _sysenter_ push the value EIP should take when the system call is completed and the task can be resumed. (the last thing the kernel does is call the _ret_ instruction) |
| EAX | syscall function | the numeric function id of the system call. This value serves as an index for different handlers for different system calls in the kernel |
| EBX | parameter 0 | the first parameter the system call handler will receive |
| ECX | parameter 1 | the second parameter the system call handler will receive |
| EDX | parameter 2 | the third parameter the system call handler will receive | 
| ESI | parameter 3 | the fourth parameter the system call handler will receive |
| EDI | return stack | the value ESP should take before returning from the system call. Keep in mind the return address should be on top of this return stack value. |

When returning to the service from the system call, the kernel will set _EAX_ to an appropriate return value.

### System call functions

There are several different system call functions which are differentiated using the EAX (syscall function) register when calling _sysenter_.

#### Function 0: exit task

System call function 0 is used internally in the kernel to signal a task exiting successfully.

#### Function 1: Install provider function

| parameter | name | description |
| --- | --- | --- |
| 0 | Function name | The string Id of the intended name of the new function |
| 1 | Function address | the virtual address (of the calling service) of the function's entry point |
| return value | function id | the id of the installed function which can be used to call this function using the [__request system call__](#Function 2: Request system call) |

The __Install provider__ system call lets a service install a new public function. This function can be called from any other service using the __request system call__.

#### Function 2: Request system call

| parameter | name | description |
| --- | --- | --- |
| 0 | target service | the service id of the targeted service |
| 1 | target function | the function id of the requested function |
| 2 | parameter 0 | the first parameter passed to the handler function of the request |
| 3 | parameter 1 | the second parameter passed to the handler function of the request |

The __Request system call__ will call a public function of a certain target service with 2 custom parameters. The call will only be resumed whenever the request has finished processing and a result is available.

#### Function 3: IO in system call

| parameter | name | description |
| --- | --- | --- |
| 0 | port | the targeted IO port |
| 1 | size | the targeted IO port width |

The __IO in system call__ lets services access the normally hidden function _in_ which uses the IO-port of the processor to communicate with external equipment. The size determines the operator width of this operation and must be either 1, 2 or 4 depending on the intended result and represents the number of bytes read. Other values will be treated as invalid and will not call any _in_-instruction. The result of this operation will be the return value of the system call.

#### Function 4: IO out system call

| parameter | name | description |
| --- | --- | --- |
| 0 | port | the targeted IO port |
| 1 | size | the targeted IO port width |

The __IO out system call__ lets services access the normally hidden function _out_ which uses the IO-port of the processor to communicate with external equipment. The size determines the operator width of this operation and must be either 1, 2 or 4 depending on the intended result and represents the number of bytes written. Other values will be treated as invalid and will not call any _out_-instruction.

#### Function 5: Load program from initrd system call

| parameter | name | description |
| --- | --- | --- |
| 0 | program name  | a string ID describing the program name to be loaded |

The __Load program from initrd system call__ fetches a ELF file from the initial ramdisk, prepares its content as a new service and calls its main / initialize function. Whenever this system call is called, the _loadInitrd_ kernel event will also be fired.

#### Function 5: Retrieve Service ID system call

| parameter | name | description |
| --- | --- | --- |
| 0 | service name  | a string ID pointing to the service's name |

The __Retrieve Service ID system call__ searches the list of installed services and returns its id (its index) to be used in cunjunction with other system calls to uniquely identify a service.

#### Function 6: Retrieve Service function ID system call

| parameter | name | description |
| --- | --- | --- |
| 0 | service ID  | the target service's service Id, obtained through a [Retrieve Service ID system call](#Function 5: Retrieve Service ID system call) |
| 1 | function name | a string id pointing to the name of the function to be searched for |

The __Retrieve Service function ID system call__ searches the list of registered functions of the service identified by the _service ID_-Parameter and returns the corresponding id of the function matching the function name.

#### Function 7: Subscribe to interrrupt system call

__This function is soon to be deprecated to be replaced by events fired by the kernel__

| parameter | name | description |
| --- | --- | --- |
| 0 | interrupt number | a index in the range (0 - 255) describing the interrupt to be subscribed to |
| 1 | handler function | a pointer to the handler function (virtual address of calling service) |

The __Subscribe to interrrupt system call__ adds a subscription to an interrupt described by the _interrupt number_ parameter. Whenever the specified interrupt is triggered, all subscriptions shall be added to the processing queue by the kernel.

#### Function 8: Create event system call

| parameter | name | description |
| --- | --- | --- |
| 0 | event name | a string ID describing the event |

The __Create event system call__ registers a new event for the calling service, described by its event name. Using a [Fire event system call](#Fire event system call), all functions subscribed to this event using the [Subscribe event system call](#Function 11: Subscribe event system call) will be called.

#### Function 9: Retrieve event ID system call

| parameter | name | description |
| --- | --- | --- |
| 0 | target service ID | the service ID of the service which provides the event |
| 1 | event name | a string Id containing the service name to be retrieved |

The __Retrieve event ID system call__ searches the events the targeted service has already registered using a [Create event system call](#Function 8: Create event system call) and returns the resulting event's ID.

#### Function 10: Fire event system call

| parameter | name | description |
| --- | --- | --- |
| 0 | event id | the id of the event returned by a [Create event system call](#Function 8: Create event system call) |

The __Fire event system call__ calls all handlers that have previously been installed using a [Subscribe event system call](#Function 11: Subscribe event system call) associated with the calling service.

#### Function 11: Subscribe event system call

| parameter | name | description |
| --- | --- | --- |
| 0 | service ID | the id of the service providing the event, if 0: reference kernel events |
| 1 | event id | the id of the targeted event |
| 2 | handler | a pointer to the handling function for the event |

The __Subscribe event system call__ adds a new handler to the list of subscriptions of a certain event which will be fired by a certain service.

#### Function 12: Get service id system call

| parameter | name | description |
| --- | --- | --- |
| 0 | service name | a string ID for the service |

The __Get service id system call__ returns the ID of a requested service given its name.

#### Function 13: Insert string system call

| parameter | name | description |
| --- | --- | --- |
| 0 | string | a pointer to a null-terminated string in the service's virtual memory |

The __Insert string system call__ copies a string pointed to by the caller into the kernel's memory and returns the determined string ID.

#### Function 14: Read string length system call

| parameter | name | description |
| --- | --- | --- |
| 0 | string ID | a string ID of the string whose length is desired |

The __Read string length system call__ retrieves a string given its ID from the kernel string map and returns its length.

#### Function 15: Read string system call

| parameter | name | description |
| --- | --- | --- |
| 0 | string ID | a string ID of the string whose length is desired |
| 1 | data | a pointer to the desired location where the string data should be transferred |

The __Read string system call__ retrieves a string by its string ID from the string map and copies it into the _data_-field for the calling service.

#### Function 16: Discard string system call

| parameter | name | description |
| --- | --- | --- |
| 0 | string ID | the ID of the string which should be discarded |

The __Discard string system call__ purges the desired string from the kernel string map and frees its associated memory.

#### Function 17: Request memory system call

| parameter | name | description |
| --- | --- | --- |
| 0 | page count | the number of 4096-byte pages requested |
| 1 | target address | the preferred address of the memory in the service's virtual memory, a free slot will be chosen if this field is 0 |
| 2 | physical address | the preferred physical address of the allocated memory, a free slot will be chosen if this field is 0 | 

The __Request memory system call__ reserves _page count_ physical pages for a service and maps it to a _target address_. The new virtual address of the allocated memory will be returned.

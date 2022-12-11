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

### System call functions

There are several different system call functions which are differentiated using the EAX (syscall function) register when calling _sysenter_.

#### Function 0: exit task

System call function 0 is used internally in the kernel to signal a task exiting successfully.

#### Function 1: Install provider function

| parameter | name | description |
| --- | --- | --- |
| 0 | Function name | The string Id of the intended name of the new function |

# Honey-os

This is the wiki page for honey-os

## primary design principles

Honey-os is designed to be as easy to understand as possible and give applications lots of flexibility. Primarily, the main goal consists of user mode programs as easy as possible.

To implement a micro-kernel-like approach, I decided to have (nearly) all subsystems and drivers be individual programs. To let these programs interact with each other, there is a 'request system'. This request system allows certain services to call methods located in other services.

## system calls

all system calls used for communication with the kernel are initialized using the  [sysenter](https://c9x.me/x86/html/file_module_x86_id_313.html) x86 instruction.  Information about the intended effect of the caller is communicated using the cpu registers like this:

| Register | Useage | description |
| --- | --- | --- |
| EAX | return address | this is the value EIP will take when the system call is completed and the task can be resumed. |

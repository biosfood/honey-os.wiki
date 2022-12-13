# The service model

Honey OS is based on a microkernel architecture. Any functionality will be given through user mode programs. A user mode program is known as a service, where one ELF file, after being loaded and initialized equates to a service. Inside of the kernel, the following attributes exist for each service:

| name | type | description |
| --- | --- | --- |
| paging info | Paging Info | the paging information for the service. |
| name | String | the service's name (mapped in kernel space) |
| functions | List&lt;Function&gt; | a collection of functions being provided by the service |
| events | List&lt;Event&gt; | a collection of event being fired by the service |

The _paging information_ contains information about weather any single page is mapped to some portion of memory and also includes the page table for this specific service.

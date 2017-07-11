[Microsoft Docs on File system filter drivers](https://docs.microsoft.com/en-us/windows-hardware/drivers/ifs/file-system-filter-drivers)

~~[CodeProject Tutorial on File System Filter Drivers](https://www.codeproject.com/Articles/43586/File-System-Filter-Driver-Tutorial)~~

Things you need:

[Windows SDK For Windows 10](https://go.microsoft.com/fwlink/p/?LinkID=845298)

[Windows WDK For Windows 10](https://go.microsoft.com/fwlink/p/?LinkId=845980)

### What we need to do to register this thing

[Microsoft Request for Mini Filter Altitude](https://docs.microsoft.com/en-us/windows-hardware/drivers/ifs/minifilter-altitude-request)

### Provisioning Windows Driver Debug

https://docs.microsoft.com/en-us/windows-hardware/drivers/gettingstarted/provision-a-target-computer-wdk-8-1


### Minifilter Examples

[File System Driver Samples](https://docs.microsoft.com/en-us/windows-hardware/drivers/samples/file-system-driver-samples)

### How do I sign this thing?

in command line (visual studio native tools)

```
signtool sign /sha1 F5053DDD32DECAB95A38F0FF17BAED8597FFB62D FsFilter1.sys  
```
The hex ID in the above example is the fingerprint of my CAC Cert (listed when you run signtool without said example)


### Unanswered questions 

* How do I test and load this thing?

### Visual Studio Remote Debugging

https://docs.microsoft.com/en-us/windows-hardware/drivers/gettingstarted/provision-a-target-computer-wdk-8-1

If we get a remote windows 10 host setup, we can use the WDK Test Target stuff to remote install and debug the driver.

This is probably the way to go.

This page contains a list of future plans on things to implement, change, or do research on. Unless otherwise stated, there is no implied ordering of importance to these.


### Data Management

* Research/Implement  -  Dedicated Transfer Queues
  * On platforms that support it, this queue type can perform fast DMA data transfers over the PCIe bus asynchronous of graphics/compute ops
  * This requires dealing with queue ownership management, but could enable faster loading and streaming
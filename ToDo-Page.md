## Things written below are tasks that need to be addressed:


### General Project Related:
* **Bring everything together** - this is in regards to bringing all of the different components into one contiguous use. Accel, writing to flash, and power related things to bring together. Make sure everything is running smooth.

* **Prep for Field Test** - Assembly and hookup to battery. Also, stick the Breadboard in the enclosure. This also means to make sure the above task is finished.

### Accel Related:
* **Counting people**- Make sure the callback ~~is incrementing~~ and also resetting after every write to flash
* **Absolute versus Relative TEST** - It's almost certain that we would want Relative over Absolute. This allows us to have any axis changing rather than a single orientation dependency.
* **Loop vs. Linked vs. Default Modes for ADXL362**
* **Eliminating Inactivity Check**
* **Thresholding** - This will have to be done in time. We do not currently know the sensitivity of our test bench in relation to the test bridge at McCormick's. 

### Power Related:
* **Hookup Battery and RTC ext power**
* Have we done any actual power testing?

###Memory Related:
* **Callback/Alarm writes to Flash every hour**
* Are we able to write to flash no problem?
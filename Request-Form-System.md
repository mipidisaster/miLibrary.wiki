The drivers within this repository have been designed in an attempt to cater for all use cases that would be needed within a MCU/embedded device. Therefore, in the case of external communication, there are typically two ways that this can be managed:
'[Polling](https://en.wikipedia.org/wiki/Polling_(computer_science))' Communication | '[Interrupt](https://en.wikipedia.org/wiki/Interrupt)' Communication
--- | --- 
When communicating with an external device the embedded device will do nothing other than check the status of the I/O, until the input has been recieved | Interrupt based, will allow the embedded device to do other functions whilst awaiting a receive event from the external device

Therefore, the functions within the repository have been named accordingly. If the function will poll for the data, then the function name begins with `pole`, e.g. `.poleSingleRead`, `.poleSingleTransmit`, etc.
 * Yes! I understand that the wrong poll has been used within the function name - however I've used this for **ALL** the functions, and I don't see the point in re-naming; so please live with it :D

Interrupt function names has followed the same layout, using `int` at the start, e.g. `.intWrtePacket`, `.intReadPacket`, etc.

So....why am I writing this here? Well that is because the design of the polling function(s) is fairly easy, as the device is dedicated to that particular communication, however! the interrupt based communication is different. This is because once the device comes back to service the I/O it won't necessarily know what to do with the data, without some level of infrastructure around it - hence the introduction of my ***Form System***.

# Form System
What the Form System allows, is for the class to have a queuing system for data requests along a particular I/O device. The contents of this form will vary depending upon the device/driver, however the basics are:
 * Pointer to were data to be transmitted/received
 * Number of data points to transmit (in all cases assumed to be 8bits)
 * Pointer to a completed flag (expected to be unique for each communication string)
   * This will essentially be a counter, starting at the number of data points to transmit, and be decremented till hits zero.
 * Pointer to a fault flag (so can indicate any specific faults with communication)

## How this works
You will need to have a `Driver` that you want to communicate via, on creation of the class for this it will need to be provided the `Form` stored in some memory location to use as it's internal queue/memory of data requests.
When a request is triggered, it will be put onto the queue, and the interrupts for that driver enabled.
The driver will then pull the next request off the queue, and make it the active `Form`, and retrieve the data and push/pull data as required.

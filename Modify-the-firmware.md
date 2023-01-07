Since this is an open-source project, it can be modified. One of the use cases is to change what the ZY12PD does at startup, how it reacts to button presses and how it uses the LED. So the USB PD communincation is reused, but the "user interface" is changed.

To do that, copy or clone the entire project and modify `main.cpp`.


## Minimal example

Below is a minimal example. It selects a fixed voltage (9V) once the power source announces its capabilities. When the desired voltage is active, the LED is green. Otherwise, it's red.

This illustrates the minimal setup that needs to be in place:

- The hardware abstraction layer (HAL) and the power sink need to be initialized.
- An event callback function must be registered.
- When the source announces its capabilities (supported voltages and currents), a voltage must be requested almost immediately.
- The `poll()` functions of the hardware abstraction layer and the power sink must be call frequently so they can handle the events they are responsible for.


**main.cpp**

```c++
#include "pd_sink.h"

using namespace usb_pd;

// voltage in mV
const int desired_voltage = 9000;

mcu_hal usb_pd::hal;
pd_sink power_sink;


// called when the USB PD controller triggers an event
void sink_callback(callback_event event) {

    if (event == callback_event::source_caps_changed) {
        // source has announced its capabilities; sink must request voltage
        int res = power_sink.request_power(desired_voltage);

        if (res == -1) {
            // desired voltage is not available, request 5V instead
            power_sink.request_power(desired_voltage);
        }
    }
}

int main() {
    // initialize the board
    hal.init();
    hal.set_led(color::red);

    // initialize PD power sink
    power_sink.set_event_callback(sink_callback);
    power_sink.init();

    // loop and poll
    while (true) {
        hal.poll();
        power_sink.poll();

        // set LED: green for desired voltage, red otherwise
        hal.set_led(power_sink.active_voltage == desired_voltage
            ? color::green : color::red);
    }
}
```

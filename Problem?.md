## When I try to build the app in Code or Atom, PlatformIO asks me to choose a port? Which one?

None of them: OSX is missing the CP210x series USB-UART adapter drivers. Obtain them from [silab](https://www.silabs.com/products/development-tools/software/usb-to-uart-bridge-vcp-drivers), and you should be good.

## When I open the serial console, it just outputs nonsense.

The UART serial protocol is clockless, so phase issues turn normal data streams into garbled noise. Get useful outputs by hitting the "RST" button located near the "top" of the ESP-32 WROOM module. If that still does not work, make sure your baud rate for the serial console is `115200`.
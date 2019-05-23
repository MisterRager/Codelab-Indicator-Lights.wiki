# Connecting to WiFi

WiFi credentials are read from `wifi_credentials.local` with a fallback to `wifi_credentials.default` in [`platformio.ini`](https://github.com/MisterRager/Codelab-Indicator-Lights/blob/master/platformio.ini):

platformio.ini:
```
build_flags = ! cat wifi_credentials.local || cat wifi_credentials.default
```

wifi_credentials.default:
```
-DCONFIG_WIFI_SSID="\"**REMOVED**\"" -DCONFIG_WIFI_PASSWORD="\"**REMOVED**\""
```

The escaped quotes (`\"`) are necessary due to the macro expansion used to include the configuration values. Replace the `**REMOVED**` between them to set the ssid and password.

Once those are in place, it's just one call to connect to the WiFi using FreeRTOS tasks:
```
#include "system/wifi.h"
...

void app_main()
{
    connect_wifi();
}
```

Watch the serial console for connection information.
One of the many powerful built in developer tools is the Logger. This can be accessed through the command ```show_logger()```. The logger has 6 log levels:

* Trace
* Debug
* Info
* Warning
* Error
* Off

See example below:

```python
from dearpygui.core import *
from dearpygui.simple import *

show_logger()

set_log_level(mvTRACE)
log("trace message")
log_debug("debug message")
log_info("info message")
log_warning("warning message")
log_error("error message")

start_dearpygui()
```
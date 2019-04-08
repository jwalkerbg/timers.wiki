## Forward Backward Single Pulse Timer

Forward/Backward (in short FB) timers are capable to count forward to a preset value or backward to zero. The direction is determined by a `Direction` binary flag. It can be in one of the two states `FB_FORWARD` and `FB_BACKWARD`. The flag is controlled by the application - the application decides when the timer to count forward or backward.

While counting forward, when the timer's counter reaches the preset setting the timer's `Expired` flag is raised and the timer is stopped.

While counting backward, when the timer's counter reaches zero it stays here (does not make integer overflow).

FB timers act as integrating circuits - they charge linearly a capacitor in `FB_FORWARD` mode and discharge linearly in `FB_BACKWARD` mode. The `Setting` value acts as a comparator's threshold. When the counter reaches the threshold the comparator toggles an `Expired` flag. FB timers can be used in algorithms implementing temperature protection.

### Declaration.

| Macro | Description |
| --- | --- |
| `DEFINE_FBSINGLE_PULSE_TIMER(tag,ttype)` | Declare a FB timer in **.c** file by decalring its variables. `tag` is the tag of the timer, and `ttype` is its type. |
| `EXTERN_FBSINGLE_PULSE_TIMER(tag,ttype)` | Define external definitions in **.h** file. `tag` is the tag of the timer, and `ttype` is its type. |

### Variables.

| Variable | Description |
| --- | --- |
| `FBSinglePulseTimerSetting(tag)` | Setting of the timer. It can be used as `lvalue`. This variable hold the value to which timer counters forward. |
| `FBSinglePulseTimerCounter(tag)` | Counter of type `ttype`. it can be used as `lvalue`. Direct access to this variable is not recommended. |
| `FBSinglePulseTimerDirection(tag)` | This variable accepts one of the two values `FB_BACKWARD` and `FB_FOREWARD`. It can be used as `lvalue`. It determiones the direction of the timer. Direct access to this variable is not recommended. |
| `FBSinglePulseTimerFlag(tag)` | When `true`, this flag indicates active, working timer. When `false` the flag indicates a stopped timer. |
| `FBSinglePulseTimerExpired(tag)` | When `true`, the flag indicates that the time interval has expired. When `false` the flag indicates that the time interval is not expired or the timer is not started at all. It can be used as `lvalue`. |
## Single Pulse Timer.

This timer measures a single interval and at its end, it raises an `expired` flag.

### Declaration.

| Macro | Description |
| --- | --- |
| `DEFINE_SINGLE_PULSE_TIMER(tag,ttype)` | Declare single pulse timer in **.c** file by declaring its variables. `tag` is the tag of the timer, and `ttype` is its type. |
| `EXTERN_SINGLE_PULSE_TIMER(x,ttype)` | Define external definitions in **.h** file. `tag` is the tag of the timer, and `ttype` is its type. |

### Variables.

| Variable | Description |
| --- | --- |
| `ShortElapsingTimerCounter(tag)` | Counter of type `ttype`. Can be used as `lvalue`. Direct access to this variable is not recommended. |
| `SinglePulseTimerFlag(tag)` | When `true`, the flag indicates active, working timer and that the time interval has not expired. When `false`, the flag indicates that the timer is not started or the time interval has expired. Can be used as `lvalue`. |
| `SinglePulseTimerExpired(tag)` | When `true`, the flag indicates that the time interval has expired. When `false` the flag indicates that the time interval is not expired or the timer is not started at all. Can be used as `lvalue`. |

### Manipulation macros.

| Macro | Description |
| --- | --- |
| `SetSinglePulseTimer(tag,per)` | This macro activates a timer with tag `tag`, for an interval `per`. `per` must be an expression of the same type that was used in `DEFINE` and `EXTERN` macros. `ShortElapsingTimerCounter(tag)` is set to `per`, `SinglePulseTimerFlag(tag)` is set to `true` and `SinglePulseTimerExpired(tag)` is set to `false`. The macro disables the interrupts at the beginning and enables them at the end. |
| `SetSinglePulseTimerI(tag,per)` | This macro activates a timer with tag `tag`, for an interval `per`. `per` must be an expression of the same type that was used in `DEFINE` and `EXTERN` macros. `ShortElapsingTimerCounter(tag)` is set to `per`, `SinglePulseTimerFlag(tag)` is set to `true` and `SinglePulseTimerExpired(tag)` is set to `false`. The macro does not touch the interrupts and thus it is convenient to be used with previously disabled interrupts. |
| `StopSinglePulseTimer(tag)` | This macro stops a timer with tag `tag`. It simply clears both flags `SinglePulseTimerFlag(tag)` and `SinglePulseTimerExpired(tag)`.  The macro disables the interrupts at the beginning and enables them at the end of the macro execution. |
| `ResetSinglePulseTimer(tag)` | This macro stops a timer with tag `tag`. It simply clears both flags `SinglePulseTimerFlag(tag)` and `SinglePulseTimerExpired(tag)`. The macro does not touch the interrupts and thus it is convenient to be used with previously disabled interrupts. |
| `ClearSinglrPulseTimer(tag)` | This macro clears all the variables associated with a timer with tag `tag`.  The macro does not touch the interrupts. |
| `SuspendSinglePulseTimer(tag)` | This macro suspends a timer with tag `tag` but keeps its counter no altered. The application may interrupt counting for a while. This macro is rarely used. |
| `ResumeSinglePulseTimer(tag)` | This macro resumes a previously suspended timer. Potentially dangerous macro if called with not a started timer and with zeroed variables. This macro is rarely used. |
| `ClearSinglePulseTimerExpired(tag)` | This macro clears `SinglePulseTimerExpired(tag)`. It is used by the application when it sees risen `SinglePulseTimerExpired(tag)` before performing some actions upon the end of the interval `per`. |
| `TickSinglePulseTimer(tag)` | This macro decrements by one `ShortElapsingTimerCounter(tag)`. If the counter becomes zero, the macro clears `SinglePulseTimerFlag(tag)` and rises `SinglePulseTimerExpired(tag)`. This way the macro indicates the end of the interval `per`. The macro does not touch stopped and suspended timers because they have `SinglePulseTimerFlag(tag)` cleared. |

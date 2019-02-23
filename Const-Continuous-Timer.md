## Const Continuous Timer.

This timer measures consecutive equal intervals and at the end of each of the intervals raises `TimerTick` flag. So it is capable to trigger periodic events in an embedded system. This timer cannot change its interval (easily).

### Declaration.

| Macro | Description |
| --- | --- |
| `DEFINE_CONST_CONTINUOUS_TIMER(tag,ttype)` | Declare a constant continuous timer in **.c** file by declaring its variables. `tag` is the tag of the timer, and `ttype` is its type. |
| `EXTERN_CONST_CONTINUOUS_TIMER(x,ttype)` | Define external definitions in **.h** file. `tag` is the tag of the timer, and `ttype` is its type. |


| Variable | Description |
| --- | --- |
| `ConstContinuousCounter(tag)` | Counter of type `ttype`. Can be used as `lvalue`. Direct access to this variable is not recommended. |
| `ConstContinuousTimerFlag(tag)` | When `true`, this flag indicates active, working timer. When `false` the flag indicates a stopped timer. |
| `ConstContinuousTimerTick(tag)` | This flag, when `true` indicates that an interval has expired. When an application sees this flag risen, it should clear it by calling `ClearConstContinuousTick(tag)` and eventually execute some periodic actions. |

As we can see this timer does not have `Setting` variable, because it is constant timer. See `TickConstContinuousTimer(tag,per)` about initializing next interval.

| Macro | Description |
| --- | --- |
| `SetConstFreeContinuousTimer(tag,per)` | This macro activates a timer with tag `tag` to measure intervals `per`. `per` must be an expression of the same type that was used in `DEFINE` and `EXTERN` macros. `ConstContinuousTimerFlag(tag)` is set to `true`, `ConstContinuousTimerTick(tag)` is set to `false`. `ConstContinuousCounter(tag)` is set to `per`. The macro disables the interrupts at the beginning and enables them at the end. |
| `SetConstFreeContinuousTimerI(tag,per)` | This macro activates a timer with tag `tag` to measure intervals `per`. `per` must be an expression of the same type that was used in `DEFINE` and `EXTERN` macros. `ConstContinuousTimerFlag(tag)` is set to `true`, `ConstContinuousTimerTick(tag)` is set to `false`. `ConstContinuousCounter(tag)` is set to `per`. The macro does not touch the interrupts and thus it is convenient to be used with previously disabled interrupts. |
| `StopConstContinuosTimer(tag)` | This macro stops a timer with tag `tag`. It simply clears both `ConstContinuousTimerFlag(tag)` and `ConstContinuousTimerTick(tag)`. The macro disables the interrupts at the beginning and enables them at the end of the macro execution. |
| `ResetConstContinuousTimer(tag)` | This macro stops a timer with tag `tag`. It simply clears both `ConstContinuousTimerFlag(tag)` and `ConstContinuousTimerTick(tag)`. The macro does not touch the interrupts and thus it is convenient to be used with previously disabled interrupts. |
| `ClearConstContinuousTimer(tag)` | This macro clears all variables associated with a timer with tag `tag`. The macro does not touch the interrupts and thus it is convenient to be used with previously disabled interrupts. Note: Normally, this macro is not much useful. It exists for history purposes. |
| `SuspendConstContinuousTimer(tag)` | This macros suspends a timer with tag `tag` while keeping the value of the counter. |
| `ResumeConstContinuousTimer(tag)` |  This macro resumes a timer that was previously suspended. |
| `TickConstContinuousTimer(tag,per)` | This macro decrements by one `ConstContinuousCounter(tag)`. If the counter becomes zero, the macro raises `ConstContinuousTimerTick(tag)` and sets `ContinuousTimerCounter(tag)` to `per`. It is common `per` to be a constant expression. However, if `per` is a variable, then this timer is converted to a normal continuous timer. |

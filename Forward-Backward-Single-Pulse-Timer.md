## Forward Backward Single Pulse Timer

Forward/Backward (in short FB) timers are capable to count forward to a preset value or backward to zero. The direction is determined by a `Direction` binary flag. It can be in one of the two states `FB_FORWARD` and `FB_BACKWARD`. The flag is controlled by the application - the application decides when the timer to count forward or backward.

While counting forward, when the timer's counter reaches the preset setting the timer's `Expired` flag is raised and the timer is stopped.

While counting backward, when the timer's counter reaches zero it stays here (does not make integer overflow).

FB timers act as integrating circuits - they charge linearly a capacitor in `FB_FORWARD` mode and discharge linearly in `FB_BACKWARD` mode. The `Setting` value acts as a comparator's threshold. When the counter reaches the threshold the comparator toggles an `Expired` flag. FB timers can be used in algorithms implementing temperature protection.
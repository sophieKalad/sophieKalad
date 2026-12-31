# CPU scheduling simulator

*Team coursework · C++11*

The simulator compares eight scheduling policies on process workloads. It produces a timeline of running and waiting processes or a table of completion and turnaround statistics.

## How scheduling changes response time

Consider two processes. A arrives at time 0 and needs three CPU units. B arrives at time 2 and needs six. The first four time slots show the trade-off.

| Policy | 0–1 | 1–2 | 2–3 | 3–4 |
| --- | --- | --- | --- | --- |
| First come, first served | A | A | A | B |
| Round robin, quantum 1 | A | A | B | A |

Round robin lets B start immediately on arrival. A finishes one time unit later. The simulator makes this trade-off visible at the level of individual time slots.

## Implemented policies

- First come, first served and round robin
- Shortest process next and shortest remaining time
- Highest response ratio next
- Feedback with a fixed quantum and feedback with exponentially increasing quanta
- Aging

## Verification

The integrated C++ implementation passed **36 of 36 supplied test cases**. The test runner compiles the program, runs each input, and compares its full output against the expected text. These checks cover the supplied workloads and output formatting.

# Cycle CSV contract check

This branch in the Kleinrat fork tests MoonFriction on a copy of the public seven-row MoonRainflow fixture. The raw cycle output is in `examples/mathworks-nine.cycles.csv`. The copy in this directory models the file received downstream.

The **Cycle CSV contract** workflow checks `received.csv` on a clean hosted runner. The demonstration commits keep the rule and Action revision fixed, change only the end index at physical line 4, and then restore the original file. A red run on the changed copy is expected. The experiment and its branches are maintained by Kleinrat.

# Tapped Delay Line TDC — Box Diagram Mock-up

A small, self-contained web app that simulates a **tapped delay line TDC** of the kind you
would implement in an FPGA, and shows its **box diagram**: a histogram of how often the
leading edge of a periodic test pulser lands on each delay element of the chain.

No dependencies, no build step — just open [`tdc.html`](tdc.html) in a browser.

[START DEMO](http://htmlpreview.github.io/?https://raw.githubusercontent.com/acidbourbon/tdc_artifact/refs/heads/main/tdc.html)


## The model

- **Delay chain** — `taps` delay elements (default 500), each with average propagation
  delay `tp` (default 20 ps). A rising edge enters at tap 0 and walks down the chain.
- **Tap delay variation** — each tap may carry a fixed random deviation: its delay is
  `tp + dev_i` with `dev_i ~ Uniform(−max deviation, +max deviation)`. The max
  deviation is dialable from 0 to tp (i.e. individual delays range from 0 to 2tp).
  Changing the max deviation re-randomizes **all** taps (and clears the histogram,
  since the box mapping changed); otherwise the deviations stay fixed through every
  other operation (resets, parameter changes, pausing).
- **Snapshot register** — the chain is read at every rising edge of the TDC clock
  (`F_TDC`, default 150 MHz). The tap the edge is in at snapshot time is the **box**
  for that event: with an edge travel time T since arrival, the box is the largest
  tap b with cumulative delay `cumDelay[b] ≤ T` (for uniform taps this is
  `box = floor((T_clk − δ)/tp)`, where `δ` is how far past the previous clock edge
  the pulser edge arrived).
- **Sub-clock range** — the edge can only be in boxes `0 … floor(T_clk/tp)` at
  snapshot time. With the defaults (T_clk = 6.667 ns, tp = 20 ps) that is box 333.
  Taps beyond that are physically unreachable and are shaded on the chart. If the
  chain is *shorter* than one clock period (`taps·tp < T_clk`), edges that arrive too
  late for the chain to hold them are counted as **overflow**.
- **Pulser** — a periodic test signal at `F_pulser` (default 1001.1 Hz). Because the
  pulser and the TDC clock are (nearly) incommensurate, the edge phase creeps slowly
  from box to box: the classic box-diagram *walk*. Watching the histogram flatten out
  (or distort, in a real TDC) is how one checks the linearity of a TDC.
- **Trigger generator** — a synchronous entity running on the TDC clock. It is modeled
  as a free-running counter that fires a trigger every `M = round(F_TDC / F_trigger)`
  clock cycles, so triggers land exactly on the clock grid (the realized frequency is
  `F_TDC / M`, shown in the info line). It runs continuously, even when disabled.

  With the **Trigger logic** checkbox enabled, a trigger *arms* the recorder: the
  **next** pulser edge is written to the histogram, and all further pulser edges are
  ignored (counted under *Ignored*) until the next trigger. With the checkbox
  disabled, every pulser edge is recorded, as before.

  Optionally, the trigger logic can be restricted by a **trigger window** (second
  checkbox): when on, an armed recorder only accepts an edge that arrives within
  `T_window` (default 1 µs) after the trigger. Edges that miss the window are
  ignored. If a new trigger fires before the window has expired (or before an edge
  was recorded), the window restarts at the new trigger. The window — and its
  `T_window` control — is only active while the trigger logic is enabled.

## Controls

| Control | Range | Default |
|---|---|---|
| `taps` | 10 – 4,000 | 500 |
| `tp` | 1 – 100 ps | 20 ps |
| `max deviation` | 0 – tp, uniform per-tap deviation; changing it re-randomizes all taps | 0 ps |
| `F_TDC` | 10 – 400 MHz (6-decimal text box) | 150 MHz |
| `F_pulser` | 0.1 – 200 kHz (6-decimal text box) | 10001.1 Hz |
| `F_trigger` | 1 – 200 kHz (6-decimal text box) | 1500 Hz |
| Trigger logic | on/off | off |
| Trigger window | on/off (needs trigger logic) | off |
| `T_window` | 1 ns – 1 ms (6-decimal text box) | 1000 ns |
| `buffer` | 1k – 1M events (Δt event ring buffer) | 100,000 |
| Infinite buffer | on/off — grows (doubling) instead of wrapping | off |
| `Δt range` | 0.01 – 100 ns (± half-range of the fixed, zero-centered Δt x axis) | 1 ns |

**Presets** (dropdown in the button row) load ready-made demo parameter sets:

- **Default parameters** — identical to "Reset to defaults".
- **Wobble** — taps=500, tp=20 ps, max deviation=15 ps, F_TDC=150 MHz,
  F_pulser=10001.1 Hz, trigger logic **on** at F_trigger=1299.8 Hz, trigger
  window off, buffer=100,000, Δt range=±1 ns. A strong demo of calibration
  against a wiggly (random-tap) delay chain with trigger gating.
- **60ps** — same as Wobble, but F_trigger=200 Hz (≈50 pulser edges per
  trigger period, so ~1 out of every 50th edge is recorded).
- **3 towers** — same as Wobble, but F_pulser=15001.1 Hz, F_trigger=1500 Hz
  and max deviation=0. The near-resonant ratio (T_trig ≈ 10.0007×T_pulser)
  makes the trigger-selected edges land in three boxes a third of the axis
  apart, which slowly precess — three "towers" in the box diagram.
- **2 towers** — same as "3 towers", but F_trigger=2000 Hz.

Applying a preset stops the run (state → idle) so you can press Start for a
fresh demo; the dropdown returns to its placeholder, so a preset can be
re-applied.

Every parameter is adjustable live while the simulation runs. Sliders give coarse
control, the text boxes accept 6 decimal places for precise values.

- **Start / Pause (→ Continue) / Reset** — control the simulation; Reset clears the
  histogram.
- **Calculate calib. curve / Hide calib. curve** — toggles a second plot below the box
  diagram: the **calibration curve**, i.e. the normalized cumulative sum of the box
  diagram multiplied by T_clk = 1/F_TDC. The x axis is the tap index (as in the box
  diagram), the y axis runs from 0 to 1/F_TDC — the time period the delay chain
  bridges. The curve updates live while the simulation runs; a dashed line shows the
  ideal calibration for comparison — a straight line for uniform taps, and the true
  (random) cumulative delay curve when tap delay variation is active.
- **Calculate Δt hist. / Hide Δt hist.** — toggles a third plot: a histogram of the
  timing error **Δt = t_meas − t_exact**, where t_meas is the time reconstructed from
  the (current) calibration curve for the event's box and t_exact is the true time of
  the pulser edge (arrival → snapshot clock edge). The last `buffer` recorded events
  (ring buffer, size 1k–1M, adjustable; changing the size clears the buffer) are
  used. The "Clear buffer" button empties it at any time; with the "Infinite buffer"
  checkbox, the buffer doubles in size whenever it fills (until RAM runs out) instead
  of discarding the oldest events. The x axis is fixed and always centered on Δt = 0,
  spanning ±"Δt range" (default ±1 ns; axis unit switches to ps below 1 ns).
  Events outside the range do not appear in the bars but still count into μ/σ/N. The
  plot shows the mean μ, the standard deviation σ, and the sample count N.
  For uniform taps (max deviation = 0) this converges to a flat distribution of width
  tp — the pure quantization error (σ ≈ tp/√12 ≈ 0.29·tp); with tap delay variation
  the width varies from tap to tap (0 … 2tp) and the distribution reflects the random
  delays. While the box diagram is still filling, the imperfect calibration curve
  makes the spread wider, and you can watch it collapse as the calibration converges.
- **Reset to defaults** — restores all parameters, clears the histogram, and stops.
- Keyboard: `Space` = start/pause, `R` = reset.

## Read-outs

- **Events / Ignored / Overflow** — recorded events, edges discarded by trigger
  gating, events that don't fit the chain.
- **Next edge → tap** — where the next *recorded* edge will land (trigger-aware).
- **Walk** — the box drift per pulse; *stationary* means the pulser is exactly
  commensurate with the TDC clock.
- The info line shows T_clk, the chain delay, T_clk/tp, the pulse-to-pulse interval
  in TDC cycles plus sub-cycle offset, the full-walk duration, and the trigger period
  with its realized frequency.
- Chart markers: dashed amber line = end of the sub-clock range (T_clk/tp);
  dashed white line = uniform average of the reachable boxes; green line = position
  of the next recorded edge; small blue tick = last event.

## Notes

- The simulation runs in **real time** and is fully deterministic (no noise) — this
  is an ideal TDC, so a perfect box diagram fills uniformly, and the calibration
  curve is a straight line (up to the sub-clock range T_clk/tp) that flattens off.
- The calibration curve is the TDC transfer function: it maps a tap index to the
  time offset that tap corresponds to. Deviations from linearity in a real TDC show
  up directly here.
- It is an educational/verification mock-up, not a cycle-accurate hardware model:
  setup/hold, metastability and routing effects are not modeled.

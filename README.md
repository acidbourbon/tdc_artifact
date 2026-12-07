# Tapped Delay Line TDC — Box Diagram Mock-up

A small, self-contained web app that simulates a **tapped delay line TDC** of the kind you
would implement in an FPGA, and shows its **box diagram**: a histogram of how often the
leading edge of a periodic test pulser lands on each delay element of the chain.

No dependencies, no build step — just open [`tdc.html`](tdc.html) in a browser.

[START DEMO](http://htmlpreview.github.io/?https://raw.githubusercontent.com/acidbourbon/tdc_artifact/refs/heads/main/tdc.html)


## The model

- **Delay chain** — `taps` delay elements (default 500), each with propagation delay
  `tp` (default 20 ps). A rising edge enters at tap 0 and walks down the chain at
  1 tap per `tp`.
- **Snapshot register** — the chain is read at every rising edge of the TDC clock
  (`F_TDC`, default 150 MHz). The tap the edge is in at snapshot time is the **box**
  for that event: `box = floor((T_clk − δ) / tp)`, where `δ` is how far past the
  previous clock edge the pulser edge arrived.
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
| `F_TDC` | 10 – 400 MHz (6-decimal text box) | 150 MHz |
| `F_pulser` | 0.1 – 200 kHz (6-decimal text box) | 10001.1 Hz |
| `F_trigger` | 1 – 200 kHz (6-decimal text box) | 1500 Hz |
| Trigger logic | on/off | off |
| Trigger window | on/off (needs trigger logic) | off |
| `T_window` | 1 ns – 1 ms (6-decimal text box) | 1000 ns |

Every parameter is adjustable live while the simulation runs. Sliders give coarse
control, the text boxes accept 6 decimal places for precise values.

- **Start / Pause (→ Continue) / Reset** — control the simulation; Reset clears the
  histogram.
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
  is an ideal TDC, so a perfect box diagram fills uniformly.
- It is an educational/verification mock-up, not a cycle-accurate hardware model:
  setup/hold, metastability and routing effects are not modeled.

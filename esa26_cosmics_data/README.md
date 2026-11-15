# ESA26 cosmics with the trigger scintillator

`run408_ts_skim.dat.xz`: skim of ESA26 run 408 (14-Nov-2026,
Run_408_20261114_125903.dat): HCal-triggered cosmics at ~400 Hz with the TS in
the readout (15-sample window, WindowDelay -55), ECal L1 (ROC0, 1, 3, 4), L2, L3
and HCal, all zero suppressed, 5 samples, sample of interest 2, L1-L3 at 100 V.
From the first 9 GB of the run, whole events (all streams, file order) with a
TS pulse >= 35 ADC codes above pedestal, ZS-kept ECal data and ZS-kept HCal
data, cut at 125 MB: 16730 events. Non-event records are kept.

Needs `reorder_window_ns=1e9` in the EventBuilder (TS streams reach the file up
to ~0.3 s late around readout stalls). Gold made with ldmx-sw trunk e3e504353 and
the run 408 config (branch esa26-ts-ci-sample), 10000 events. Replaces run 271.

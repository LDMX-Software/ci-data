# ESA26 cosmics with four ECal layers, HCal and trigger scintillator

`run880_skim.dat.xz`: skim of ESA26 run 880 (08-Dec-2026,
Run_880_20261208_080406.dat, 45 min): HCal-triggered cosmics at ~500 Hz with
ECal L0 (ROC1, 2, 4, 5), L1 (ROC0, 1, 3, 4), L2 (6 ROCs) and L3 (ROC0, 2, 3) at
100 V, HCal (ROC0-3) and the TS in the readout (15-sample window). ECal: 3
samples, sample of interest 1; HCal: 5 samples, sample of interest 2; both zero
suppressed. Whole events (all streams, file order): all 7127 events with an ECal
L1-L3 sample at least 4 ADC above the lowest kept value of its channel, and
every sixth event with a TS pulse >= 35 ADC codes above pedestal: 16790 events,
130 MB uncompressed. Non-event records are kept.

Needs `reorder_window_ns=1e9` in the EventBuilder (TS streams reach the file up
to ~0.3 s late around readout stalls). Gold made with ldmx-sw branch
esa26-ci-run880 (dccff8156, on trunk 9e1e55f00) and conditions-data 2b162b2,
10000 events. Replaces run 408.

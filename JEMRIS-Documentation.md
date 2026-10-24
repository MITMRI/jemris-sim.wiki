# JEMRIS Documentation

JEMRIS is a general-purpose MRI simulator that numerically integrates the
Bloch equations for an ensemble of spins. A complete experiment is described
by separate sample, sequence, coil, and simulation-driver files.

## Documentation map

1. **[Inputs](Inputs)** explains sample HDF5 data, tissue parameters,
   off-resonance, JEMRIS sequence XML, Pulseq conversion, and TX/RX coils.
2. **[Simulation](Simulation)** explains `simu.xml`, Bloch/CVODE evolution,
   execution, runtime considerations, and MPI scaling.
3. **[Outputs](Outputs)** explains native signal HDF5, complex receive signals,
   ISMRMRD output, sequence diagnostics, and Python parsing.

## End-to-end data flow

```text
sample.h5 ─┐
TX/RX XML ─┼─> simu.xml ─> Bloch/CVODE ─> signal HDF5
sequence  ─┘                              └> ISMRMRD
```

At every time and location, the sequence and field descriptions define an
effective magnetic field. JEMRIS integrates the resulting magnetization and
sums the receive-coil-weighted transverse components at ADC times.

## Repository-specific features

This `jemris-sim` repository provides:

- a checked-in EPI reference experiment and approved outputs;
- a Pulseq-to-JEMRIS converter at `tools/seq_to_jemris_xml.py`;
- native signal and ISMRMRD examples;
- a convenience runner at `run_jemris.sh`; and
- documentation connecting every input to the generated signal.

## Quick start

```bash
./run_jemris.sh
```

For Pulseq input:

```bash
python tools/seq_to_jemris_xml.py input.seq -o converted -n sequence
```

See the [repository README](https://github.com/MITMRI/jemris-sim#readme) for
installation and the full reference walkthrough.

## External references

- [Official JEMRIS documentation](https://www.jemris.org/)
- [Upstream JEMRIS repository](https://github.com/JEMRIS/jemris)
- [jemris-sim repository](https://github.com/MITMRI/jemris-sim)


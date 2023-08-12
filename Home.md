Welcome to the OpenEphys_analysis wiki!


**Open Ephys Binary Data Format:**
- **Platforms:** Windows, Linux, macOS.
- **Key Developers:** Aarón Cuevas López, Josh Siegle.
- **Source Code:** open-ephys/plugin-GUI.

**Advantages:**
- Uses compact format of tiled 16-bit integers for continuous data.
- Incorporates open standards like JSON and NumPy.
- No limit on the number of channels that can be recorded simultaneously.
- Continuous data files are compatible with most spike sorting packages.

**Limitations:**
- Requires more disk space due to storage of two 64-bit timestamps for every sample.
- Continuous files are not self-contained.
- Vulnerable to crashes, as the NumPy file headers need to be updated when recording stops.

**File Organization:**
- The directory structure is organized into Record Node directories, with data for each experiment and recording.
- Data types include continuous, events, spikes, and text events, each with their own file format and structure.

**Reading Data:**
- **In Python:** One can use the `open-ephys-python-tools` package, the `pyopenephys` package, or the `DatLoad()` method from the `Binary.py` script in the `open-ephys/analysis-tools` repository.
- **In Matlab:** The `open-ephys-matlab-tools` library is recommended.

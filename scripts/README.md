# Scripts

## AddBiomechanics Engine (Local IK)

Run the AddBiomechanics processing engine locally for scaling + inverse kinematics.

### Setup (one-time)

**Quick setup (all-in-one):**
```bash
bash scripts/setup_ik_pipeline.sh
```

**Manual setup:**

1. **Clone AddBiomechanics** (if not already present):
   ```bash
   git clone https://github.com/keenon/AddBiomechanics
   ```

2. **Create engine virtual environment** (requires Python 3.10 or 3.11; 3.12 is incompatible):
   ```bash
   cd AddBiomechanics/server/engine
   python3.11 -m venv venv && source venv/bin/activate
   pip install -r requirements.txt
   cd ../..
   ```

3. **Install OpenSim** (for `opensim-cmd` used in scaling). PyOpenSim does not include the CLI; you need the full OpenSim distribution:

   **Option A – Minimal conda (venv + conda hybrid):** Use conda only for `opensim-cmd`, keep venv for the rest:
   ```bash
   conda create -n opensim_cmd -c opensim-org opensim
   # Point to the conda env's bin (adjust path if your conda is elsewhere):
   export OPENSIM_BIN_PATH="$HOME/miniconda3/envs/opensim_cmd/bin"
   python scripts/run_addbio_engine.py -i engine_input
   ```
   The run script reads `OPENSIM_BIN_PATH` and adds it to PATH for the engine subprocess.

   **Option B – OpenSim GUI:** Install the [OpenSim GUI](https://github.com/opensim-org/opensim-gui/releases) for your platform; it includes `opensim-cmd`. Add its install directory to PATH.

### Usage

1. **Generate SMPL2AddBiomechanics output** (if you haven't already):
   ```bash
   python smpl2ab/smpl2addbio.py -i OUT -o OUT_addbio
   ```

2. **Prepare engine input**:
   ```bash
   python scripts/prepare_engine_input.py -i OUT_addbio/OUT -o engine_input
   ```
   Optionally specify a custom OpenSim model: `-m models/bsm/bsm.osim`

3. **Run the engine** (activate the engine venv first):
   ```bash
   source AddBiomechanics/server/engine/venv/bin/activate
   python scripts/run_addbio_engine.py -i engine_input
   ```

Results will be written to the input folder (e.g. `engine_input/osim_results_*.mot`, scaled model, etc.).

# Bridge Health Monitoring System

A Python-based system for monitoring bridge structural health using vibration analysis. This tool computes theoretical baseline frequencies for bridge structures and compares them with measured accelerometer data to detect potential damage.

## Features

- **Theoretical Frequency Calculation**: Computes the first-mode bending frequency based on bridge parameters (span length, width, depth, elastic modulus, density, and support type).
- **Vibration Analysis**: Analyzes accelerometer data from CSV files to extract dominant frequencies using FFT.
- **Damage Classification**: Classifies bridge health into categories: Healthy, Minor Damage, Moderate Damage, or Major Damage based on frequency deviation.
- **Support for Multiple Bridge Types**: Handles cantilever, simply supported, and fixed-fixed boundary conditions.

## Requirements

- Python 3.6 or higher
- Required libraries:
  - NumPy
  - Pandas
  - SciPy

## Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/shivam9241g-hub/bridgeHealth.git
   cd bridgeHealth
   ```

2. Install dependencies:
   ```bash
   pip install numpy pandas scipy
   ```

## Usage

1. Prepare your accelerometer data in a CSV file named `data.csv` with columns: `Accel_X`, `Accel_Y`, `Accel_Z` (in m/s²).

2. Run the script:
   ```bash
   python bridge.py
   ```

3. Enter the bridge parameters when prompted:
   - Span Length L (m)
   - Width b (m)
   - Depth h (m)
   - Elastic Modulus E (GPa)
   - Density ρ (kg/m³)
   - Support type (simply_supported/cantilever/fixed_fixed)

4. The system will output:
   - Theoretical baseline frequency
   - Dominant frequency from data
   - Percent difference
   - Damage level classification

## Example

```
ENTER BRIDGE PARAMETERS:

Span Length L (m): 10
Width b (m): 2
Depth h (m): 0.5
Elastic Modulus E (GPa): 30
Density ρ (kg/m³): 2400
Support type [simply_supported/cantilever/fixed_fixed]: simply_supported

Theoretical Baseline Frequency = 5.1234 Hz

===========================
Dominant Frequency:   5.050 Hz
Theoretical Baseline: 5.123 Hz
Percent Difference:   1.43%
Damage Level:         Healthy
===========================
```

## How It Works

The system uses structural dynamics principles to calculate the natural frequency of the bridge's first bending mode. By comparing this theoretical frequency with the dominant frequency extracted from vibration data, it can detect changes that may indicate structural damage or deterioration.

## License

This project is open-source. Please refer to the repository for licensing details. 

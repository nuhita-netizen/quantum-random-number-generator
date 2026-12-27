# Quantum Random Number Generator

Simulated QRNG built with Qiskit. It generates random bits, dice rolls
and passwords by measuring a qubit in superposition.

## How it works
A Hadamard gate puts a qubit into an equal superposition of 0 and 1.
Measuring it gives either outcome with 50% probability.

## Run it
Open `qrng.ipynb` in Google Colab, or install the dependencies locally:

    pip install qiskit qiskit-aer

## Results
| Bits | % ones |
|------|--------|
| 100 | 52.00% ones|
| 1,000 | 50.00% ones |
| 100,000 | 50.07% ones |

## Limitations
- Runs on a simulator, so the randomness is pseudorandom.
- Educational only. Use Python's `secrets` module for real passwords.

## Next steps
- Run on real IBM Quantum hardware
- Add a histogram and a runs test

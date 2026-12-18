# BB84 Quantum Key Distribution (QKD) & Eavesdropper Detector

## Project Overview

This project implements an educational simulation of the **BB84 Quantum Key Distribution Protocol** using Python and Qiskit.

The BB84 protocol demonstrates how quantum mechanics can help two users establish a shared secret key and detect disturbances caused by potential eavesdropping.

The project simulates Alice sending quantum bits to Bob, basis comparison, key generation, eavesdropper detection, channel noise and One-Time Pad encryption.

## Objectives

- Understand the fundamentals of quantum cryptography.
- Implement the BB84 quantum key distribution protocol.
- Generate random bits and quantum measurement bases.
- Simulate Alice's quantum encoder and Bob's receiver.
- Perform basis sifting to generate a shared key.
- Calculate Quantum Bit Error Rate (QBER).
- Simulate an intercept-resend eavesdropping attack.
- Analyze the effects of quantum channel noise.
- Demonstrate One-Time Pad encryption and decryption.

## Technologies Used

- Python
- Qiskit
- Qiskit Aer
- NumPy
- Matplotlib
- Google Colab

## Quantum Concepts Used

1. **Qubits:** Basic units of quantum information.
2. **Pauli-X Gate:** Used to encode binary value 1.
3. **Hadamard Gate:** Used to prepare and measure states in the X basis.
4. **Z Basis:** Computational measurement basis.
5. **X Basis:** Superposition measurement basis.
6. **Quantum Measurement:** Obtaining classical information from quantum states.
7. **Quantum Bit Error Rate (QBER):** Measures the percentage of errors in compared key bits.
8. **Intercept-Resend Attack:** An educational model of an eavesdropping attempt.

## Project Methodology

### 1. Random Bit Generation
Alice generates 256 random binary bits and randomly selects a basis for each bit. Bob independently selects measurement bases.

### 2. Alice's Quantum Encoder
Alice encodes the binary bits into quantum states using X and Hadamard gates.

### 3. Bob's Quantum Receiver
Bob measures the received quantum states using his randomly selected bases.

### 4. Basis Sifting
Alice and Bob compare their basis choices and retain only the positions where their bases match.

### 5. QBER Calculation
A sample of the sifted key is compared to estimate the Quantum Bit Error Rate. The disclosed verification bits are removed from the remaining key.

### 6. Eavesdropper Simulation
An intercept-resend attack is simulated to observe how different interception probabilities affect QBER.

### 7. Channel Noise Simulation
A simplified bit-flip noise model demonstrates how transmission errors affect the communication channel.

### 8. One-Time Pad Demonstration
The shared simulated key is used to demonstrate XOR-based message encryption and decryption.

## Simulation Results

| Experiment | Result |
|---|---:|
| Total generated bits | 256 |
| Matching bases | 122 |
| Discarded bits | 134 |
| Sifted key length | 122 |
| Ideal channel QBER | 0% |
| Verification sample size | 30 |
| Verification errors | 0 |
| Remaining key length | 92 |
| 2% noise-model QBER | 0.82% |
| Full Eve interception QBER | 27.05% |

### QBER vs Eavesdropper Interception

| Eve Interception | Measured QBER |
|---:|---:|
| 0% | 0.00% |
| 25% | 10.66% |
| 50% | 13.11% |
| 75% | 20.49% |
| 100% | 27.05% |

The simulation demonstrates that increasing Eve's interception probability generally increases QBER.

The 11% threshold is used as an educational protocol-abort criterion, not as proof that an attacker is present.

## One-Time Pad Demonstration

A sample message, `HELLO BB84`, was encrypted using XOR and decrypted using the same key.

**Result:** Decryption successful — True.

## Installation and Execution

Install the required libraries:

```bash
pip install qiskit qiskit-aer numpy matplotlib
```

Open the project notebook in Google Colab or Jupyter Notebook and execute the cells in order.

## Project Limitations

- This is a software-based educational simulation, not a real quantum hardware implementation.
- The channel noise model uses simplified random bit-flip errors.
- The QBER threshold is an illustrative decision criterion.
- The simulation does not implement a complete security proof, privacy amplification or authenticated classical communication.
- The generated key should not be used for real-world secure communication.

## Learning Outcomes

- Understanding the BB84 quantum cryptography protocol.
- Practical experience with Qiskit and quantum circuits.
- Understanding quantum measurement and basis selection.
- Learning how eavesdropping can disturb quantum states.
- Calculating and interpreting QBER.
- Applying XOR operations for basic encryption and decryption.

## Conclusion

The BB84 Quantum Key Distribution simulation demonstrates the fundamental principles of quantum cryptography through quantum-state preparation, measurement, basis sifting and eavesdropper detection.

The experiments show how an intercept-resend attack can introduce detectable errors and how channel noise can also influence QBER.

This project provides a practical introduction to quantum computing and its potential applications in information security.

---

**Project Domain:** Quantum Computing | Quantum Cryptography | Information Security

**Developed using:** Python, Qiskit, NumPy and Matplotlib.# BB84-Quantum-Key-Distribution
An educational BB84 Quantum Key Distribution simulator using Python and Qiskit, demonstrating quantum encryption, key generation, eavesdropper detection, QBER analysis, channel noise, and One-Time Pad encryption.

## Project Screenshots

### 1. Alice's Quantum Circuit
![Alice Quantum Circuit](results/alice_quantum_circuit.png)

### 2. Ideal BB84 Results
![Ideal BB84 Results](results/ideal_bb84_results.png)

### 3. Eve Detection – QBER Analysis
![Eve Detection Graph](results/eve_detection_graph.png)

### 4. Channel Noise Simulation
![Channel Noise Results](results/channel_noise_results.png)

### 5. One-Time Pad Encryption
![OTP Encryption](results/otp_encryption.png)

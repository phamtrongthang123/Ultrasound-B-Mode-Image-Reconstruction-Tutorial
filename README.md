# Hands-On Ultrasound Image Reconstruction Tutorial

## Introduction

This tutorial demonstrates how ultrasound B-mode images are reconstructed from Radio Frequency (RF) signals using delay-and-sum beamforming.

## Ultrasound Reconstruction Process

Ultrasound image formation follows this approach:

1. **RF signals** are generated from ultrasound pulse-echo reflections
2. Array transducer elements receive echoes at slightly different times
3. **Beamforming** (delay-and-sum) coherently combines these signals
4. **Envelope detection** extracts the signal amplitude
5. **Log compression** creates the final B-mode image

## B-Mode Ultrasound Imaging Basics

### What is B-Mode?
B-mode (Brightness mode) is the most common ultrasound imaging format, displaying a 2D cross-sectional image where brightness represents echo intensity.

### The Imaging Pipeline

```
Transducer Array → Pulse Transmission → Echo Reception → RF Signals
       ↓
   Beamforming (Delay-and-Sum)
       ↓
   Envelope Detection (Hilbert Transform)
       ↓
   Log Compression
       ↓
   B-Mode Image
```

## Mathematical Foundation: Delay-and-Sum Beamforming

### Physical Principles

When an ultrasound pulse is transmitted, it reflects off tissue interfaces (scatterers). These echoes return to the transducer array, but reach different elements at different times due to geometric path differences.

### The Speed of Sound
Ultrasound propagates through soft tissue at approximately:
```
c = 1540 m/s
```

### Time Delay Calculation

For a pixel at position **(x, z)** and transducer element **n** at position **(x_n, 0)**:

```
Distance = sqrt((x - x_n)² + z²)
Time delay: τ_n(x,z) = Distance / c
```

### Beamforming Formula

The intensity at each pixel is computed by:

```
I(x,z) = |Σ_n s_n(t + τ_n(x,z))|
```

Where:
- **I(x,z)**: Reconstructed intensity at pixel (x,z)
- **s_n(t)**: RF signal received by element n
- **τ_n(x,z)**: Time delay from element n to pixel (x,z)
- **Σ**: Sum over all transducer elements
- **|·|**: Envelope detection (magnitude)

### Step-by-Step Algorithm

1. **For each pixel (x,z) in the image:**
   - Calculate the distance from each transducer element to the pixel
   - Convert distance to time delay using the speed of sound
   
2. **Apply time delays:**
   - Extract the RF signal value at the calculated time for each element
   - This "focuses" the array at that pixel location
   
3. **Coherent summation:**
   - Sum the delayed signals from all elements
   - Constructive interference enhances true reflectors
   - Random noise tends to cancel out
   
4. **Envelope detection:**
   - Apply Hilbert transform to extract signal amplitude
   - This removes the carrier frequency oscillations

5. **Log compression:**
   - Apply logarithmic scaling for display (20*log10)
   - Maps the wide dynamic range to visible intensities

## Python Implementation

This repository includes a complete Python implementation with:

- `ultrasound_reconstruction.py`: Standalone script demonstrating the full pipeline
- `tutorial.ipynb`: Interactive Jupyter notebook for hands-on learning
- Synthetic data generation with point scatterers
- Delay-and-sum beamforming implementation
- Visualization of RF signals and reconstructed images

### Running the Demo

```bash
# Install dependencies
pip install -r requirements.txt

# Run the standalone script
python ultrasound_reconstruction.py

# Or launch the interactive notebook
jupyter notebook tutorial.ipynb
```

## Key Takeaways

1. **Ultrasound uses beamforming** to focus signals from multiple transducer elements
2. **Time delays** are critical for coherent summation
3. **Array geometry** determines spatial resolution
4. **Speed of sound** (1540 m/s) is assumed constant in soft tissue
5. **Envelope detection** extracts the image from RF oscillations

## References

1. **Jensen, J.A.** (1996). "Field: A Program for Simulating Ultrasound Systems." *Medical & Biological Engineering & Computing*, 34(1), 351-353.
   - Fundamental reference for ultrasound simulation and beamforming

2. **Szabo, T.L.** (2004). *Diagnostic Ultrasound Imaging: Inside Out*. Academic Press.
   - Comprehensive textbook covering ultrasound physics and reconstruction
   - ISBN: 978-0126801453

3. **Montaldo, G., Tanter, M., Bercoff, J., Benech, N., & Fink, M.** (2009). "Coherent Plane-Wave Compounding for Very High Frame Rate Ultrasonography and Transient Elastography." *IEEE Transactions on Ultrasonics, Ferroelectrics, and Frequency Control*, 56(3), 489-506.
   - Modern beamforming techniques for improved image quality
   - DOI: 10.1109/TUFFC.2009.1067

4. **USTB (Ultrasound Toolbox)** - Open-source MATLAB toolkit
   - https://www.ustb.no/
   - Comprehensive resource for ultrasound beamforming algorithms

5. **Jensen, J.A., & Svendsen, N.B.** (1992). "Calculation of Pressure Fields from Arbitrarily Shaped, Apodized, and Excited Ultrasound Transducers." *IEEE Transactions on Ultrasonics, Ferroelectrics, and Frequency Control*, 39(2), 262-267.
   - Theoretical foundation for transducer modeling
   - DOI: 10.1109/58.139123

## Additional Resources

- **Field II**: Free ultrasound simulation software by Jørgen Arendt Jensen
  - http://field-ii.dk/
  
- **k-Wave Toolbox**: MATLAB toolbox for acoustic wave simulation
  - http://www.k-wave.org/

## About This Tutorial

This tutorial was created to provide a simple, hands-on introduction to ultrasound image reconstruction for researchers and students. The Python implementation uses synthetic data to clearly demonstrate the mathematical principles without the complexity of real ultrasound hardware variations.

For questions or feedback, please open an issue on the repository.


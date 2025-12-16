# #!/usr/bin/env python3
# -*- coding: utf-8 -*-
"""
Created on Fri Dec 13 20:47:41 2024

@author: benhammoudasalma
"""

import numpy as np
import matplotlib.pyplot as plt

# Parameters
L = 1.0  # Length of the well
x = np.linspace(0, L, 1000)  # Position array
n_values = [1, 2, 3]  # Quantum numbers

# Plot wavefunctions
plt.figure(figsize=(8,5))
for n in n_values:
    psi_n = np.sqrt(2/L) * np.sin(n * np.pi * x / L)
    plt.plot(x, psi_n, label=f'n={n}')

plt.title('1D Infinite Square Well Wavefunctions')
plt.xlabel('x (position)')
plt.ylabel('ψ_n(x)')
plt.legend()
plt.grid(True)
plt.show()

# CipherMetrics 

CipherMetrics is an interactive cryptographic algorithm comparison and asymptotic analysis tool. It evaluates the performance, CPU workload, and time complexity of modern and classical encryption methods using a live, Matrix-themed dashboard.

##  Features

*   **Live Dashboard:** Built with Streamlit and Plotly for real-time visual analytics.
*   **Dummy Data Generation:** Dynamically generates large payloads (1-10 MB) in memory for stress-testing algorithms without requiring external file uploads.
*   **Algorithm Implementations:** Compares Affine Cipher (Classical), RSA (Asymmetric textbook logic), and AES (Modern standard).
*   **Hardware Monitoring:** Tracks real-time CPU percentage loads during encryption operations using `psutil`.

##  Asymptotic Analysis & Optimization

The core of this project is demonstrating mathematical time complexity and the immense power of algorithmic optimization:

*   **O(n) - Linear Time:** The standard Affine Cipher and Standard Modular Exponentiation operate in O(n) complexity. As the data payload increases, the processing time and CPU load increase linearly.
*   **O(log n) - Logarithmic Time:** By implementing **Fermat's Little Theorem** and bitwise shifting operations, the massive modular exponentiation process is reduced from millions of steps to mere fractions of a millisecond.

##  Installation & Setup

To run this laboratory on your local machine, follow these steps:

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/yourusername/CipherMetrics.git](https://github.com/UserName/CipherMetrics.git)
   cd CipherMetrics

2.**Install the required libraries:**

Bash
pip install streamlit psutil

3."Run the application:"
python -m streamlit run CipherMetrics.py


cryptography plotly

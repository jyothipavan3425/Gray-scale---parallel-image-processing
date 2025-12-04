# 🚀 Parallel Image Processing using Python (HPC Project)

This project demonstrates high-performance parallel image processing using Python.  
The goal is to compare **serial vs. parallel execution** for applying convolution filters (such as Sobel edge detection) on images.  
We evaluate **speedup**, **efficiency**, and **scalability** using multiple processing approaches.

---

## 🎯 Project Objectives
- Implement serial and parallel image processing workflows.
- Apply convolution filters (Sobel, Blur, Sharpen) on image datasets.
- Measure performance metrics:
  - Serial time vs. parallel time
  - Speedup = T_serial / T_parallel
  - Efficiency
- Visualize the performance improvements.
- Run experiments across different systems:
  - Personal laptop (CPU only)
  - HPC clusters (CarNie, Anvil)
  - GPU acceleration (optional)

---

---

## 🧠 Methods & Techniques Used

### 🟦 1. **Serial Image Processing**
- Reads images one by one.
- Applies convolution filter pixel-by-pixel.
- Baseline for measuring speedup.

### 🟩 2. **Parallel Threading (ThreadPoolExecutor)**
- Uses Python’s `concurrent.futures`.
- Processes multiple images in parallel.
- Good for I/O-bound workloads.

### 🟧 3. **Parallel Processing with Dask**
- Distributed computation.
- Parallel execution of NumPy arrays.
- Scales from local machine → HPC clusters.

---

## ⚙️ Technologies Used
- **Python**
- **NumPy**
- **OpenCV (cv2)**
- **Dask**
- **ThreadPoolExecutor**
- **Matplotlib** (for performance plots)

---

### **4. Scalability**
- Strong scaling is observed up to 8–16 cores.
- Dask performs better for large image datasets.

---

## 📈 Visualizations Included
- Runtime Comparison Graph  
- Speedup vs Number of Cores  
- Scalability Plot  

These are automatically saved inside the `results/` folder.

---

## 🏆 Key Outcomes
✔ Parallel processing significantly reduces runtime.  
✔ Dask performs better than Python threading for larger datasets.  
✔ HPC cluster execution achieves highest efficiency.  
✔ Demonstrates strong understanding of:
- Parallel computing
- Performance optimization
- Image processing
- HPC metrics

---

## 👤 Author
**Jyothi Pavan Kutala**  
MS Data Science — University of Massachusetts Dartmouth  
Parallel Computing | Machine Learning | High-Performance Systems





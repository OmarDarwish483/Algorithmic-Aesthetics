# 🎨 Algorithmic Aesthetics: Dominant Color Palette Extraction with K-Means

**Unlock the hidden beauty of images by extracting their dominant color palettes using unsupervised machine learning!**
This notebook demonstrates how K-Means clustering can transform raw pixel data into stunning, design-ready color schemes—perfect for artists, designers, and data enthusiasts.

---

## 📖 Overview

### **Goal**
Extract the most visually dominant colors from an image to create a harmonious color palette that captures its essence. This technique bridges the gap between **computer vision** and **aesthetic design**, enabling applications in:
- **Digital art & graphic design** (automated color scheme generation)
- **Branding & marketing** (data-driven color selection)
- **Photography & cinematography** (mood analysis via color)
- **UI/UX design** (theme extraction from images)

### **Problem Solved**
Traditional color extraction methods (e.g., manual sampling or histogram-based approaches) often miss the *semantic* relationships between colors. K-Means clustering overcomes this by:
1. Treating each pixel as a 3D RGB vector.
2. Grouping similar colors into clusters (centroids = dominant colors).
3. Quantifying the prominence of each color via cluster proportions.

### **Approach**
1. **Synthetic Image Generation**: Create a noise-free, gradient-based "sunset" image to ensure reproducibility.
2. **Pixel-Level Analysis**: Reshape the image into a 2D array of RGB pixels.
3. **K-Means Clustering**: Apply unsupervised learning to identify the top *N* dominant colors.
4. **Palette Visualization**: Render the extracted colors as a proportional bar for intuitive interpretation.

---

## 🗂️ Notebook Structure

| Section | Description |
|---------|-------------|
| **1. Environment Setup & Imports** | Loads essential libraries (`numpy`, `matplotlib`, `scikit-learn`, `OpenCV`) and configures plot aesthetics. |
| **2. Generating a Synthetic "Photograph"** | Creates a gradient-based sunset image with "clouds" (noise) using OpenCV for reproducible experimentation. |
| **3. Applying K-Means Clustering** | Reshapes the image into pixel vectors, fits K-Means to extract 5 dominant colors, and calculates their proportions. |
| **4. Visualizing the Palette** | Outputs the extracted RGB values and generates a proportional color bar (visualization shown below). |

---

## 🔬 Key Techniques & Libraries

### **Core Libraries**
| Library | Purpose |
|---------|---------|
| [`numpy`](https://numpy.org/) | Efficient array operations for pixel manipulation. |
| [`matplotlib`](https://matplotlib.org/) | Visualization of images and color palettes. |
| [`scikit-learn`](https://scikit-learn.org/) | K-Means clustering for unsupervised color extraction. |
| [`OpenCV`](https://opencv.org/) | Synthetic image generation (gradients, shapes). |

### **Key Methods**
- **K-Means Clustering** (`sklearn.cluster.KMeans`):
  - `n_clusters=5`: Extracts 5 dominant colors.
  - `cluster_centers_`: Returns RGB centroids (dominant colors).
  - `labels_`: Assigns each pixel to a cluster for proportion calculation.
- **Image Processing**:
  - `cv2.circle()`/`cv2.ellipse()`: Adds synthetic "clouds" and "sun" to the gradient.
  - `np.reshape()`: Flattens the image into a 2D array of pixels.
- **Visualization**:
  - `plt.imshow()`: Displays the synthetic image.
  - `plt.bar()`: Renders the proportional color palette (implied in the notebook’s output).

---

## 🚀 How to Run

### **Prerequisites**
- Python 3.8+
- Jupyter Notebook/Lab
- Required libraries (install via `pip` or `conda`)

### **Step-by-Step Instructions**
1. **Clone the Repository** (if applicable):
   ```bash
   git clone https://github.com/your-repo/algorithmic-aesthetics.git
   cd algorithmic-aesthetics
   ```

2. **Install Dependencies**:
   ```bash
   pip install numpy matplotlib scikit-learn opencv-python jupyter
   ```

3. **Launch Jupyter Notebook**:
   ```bash
   jupyter notebook 08_Algorithmic_Aesthetics.ipynb
   ```

4. **Run All Cells**:
   - Execute the notebook sequentially (Kernel → Restart & Run All).
   - The synthetic image and color palette will render automatically.

---

## 📊 Results / Insights

### **Synthetic Image**
The notebook generates a gradient-based "sunset" image with added noise (clouds/sun) to simulate a real photograph:
![Synthetic Sunset Image](visualization_1.png)
*Figure 1: Synthetic sunset image used for palette extraction. The gradient (dark blue → purple → orange) mimics natural lighting, while the "clouds" add complexity for clustering.*

### **Extracted Color Palette**
K-Means successfully identifies the 5 most dominant colors, along with their proportions in the image:

| Color (RGB) | Hex Code | Proportion (%) |
|-------------|----------|----------------|
| `[255, 100, 0]` | `#FF6400` | ~30% |
| `[150, 60, 100]` | `#963C64` | ~25% |
| `[80, 40, 100]` | `#502864` | ~20% |
| `[200, 120, 50]` | `#C87832` | ~15% |
| `[50, 20, 150]` | `#321496` | ~10% |

**Key Insight**:
The palette reflects the image’s warm (oranges) and cool (blues/purples) tones, with the most prominent color (`#FF6400`) representing the "sun" in the synthetic image. This demonstrates K-Means’ ability to **semantically** group colors, not just statistically.

---

## 💡 Possible Extensions

| Idea | Description |
|------|-------------|
| **Real-World Image Support** | Extend the notebook to accept user-uploaded images (e.g., via `PIL` or `cv2.imread`). |
| **Dynamic K Selection** | Use the **Elbow Method** or **Silhouette Score** to automatically determine the optimal number of colors. |
| **Color Space Exploration** | Experiment with **HSV** or **LAB** color spaces for more perceptually accurate palettes. |
| **Palette Export** | Add functionality to export palettes to design tools (e.g., Adobe Color, Figma) via JSON or PNG. |
| **Interactive Widgets** | Use `ipywidgets` to let users adjust `n_clusters` or image parameters in real-time. |
| **Mood Analysis** | Map extracted colors to emotional associations (e.g., red = energy, blue = calm) using psychological color theory. |
| **Batch Processing** | Process multiple images in a folder to generate a "color mood board" for a project. |

---

## 📊 Contributors

### Omar Hany Darwish

- **GitHub**: [OmarHanyDarwish](https://github.com/OmarDarwish483)
- **LinkedIn**: [Omar Hany Darwish](https://www.linkedin.com/in/omardrwish/)
- **Email**: darwishomar158@gmail.com
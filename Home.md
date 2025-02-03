# DS-LPPLS Model Wiki

Welcome to the **DS-LPPLS Model Wiki**, your comprehensive guide to understanding and utilizing the DS-LPPLS (Diagnostic of Super-exponential Log-Periodic Power Law Singularity) model for detecting financial bubbles in real-time. This wiki provides detailed information about the model, its features, installation, usage, and more.

---

## **What is DS-LPPLS?**
The DS-LPPLS model is a sophisticated mathematical framework designed to detect and diagnose financial bubbles in their development phase. It combines advanced techniques such as:
- **Log-Periodic Power Law (LPPL)** pattern recognition.
- **Multi-scale analysis** for robust detection across different time windows.
- **Quantile regression methods** to enhance reliability.
- **Ensemble forecasting techniques** for improved prediction accuracy.

The model generates two key indicators:
1. **DS LPPLS Confidence™**: Measures the sensitivity of bubble patterns across multiple time windows.
2. **DS LPPLS Trust™**: Quantifies how well the theoretical LPPL model matches empirical price data, with values ranging from 0 (poor match) to 1 (perfect match).

---

## **Key Features**
The DS-LPPLS model offers several powerful features:
- **Real-time bubble detection** in both cryptocurrency and traditional markets.
- **Robust pattern recognition** across multiple time scales.
- **Ensemble forecasting** to improve prediction reliability.
- Detection of both **positive (price increase)** and **negative (price decrease)** bubbles.
- **Detailed visualization tools** for analyzing results, including:
  - Confidence and Trust indicators.
  - Simulated Price trajectories.
  - Critical Time predictions.

---

## **Installation**
To set up the DS-LPPLS model on your system, follow these steps:

### **Step 1: Clone the Repository**
```bash
git clone https://github.com/ImanNasrEsfahani/DS-LPPLS
cd DS-LPPLS
```

### **Step 2: Create and Activate a Virtual Environment**
For Linux/Mac:
```bash
python -m venv venv
source venv/bin/activate
```
For Windows:
```bash
python -m venv venv
venv\Scripts\activate
```

### **Step 3: Install Required Packages**
```bash
pip install -r requirements.txt
```

---

## **Usage**
Run the main program using the following command:
```bash
python setup.py
```

Follow the interactive prompts to:
1. Select a currency pair or asset.
2. Set the date range for analysis.
3. Choose operations:
   - Download data.
   - Run the model.
   - Apply filters.
   - Display charts.

### **Available Visualization Options**
- **Confidence and Trust Indicators**: Visualize the strength of bubble detection signals.
- **Simulated Price Trajectories**: Explore potential future price movements.
- **Critical Time Predictions**: Identify when a bubble may burst.

---

## **System Requirements**
To ensure optimal performance, the DS-LPPLS model requires:
- **Python 3.10+**.
- **Hardware Specifications**:
  - Minimum 16GB RAM.
  - Minimum 16 CPU cores for efficient processing.
  - At least 20GB of free HDD space.
- **Storage**: Expect approximately **1GB of storage per year of analyzed data**.

---

## **Data Storage**
Model results are stored in chunks of **250 rolling windows**, with each chunk occupying approximately **500-750MB** of space. Results are saved in both `.joblib` and `.csv` formats for easy access and analysis.

---

## **Contributing**
We welcome contributions to improve the DS-LPPLS model! To contribute:
1. Fork the repository.
2. Create a feature branch.
3. Commit your changes.
4. Push to the branch.
5. Submit a pull request.

For major changes, please open an issue first to discuss proposed modifications.

---

## **Support and Contact**
If you have questions, need help, or want to contribute, feel free to:
- Open an **Issue** for bugs, feature requests, or questions.
- Contact the author directly:
  - Email: [📧 Email: Contact@ImanNasr.com](mailto:Contact@ImanNasr.com).
  - Website: [🌐 Website:ImanNasr.com](https://ImanNasr.com).

Your feedback and contributions are highly appreciated!

---

## **Citations**
The DS-LPPLS model builds upon extensive research in financial bubble detection. For further reading, refer to the following sources:
- [[1]](https://medium.com/@iman.nasr.esfahan/detecting-financial-bubbles-with-ds-lppls-a-python-package-for-early-warning-signals-9fb4f97ed330) "Detecting Financial Bubbles with DS-LPPLS: A Python Package for bubble detection."
- [[2]](https://www.sciencedirect.com/science/article/abs/pii/S0378437121008062) "Bubble detection in Greek Stock Market: A DS-LPPLS model approach."
- [[3]](https://www.imperial.ac.uk/media/imperial-college/faculty-of-natural-sciences/department-of-mathematics/math-finance/marc_jeremy_01795865.pdf) "[PDF] Prediction of financial bubbles and backtesting of a trading strategy."
- [[4]](https://wires.onlinelibrary.wiley.com/doi/abs/10.1002/wics.1649) "Detection of financial bubbles using a log-periodic power law."

Thank you for exploring the DS-LPPLS Model Wiki. Happy bubble hunting! 🚀
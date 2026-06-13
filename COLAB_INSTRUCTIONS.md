# Running This Project in Google Colab

## Option 1: Direct From GitHub (Recommended)
This approach downloads the project directly into your Colab environment.

### Steps:
1. Open Google Colab: https://colab.research.google.com/
2. Create a new notebook or open an existing one
3. In the first cell, paste this code:

```python
# Clone the repository
!git clone https://github.com/YOUR_USERNAME/final-project.git
%cd final-project

# Install dependencies
!pip install -r requirements.txt

# Load and run the analysis
import pandas as pd
exec(open('run_analysis.py').read())
```

## Option 2: Upload Notebook Directly
1. Go to Google Colab
2. Click "File" → "Upload Notebook"
3. Select `Finance_Analytics.ipynb` from your computer
4. Run cells in order

## Option 3: Mount Google Drive
If you want to save results to Google Drive:

```python
from google.colab import drive
drive.mount('/content/drive')

# Copy project files
!cp -r /path/to/project /content/drive/MyDrive/final-project
```

## Important Notes for Colab

### Path Adjustments
When running in Colab, file paths need adjustment:

```python
# For Colab - use absolute paths
import os
os.chdir('/content/final-project')  # After git clone
df = pd.read_csv('Raw_Dataset/finance_transactions.csv')
```

### Installing Packages
All packages are already specified in `requirements.txt`:
```bash
!pip install -r requirements.txt
```

### Visualizations
All visualizations will display directly in Colab cells. 
For saving visualizations to Drive:

```python
plt.savefig('/content/drive/MyDrive/visualization.png', dpi=300, bbox_inches='tight')
```

### Data Files
- **Raw data**: `/Raw_Dataset/finance_transactions.csv`
- **Cleaned data**: `/Cleaned_Dataset/cleaned_finance_transactions.csv`
- Both are small (~50-100 KB) and load instantly in Colab

## Troubleshooting

### Issue: "FileNotFoundError"
**Solution**: Check your working directory
```python
import os
print(os.getcwd())
os.chdir('/content/final-project')  # Adjust path as needed
```

### Issue: "ModuleNotFoundError"
**Solution**: Install missing packages
```python
!pip install package_name
```

### Issue: Slow performance
**Solution**: Use Colab Pro for GPU acceleration
- Dataset is small (~550 rows), so performance shouldn't be an issue
- Standard Colab is sufficient for this project

## Next Steps After Running
1. Export results: Download `Finance_Analytics.ipynb` with executed cells
2. Share insights: Use Colab's sharing features
3. Modify analysis: Edit cells to customize analysis
4. Save to Drive: Keep backup of your work

## Running Scheduled Analysis
For automated weekly runs:
1. Save notebook to Google Drive
2. Use Google Cloud Scheduler + Cloud Functions (advanced)
3. Or use Colab's native scheduling features (if available)

---
**Happy Analyzing! 📊**

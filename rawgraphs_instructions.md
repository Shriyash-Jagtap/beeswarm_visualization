# RAWGraphs Beeswarm Plot Creation Instructions

## Step-by-Step Guide

### 1. Prepare the Data
- Open `salary_data.csv` in a text editor
- Copy all the content (including headers)

### 2. Access RAWGraphs
- Navigate to https://rawgraphs.io/
- Click on "Use it now!" or go directly to the app

### 3. Import Data
- In the "Load your data" section, paste the CSV data
- Verify the data is correctly parsed (should show 20 rows, 3 columns)
- Click "Use this data" or proceed to chart selection

### 4. Select Beeswarm Plot
- Scroll through the chart types
- Select "Beeswarm Plot" from the distribution charts section

### 5. Map Data Dimensions
Configure the following mappings:
- **X Axis:** `department` (for horizontal distribution by department)
- **Y Axis:** `salary` (for vertical salary values)
- **Color:** `level` (to distinguish experience levels)
- **Size:** Keep constant or map to `salary` for additional emphasis

### 6. Customize the Visualization

#### Color Scheme
- Use a professional gradient:
  - Junior: Light blue (#6BAED6)
  - Mid-level: Medium blue (#3182BD)
  - Senior: Dark blue (#08519C)

#### Layout Settings
- **Width:** 512px
- **Height:** 512px
- **Margins:** Top: 40, Right: 40, Bottom: 60, Left: 80
- **Show grid:** Yes (for better readability)

#### Labels and Typography
- **Title:** "Employee Salary Distribution by Department"
- **X-axis label:** "Department"
- **Y-axis label:** "Annual Salary (USD)"
- **Font:** Sans-serif, 12px
- **Show legend:** Yes (for experience levels)

#### Additional Styling
- **Opacity:** 0.8 (to see overlapping points)
- **Stroke:** White, 1px (for better point separation)
- **Background:** White or light gray (#F5F5F5)

### 7. Fine-tune the Plot
- Adjust point size: 6-8px radius for optimal visibility
- Enable tooltips if available
- Ensure all department labels are visible
- Format salary values with thousand separators

### 8. Export the Visualization
- Click on "Export" or download button
- Select "PNG" format
- Set dimensions to 512x512px
- Name the file: `chart.png`
- Download to the project folder

### 9. Quality Check
Before finalizing, ensure:
- All data points are visible
- Colors clearly distinguish experience levels
- Axis labels are readable
- The overall design is professional and clean
- File size is appropriate for web/presentation use

## Tips for Best Results
1. **Data Distribution:** The beeswarm naturally shows clustering - look for patterns
2. **Color Choice:** Use colorblind-friendly palettes if needed
3. **Interactivity:** Consider exporting as SVG for interactive web versions
4. **Documentation:** Note any interesting patterns for your analysis

## Alternative Configurations
If the standard beeswarm doesn't work well, try:
- Rotating axes (salary on X, department on Y)
- Grouping by level instead of department
- Using size to encode a third dimension
- Adjusting force simulation parameters if available
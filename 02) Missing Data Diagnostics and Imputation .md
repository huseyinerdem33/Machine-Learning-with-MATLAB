# 📂 Module 4: Advanced Data Analysis and Preprocessing Pipeline

Missing data, categorical encoding, outliers and feature scaling with MATLAB.

> **Requirements:** MATLAB with the Statistics and Machine Learning Toolbox.

## 📑 Table of Contents

- [Part A: Missing Data and Categorical Encoding](#part-a-missing-data-and-categorical-encoding)
- [Part B: Outliers and Feature Scaling](#part-b-outliers-and-feature-scaling)

## Part A: Missing Data and Categorical Encoding

| Stage | Topic |
|---|---|
| 1 | Data ingestion into a table |
| 2 | Missing data diagnostics and imputation |
| 3 | Binary, label and one-hot encoding |

The script uses MATLAB's built-in `carsmall` dataset (100 rows; 8 variables are selected).

```matlab
clc; clear; close all;

%% Stage 1: Data ingestion
load carsmall
Origin = cellstr(Origin);   % char matrix -> cell array of text
dataLines = table(MPG, Cylinders, Displacement, Horsepower, Weight, ...
    Acceleration, Model_Year, Origin);
disp(head(dataLines, 5));

%% Stage 2: Missing data
missingCount = sum(ismissing(dataLines));
missingTable = table(dataLines.Properties.VariableNames', missingCount', ...
    'VariableNames', {'Feature', 'MissingCount'});
disp(missingTable);

% Linear interpolation based on row order
dataLines.Horsepower = fillmissing(dataLines.Horsepower, 'linear');

%% Stage 3: Categorical encoding
dataLines.Origin = categorical(dataLines.Origin);
names = categories(dataLines.Origin);

% Binary encoding: USA (1) vs. other (0)
dataLines.Is_USA = double(dataLines.Origin == 'USA');

% Label encoding: one integer per category
dataLines.Origin_Label = double(dataLines.Origin);
disp(table((1:numel(names))', names, 'VariableNames', {'Label', 'Category'}));

% One-hot encoding: one 0/1 column per category
for i = 1:numel(names)
    dataLines.(['Origin_OneHot_', names{i}]) = double(dataLines.Origin == names{i});
end
disp(head(dataLines(:, end-numel(names)+1:end), 10));
```

**Notes**

- `MPG` has 6 missing values and `Horsepower` has 1. Only `Horsepower` is filled here; handle `MPG` before using it in a model.
- Row-order interpolation suits ordered data such as time series. For unordered records, median imputation is often a better choice.
- Label encoding implies an order. For nominal features such as `Origin`, prefer one-hot encoding in models that treat numbers as magnitudes.

## Part B: Outliers and Feature Scaling

### 🔍 Outlier detection (IQR method)

An outlier is a value that differs markedly from the rest of the data.

$$IQR = Q3 - Q1$$

$$\text{Lower} = Q1 - 1.5 \times IQR \qquad \text{Upper} = Q3 + 1.5 \times IQR$$

- **Removal:** delete rows that contain outliers.
- **Winsorization (capping):** replace extreme values with the nearest bound.

### 📈 Feature scaling

Features with very different ranges can dominate distance-based models.

$$x_{minmax} = \frac{x - \min(x)}{\max(x) - \min(x)} \qquad z = \frac{x - \mu}{\sigma}$$

Min-max maps values to [0, 1]. Z-score gives mean 0 and standard deviation 1.

**Required files:** `HousingData.csv` (columns `RM`, `MEDV`) and `train.csv` (Titanic; columns `Age`, `Fare`).

```matlab
clc; clear;

%% Part 1: Outlier detection
data = readtable('HousingData.csv');
disp(head(data, 5));

vars = {'RM', 'MEDV'};
data_winsor = data;

for i = 1:numel(vars)
    col = data.(vars{i});
    Q1 = quantile(col, 0.25);
    Q3 = quantile(col, 0.75);
    IQR = Q3 - Q1;
    lowerBound = Q1 - 1.5 * IQR;
    upperBound = Q3 + 1.5 * IQR;

    outliers = (col < lowerBound) | (col > upperBound);
    fprintf('%s variable has %d outliers.\n', vars{i}, sum(outliers));
    data.([vars{i} '_Outlier']) = outliers;

    % Capping
    col(col < lowerBound) = lowerBound;
    col(col > upperBound) = upperBound;
    data_winsor.(vars{i}) = col;
end

%% Part 2: Removal
data_removed = data(~data.RM_Outlier & ~data.MEDV_Outlier, :);
fprintf('Rows remaining after removal: %d\n', height(data_removed));

%% Part 3: Feature scaling
data_scaling = readtable('train.csv');
numericVars = {'Age', 'Fare'};

for i = 1:numel(numericVars)
    name = numericVars{i};
    col = data_scaling.(name);

    colMin = min(col, [], 'omitnan');
    colMax = max(col, [], 'omitnan');
    data_scaling.([name '_MinMax']) = (col - colMin) ./ (colMax - colMin);

    mu = mean(col, 'omitnan');
    sigma = std(col, 'omitnan');
    data_scaling.([name '_Zscore']) = (col - mu) ./ sigma;

    fprintf('%s -> Range: [%.2f, %.2f], Mean: %.2f, Std: %.2f\n', ...
        name, colMin, colMax, mu, sigma);
end
```

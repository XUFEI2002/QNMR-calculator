# qNMR Calculator

A browser-based tool for internal-standard-normalized relative ¹H NMR analysis of impurity removal.

**Online:** https://xufei2002.github.io/QNMR-calculator/

## Usage / 使用方法

1. Open the online page or open `index.html` locally in a browser.
2. Select normalized integrals (identical internal standard integral across spectra) or raw integrals (enter analyte and internal standard integrals separately).
3. Enter the control and Method A/B/C integrals for each compound and replicate.
4. Review residual and removal percentages, replicate statistics and chart; export CSV as needed.

## Calculation / 计算公式

Q = analyte integral / internal standard integral.

Residual (%) = 100 × Q_treated / Q_control.

Removal (%) = 100 × (1 − Q_treated / Q_control).

For spectra already normalized to the same internal standard integral, use analyte integrals directly. Equal initial sample loading, equal internal standard amounts and comparable acquisition and integration conditions are required. Use the same analyte signal across samples. No exact concentration or molecular weight is required.

ND and zero integrals are not treated as 100% removal. Negative removal is retained. Sample SD is calculated for quantifiable replicates only; missing or ND results are excluded and counts are displayed. This tool does not establish detection limits or correct for sample preparation losses.

## Example / 示例

Normalized analyte integrals: control 4.58, A 0.33, B 0, C 4.08. Expected removal: A 92.79%, B not quantified, C 10.92%. These are demonstration values, not experimental results.

## Citation / 引用

qNMR Calculator, version 2.0.0 (proposed release). https://github.com/XUFEI2002/QNMR-calculator

Author attribution and software license should be confirmed before formal publication. No DOI has been assigned in this package.

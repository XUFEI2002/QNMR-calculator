# Calculation checks / 计算检查

Chromium headless browser, HTML loaded with page.set_content (environment prohibits file:// navigation). UI calculation, adding records, grouped statistics, ND flag, correction factor and negative result tested. No page JavaScript errors in these tests. This does not constitute qNMR analytical method validation.

| Test | Input / operation | Expected and observed |
|---|---|---|
| Standard | 23.29, 3.00; 3.21, 3.00; K=F=1 | 86.22% |
| Internal standard correction | As above, K=2 | 72.43% |
| Negative result | 23.29, 3.00; 30, 3.00; K=F=1 | −28.81% |
| Replicates | 23.29 before, 3.21 and 4.00 after, equal standards | n=2, mean 84.52%, SD 2.40 percentage points, RSD 2.84% |
| ND record | Check ND and add to same group | n=2, excluded n=1, no exact numerical result for ND |

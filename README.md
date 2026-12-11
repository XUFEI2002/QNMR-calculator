# qNMR Removal Efficiency Calculator · V1.1

定量核磁共振杂质去除率计算工具 / Quantitative NMR removal efficiency calculator.

## 使用 / Use

双击 index.html，使用现代浏览器（Chrome、Edge、Firefox 等）打开。不需要安装或联网。所有运算在浏览器端完成，实验记录保存在当前网页会话，刷新或关闭前请导出 CSV。

1. 输入样品名称、统计分组及平行编号；同一组仅应包含同一化合物和同一处理条件下独立的平行实验。
2. 输入萃取前后待测峰和内标峰积分。使用相同归属、相同质子数的待测峰及内标峰；不同谱图的归一化尺度可以不同。
3. 如内标物质的量或取样比例不同，展开高级修正。K = 萃取后/前内标物质的量；F = 前/后取样比例。
4. 点击加入实验记录；导出原始记录及分组统计 CSV。
5. ND 或低于 LOQ 时勾选对应选项，不将其视为精确 100% 去除；手动输入零积分的记录也不参与统计。

## 公式 / Equation

Residual (%) = 100 × (I_x,after / I_s,after) / (I_x,before / I_s,before) × K × F.
Removal (%) = 100 − Residual (%).

前后等量内标且相同取样比例时，K = F = 1。该程序报告表观去除率；萃取后加入内标不能校正前处理损失。实验方法学（峰归属、弛豫延迟、信噪比、LOQ 等）仍需独立验证。

分组统计：均值、样本 SD（n−1）以及 RSD = SD / mean × 100%（仅在均值为正且 n≥2 时计算）。记录不会自动去重。

## 软件发布 / Publishing

- 临时或长期共享：将 index.html 直接发送给他人，接收者在浏览器打开。
- 公网：登录 Netlify，访问 https://app.netlify.com/drop ，上传包含 index.html 的文件夹或 ZIP；在自己的账户中保留部署并核对公开 URL。
- GitHub Pages：创建仓库，将 index.html 及此 README 放到 main 分支根目录，Settings → Pages → Deploy from a branch → main / root。文档：https://docs.github.com/en/pages/quickstart
- 学术归档：在 Zenodo（https://zenodo.org/）上传经审核的发布版本，选择 Software，填写真实作者、单位、版本、授权许可及正式发布日期，发布后取得 DOI。文档：https://help.zenodo.org/docs/get-started/quickstart/

本程序尚未公开部署或注册 DOI。正式发布前，请确认示例数据（二苄胺 23.29、3.21；内标均 3.00）是否可公开，按课题组要求确定作者及软件授权许可。未预先代填作者、单位或许可证。

## 论文引用模板（发布后填写）

作者. qNMR Removal Efficiency Calculator: Version 1.1 [CP/OL]. 发布年份. DOI: 实际DOI.

## 定量原理参考

Malz F, Jancke H. Validation of quantitative NMR. Journal of Pharmaceutical and Biomedical Analysis, 2005, 38(5): 813–823. https://doi.org/10.1016/j.jpba.2005.01.043

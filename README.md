# Multiple Regression and Model Building in R

This repository contains my work for **DAT 650 Module Five Lab Worksheet: Multiple Regression and Model Building**. The goal of this lab was to gain hands-on experience with multiple regression, practice model construction and optimization techniques, and apply diagnostic tools to evaluate model performance and interpretability in R.

The repository includes five lab activities, each illustrated with figures and explained in detail to highlight both technical and applied insights.

---

## Lab 7.1.1: Approximating the Relationship

<figure>
  <img src="6501.png" alt="3D Scatterplot Iris Dataset">
  <figcaption><strong>Figure 1:</strong> Scatterplot3D visualizing Sepal.Length, Sepal.Width, and Petal.Length from the iris dataset, colored by species.</figcaption>
</figure>

**Explanation**  
The code used the `scatterplot3d` package in R to visualize the relationship between three numerical variables in the iris dataset: **Sepal.Length**, **Sepal.Width**, and **Petal.Length**. Each species is assigned a unique color, enabling clearer visual grouping and comparison.  

**Reflection & Real-World Application**  
Scatterplots like this are useful when exploring three-dimensional data. For instance, businesses could apply similar visualizations to **customer segmentation**, comparing purchase frequency, average spending, and visit duration. The ability to identify patterns across multiple dimensions helps guide decisions in marketing and operations.

---

## Lab 7.3.1: Identifying Confidence Intervals

<figure>
  <img src="6506.png" alt="Confidence Intervals for Regression Coefficients">
  <figcaption><strong>Figure 2:</strong> Multiple regression model predicting cereal ratings using sugar and fiber content, with 95% confidence intervals.</figcaption>
</figure>

**Explanation**  
A multiple regression model was created to predict **cereal ratings** based on sugar and fiber content. The `confint()` function was applied to calculate 95% confidence intervals for the coefficients, and the `predict()` function was used to compute confidence and prediction intervals for new data points.  

**Reflection & Real-World Application**  
Confidence intervals are crucial because they quantify the uncertainty around parameter estimates. For example, a cereal manufacturer could use this analysis to test whether reducing sugar or increasing fiber is likely to improve ratings, while also understanding the margin of error. This ensures decision-makers aren’t overconfident in single-point predictions.

---

## Lab 7.4.1: Creating a Dot Plot

<figure>
  <img src="6503.png" alt="Dot Plot of Cereal Ratings by Shelf Placement">
  <figcaption><strong>Figure 3:</strong> Dot plot of cereal ratings grouped by shelf placement.</figcaption>
</figure>

**Explanation**  
The code used the `stripchart()` function to create a dot plot that visualized **cereal ratings grouped by shelf placement**. Binary variables were created for shelf categories, with colors distinguishing each placement group.  

**Reflection & Real-World Application**  
Dot plots are excellent for comparing distributions across categories. In this example, the dot plot shows how cereals perform across different shelf levels. Similarly, businesses could use dot plots to compare **customer ratings across store locations** or service types, identifying trends or underperforming areas for targeted improvements.

---

## Lab 7.6.1: Determining the Sequential Sum of Squares

<figure>
  <img src="6504.png" alt="Sequential Sum of Squares Analysis">
  <figcaption><strong>Figure 4:</strong> Sequential sum of squares results comparing regression models with additional predictors.</figcaption>
</figure>

**Explanation**  
Two regression models (`mreg4.1` and `mreg4.2`) of increasing complexity were fitted and compared using the `anova()` function. This allowed calculation of the **sequential sum of squares**, showing how much extra variance each added predictor explained.  

**Reflection & Real-World Application**  
This technique is central to **model selection**. It helps determine which predictors meaningfully improve the model while avoiding overfitting. For instance, a marketing analyst might assess whether adding “social media engagement” to a sales prediction model significantly improves predictive accuracy, or if traditional advertising metrics alone suffice.

---

## Lab 7.7.1: Analyzing Multicollinearity

<figure>
  <img src="6505.png" alt="Multicollinearity Analysis Using VIF">
  <figcaption><strong>Figure 5:</strong> Correlation analysis and VIF results to identify multicollinearity in regression predictors.</figcaption>
</figure>

**Explanation**  
The lab examined multicollinearity using correlation matrices (`cor()`), scatterplot pairs (`pairs()`), and the Variance Inflation Factor (`vif()` function from the `car` package). High VIF values indicate strong correlations among predictors, which can destabilize coefficient estimates.  

**Reflection & Real-World Application**  
Identifying and addressing multicollinearity is crucial in regression. For example, if **advertising budget** and **number of ads** are highly correlated, including both in the same model may distort results. Businesses can resolve this by removing or combining correlated predictors, ensuring the model is both stable and interpretable.

---
## Reproducibility
This work was completed using **RStudio within the uCertify lab environment**.  
- R version: *4.x.x* (uCertify virtual environment)  
- Key packages: `scatterplot3d`, `car`, `ggplot2`, `stripchart`, `anova`  
- Dataset examples: `iris`, cereal dataset (sugar, fiber, ratings).

---

## Skills Demonstrated
- Built and evaluated multiple regression models in R.  
- Visualized relationships with scatterplots, dot plots, and correlation plots.  
- Calculated and interpreted confidence intervals for regression coefficients.  
- Applied ANOVA to assess sequential sums of squares and model fit.  
- Diagnosed multicollinearity using correlation matrices and VIF.  
- Translated technical outputs into actionable business insights.  

---

## Repository Structure
- `README.md` — Full project explanation and reflections.  

---

## License
This repository is licensed under the **MIT License** — meaning you are free to use, modify, and share the materials here, with attribution. See the [LICENSE](LICENSE) file for details.

---


## Tags
`r`, `rstudio`, `multiple-regression`, `model-building`, `predictive-analytics`, `data-visualization`, `confidence-intervals`, `anova`, `multicollinearity`

# An-Embedded-System-for-Eggs-Freshness-Detection
This paper is published at ISDS 2024 [📄 Paper](https://link.springer.com/chapter/10.1007/978-981-97-9613-7_4)

Abstract: chicken eggs contain many natural nutrients rich in antioxidants, such as protein, calcium, phosphorus, and iron. Traditional methods to quantify egg freshness, including laborious sorting and chemical analysis, have been widely used with significant errors and sample destruction. This study introduces a non-destructive method for detecting egg freshness using near-infrared spectroscopy and machine learning models. The research successfully developed a portable embedded system device using a multi-spectral sensor and Raspberry Pi 4B microprocessor for non-invasive egg freshness detection. Our non-invasive proposed system for detecting egg quality is created with an affordable price of around 250 US dollar and is an easily carriable device. Some regression methods, such as Multiple Linear Regression and Support Vector Machine, were utilized to predict egg freshness with a coefficient of determination of 0.8. It was also compared with invasive measurements.
<p align="center">
  <img width="434" height="190" src="https://github.com/user-attachments/assets/4675e069-fab5-427c-8621-dbfecc373f34" />
</p>

<p align="center">
  <strong>Figure 1.</strong> Device schematic diagram
</p>
<p align="center">
  <img width="731" height="264" alt="image" src="https://github.com/user-attachments/assets/78079b2d-f42a-4f32-ad7a-339edc92bbbb" />
</p>

<p align="center">
  <strong>Figure 2.</strong>  Components of Hardware designing process
</p>
<p align="center">
  <img width="895" height="656" alt="image" src="https://github.com/user-attachments/assets/be50cdd6-503a-4d73-8646-0845e934c7f9" />
</p>

<p align="center">
  <strong>Figure 3.</strong> Principle operation of the proposed device
</p>


<p align="center">
  <img width="764" height="417" alt="image" src="https://github.com/user-attachments/assets/e0b0ad4a-820a-4a30-8c7d-1137851cc43f" />
</p>

<p align="center">
  <strong>Figure 4.</strong> Scatter plot result of SVR model with Full wavelengths
</p>

The study introduced a device to predict egg freshness, providing output such as the quality index Haugh unit and the date. The proposed egg freshness prediction device demonstrated good accuracy in real-life testing at a low cost. By utilizing an NIR multi-spectral sensor and regression model, the system showed excellent potential for predicting egg freshness. However, the study did not address certain factors that could affect the system’s performance, including eggshell color, water absorption within the eggs, and eggshell thickness. These factors will be the focus of our next study to increase the accuracy of the machine learning model and the system’s performance. Based on the F-test method, this study has shown significant wavebands that highly impact egg freshness. From this conclusion, some photo-diodes will take the place of the halogen light source to mitigate the power consumption and heat generation. Further data collection will be undertaken to enhance the performance of the system’s regression models. The non-destructive egg freshness measurement device will significantly impact how people perceive egg freshness, even without any prior experience.

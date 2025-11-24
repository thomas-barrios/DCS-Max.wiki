crop2fov is a mod for OpenXR Toolkit, that allows to better crop the rendered FOV, theoretically reducing computational load.

## Sofware and Hardware

Describes the software and hardware used on the test. Test results vary widely on software and hardware variations.

### Software used
- crop2fov mod for OpenXR Toolkit  version v1.3.8
  [https://www.youtube.com/watch?v=CieIQ7cE4CU](https://www.youtube.com/watch?v=CieIQ7cE4CU)
- OpenXR Toolkit version: 1.3.2
  [https://mbucchia.github.io/OpenXR-Toolkit/](https://mbucchia.github.io/OpenXR-Toolkit/)
- DCS version 2.9.21.16552
  [https://www.digitalcombatsimulator.com/en/downloads/world/](https://www.digitalcombatsimulator.com/en/downloads/world/)
- CapFrameX version 1.7.7 beta
  [https://www.capframex.com/download](https://www.capframex.com/download)
- DCS-Max version v1.1.1
  [https://github.com/thomas-barrios/DCS-Max/releases/tag/v1.1.1](https://github.com/thomas-barrios/DCS-Max/releases/tag/v1.1.1)

### Hardware used
- Processor: AMD Ryzen 7 9800X3D
- Memory: 96GB (2 x 48GB) RAM DDR5 6000
- GPU: RTX 4090 OG OC Edition
- Motherboard: ASUS ROG STRIX X870E-E GAMING WIFI
- Disks: 2x SSD XPG S70 Blade 1TB
- DCS Instalation: on dedicated SSD

## Metodology

Describes how the test was performed, what was isolated, intercurrences during the test, and observations.

The test was ran automatically, 3 runs on a default DCS setting, and 3 runs on OpenXR Toolkit installed with the crop2fov mod activated as described in [Posted Wednesday at 07:21 PM ](https://forum.dcs.world/topic/313901-dcs-vr-performance-optimization/page/20/#findComment-5719231)(edited)
crop2fov - OpenXR Toolkit mod. After the runs, the results were aggregate (consolidated) in a single record for comparison.

## Results

Comparison of the data on with variation and control run. Presents the test results, showing data according to what is being tested. This test recorded data independently of the observer, on an automated basis.

| KPI / Results         | crop2fov disabled   | crop2fov enabled    | 
|-----------------------|---------------------|---------------------|
| 0.2% percentile FPS   | 66.5 FPS            | 63.9 FPS (-2.7%)    | 
| 1% percentile FPS     | 68.3 FPS            | 68.6 FPS (+0.4%)    | 
| Average FPS           | 72 FPS              | 72 FPS (identical)  | 

0.2% percentile FPS and 1% percentile FPS were elected as primary and secondary KPIs as per representation KPIs of lowest FPS recorded in gaming session at 0.2% and 1% percentiles, higher values are better.

<img width="988" height="362" alt="image" src="https://github.com/user-attachments/assets/d78f40af-1254-46ea-ad02-a562b2404e18" />

<img width="1423" height="1359" alt="image" src="https://github.com/user-attachments/assets/ccba9e6b-664d-4fa6-b1f8-1a3a1c216f6d" />

## Conclusion

Conclusion if what is being tested is a valid strategy to improve performance or not.

**REDUCED PERFORMANCE** 
Enabling crop2fov reduced performance on the primary KPI in -2.7%.

## Disclaimers

DCS is very sensible on hardware and software, so background services, tasks, other programs running during the test, and even if the computer was restarted just prior the test can impact results. 

Its recommended to replicate the test on your machine to assure results.
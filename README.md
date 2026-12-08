# Awesome Driver Safety [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of data, research, standards, open-source tools and products for preventing driver fatigue and distraction, for fleet safety teams, mobility platforms and ML engineers.

Road crashes kill 1.19 million people a year ([WHO](https://www.who.int/publications/i/item/9789240086517)). Fatigue and distraction are two of the biggest causes and two of the hardest to measure. This list collects the best public resources on both.

Maintained by [WingDriver](https://www.wingdriver.com). Pull requests welcome; see [Contributing](#contributing).

## Contents

- [Key statistics](#key-statistics)
- [Reports and research](#reports-and-research)
- [Regulations and standards](#regulations-and-standards)
- [Datasets](#datasets)
- [Open-source tools](#open-source-tools)
- [Products](#products)
- [Organisations](#organisations)

## Key statistics

| Statistic | Source |
|---|---|
| 1.19 million road traffic deaths a year worldwide | [WHO, 2023](https://www.who.int/publications/i/item/9789240086517) |
| 3,275 US deaths in distraction-affected crashes in 2023 | [NHTSA](https://crashstats.nhtsa.dot.gov/Api/Public/ViewPublication/813703) |
| ~6,326 US deaths in drowsy-driving crashes in 2023 (estimate), vs 633 police-reported | [GHSA, 2026](https://www.ghsa.org/sites/default/files/2026-02/Wake_Up_Call_2026_Update.pdf) |
| $61.7 billion: cost of crashes to US employers in 2023 | [NETS, 2026]([https://trafficsafety.org/wp-content/uploads/2026/07/NETS-Cost-of-Crashes-Update_2026_Final.pdf](https://www.businesswire.com/news/home/20260722134803/en/
)) |

A sourced CSV of these figures: [Drowsy and Distracted Driving Statistics 2026](https://www.kaggle.com/datasets/joocrisstomo/drowsy-and-distracted-driving-statistics-2026)

## Reports and research

- [Global status report on road safety 2023](https://www.who.int/publications/i/item/9789240086517) - WHO's global baseline for the UN Decade of Action.
- [Wake Up Call 2026 Update](https://www.ghsa.org/sites/default/files/2026-02/Wake_Up_Call_2026_Update.pdf) - GHSA on why drowsy driving is underreported about tenfold.
- [Distracted Driving in 2023](https://crashstats.nhtsa.dot.gov/Api/Public/ViewPublication/813703) - NHTSA research note with US distraction and cellphone figures.
- [Costs of Motor Vehicle Crashes to Employers (2026)]([https://trafficsafety.org/wp-content/uploads/2026/07/NETS-Cost-of-Crashes-Update_2026_Final.pdf](https://www.businesswire.com/news/home/20260722134803/en/
)) - NETS on what crashes cost employers, on and off the job.
- [Characteristics of crashes and injuries on delivery motorcycles](https://trid.trb.org/View/1925484) - 26,982 motorcycle-crash patients in Korean ERs; 14.4% were delivery riders.
- [Real-time eye blink detection using facial landmarks](https://vision.fe.uni-lj.si/cvww2016/proceedings/papers/05.pdf) - Soukupová and Čech (2016), the eye aspect ratio (EAR) paper.

## Regulations and standards

- [EU General Safety Regulation (EU) 2019/2144](https://eur-lex.europa.eu/eli/reg/2019/2144/oj) - requires driver drowsiness and attention warning and advanced driver distraction warning in new vehicles.
- [ISO 39001](https://www.iso.org/standard/44958.html) - road traffic safety management systems.
- [Euro NCAP](https://www.euroncap.com/) - safety ratings that reward driver monitoring.
- [GDPR](https://eur-lex.europa.eu/eli/reg/2016/679/oj) - the EU data protection rules that apply to in-cab monitoring of drivers.

## Datasets

- [State Farm Distracted Driver Detection](https://www.kaggle.com/c/state-farm-distracted-driver-detection) - Kaggle competition images of 10 distracted-driving classes.
- [UTA Real-Life Drowsiness Dataset (UTA-RLDD)](https://sites.google.com/view/utarldd/home) - real (not acted) alert, low-vigilant and drowsy videos from 60 participants.
- [Driver Monitoring Dataset (DMD)](https://dmd.vicomtech.org/) - multi-camera dataset for distraction, drowsiness and gaze.
- NTHU Driver Drowsiness Detection (NTHU-DDD) - acted drowsiness videos, day and night, with and without glasses (request access from National Tsing Hua University).
- YawDD - yawning detection videos (available on IEEE DataPort).

## Open-source tools

- [MediaPipe Face Landmarker](https://ai.google.dev/edge/mediapipe/solutions/vision/face_landmarker) - real-time face landmarks on mobile, the usual base for EAR and head pose.
- [OpenCV](https://opencv.org/) - computer vision building blocks.
- [dlib](http://dlib.net/) - classic 68-point face landmark detector.
- [LiteRT (TensorFlow Lite)](https://ai.google.dev/edge/litert) - on-device inference on Android and iOS.
- [Core ML](https://developer.apple.com/machine-learning/core-ml/) - on-device inference on Apple devices.

## Products

Listed alphabetically within each group. Descriptions are kept factual; check each vendor for current features.

**Smartphone-based driver monitoring and telematics**

- [Cambridge Mobile Telematics](https://www.cmt.ai/) - smartphone and sensor telematics, widely used by insurers.
- [WingDriver](https://www.wingdriver.com) - on-device AI on the driver's phone (app or SDK) that detects fatigue, distraction and phone use, for ride-hailing, delivery and fleets. *(Maintainer.)*

**AI dashcams and video telematics**

- [Lytx](https://www.lytx.com/) - video telematics (DriveCam).
- [Motive](https://gomotive.com/) - fleet platform with AI dashcams.
- [Nauto](https://www.nauto.com/) - AI driver-safety device for fleets.
- [Netradyne](https://www.netradyne.com/) - AI camera systems for fleets (Driver•i).
- [Samsara](https://www.samsara.com/) - fleet platform with AI dashcams.

**Telematics platforms**

- [Geotab](https://www.geotab.com/) - telematics platform with a marketplace of add-on solutions.

## Organisations

- [ETSC](https://etsc.eu/) - European Transport Safety Council, including work-related road safety.
- [GHSA](https://www.ghsa.org/) - Governors Highway Safety Association (US).
- [NETS](https://trafficsafety.org/) - Network of Employers for Traffic Safety.
- [NHTSA](https://www.nhtsa.gov/) - US National Highway Traffic Safety Administration.
- [WHO road safety](https://www.who.int/health-topics/road-safety) - World Health Organization.

## Contributing

Add a resource with a pull request: one line, a link, and a factual description. No affiliate links. Every statistic needs a primary source.

## License

[CC0](https://creativecommons.org/publicdomain/zero/1.0/)

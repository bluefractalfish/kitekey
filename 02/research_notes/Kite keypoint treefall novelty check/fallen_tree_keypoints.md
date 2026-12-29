# Prior work on keypoint / point / line / vector detection of fallen trees (novelty check, as of 28 Dec 2026)

Scope: fallen / windthrown / downed trees, logs and coarse woody debris only. Verification level is stated per item: **[full text]** = body text read; **[partial]** = long page truncated, or only project page / abstract / metadata read; **[snippet]** = search-result snippet only, page could not be opened (HTTP 403 or oversized PDF).

Headline: across about 30 searches and about 35 page fetches, **no publication, preprint, thesis or conference abstract was found that trains a keypoint / pose-estimation model on fallen trees in aerial, UAV, satellite or lidar data.** The only artefact found that does so is a public GitHub repository, `bluefractalfish/treeangle`, which uses exactly the four-point kite scheme and ships a ViT-B keypoint detector; its account name matches the git user of this project, so it appears to be the draft authors' own tool, not independent prior art (see Q1).

---

## Q1. Has anyone used keypoint / pose estimation for fallen trees, windthrow, downed logs or coarse woody debris? How many keypoints, which ones?

### Takeaway
No independent prior work found. The nearest hits are (a) the authors' own public QGIS plugin with a shipped keypoint model, (b) a 2025 Chinese patent that uses 3 tree keypoints from a fixed ground camera to decide whether a standing street tree has tilted or fallen, and (c) keypoint models on standing trees (out of scope, listed for the record).

### Cited Findings

**1. TreeAngle (GitHub repository `bluefractalfish/treeangle`), undated, no paper. [partial: README as rendered by fetch tool]**
- URL: https://github.com/bluefractalfish/treeangle
- What it is: "a QGIS plugin for marking fallen trees in aerial imagery". Annotator clicks four points in order: base or trunk break, tree tip, left crown edge, right crown edge. — [TreeAngle](https://github.com/bluefractalfish/treeangle)
- Outputs: an annotation layer with kite geometry, measurements and damage attributes, plus a fall-vector layer (line base to tip), linked by `tree_id`; exports COCO keypoint JSON, PNG/GeoTIFF crops, WebDataset shards. — [TreeAngle](https://github.com/bluefractalfish/treeangle)
- Model: README says "The plugin ships one model, vitb_t1x" (described as a ViT-B keypoint detector) and a DETECT feature that writes model output as editable kites; it cautions "The shipped model was trained and tested on a single scene". — [TreeAngle](https://github.com/bluefractalfish/treeangle)
- 29 commits; no commit dates, releases or associated paper visible on the fetched page. — [TreeAngle](https://github.com/bluefractalfish/treeangle)
- Relevance: this is a public disclosure of the same four-landmark kite scheme plus a trained keypoint detector. The account name is identical to this project's git user, so it is almost certainly the draft's own code. It does not undercut a "nobody else" claim, but the paper should cite it as its own software rather than be silent, and reviewers who search will find it.

**2. CN119495029B, "Tree fall detection method and system combined with reference image analysis" (结合参照物图像分析的树木倒伏检测方法及系统), Yuntu Information Technology (Hangzhou) Co., Ltd.; filed 2025-01-20, published as CN119495029A 2025-02-21, granted 2025-03-25. [partial: description read, claims section truncated]**
- URL: https://patents.google.com/patent/CN119495029B/en
- Sensor: periodic images from a "low-altitude camera" (one embodiment a fixed-position camera; an optional embodiment adds drones/overhead cameras for multi-view 3D reconstruction). — [CN119495029B](https://patents.google.com/patent/CN119495029B/en)
- Representation: a pre-trained "tree and reference keypoint detection model". Three tree keypoints (crown, trunk, root/base) and two reference-object keypoints (top and bottom of a street lamp or utility pole). Lines are fitted through each keypoint set and the included angle is thresholded into normal / inclined / fallen. — [CN119495029B](https://patents.google.com/patent/CN119495029B/en)
- Direction: on a detected fall the system "determines the fall direction from the tree's position in the image and its guiding angle" (fetch-tool paraphrase); no 0-360 geographic azimuth convention was found in the text read. — [CN119495029B](https://patents.google.com/patent/CN119495029B/en)
- Does NOT: detect already-fallen trees in nadir aerial/UAV imagery; it monitors standing trees over time. No crown-width keypoints, no stem length / crown width / area, no multispectral data, no tornado or forest application.

**3. Standing-tree keypoint models (out of scope, noted only because they are the nearest tree-keypoint precedents).**
- Grondin, V., Pomerleau, F., Giguère, P. (2022). "Training Deep Learning Algorithms on Synthetic Forest Images for Tree Detection." arXiv:2210.04104. Five keypoints per tree (felling cut, right and left diameter, middle, top) via an optional keypoint branch on Mask R-CNN; ground-level harvester viewpoint, trees within 10 m of the camera. **[snippet]** — [arXiv 2210.04104](https://arxiv.org/pdf/2210.04104)
- Grondin, V., Fortin, J.-M., Pomerleau, F., Giguère, P. (2022). "Tree Detection and Diameter Estimation Based on Deep Learning." arXiv:2210.17424; journal DOI 10.1093/forestry/cpac043. Abstract reports "centimeter accurate keypoint estimations". **[partial: abstract page]** — [arXiv 2210.17424](https://arxiv.org/abs/2210.17424)
- BranchPoseNet: YOLOv8 pose model detecting whorl keypoints on tree stems in laser scanning data; not windthrow. **[snippet]** — [arXiv 2409.14755](https://arxiv.org/abs/2409.14755v1)
- None of these three was reported to handle fallen trees in the text seen.

**4. Negative results for this question (searches that returned no keypoint work on fallen trees).**
- "fallen tree keypoint detection UAV deep learning": only box detection (Faster R-CNN / RetinaNet on fallen Acacia, Lake Nakuru) and deadwood segmentation. — [arXiv 2204.07096](https://arxiv.org/abs/2204.07096v1)
- "YOLO-pose fallen tree windthrow root tip keypoints": nothing; returned segmentation work and BranchPoseNet.
- "fallen trees / windthrown / downed trees" with "HRNet" OR "Keypoint R-CNN" OR "CenterNet" OR "pose estimation": nothing; returned Mask R-CNN, U-Net and change-detection work only. — [Forests 16(11) 1730](https://doi.org/10.3390/f16111730), [Remote Sens. 12(7) 1145](https://www.mdpi.com/2072-4292/12/7/1145)
- "treefall keypoint pose estimation tornado ... arXiv 2025 2026": nothing.
- Chinese-language query "倒木 关键点检测 无人机 倒伏方向 深度学习": nothing relevant (returned pine-wilt, rice-lodging and a 2014 manual UAV fallen-tree survey). — [PMC4184894](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4184894/)
- Roboflow Universe search "fallen tree keypoint detection" (first 12 results): all keypoint-type projects were human fall / human pose datasets; no fallen-tree keypoint dataset. A "Fallen Trees" project exists but with no published description and unknown label type. — [Roboflow Universe](https://universe.roboflow.com/steve-chun/fallen-trees-1dfmg)
- A 2026 follow-up by the leading tornado-treefall group (Nasimi & Wood) does not mention keypoints, pose estimation or oriented boxes, including as future work. — [Remote Sens. 18(1) 141](https://www.mdpi.com/2072-4292/18/1/141)

### Inferences
- The specific claim "nobody has used a kite-based keypoint model" survived every search made. A broader claim, "nobody has used keypoint detection for already-fallen trees in aerial imagery", also survived, with the patent in item 2 as the one tree-fall keypoint precedent that should be distinguished (ground camera, standing trees, tilt angle against a reference pole).
- "To the best of our knowledge" wording remains appropriate: the web-search tool indexes arXiv, Chinese-language and conference-abstract literature unevenly.

### Gaps
- Could not query Google Scholar, Semantic Scholar, CNKI, EarthArXiv, ESSOAr or SSRN directly; coverage of those is via general web search only.
- TreeAngle commit dates not retrieved, so the public-disclosure date of the kite scheme is unknown.
- Claims of CN119495029B were not read (page truncated at 100k of 133k characters).

---

## Q2. Has anyone detected fallen trees as directed vectors or line segments (LSD, Hough, root-to-tip vectors, arrows) in imagery or lidar?

### Takeaway
Yes, extensively, but as lines or masks, never as learned landmarks. Line-based methods (LSD, Hough, template matching, lidar line fitting) give axial orientation only. Directed 0-360 per-tree fall vectors exist in the tornado literature, obtained by post-processing: trunk-mask taper (Nasimi & Wood 2024, 2026) or image processing (Rhee et al. 2021; Butt et al. 2024).

### Cited Findings

**A. Tornado treefall, directed vectors**

**A1. Nasimi, M.; Wood, R.L. (2024). "Using Deep Learning and Advanced Image Processing for the Automated Estimation of Tornado-Induced Treefall." Remote Sensing 16(7), 1130. DOI 10.3390/rs16071130. [partial: first 100k of 119k characters read]**
- Sensor: visible-spectrum (RGB) fixed-wing UAS orthomosaics, about 2 cm GSD, 1024x1024 tiles, leaf-off; Land Between the Lakes, KY, December 2021 EF-4 track. — [Nasimi & Wood 2024](https://www.mdpi.com/2072-4292/16/7/1130)
- Representation: polygon instance masks from YOLOv8x-seg, two classes (treefall trunk, root ball); trunk label covers "the visible portion of the tree trunk". No keypoints. — [Nasimi & Wood 2024](https://www.mdpi.com/2072-4292/16/7/1130)
- Direction: directed, from taper. Third-degree regression through the trunk midline, edge widths, taper rate; "the top of the tree is identified in the direction where the taper rate is negative". A per-tree arrow with start and end points in WGS-84 is output. An explicit 0-360 convention was not found in the text read. — [Nasimi & Wood 2024](https://www.mdpi.com/2072-4292/16/7/1130)
- Outputs: per-tree direction arrow; 75 m x 75 m grid with "the median direction of fallen trees" for cells with at least 10 trees. 907,863 detections, 788,332 after filtering. Direction accuracy 73.22% (weighted) on about 2,300 manually annotated trees. — [Nasimi & Wood 2024](https://www.mdpi.com/2072-4292/16/7/1130)
- Limitation stated: "the mispredicted angles have a 180-degree error"; root-ball class is "not explicitly utilized in the current treefall detection algorithm". — [Nasimi & Wood 2024](https://www.mdpi.com/2072-4292/16/7/1130)
- Does NOT: use keypoints; use crown extent, crown width or kite area; use multispectral bands; use root balls for direction.

**A2. Nasimi, M.; Wood, R.L. (2026). "Shape-Aware Refinement of Deep Learning Detections from UAS Imagery for Tornado-Induced Treefall Mapping." Remote Sensing 18(1), 141. DOI 10.3390/rs18010141 (published 31 Dec 2025). [full text, read in two parts]**
- Sensor: UAS nadir orthomosaics, GSD about 1.1 to 4.7 cm; 5,400 annotated 1024x1024 tiles. — [Nasimi & Wood 2026](https://www.mdpi.com/2072-4292/18/1/141)
- Representation: YOLO11x-seg polygon masks, classes treefall and root ball; shape-aware NMS and fragment merging on masks. Bounding boxes recorded but not used. No keypoints, pose or oriented boxes. — [Nasimi & Wood 2026](https://www.mdpi.com/2072-4292/18/1/141)
- Direction: "the orientation vectors computed after taper analysis"; merged fragments combined by a confidence-, length- and taper-weighted average of signed angles. Reported 76.4% and 77.1% "instance-level orientation agreement accuracy in two validation zones". — [Nasimi & Wood 2026](https://www.mdpi.com/2072-4292/18/1/141)
- Root balls: "orientation analysis depended on trunk geometry, while root ball shape was derived from best-fit ellipses", so root balls are not used for direction. — [Nasimi & Wood 2026](https://www.mdpi.com/2072-4292/18/1/141)
- Per-tree outputs: polygon, orientation vector, segment length, thickness, taper rate, confidence. — [Nasimi & Wood 2026](https://www.mdpi.com/2072-4292/18/1/141)
- Does NOT: mention keypoints / pose / OBB even as future work; state a 0-360 convention; discuss 180-degree ambiguity explicitly; output crown width or area.

**A3. Butt, D.G.; Jaffe, A.L.; Miller, C.S.; Kopp, G.A.; Sills, D.M.L. (2024). "Automated Large-Scale Tornado Treefall Detection and Directional Analysis Using Machine Learning." Artificial Intelligence for the Earth Systems 3(1), e230062. DOI 10.1175/AIES-D-23-0062.1. [partial: Crossref abstract only; AMS, UWO repository, ResearchGate and Semantic Scholar all returned HTTP 403]**
- A machine learning and image-processing model that extracts fallen trees from large aerial images, determines fall directions and produces an area-averaged treefall vector map ("TrIDA maps"); median direction difference 13.3 degrees versus manual directions for the Alonsa, Manitoba tornado. — [Crossref record](https://api.crossref.org/works/10.1175/AIES-D-23-0062.1)
- A search snippet attributed to this paper mentions "a dataset of nearly half a million trees labeled with their geographic location and fall direction". **[snippet]** — [ResearchGate record](https://www.researchgate.net/publication/377614557_Automated_large-scale_tornado_treefall_detection_and_directional_analysis_using_machine_learning)
- Not verified: the detector architecture, per-tree representation, and how the 180-degree ambiguity is resolved.

**A4. Rhee, D.M.; Lombardo, F.T.; Kadowaki, J. (2021). "Semi-automated tree-fall pattern identification using image processing technique: Application to Alonsa, MB tornado." Journal of Wind Engineering and Industrial Aerodynamics 208, 104399. DOI 10.1016/j.jweia.2020.104399. [snippet + Crossref metadata; publisher and Illinois pages returned 403]**
- Identifies downed trees in aerial photographs and determines tree-fall direction; versus manual identification, 59% of samples differed by less than 20 degrees and 73% by less than 45 degrees. — [search summary of Illinois Experts record](https://experts.illinois.edu/en/publications/semi-automated-tree-fall-pattern-identification-using-image-proce/); bibliographic data from [Crossref](https://api.crossref.org/works/10.1016/j.jweia.2020.104399)
- A later paper characterises it as: "the median fall direction of the downed trees was determined using the Hough Transformation and the relative position between the leaf and stem pixels" (snippet from the Butt et al. text), and Nasimi & Wood 2026 cite it as having "reported only 59% of predictions within a ±20°". — [UWO repository copy of Butt et al.](https://uwo.scholaris.ca/server/api/core/bitstreams/6af0ad53-ebd4-4a9c-a7a1-a7086909f6ed/content); [Nasimi & Wood 2026](https://www.mdpi.com/2072-4292/18/1/141)
- Not deep learning; output is a median direction per area per the snippet, not a per-tree landmark set.

**A5. Tirone, E.; Wagner, M.A.; Chen, Z.; Candela, D.; Rasmussen, E.; Coniglio, M.C. (2024). "Automated Treefall Detection using Zero-Shot Deep Learning." Presentation 16B.5, 23rd Conf. on Artificial Intelligence for Environmental Science, 104th AMS Annual Meeting, Baltimore, 1 Feb 2024. [abstract read]**
- Applies Meta's Segment Anything Model zero-shot to UAS SfM orthomosaics from the PERiLS campaign: "We demonstrate that the SAM provides an avenue to create tornado damage datasets with minimal time and effort". — [AMS abstract](https://ams.confex.com/ams/104ANNUAL/webprogram/Paper439466.html)
- The abstract does not say how, or whether, treefall direction is obtained. Masks only; no keypoints.

**A6. Hong, E. (University of Western Ontario thesis), AI-based treefall identification. [snippet only; repository returned 403]** — [UWO ETD 10343](https://ir.lib.uwo.ca/etd/10343). Title, year and method not verified.

**B. Line-segment detection in imagery (axial)**

**B1. Ritter, T.; Gollob, C.; Kraßnitzer, R.; Stampfer, K.; Nothdurft, A. (2022). "A Robust Method for Detecting Wind-Fallen Stems from Aerial RGB Images Using a Line Segment Detection Algorithm." Forests 13(1), 90. DOI 10.3390/f13010090. [full text]**
- Sensor: aerial RGB orthomosaics (UAV and airplane), GSD 11.84 to 20.02 cm; reference of 6,794 manually digitised stems on 36 blowdown areas. — [Ritter et al. 2022](https://www.mdpi.com/1999-4907/13/1/90)
- Representation: georeferenced line segments from the LSD algorithm (Grompone von Gioi), merged when within 8 m and ±5 degrees; no learning. — [Ritter et al. 2022](https://www.mdpi.com/1999-4907/13/1/90)
- Direction: axial. The method "did not allow for differentiation between the top and base of the stems, only the 0° to 180° range was regarded". — [Ritter et al. 2022](https://www.mdpi.com/1999-4907/13/1/90)
- Outputs: stem count, location, length (bias about -60%), azimuth. Because trees are "represented by lines and not by polygons", no diameter or volume. No root plates. — [Ritter et al. 2022](https://www.mdpi.com/1999-4907/13/1/90)

**B2. Panagiotidis, D.; Abdollahnejad, A.; Surový, P.; Kuželka, K. (2019). "Detection of fallen logs from high-resolution UAV images." New Zealand Journal of Forestry Science 49. DOI 10.33494/nzjfs492019x26x. [partial: abstract page]**
- UAV RGB; "line template matching algorithm" with morphological filters, edge detection and Hough transform; 136 linear objects found, 92 detected as fallen logs. — [Panagiotidis et al. 2019](https://mail.nzjforestryscience.nz/index.php/nzjfs/article/view/26)
- The abstract page does not state per-log length or orientation outputs, nor directed versus axial.

**B3. Pirotti, F.; Travaglini, D.; Giannetti, F.; Kutchartt, E.; Bottalico, F.; Chirici, G. (2016). "Kernel feature cross-correlation for unsupervised quantification of damage from windthrow in forests." ISPRS Archives XLI-B7, 17-22. DOI 10.5194/isprsarchives-XLI-B7-17-2016. [first 3 pages of PDF read]**
- RGB aerial imagery at 0.2 m GSD; a 13x13 pixel kernel with a linear-feature representation of a cylinder "applied at different rotation angles (from 0° to 170° at 10° steps)"; normalised cross-correlation statistics regressed against damaged volume for 10 areas (SVM R-squared 0.92). — [Pirotti et al. 2016](https://isprs-archives.copernicus.org/articles/XLI-B7/17/2016/isprs-archives-XLI-B7-17-2016.pdf)
- Axial by construction (0 to 170 degrees); output is area-level volume, not per-tree objects or direction.

**B4. Polewski, P.; Shelton, J.; Yao, W.; Heurich, M. (2021). "Instance segmentation of fallen trees in aerial color infrared imagery using active multi-contour evolution with fully convolutional network-based intensity priors." ISPRS Journal of Photogrammetry and Remote Sensing 178, 297-313; arXiv:2105.01998. [partial: abstract; PDF too large to fetch]**
- Aerial colour-infrared (multispectral) imagery, 10 cm GSD, Bavarian Forest National Park; individual stems segmented by multiple active contours over FCN semantic maps, with an explicit shape model; evaluated "on both the polygon and line segment level", up to 0.93 precision and 0.82 recall; baseline is "an iterative sample consensus line segment detection". — [arXiv 2105.01998](https://arxiv.org/abs/2105.01998)
- The abstract mentions no stem direction, root/top distinction or length output. This is the closest prior multispectral fallen-stem instance work found; it is mask/contour based, not keypoint based.

**B5. Reder, S.; Mund, J.-P.; Albert, N.; Waßermann, L.; Miranda, L. (2022). "Detection of Windthrown Tree Stems on UAV-Orthomosaics Using U-Net Convolutional Networks." Remote Sensing 14(1), 75. DOI 10.3390/rs14010075; and Reder, S.; Kruse, M.; Miranda, L.; Voss, N.; Mund, J.-P. (2025). "Unveiling wind-thrown trees: Detection and quantification of wind-thrown tree stems on UAV-orthomosaics based on UNet and a heuristic stem reconstruction." Forest Ecology and Management 578, 122411. DOI 10.1016/j.foreco.2024.122411. [partial: WINMOL Analyzer project page; journal full texts not opened]**
- UAV RGB orthomosaics, GSD below 3 cm. U-Net semantic stem map, then "bottom-up object detection based on a skeletonization algorithm" with a heuristic voting system that merges skeleton segments and reconstructs occluded stem parts. — [WINMOL Analyzer](https://stefanreder.github.io/WINMOL_Analyzer/index.html)
- Outputs: a "line vector layer of the detected tree stems"; point vectors of measuring nodes with diameter and measuring angle; "the diameter is determined every 25 cm, and the volume is calculated as sum of truncated cone volumes". — [WINMOL Analyzer](https://stefanreder.github.io/WINMOL_Analyzer/index.html)
- The project page describes no root-to-tip direction, no root plate detection and no explicit endpoint output. This is the "mask plus skeleton" representative.

**B6. Furukawa, F.; Morimoto, J.; Yoshimura, N.; Koi, T.; Shibata, H.; Kaneko, M. (2022). "UAV Video-Based Approach to Identify Damaged Trees in Windthrow Areas." Remote Sensing 14(13), 3170. DOI 10.3390/rs14133170. [full text]**
- DJI Phantom RTK 4K video as full motion video; **manual** interpretation: "One feature line was created for each fallen tree, and one feature point for each snapped tree". No deep learning; authors recommend it as future work. — [Furukawa et al. 2022](https://www.mdpi.com/2072-4292/14/13/3170)
- Per-tree: line length and position error; no stated root-to-top direction. 111 fallen trees versus 105 in ground survey on 0.37 ha.

**C. Lidar line / segment detection (axial)**

**C1. Lindberg, E.; Hollaus, M.; Mücke, W.; Fransson, J.E.S.; Pfeifer, N. (2013). "Detection of lying tree stems from airborne laser scanning data using a line template matching algorithm." ISPRS Annals II-5/W2, 169-174. DOI 10.5194/isprsannals-II-5-W2-169-2013. [full text PDF read locally]**
- ALS point cloud; a 0.5 x 10 m line template "rotated in steps of 2°", angle of maximum support stored per raster cell; "Line elements are vectorized based on the raster to represent lying tree stems", each "with length 2 × dmax and angle αmax" (dmax = 5 m in the stem step). — [Lindberg et al. 2013](https://isprs-annals.copernicus.org/articles/II-5-W2/169/2013/isprsannals-II-5-W2-169-2013.pdf)
- 845 lines detected, 268 linked to the 651 field-measured stems; ditches and roads also produce lines. — [Lindberg et al. 2013](https://isprs-annals.copernicus.org/articles/II-5-W2/169/2013/isprsannals-II-5-W2-169-2013.pdf)
- Field reference recorded root-end GPS position and horizontal direction, but the detected lines are fixed-length templates with an angle only: no root/top end, no true length.

**C2. Polewski, P.; Yao, W.; Heurich, M.; Krzystek, P.; Stilla, U. (2014/2015). Fallen-tree detection in ALS point clouds via Normalized Cut. ISPRS Annals II-3, 111 (2014); ISPRS J. Photogramm. Remote Sens. (2015), ScienceDirect PII S0924271615000271. [snippet]**
- Point cloud split into short segments that are clustered into individual stems with Normalized Cut, "building understanding from the single point level, through the segment level, to the object (fallen tree) perspective"; segment-pair features include a "starting point and direction" group; trained on simulated fallen trees. — [ScienceDirect abstract](https://www.sciencedirect.com/science/article/abs/pii/S0924271615000271); [PCV14 paper](http://www.stilla.de/pub/2014/polewski_co_stilla_pcv14_pap.pdf)
- The direction vector is used to merge segments; no root-versus-top fall direction was reported in the snippets.

**C3. Heinaro, E.; et al. (2023). "Evaluating Factors Impacting Fallen Tree Detection from Airborne Laser Scanning Point Clouds." Remote Sensing 15(2), 382. DOI 10.3390/rs15020382. [snippet]**
- Compares line-detection-based fallen-tree mapping at 15 and 285 points/m²; "a line-detection-based fallen tree detection approach is sensitive to noise, thus generating a large number of false detections, especially with high-point-density data". — [Heinaro et al. 2023](https://mdpi.com/2072-4292/15/2/382)

**C4. FallenTreeDetection3D (GitHub, user saugatadhikari; no paper listed). [README read]**
- "Fallen tree detection from 3D point clouds over tornado-affected regions"; PointNet++ part segmentation on aerial lidar, "separating standing trees from fallen trees so that individual downed stems can be extracted". Fall direction is not mentioned. — [GitHub](https://github.com/saugatadhikari/FallenTreeDetection3D)

**D. Mask or box detectors with no direction (for completeness)**
- Brandao, I.; Fidalgo, B.; Salas-González, R. (2025). "Storm Damage and Planting Success Assessment in Pinus pinaster Aiton Stands Using Mask R-CNN." Forests 16(11), 1730. DOI 10.3390/f16111730. DJI Mavic 3M, RGB orthomosaics, Mask R-CNN polygons; no direction, no per-tree geometry. **[full text]** — [Brandao et al. 2025](https://www.mdpi.com/1999-4907/16/11/1730)
- Kislov & Korznikov (2020), "Automatic Windthrow Detection Using Very-High-Resolution Satellite Imagery and Deep Learning", Remote Sensing 12(7), 1145. DOI 10.3390/rs12071145. U-Net-like CNN on satellite imagery, area mapping. **[snippet]** — [Remote Sens. 12(7) 1145](https://www.mdpi.com/2072-4292/12/7/1145)
- Dietenberger et al. (2025), "Accurate Mapping of Downed Deadwood in a Dense Deciduous Forest Using UAV-SfM Data and Deep Learning", Remote Sensing 17(9), 1610. DOI 10.3390/rs17091610. CNN on UAV RGB, evaluated at area, length and object levels; volume derived. No orientation output reported in snippets. **[snippet]** — [Dietenberger et al. 2025](https://dx.doi.org/10.3390/rs17091610)
- GIBN-Net (2026), windthrown eucalyptus after typhoons, UAV imagery, detection and boundary segmentation; no fall direction in the abstract. ScienceDirect PII S1569843226000373. **[snippet; page returned 403]** — [ScienceDirect](https://www.sciencedirect.com/science/article/pii/S1569843226000373)
- Fallen Acacia xanthophloea, Lake Nakuru: Faster R-CNN and RetinaNet boxes on UAV RGB (RetinaNet 38.9% precision, 57.9% recall). ISPRS Annals V-3-2022, 455; arXiv:2204.07096. **[snippet]** — [arXiv 2204.07096](https://arxiv.org/abs/2204.07096v1)

**E. Oriented bounding boxes**
- Search "oriented bounding box fallen trees windthrow UAV YOLO OBB direction" found no study using OBB detection for fallen trees. A 2026 animal-tracking preprint notes that common YOLO-OBB implementations limit angles to a 180-degree range, so head and tail cannot be told apart. — [arXiv 2603.03604](https://arxiv.org/html/2603.03604)

### Inferences
- Directed per-tree fall vectors from UAV imagery are not new: Nasimi & Wood (2024, 2026) already output a per-tree arrow with start and end points, and Butt et al. (2024) and Rhee et al. (2021) output fall directions. The draft's novelty therefore lies in the representation (four learned landmarks with visibility flags, which makes base and tip explicit) and in the extra attributes (crown width, kite area), not in "directed azimuth per tree" as such. The novelty sentence should be worded accordingly.
- The taper-based route has a documented failure mode ("mispredicted angles have a 180-degree error"), which is the natural comparison point for a base/tip keypoint model.
- The start and end points of Nasimi & Wood's arrows are functionally a base/tip pair derived from a mask; a careful reviewer may raise this. They are computed, not detected as keypoints.
- All line-based methods found (Ritter, Lindberg, Pirotti, Panagiotidis as far as verified) are axial.

### Gaps
- Butt et al. 2024 and Rhee et al. 2021 full texts were not readable (403); their per-tree representation and ambiguity-resolution logic are known only from abstracts and third-party snippets. These two should be read manually before the claim is finalised.
- Polewski et al. 2021 full text (stem shape parameterisation) not opened; ISPRS-journal version DOI not retrieved.
- Not opened and not confirmed by any source in this session, though they came up as cited names in reference lists: Mücke et al. 2013 and Nyström et al. 2014 (ALS fallen/windthrown trees), Heinaro et al. 2021 (Forest Ecology and Management), Thiel et al. 2020 (Hainich CWD mapping), Inoue et al. 2014 (manual UAV survey, PMC4184894). A snippet also mentions an unnamed study using edge filters plus Hough transform on 3 cm UAV imagery of wind-thrown logs; its citation was not resolved.
- No satellite-based per-tree direction work was found; satellite work found was area mapping only.

---

## Q3. Has anyone detected root plates / root wads or crowns separately in order to give a fallen stem a direction?

### Takeaway
Root balls are detected as a separate class in the Nasimi & Wood pipeline, but both papers state they are not used for direction. Root-plate detection from lidar exists (Godziek) for geomorphic purposes, not for fall direction. Rhee et al. 2021 reportedly use leaf versus stem pixel positions (a crown cue) to orient trees.

### Cited Findings
- Nasimi & Wood 2024 annotate and segment a root-ball class, but it is "not explicitly utilized in the current treefall detection algorithm". — [Nasimi & Wood 2024](https://www.mdpi.com/2072-4292/16/7/1130)
- Nasimi & Wood 2026: "orientation analysis depended on trunk geometry, while root ball shape was derived from best-fit ellipses"; root-ball evaluation limited by small sample size. — [Nasimi & Wood 2026](https://www.mdpi.com/2072-4292/18/1/141)
- Rhee et al. 2021, as described in a later paper's text: median fall direction from "the Hough Transformation and the relative position between the leaf and stem pixels". **[snippet, not verified in the original]** — [UWO repository copy of Butt et al.](https://uwo.scholaris.ca/server/api/core/bitstreams/6af0ad53-ebd4-4a9c-a7a1-a7086909f6ed/content)
- Godziek, EGU23-8933: "an automatic method for the detection of root plates and for biotransport estimation, based on point cloud data"; a related University of Silesia doctoral dissertation (supervisor Ł. Pawlik) reports root-plate detection on lidar-derived rasters with TPR 66.04% and FPR 0.89% at one threshold. **[snippet]** — [EGU23-8933](https://meetingorganizer.copernicus.org/EGU23/EGU23-8933.html); [dissertation PDF](https://www.bip.us.edu.pl/sites/default/files/2026-03/Rozprawa_doktorska.pdf)
- A 2026 forest-disturbance dataset defines its windthrow class as uprooted or fallen trees "often with attached root plates", as a class description only. **[snippet]** — [Scientific Data 2026](https://www.nature.com/articles/s41597-026-07084-8)
- Search for "root plate / root wad / rootwad / root ball detection deep learning UAV windthrow" found no UAV deep-learning root-plate detector other than the Nasimi & Wood root-ball class.

### Inferences
- No work found pairs a detected root plate with a detected crown or tip to orient a stem. The idea is latent in Nasimi & Wood's two-class labels but unused there.
- The draft's left/right crown-extreme landmarks have no counterpart in any fallen-tree work found.

### Gaps
- Godziek dissertation and EGU abstract not opened; whether root-plate position is ever used to infer fall direction there is unknown.
- Rhee et al. leaf/stem mechanism not verified in the original paper.

---

## Q4. Are there keypoint approaches for felled logs / timber in forestry operations that are close analogues?

### Takeaway
No log-keypoint method for felled logs was confirmed. Forestry-operations work on logs uses instance segmentation, oriented boxes, grasp-point regression or point clouds. The keypoint precedent in forestry machines is on standing trees (Grondin et al.), and one source explicitly says extending it to bucked logs would need new keypoint annotation.

### Cited Findings
- A Norwegian log-loading study notes that a keypoint-based method was built on a harvesting dataset and that "applying this keypoint-based method to log loading requires the labor-intensive annotation of a dataset of bucked logs with keypoints". **[snippet; source page not identified with certainty, returned alongside Silva Fennica article 23062]** — [Silva Fennica 23062](https://silvafennica.fi/article/23062)
- Steininger, D.; Simon, J.; Trondl, A.; Murschitz, M. (2025). "TimberVision: A Multi-Task Dataset and Framework for Log-Component Segmentation and Tracking in Autonomous Forestry Operations." WACV 2025; arXiv:2501.07360. More than 2k RGB images, about 51k trunk components (cut and lateral surfaces); oriented object detection and instance segmentation fused into unified trunk representations with derived geometric properties and tracking. No keypoints mentioned on the abstract page. **[partial: abstract]** — [arXiv 2501.07360](https://arxiv.org/abs/2501.07360)
- Fortin et al. (2022). "Instance Segmentation for Autonomous Log Grasping in Forestry Operations." arXiv:2203.01902. Compares three architectures for individual log detection and segmentation (two region-based, one attention-based). **[snippet]** — [arXiv 2203.01902](https://arxiv.org/abs/2203.01902v2)
- Gietler et al. (2022). "Forestry Crane Automation using Learning-based Visual Grasping Point Prediction." IEEE Sensors Applications Symposium. DOI 10.1109/SAS54819.2022.9881370. A learned visual grasp-point detector for a retrofitted log crane. **[snippet]** — [IEEE Xplore](https://ieeexplore.ieee.org/document/9881370/)
- "Learning Grasp Targeting from Point Clouds for Log Pile Clearing on a Hydraulic Crane" (2026 preprint, arXiv:2610.07613): grasp position and yaw from unsegmented point clouds. **[snippet]** — [arXiv 2610.07613](https://arxiv.org/pdf/2610.07613)
- Log-end measurement work uses Mask R-CNN / Cascade Mask R-CNN with Deep SORT, or YOLOv5 box width, not keypoints. **[snippet]** — [Forests 15(11) 1884](https://www.mdpi.com/1999-4907/15/11/1884); [arXiv 2507.17219](https://arxiv.org/html/2507.17219v1)
- Searches "log keypoint detection forestry harvester log pose estimation", "log end detection keypoints timber pile" and "log grasp detection forestry crane keypoint" returned no keypoint model for felled logs.

### Inferences
- TimberVision's oriented boxes plus cut-surface / lateral-surface components are the closest ground-level analogue to giving a log two distinguishable ends, but via component segmentation, not keypoints.
- Grasp-point prediction is a single-point regression per log and is conceptually adjacent, yet it encodes no base/tip semantics.

### Gaps
- Full texts of TimberVision, Fortin et al. and Gietler et al. were not read; a keypoint head in any of them cannot be completely excluded from abstracts alone.
- The exact source of the "bucked logs with keypoints" sentence was not opened.

---

## Q5. Any preprints, theses or conference abstracts from 2022-2026 that do this?

### Takeaway
None found that use keypoints for fallen trees. The 2022-2026 grey literature located is mask-based (SAM zero-shot AMS abstract; a UWO thesis), lidar part segmentation (GitHub), or the authors' own TreeAngle repository.

### Cited Findings
- AMS 104th Annual Meeting 2024, 16B.5, Tirone et al.: zero-shot SAM on PERiLS UAS orthomosaics; masks, no direction method in the abstract. — [AMS abstract](https://ams.confex.com/ams/104ANNUAL/webprogram/Paper439466.html)
- An AMS 2020 abstract, 7B.4 "Detecting and Classifying Tornado Damage Utilizing Deep Neural Networks and UAS-Based Imagery", surfaced by title only; not opened. **[snippet]** — [AMS 2020 7B.4](https://ams.confex.com/ams/2020Annual/webprogram/Paper367174.html)
- UWO thesis by E. Hong on AI-based treefall identification. **[snippet; 403]** — [UWO ETD 10343](https://ir.lib.uwo.ca/etd/10343)
- Illinois thesis (IDEALS item 118554) with a chapter on automated tree-fall pattern identification, corresponding to Rhee et al. 2021. **[snippet; 403]** — [IDEALS](https://ideals.illinois.edu/items/118554/bitstreams/389159/data.pdf)
- EGU23-8933 (Godziek), root-plate detection from point clouds. **[snippet]** — [EGU23-8933](https://meetingorganizer.copernicus.org/EGU23/EGU23-8933.html)
- GitHub: FallenTreeDetection3D (PointNet++, lidar, tornado regions) and TreeAngle (four-point kite plugin with ViT-B keypoint model). — [FallenTreeDetection3D](https://github.com/saugatadhikari/FallenTreeDetection3D); [TreeAngle](https://github.com/bluefractalfish/treeangle)
- Searches targeting AMS 2025/2026 treefall abstracts and arXiv 2025/2026 treefall keypoint preprints returned nothing beyond the items above.

### Inferences
- As of late December 2026 the claim "to the best of our knowledge, nobody has used a kite-based keypoint model" for fallen-tree detection is consistent with everything found, with the caveat that the authors' own repository is public.
- Suggested safer wording for the paper: prior work obtains fall direction from line detection (axial) or from post-processing of segmentation masks (taper); "we are not aware of prior work that formulates fallen-tree mapping as keypoint detection".

### Gaps
- AMS, AGU, EGU, IGARSS and ISPRS programme databases were not searched directly; only general web search was available, which indexes conference abstracts poorly. AMS Severe Local Storms 2024 and AMS Annual 2025/2026 programmes deserve a manual keyword check ("treefall", "keypoint", "pose").
- EarthArXiv, ESSOAr and SSRN were not individually searchable; no hits from those domains appeared in any result list.
- Six sources returned HTTP 403 (AMS journals, UWO repository, Illinois Experts and IDEALS, ScienceDirect, ResearchGate, Semantic Scholar) and two PDFs exceeded the fetch size limit (NSF PAR copy of Nasimi & Wood 2024, arXiv PDF of Polewski 2021).

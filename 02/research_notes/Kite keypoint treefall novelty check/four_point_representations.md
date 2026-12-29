# Prior use of four-point "kite", cross, diamond or two-axis landmark representations (as of December 2026)

Read-depth legend used below: **[FULL]** = I read the paper text itself; **[ABS]** = abstract or landing page only; **[SNIP]** = search-engine summary/snippet only, not opened. Anything marked [SNIP] should be re-checked against the paper before being quoted in the manuscript. Bibliographic details I could not confirm from a source are flagged in Gaps rather than stated.

Reference object ("the kite"): four keypoints per fallen tree (base, tip, left extreme, right extreme); base-to-tip is the main axis; left/right are independent extremes on each side of that axis, not necessarily opposite each other; derived quantities are directed heading, length, perpendicular width and quadrilateral area.

---

## 1. Oriented object detection with head/direction: which methods use four boundary, mid-edge or extreme points, or a head point? Which are effectively a length axis plus a width axis?

### Takeaway
Several oriented-detection representations are structurally "length axis plus width axis" (DiamondNet, X-LineNet, O2-DNet, BBAVectors), and two of them (DiamondNet, X-LineNet) use exactly head, tail, left, right points. All of them use the points as an intermediate encoding to produce a box or mask and are scored by box AP; none of the ones I read derives or evaluates length, width or heading as measurements, and none lets the two side points be independent extremes.

### Cited Findings

**DiamondNet (ships, 2020) [FULL, pp. 626-629]**
- Citation: Zhu, Z., Diao, W., Chen, K., Zhao, L., Yan, Z., Zhang, W., Xu, G., Sun, X. (2020). "DiamondNet: Ship detection in remote sensing images by extracting and clustering keypoints in a diamond." ISPRS Annals of the Photogrammetry, Remote Sensing and Spatial Information Sciences, V-2-2020, 625-632. DOI 10.5194/isprs-annals-V-2-2020-625-2020 — [ISPRS Annals landing page](https://isprs-annals.copernicus.org/articles/V-2-2020/625/2020/)
- Representation: five keypoints, "one center point and four other points located at the head, the tail, the midpoint of the left side and the midpoint of the right side"; the name comes from the keypoints being "distributed in a diamond" — [DiamondNet PDF](https://isprs-annals.copernicus.org/articles/V-2-2020/625/2020/isprs-annals-V-2-2020-625-2020.pdf)
- The points are fixed relative to the ship, chosen in explicit contrast to ExtremeNet's image-axis-aligned extreme points: "All these keypoints lie in the ships and the positions are fixed relative to the ships" — [DiamondNet PDF](https://isprs-annals.copernicus.org/articles/V-2-2020/625/2020/isprs-annals-V-2-2020-625-2020.pdf)
- Head and tail are NOT distinguished, nor are left and right: three heatmaps only (center; head+tail as one type; left+right side midpoints as one type). "The midpoints of the left side and the right side are classified as the same type ... The head and the tail are classified as the same type, despite they are distinguishable in most cases" — [DiamondNet PDF](https://isprs-annals.copernicus.org/articles/V-2-2020/625/2020/isprs-annals-V-2-2020-625-2020.pdf)
- Grouping enforces symmetry about the center: side points are accepted when ||p_w1 + p_w2 - 2 p_c|| < delta, and end points likewise, with an extra term favouring end points on the perpendicular bisector of the two side points — [DiamondNet PDF](https://isprs-annals.copernicus.org/articles/V-2-2020/625/2020/isprs-annals-V-2-2020-625-2020.pdf)
- Derived output: horizontal and rotated bounding boxes; the paper says the derivation "is quite intuitive" and does not describe it. Evaluation is Pascal VOC AP on two Google Earth ship datasets ("Dataset A", "Dataset B"); no heading, length or width error is reported — [DiamondNet PDF](https://isprs-annals.copernicus.org/articles/V-2-2020/625/2020/isprs-annals-V-2-2020-625-2020.pdf)
- Difference from the kite: side points are mid-side points constrained to be symmetric about a center (opposite each other by construction); the axis is undirected (head/tail merged); a fifth center point is needed; output is a rotated box, not measurements.

**X-LineNet (aircraft, 2019) [FULL, pp. 1-5]**
- Citation: Wei, H., Zhang, Y., Wang, B., Yang, Y., Li, H., Wang, H. "X-LineNet: Detecting Aircraft in Remote Sensing Images by a pair of Intersecting Line Segments." arXiv:1907.12474 (v3, 24 Dec 2019) — [arXiv 1907.12474](https://arxiv.org/pdf/1907.12474)
- Representation: each aircraft is "a pair of intersecting line segments. One segment is defined as the line from the head of the aircraft to the tail. The other one is the line between left and right wings." Four keypoints (x_h,y_h) head, (x_t,y_t) tail, (x_l,y_l) left wing, (x_r,y_r) right wing; L1 = head-tail, L2 = left wing-right wing — [arXiv 1907.12474](https://arxiv.org/pdf/1907.12474)
- Four heatmaps: A (L1 segment as a line area), B (L2 segment), C (all four endpoints, used to resolve "line segment adhesion" between adjacent aircraft), D (head keypoint only, "to get the direction information of aircraft") — [arXiv 1907.12474](https://arxiv.org/pdf/1907.12474)
- Segments are recovered from heatmaps by ellipse fitting (long axis of the fitted ellipse); grouping rule (a) is "L2 is split equally by L1" — [arXiv 1907.12474](https://arxiv.org/pdf/1907.12474)
- Derived outputs: horizontal bounding box, rotating bounding box and a "pentagonal mask"; datasets UCAS-AOD and NWPU VHR-10 — [arXiv 1907.12474](https://arxiv.org/pdf/1907.12474)
- The associated Aircraft-KP annotation set labels five endpoints in the order head, left wing, left tail, right tail, right wing, with the tail point taken as the midpoint of the two tail ends [SNIP] — [arXiv 1907.12474](https://arxiv.org/pdf/1907.12474)
- Difference from the kite: this is the closest detection-literature analogue (directed main axis via the head heatmap, plus a cross axis with named left/right ends). Differences: the cross axis is assumed bisected by the main axis (aircraft symmetry), so the side points are not independent; the network regresses line-segment heatmaps rather than four keypoints; outputs are boxes/pentagon and evaluation is detection AP; in the pages read, no length, wingspan or heading-error measurement is reported.

**O2-DNet (generic oriented objects, 2020) [SNIP/ABS]**
- Citation: Wei, H., Zhang, Y., Chang, Z., Li, H., Wang, H., Sun, X. (2020). "Oriented objects as pairs of middle lines." ISPRS Journal of Photogrammetry and Remote Sensing, 169, 268-279. DOI 10.1016/j.isprsjprs.2020.09.022; preprint arXiv:1912.10694 — [arXiv 1912.10694](https://arxiv.org/abs/1912.10694v3)
- Representation: "models an oriented object as a pair of middle lines", each middle line connecting the midpoints of two opposite sides of an OBB, predicted relative to their intersection point; evaluated on DOTA (also DIOR, ICDAR 2015) — [arXiv 1912.10694](https://arxiv.org/abs/1912.10694v3)
- Difference from the kite: the two axes are the mid-lines of a rectangle, so they are mutually bisecting and perpendicular by construction; no base/tip semantics, so no directed heading.

**BBAVectors (generic oriented objects, 2021) [SNIP]**
- Citation: Yi et al., "Oriented Object Detection in Aerial Images with Box Boundary-Aware Vectors", WACV 2021; arXiv:2008.07043 — [WACV 2021 open access](https://openaccess.thecvf.com/content/WACV2021/papers/Yi_Oriented_Object_Detection_in_Aerial_Images_With_Box_Boundary-Aware_Vectors_WACV_2021_paper.pdf); [arXiv 2008.07043](https://arxiv.org/abs/2008.07043v2)
- Representation: CenterNet-style center keypoint, then regression of box boundary-aware vectors distributed in the four quadrants of a Cartesian system and pointing to the top, right, bottom and left box boundaries; reported as better than regressing width, height and angle directly — [arXiv 2008.07043](https://arxiv.org/abs/2008.07043v2)
- Difference from the kite: four center-to-mid-edge vectors of a rectangle; vector identity is assigned by image quadrant, not by object semantics, so there is no head and no directed heading.

**ExtremeNet (generic objects, 2019) [SNIP]**
- Citation: Zhou, X., Zhuo, J., Krähenbühl, P. "Bottom-up Object Detection by Grouping Extreme and Center Points", CVPR 2019; arXiv:1901.08043 — [CVPR 2019 open access](https://openaccess.thecvf.com/content_CVPR_2019/html/Zhou_Bottom-Up_Object_Detection_by_Grouping_Extreme_and_Center_Points_CVPR_2019_paper.html)
- Representation: four extreme points (top-most, left-most, bottom-most, right-most) plus a center; grouped "if and only if their geometric center is predicted in the center heatmap"; an octagon fitted to the extreme points gives a coarse mask — [arXiv 1901.08043](https://arxiv.org/abs/1901.08043v3)
- DiamondNet's authors characterise these points as "aligned with the image sides while the spatial positions of the keypoints relative to the objects are not fixed" — [DiamondNet PDF](https://isprs-annals.copernicus.org/articles/V-2-2020/625/2020/isprs-annals-V-2-2020-625-2020.pdf)
- Difference from the kite: extremes are in the image frame, not the object frame; no axis semantics.

**Gliding Vertex (2019/2020) [SNIP]**
- "Gliding vertex on the horizontal bounding box for multi-oriented object detection", arXiv:1911.09358: regresses four length ratios giving the relative gliding offset of one vertex on each side of the horizontal box, plus an obliquity factor (area ratio); five extra regression targets on Faster R-CNN — [arXiv 1911.09358](https://arxiv.org/abs/1911.09358v2)
- Difference from the kite: four points are quadrilateral corners sliding on HBB sides; no length/width axes and no direction.

**Oriented RepPoints (2021/2022) [SNIP]**
- "Oriented RepPoints for Aerial Object Detection", arXiv:2105.11111: adaptive point sets converted to oriented boxes by a conversion function instead of angle regression — [arXiv 2105.11111](https://www.arxiv.org/pdf/2105.11111)
- Difference: a learned unordered point set (not four named landmarks).

**CHPDet (ships, 2021) [ABS]**
- Citation: Zhang, F., Wang, X., Zhou, S., Wang, Y., Hou, Y. "Arbitrary-Oriented Ship Detection through Center-Head Point Extraction", IEEE TGRS; arXiv:2101.11189; DOI 10.1109/TGRS.2021.3120411 — [arXiv 2101.11189](https://arxiv.org/abs/2101.11189)
- Representation: "formulates arbitrary-oriented ships as rotated boxes with head points which are used to determine the direction"; center by keypoint estimation with a rotated Gaussian kernel, size and head point regressed; datasets FGSD2021 (introduced there), HRSC2016, UCAS-AOD — [arXiv 2101.11189](https://arxiv.org/abs/2101.11189)
- Difference from the kite: two points (center, head) plus regressed width/height; the width is a scalar box dimension, not two landmark points.

**Vertex-ordering issue in quadrilateral representations [SNIP]**
- A four-vertex quadrilateral box has an ordering ambiguity: "the unordered vertices have 24 permutations" — [Representation Invariance Loss, arXiv 2103.11636](https://ar5iv.labs.arxiv.org/html/2103.11636)

### Inferences
- "Effectively length axis plus width axis": DiamondNet (head-tail + side-midpoints), X-LineNet (head-tail + wing-wing), O2-DNet (two OBB middle lines), BBAVectors (four half-axis vectors). Not axis-based: ExtremeNet (image-frame extremes), Gliding Vertex (corners), Oriented RepPoints (point set), CHPDet (center + head + scalar size).
- In every one of these, the cross axis is tied to the main axis by a symmetry or rectangle constraint (bisected, centered, or perpendicular). The kite's "independent extremes on each side, not necessarily opposite" has no counterpart among the detectors I read.
- The term "diamond" is already taken for a head/tail/left/right(+center) layout (DiamondNet), and "pair of intersecting line segments" / "X-Line" for a head-tail + wing-wing layout. A novelty claim worded as "first four-point two-axis representation" would not survive; a claim scoped to fallen trees, to independent (non-opposite) side extremes, and to direct measurement derivation would be consistent with what I found.
- The kite's named, object-frame ordering (base, tip, left, right) sidesteps the 24-permutation ordering ambiguity that quadrilateral OBB papers treat as a problem; this is the same solution DiamondNet and X-LineNet adopt (semantic rather than geometric point identity), except those two then merge symmetric classes.

### Gaps
- Not opened, so representation details unverified: FAIR1M and HRSC2016 annotation specs (whether a head point is annotated), DOTA point-order convention, OSKDet (CVPR 2022, "Orientation-Sensitive Keypoint Localization for Rotated Object Detection"), polar/ray representations (e.g. PolarDet, P-RSDet), and "arrow"/head-tail OBB variants. I ran no search dedicated to polar/ray methods.
- X-LineNet: I read only pp. 1-5 of the arXiv version; its experiments section and any journal version were not checked, so "no measurement evaluation" holds only for the pages read.
- Author lists for BBAVectors, Gliding Vertex and Oriented RepPoints, and journal details for Gliding Vertex and Oriented RepPoints, were not confirmed from the sources.

---

## 2. Ship and aircraft keypoint detection in remote sensing: bow/stern/port/starboard or nose/tail/left-wing/right-wing schemes

### Takeaway
Head/tail/left/right four-point layouts exist for both ships (DiamondNet, 2020) and aircraft (X-LineNet, 2019; eight-point nose/tail/wingtip landmark schemes; a patent that computes length and wingspan from nose-tail and wing-wing keypoint distances). These are the closest structural analogues to the kite and must be cited; they differ in assuming bilateral symmetry and (apart from the patent) in targeting boxes or type recognition, not measurements.

### Cited Findings
- DiamondNet: head, tail, left-side midpoint, right-side midpoint, center; head/tail and left/right each share a heatmap; outputs rotated boxes; AP evaluation only. Full record in section 1 — [DiamondNet PDF](https://isprs-annals.copernicus.org/articles/V-2-2020/625/2020/isprs-annals-V-2-2020-625-2020.pdf)
- I found no paper using the literal terms bow/stern/port/starboard as a four-keypoint scheme; DiamondNet's head/tail/left-mid/right-mid is the equivalent found — [DiamondNet landing page](https://isprs-annals.copernicus.org/articles/V-2-2020/625/2020/)
- X-LineNet: head, tail, left wing, right wing; head-tail segment L1 and wing-wing segment L2; separate head heatmap for direction. Full record in section 1 — [arXiv 1907.12474](https://arxiv.org/pdf/1907.12474)
- CHPDet: center + head point + regressed size for ships; head point gives bow/stern direction — [arXiv 2101.11189](https://arxiv.org/abs/2101.11189)
- TKP-Net (2024, IEEE JSTARS) [SNIP]: a three-keypoint network for SAR ships that learns bow and stern features to determine heading with a rotated box — [DOAJ record](https://doaj.org/article/4b84af1152364eabbe3aa7c0b21d87c9)
- OSD-KS (IEEE Transactions on Image Processing, listed 2026) [SNIP]: "Oriented ship detection [with] key structural landmarks [in] optical remote sensing image[s]"; a nine-landmark structural representation covering bow, stern and superstructure, in a two-stage HBB-then-OBB framework — [IEEE SPS listing](https://signalprocessingsociety.org/publications-resources/ieee-transactions-image-processing/2026/11/oriented-ship-detection-key-structural-landmarks-optical-remote-sensing-image)
- Aircraft eight-landmark scheme [SNIP]: an hourglass-based model detecting eight keypoints: nose, tail, left wingtip, right wingtip and the four wing-fuselage joints, used for aircraft type recognition. The search summary attributed this to an MDPI Remote Sensing article; candidate URLs returned were [Remote Sensing 10(7):1123](https://www.mdpi.com/2072-4292/10/7/1123) and [Remote Sensing 13(4):663](https://mdpi.com/2072-4292/13/4/663) (which of the two is not confirmed)
- Aircraft measurement from keypoints (patent) [SNIP]: US patent 12340576, "Aircraft classification from aerial imagery": a "measurement determination engine" computes length as the nose-to-tail keypoint distance times spatial resolution, wingspan as the right-wing to left-wing keypoint distance times spatial resolution, and a sweep angle from the same points — [USPTO 12340576](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/12340576)
- SAR aircraft three-point scheme (2025) [SNIP]: nose, fuselage center and tail annotated to capture body extent and orientation — [SAR2Struct, arXiv 2506.06757](https://arxiv.org/html/2506.06757v1) (attribution of the three-point statement to this specific paper is from the search summary and is not confirmed)
- A 2026 ISPRS Annals paper [SNIP] uses fuselage length, wingspan, wing sweep angle, engine count and fuselage width as class-conditional priors for aircraft recognition; these are not derived from keypoints there — [ISPRS Annals XI-3-2026, 289](https://isprs-annals.copernicus.org/articles/XI-3-2026/289/2026/isprs-annals-XI-3-2026-289-2026.pdf)

### Inferences
- The aircraft patent is the only ship/aircraft source found that goes from a nose/tail/left/right keypoint set to physical length and cross-span, i.e. the same derivation path as kite length and width. It measures the direct wing-to-wing distance (not a width perpendicular to the main axis) and I saw no directed-heading or area output in the summary.
- Ships and aircraft are rigid and bilaterally symmetric, which is why these schemes merge or constrain the side points. A fallen tree crown is not symmetric, which is the substantive justification for the kite's independent side extremes; that is a defensible point of difference.

### Gaps
- The patent and the eight-landmark aircraft paper were not opened; assignee, dates, claims and exact landmark definitions are unverified.
- I did not find, and did not exhaustively search for, HRSC2016/FGSD "ship head" annotation papers beyond CHPDet.
- No source found states a bow/stern/port/starboard scheme with independently placed port and starboard extremes.

---

## 3. Plant and tree phenotyping: crown, trunk, leaf, fruit and fish landmarks with length and width

### Takeaway
The closest prior equivalent of the kite found for any object class is the banana-leaf scheme of Vit, Shani and Bar-Hillel (CVPR Workshops 2019): four keypoints (basal, apex, left, right), with left/right defined relative to the base-to-apex vector, yielding length, width and aspect ratio, evaluated by measurement error. I found no keypoint scheme of this kind for fallen trees; existing tornado treefall work uses segmentation masks plus geometric post-processing for direction.

### Cited Findings

**Vit, Shani and Bar-Hillel (banana leaves and banana trees, 2019) [FULL]**
- Citation: Vit, A., Shani, G., Bar-Hillel, A. "Length Phenotyping with Interest Point Detection." CVPR Workshops (CVPPP), 2019 (CVF open-access version) — [Vit et al. 2019 PDF](https://tzin.bgu.ac.il/~barhille/Aharon%20BarHillel_files/Vit2019_CVPR_CVPPP.pdf)
- Representation (leaf): "A banana leaf with 4 interest points: basal (red), apex (blue), left (purple) and right (yellow) ... The line between the two former points is the leaf center line, and its length is the leaf length. The distance between the latter points is the width." — [Vit et al. 2019 PDF](https://tzin.bgu.ac.il/~barhille/Aharon%20BarHillel_files/Vit2019_CVPR_CVPPP.pdf)
- Definitions: "The leaf length is defined as the distance between the leaf's apex and the leaf's connection point with the petiole. The width is the length of the longest line perpendicular to the leaf center line, connecting the two most distant points on the left and right side of the leaf ... The left and right key points are defined with respect to the vector oriented from the leaf basal point to the apex point." — [Vit et al. 2019 PDF](https://tzin.bgu.ac.il/~barhille/Aharon%20BarHillel_files/Vit2019_CVPR_CVPPP.pdf)
- Representation (tree): two interest points, basal and upper; "The distance between them is the tree height" — [Vit et al. 2019 PDF](https://tzin.bgu.ac.il/~barhille/Aharon%20BarHillel_files/Vit2019_CVPR_CVPPP.pdf)
- Acknowledged side-point ambiguity: "the position of the latter points (left and right) is somewhat ambiguous in the direction of the leaf center line"; handled with an anisotropic Gaussian heatmap whose long axis is the center-line direction — [Vit et al. 2019 PDF](https://tzin.bgu.ac.il/~barhille/Aharon%20BarHillel_files/Vit2019_CVPR_CVPPP.pdf)
- Left/right confusion: the keypoint head "struggled to distinguish between the left and the right keypoints", fixed by searching "only in the half space relevant to the keypoint, as determined by the apex and basal point positions" — [Vit et al. 2019 PDF](https://tzin.bgu.ac.il/~barhille/Aharon%20BarHillel_files/Vit2019_CVPR_CVPPP.pdf)
- Only fully visible objects are annotated ("measurable objects"); occluded keypoints are not modelled — [Vit et al. 2019 PDF](https://tzin.bgu.ac.il/~barhille/Aharon%20BarHillel_files/Vit2019_CVPR_CVPPP.pdf)
- Pipeline: Mask R-CNN-style detection, keypoint head with L2 heatmap regression, then RGB-D de-projection; lengths are "standard Euclidean distance" between 3D points; derived outputs are tree height, leaf length, leaf width and leaf length/width ratio — [Vit et al. 2019 PDF](https://tzin.bgu.ac.il/~barhille/Aharon%20BarHillel_files/Vit2019_CVPR_CVPPP.pdf)
- Data: 454 training images / 4409 leaves; 2D test 74 images / 236 leaves; 3D test 30 images / 101 leaves — [Vit et al. 2019 PDF](https://tzin.bgu.ac.il/~barhille/Aharon%20BarHillel_files/Vit2019_CVPR_CVPPP.pdf)
- Difference from the kite: (a) width is the direct left-right point distance (in 3D), with the side points defined as the two ends of the widest perpendicular chord, i.e. nominally opposite each other, whereas the kite takes independent side extremes and a perpendicular width; (b) no directed heading and no quadrilateral area are derived; (c) close-range RGB-D of potted leaves, not overhead imagery; (d) object class is leaves, not trees.

**Follow-up journal version [SNIP]**
- A 2020 Computers and Electronics in Agriculture paper by the same group ("Length phenotyping", CEA 2020) keeps the same framing, showing a banana leaf with basal, apex, left and right points — [CEA 2020 PDF](https://tzin.bgu.ac.il/~barhille/Aharon%20BarHillel_files/CEA2020_Length_Phenotyping.pdf)

**Earlier related work cited inside Vit et al. [FULL for the citing sentence only]**
- Hu et al. (2015, International Journal of Food Properties, "Determining banana size based on computer vision") "locate five points at the edge of banana and calculated euclidean distances between point pairs" for length, ventral straight length and arc height — [Vit et al. 2019 PDF](https://tzin.bgu.ac.il/~barhille/Aharon%20BarHillel_files/Vit2019_CVPR_CVPPP.pdf)

**Other leaf / plant landmark schemes [SNIP]**
- BonnBeetClouds3D (sugar beet, 3D point clouds): estimates leaf tip, leaf base and lateral extremities ("corners") per leaf — [arXiv 2312.14706](https://arxiv.org/pdf/2312.14706)
- RumexLeaves (DTU): keypoint-guided polyline from the lowest stem point along the leaf basal to the leaf apex, with a CenterNet-style model — [arXiv 2312.08805](https://arxiv.org/html/2312.08805v1)
- Tomato plants: improved YOLOv8s-pose with bending points and nodes as keypoints to measure plant height and internode length (no leaf width) — [Remote Sensing 16(23):4385](https://mdpi.com/2072-4292/16/23/4385)
- Maize: YOLOv7-pose keypoints on leaves and stems for plant height, leaf-stem angle, leaf length and ear position (Gao et al., 2024), as cited in a 2025 Frontiers in Plant Science leaf-skeletonization paper — [Frontiers in Plant Science 2025, 10.3389/fpls.2025.1641255](https://www.frontiersin.org/journals/plant-science/articles/10.3389/fpls.2025.1641255/full)
- A Roboflow Universe "Leaf-keypoint" dataset exists but has no published keypoint definition — [Roboflow Universe](https://universe.roboflow.com/leaf-tip-detection/leaf-keypoint)

**Standing trees [SNIP]**
- Crown width is obtained from segmentation, not keypoints, in the works found: Mask R-CNN on UAV imagery (crown width RMSE 0.51 m), and ResU-Net crown extraction for Camellia oleifera — [Camellia oleifera ResU-Net, PMC9403518](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC9403518/)
- Keypoints for standing trees appear as single crown-center points (2025 palm-detection preprint) — [arXiv 2509.12400](https://arxiv.org/pdf/2509.12400v1)

**Fallen trees (the kite's own class) [SNIP]**
- Nasimi and Wood (2024), Remote Sensing 16(7):1130, DOI 10.3390/rs16071130: instance segmentation of tornado-felled trees, fall direction from tree taper rate, then subsampled treefall vectors — [Remote Sensing 16(7):1130](https://mdpi.com/2072-4292/16/7/1130)
- Follow-up, Remote Sensing 18(1):141: geometry-based post-processing of YOLO11x-seg masks for tornado-damaged trees, addressing fragmented masks of closely lying trunks — [Remote Sensing 18(1):141](https://www.mdpi.com/2072-4292/18/1/141)
- Butt, Jaffe, Miller, Kopp and Sills (2024), "Automated Large-Scale Tornado Treefall Detection and Directional Analysis Using Machine Learning", Artificial Intelligence for the Earth Systems 3(1), e230062: extracts fallen trees from aerial imagery and estimates fall directions; median tree direction difference 13.3 degrees against manual directions for the Alonsa, Manitoba tornado — [Western University repository](https://ir.lib.uwo.ca/civilpub/222)
- Earlier semi-automated method (2021): colour filtering and Hough transform, direction from relative position of leaf and stem pixels — [Illinois Experts record](https://experts.illinois.edu/en/publications/semi-automated-tree-fall-pattern-identification-using-image-proce/)
- Reder et al. (2021), Remote Sensing 14(1):75: U-Net semantic segmentation of windthrown stems on UAV orthomosaics — [Remote Sensing 14(1):75](https://mdpi.com/2072-4292/14/1/75)
- Negative result: across three searches combining fallen tree / windthrow / treefall with keypoint, pose, root, tip and oriented bounding box, no paper was returned that annotates fallen trees with keypoints (two-point or four-point).

**Fish and crustacean morphometrics [SNIP]**
- Leopard coral grouper (Scientific Reports, 2025): underwater stereo keypoint detection; body length from snout and tail 3D coordinates; about 3.2 mm mean error (MRPE 3.50%) — [PubMed 40628812](https://pubmed.ncbi.nlm.nih.gov/40628812/)
- FishPhenoKey (2024): 22 keypoints across six species; notes that "even slight deviations in the keypoint positions can lead to significant deviations in the corresponding phenotype measurements" — [arXiv 2405.12476](https://arxiv.org/html/2405.12476v2)
- Channel catfish point-based phenotyping: 3.7% average relative error for full length, 9.6% across seven phenotypes — [PMC12140260](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC12140260/)
- IMASHRIMP (2025): shrimp length, height and width from 2D keypoints in lateral and dorsal views — [arXiv 2507.02519](https://arxiv.org/pdf/2507.02519)

### Inferences
- The Vit et al. leaf scheme is, point for point, the kite's layout (base, tip, left, right, with sides defined relative to the base-to-tip vector) and predates the draft by seven years. The novelty claim cannot be "a new four-keypoint base/tip/left/right representation" without qualification. It can be scoped to: application to fallen trees in overhead imagery; independent side extremes with perpendicular (projected) width instead of point-to-point width; and derivation of a directed heading and quadrilateral area.
- Vit et al. document two practical problems the kite will share and should discuss: along-axis ambiguity of side points, and left/right confusion that had to be resolved using the main axis.
- For fallen trees specifically, the state of the art found is mask-based (segmentation, then taper or geometry for direction), so a keypoint formulation appears new for that object class within the limits of this search.

### Gaps
- DOI and page numbers for Vit et al. 2019 and full bibliographic details of the CEA 2020 follow-up were not confirmed.
- I found no four-point (dorsal/ventral + snout/tail) fish scheme and no leaf scheme other than Vit et al. with explicit left/right widest points; the YOLO-pose leaf search returned nothing matching. Coverage of Plant Methods and Computers and Electronics in Agriculture was via general web search only, not journal-site search.
- Tree trunk base/top keypoints for standing trees in terrestrial imagery, and log-end keypoints in harvester vision, were searched once with no relevant hit; this is a weak negative.
- How Butt et al. (2024) represent each fallen tree (line segment, box or mask) was not established.

---

## 4. Animal morphometrics from aerial imagery as "length axis plus width axis" analogues

### Takeaway
Drone-based whale photogrammetry is a mature analogue of measuring a length axis plus perpendicular widths, but it uses a centerline with many width stations (manual in MorphoMetriX, automated by Mask R-CNN or keypoint models), not a four-point layout. Livestock work derives body dimensions from many anatomical keypoints. None of the animal sources found uses a single left/right extreme pair.

### Cited Findings
- Bierlich, Karki, Bird, Fern and Torres (2024), "Automated body length and body condition measurements of whales from drone videos for rapid assessment of population health", Marine Mammal Science, e13137, DOI 10.1111/mms.13137 [SNIP]: DeteX selects frames, XtraX extracts body length and body condition; manual vs automated compared on gray whales (n = 86); "similar accuracy as manual measurements (mean coefficient of variation <5%)"; XtraX outputs an image "showing the keypoints (used for the body length measurement) and the shaded region (used for the body condition estimate)" — [GEMM Lab summary](https://blogs.oregonstate.edu/gemmlab/?p=5757); [DOI 10.1111/mms.13137](https://doi.org/10.1111/mms.13137)
- Southern right whales [SNIP]: two Mask R-CNN models, one segmenting the whale and one placing points along its axis; 638 annotated whales; body length and widths measured from more than 8,000 drone photographs; reported mean absolute errors 0.85% for length and 6.88% for volume — [MARMAM list announcement](https://devlists.uvic.ca/archives/list/marmam@devlists.uvic.ca/thread/LHM2KIT25PD2U47O7ZDNXEAMCLXXALG7/); [NSF PAR record](https://par.nsf.gov/biblio/10635779)
- Manual baseline [SNIP]: in MorphoMetriX the analyst clicks points along the body centerline and then border points for widths — [GEMM Lab summary](https://blogs.oregonstate.edu/gemmlab/?p=5757)
- Cattle, top-down pose estimation [SNIP]: keypoint-based body features from top-down 2D images used to predict body weight and hip height — [Journal of Animal Science article](https://academic.oup.com/jas/article/8489767)
- Cattle, Peng et al. (2024), Animals [SNIP]: improved YOLOv8-Pose with unilateral depth imaging; mean relative errors on 23 beef cattle of 1.28% (body height), 3.02% (lumbar height), 6.47% (body length), 4.43% (chest girth) — [PMC11393998](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC11393998/)

### Inferences
- The whale literature's measurement model (length along a centerline, widths perpendicular to it at fixed percentage stations) is conceptually the kite's "main axis plus perpendicular width", generalised to many stations. The kite's single perpendicular width from two independent side extremes is a two-point reduction of that idea.
- These works are useful precedent for the evaluation style (automated vs manual measurement agreement) more than for the representation.

### Gaps
- No seal or pinniped keypoint source was found or searched for specifically.
- The whale papers were not opened; exact keypoint sets (e.g. rostrum, fluke notch) and width definitions are unverified.
- No pig top-view keypoint study with length/width error was found.

---

## 5. Is the term "kite" used for an annotation, bounding shape or keypoint layout?

### Takeaway
No. Across three differently worded searches I found no use of "kite", "kite-shaped" or "deltoid" as the name of an annotation type, bounding shape or keypoint layout in computer vision or remote sensing. The only senses returned were "kite" as an object class label.

### Cited Findings
- Sense found, object class: a Roboflow Universe dataset "kitev2" with a "kite" class (the flying object) — [Roboflow Universe kitev2](https://universe.roboflow.com/test1-2yldi/kitev2)
- Nearest named layouts are "diamond" (DiamondNet: "Since these keypoints are distributed in a diamond, we name our network DiamondNet") and "pair of intersecting line segments" / "X-Line" (X-LineNet) — [DiamondNet landing page](https://isprs-annals.copernicus.org/articles/V-2-2020/625/2020/); [arXiv 1907.12474](https://arxiv.org/pdf/1907.12474)
- Searches for "kite-shaped" bounding box, "kite" quadrilateral/deltoid representation, "rhombus" bounding box and "kite" keypoint annotation returned only general oriented-box and quadrilateral-box literature (OBB vs QBB, vertex ordering, continuity of representation), with no kite, deltoid or rhombus annotation type — [Representation Invariance Loss, arXiv 2103.11636](https://ar5iv.labs.arxiv.org/html/2103.11636); [Continuous representation of OBBs, arXiv 2402.18975](https://arxiv.org/html/2402.18975v2)
- Annotation-tool documentation returned (CVAT shapes, Roboflow keypoints) lists rectangles, polygons, extreme points, skeletons and keypoints, with no "kite" shape — [CVAT shapes documentation mirror](https://mintlify.com/cvat-ai/cvat/annotation/shapes-and-objects)

### Inferences
- "Kite" appears to be free as a name for a keypoint layout. One caution: in geometry a kite is a quadrilateral with two pairs of equal adjacent sides and an axis of symmetry, which implies exactly the left/right symmetry the draft's representation does not require; a reader may assume symmetric side points unless the paper says otherwise.
- "Kite" is also a COCO object category (the flying object), so the word will collide with class-label search results; this affects discoverability, not novelty.

### Gaps
- Web search does not honour quoted phrases reliably and I did not query Google Scholar or Semantic Scholar directly, so this is a negative result from general search, not an exhaustive one. Non-English literature was not searched.
- Other fields' senses of "kite" (e.g. kite graphs in ecology, desert kites in archaeology/remote sensing) were not investigated and may exist.

---

## 6. Measurement-space evaluation: are keypoint models evaluated by derived measurements instead of OKS/PCK?

### Takeaway
Yes, this is common in phenotyping and morphometrics: models are scored by error in the derived length, width, ratio or direction against manual or physical ground truth, often alongside (or instead of) pixel keypoint error. It is not the norm in oriented object detection, which reports box AP. Evaluating a keypoint model in measurement space is therefore established practice, not a novelty in itself.

### Cited Findings
- Vit et al. (2019) [FULL] report both levels. Keypoint level: Euclidean pixel error and the same error "normalized by the length (in pixels) of the relevant distance measured", giving mean relative errors of 0.05 (leaf apex), 0.05 (leaf basal), 0.06 (leaf left), 0.06 (leaf right). Measurement level, against ruler ground truth: mean absolute error 2.01 cm leaf length (relative 0.08), 0.96 cm leaf width (relative 0.07), 0.15 for length/width ratio, 9.24 cm tree height (relative 0.03), plus R^2 of 0.74-0.89 — [Vit et al. 2019 PDF](https://tzin.bgu.ac.il/~barhille/Aharon%20BarHillel_files/Vit2019_CVPR_CVPPP.pdf)
- Vit et al. also separate keypoint error from sensor error by recomputing measurements from manually marked keypoints; for leaf width the algorithm did better than manual keypoints, which they attribute to "the ill-defined nature of the 'left' and 'right' points" — [Vit et al. 2019 PDF](https://tzin.bgu.ac.il/~barhille/Aharon%20BarHillel_files/Vit2019_CVPR_CVPPP.pdf)
- No PCK or OKS appears in Vit et al. — [Vit et al. 2019 PDF](https://tzin.bgu.ac.il/~barhille/Aharon%20BarHillel_files/Vit2019_CVPR_CVPPP.pdf)
- Direction error as the metric (not keypoint-based) [SNIP]: Butt et al. (2024) report a median tree direction difference of 13.3 degrees between automated and manual treefall directions — [Western University repository](https://ir.lib.uwo.ca/civilpub/222)
- Whales [SNIP]: automated vs manual body length and condition, agreement reported as mean coefficient of variation < 5% (Bierlich et al. 2024); length MAE 0.85% and volume MAE 6.88% (southern right whale Mask R-CNN study) — [GEMM Lab summary](https://blogs.oregonstate.edu/gemmlab/?p=5757); [MARMAM list announcement](https://devlists.uvic.ca/archives/list/marmam@devlists.uvic.ca/thread/LHM2KIT25PD2U47O7ZDNXEAMCLXXALG7/)
- Fish [SNIP]: body-length error in mm and MRPE (3.2 mm, 3.50%); relative error per phenotype for catfish (3.7% full length) — [PubMed 40628812](https://pubmed.ncbi.nlm.nih.gov/40628812/); [PMC12140260](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC12140260/)
- Cattle [SNIP]: mean relative error per body dimension (e.g. 6.47% body length) for a YOLOv8-Pose pipeline — [PMC11393998](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC11393998/)
- Critiques of OKS for few-keypoint custom objects [SNIP]: an Ultralytics issue argues that with two keypoints the default sigma is "way too forgiving" (a 20-pixel offset on a 100x200 box still gives OKS about 0.99) — [Ultralytics issue 2543](https://github.com/ultralytics/ultralytics/issues/2543)
- Geometric replacements for OKS [SNIP]: "Keyline Detection with YOLO: Runway Perception for Vision-Based Aircraft Landing" replaces OKS with a line-to-support residual (OKLS) — [arXiv 2611.09316](https://arxiv.org/pdf/2611.09316)
- Length as a consistency check on keypoints [SNIP]: FibeR-CNN compares the spline length through predicted keypoints with a separate length-regression head — [arXiv 2006.04552](https://arxiv.org/pdf/2006.04552)
- Contrast, oriented detection: DiamondNet evaluates only with Pascal VOC AP on horizontal and rotated boxes — [DiamondNet PDF](https://isprs-annals.copernicus.org/articles/V-2-2020/625/2020/isprs-annals-V-2-2020-625-2020.pdf)

### Inferences
- Reporting angle, length and width error is standard in applied measurement papers; the draft should present it as following phenotyping/morphometrics practice (Vit et al. is the direct precedent for a four-point layout), not as a new evaluation paradigm.
- What I did not find is a four-point-layout paper reporting directed heading error and length and perpendicular-width error together; Vit et al. cover length, width and ratio, and the treefall papers cover direction from masks.

### Gaps
- I found no paper that argues formally for measurement-space metrics over OKS/PCK for landmark models (only an issue-tracker discussion and task-specific substitutes); a targeted search might find one.
- Numbers marked [SNIP] come from search summaries and need checking against the papers before citation.

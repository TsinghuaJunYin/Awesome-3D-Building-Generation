# Awesome AI for 3D Building Generation

**Papers · Code · Datasets · Metrics · Research Insights**

Editable building form, structured geometry, multi-storey spaces, procedural programs, urban assets, and geometry-to-simulation interfaces.

[Research synthesis](docs/research-brief.md) · [Study comparisons](docs/evidence.md) · [Data and metrics](docs/benchmarks.md) · [Paper notes](docs/papers.md) · [Code and data](docs/software.md) · [JSON](data/papers.json) · [CSV](data/papers.csv)

[![Conditional generation of roads and building layouts](assets/figures/robus-multimodal-height-layouts-2026-fig-07.png)](assets/figures/robus-multimodal-height-layouts-2026-fig-07.png)

**Conditional generation of roads and building layouts.** Road generation uses attribute conditions, while building graphs combine block boundaries, graph encodings and building attributes. 

Figure 7 · Tao Li et al. · [Paper](https://www.mdpi.com/2073-431X/15/8/488) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

**Research resources:** [Data and metrics](docs/benchmarks.md) · [Author code and implementations](docs/software.md) · [Source index](docs/by-source.md)

## Contents

- [News](#news)
- [Research Insights](#research-insights)
- [Papers](#papers)
  - [Reviews](#reviews)
  - [Images and point clouds to building form](#images-and-point-clouds-to-building-form)
  - [Wireframes and structured geometry](#wireframes-and-structured-geometry)
  - [Interactive and controllable reconstruction](#interactive-and-controllable-reconstruction)
  - [Components and executable programs](#components-and-executable-programs)
  - [Building groups and cities](#building-groups-and-cities)
  - [Multi-storey buildings and scenes](#multi-storey-buildings-and-scenes)
  - [Shape representations and evaluation](#shape-representations-and-evaluation)
  - [Reconstruction to physical simulation](#reconstruction-to-physical-simulation)
  - [Historical interactive modeling](#historical-interactive-modeling)

## Data and metrics

[Data and metrics](docs/benchmarks.md) · [JSON](data/study-protocols.json) · [CSV](data/study-protocols.csv)

[![Aligned representations through the preparation pipeline](assets/figures/robus-multimodal-height-layouts-2026-fig-02.png)](assets/figures/robus-multimodal-height-layouts-2026-fig-02.png)

**Aligned representations through the preparation pipeline.** Aligned and cropped road, greenery, water and building information becomes image, graph and text representations.

Figure 2 · Tao Li et al. · [Paper](https://www.mdpi.com/2073-431X/15/8/488) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)



## Code and data

[Code and data](docs/software.md) · [Publication index](docs/by-source.md)


## News


- **2026-12-13:** Added 4 attributed paper figures connecting methods, results and evaluation.

- **2026-12-11 · Geometry and editing comparisons:** Integrated 28 study evaluations spanning cuboid/IFC editing, procedural CAD, roof wireframes, solid validity, multimodal alignment and memory/view budgets. Existing numerical results connect to matched comparison designs.

- **2026-12-11 · Representation and observations:** Refined 25 comparisons spanning roof geometry, drawing-to-BIM, wireframes, procedural models and urban scenes. Observation budgets, geometric stages, execution and texture outcomes are evaluated separately.

- **2026-12-10:** Added eight studies on Delaunay wireframes, plane selection, multimodal polyhedra, regional facade detail, damage-aware splatting, panorama matching, acquisition planning and executable city programs. Six insights connect geometric priors, observation budgets and transferable building skills.

- **2026-12-10:** Added twelve studies covering occluded-roof completion, epipolar alignment, multimodal wireframes, memory-aware meshing, topology repair and height-conditioned urban layouts. Six insights connect observations, structural recovery, budgets and physical use.

- **2026-12-10:** Added twelve studies on joint mesh topology, synthetic roof supervision, semantic LoD3, Gaussian-to-mesh pipelines and reusable interior programs. Six new insights connect structural validity, observation quality and cumulative production budgets.

- **2026-12-10:** Added ten studies on editable components, hierarchical reconstruction, parametric CAD, solid validity and simulation interfaces. New comparisons track successive edits, engineering relations, observation scale and modeling budgets.

- **2026-12-10 · Geometry, editing, and simulation:** compare [ProxyBuild](https://arxiv.org/abs/2609.23386) constraint-sensitive assembly, [Any2Building](https://arxiv.org/abs/2611.23187) observation modalities, and [GEMA](https://doi.org/10.1016/j.autcon.2026.106981) envelope conversion. The reading path connects intermediate geometry, task metrics, and downstream physical inputs.

## Research Insights



### 1. Objects and programs: specify what an edit must preserve

- **From point manipulation to component editing.** [Drag2Build](https://doi.org/10.52842/conf.caadria.2024.1.169) edits building point clouds from a single image;[CRAB](https://doi.org/10.1145/3829340.3842245) encodes wall lines, thickness, door/window hosts and adjacency;[ARCH3D](https://arxiv.org/abs/2611.36220) organizes components hierarchically. Across window moves, wall-thickness changes and attachment removal, check target achievement, drift in preserved regions and changed connections.
- **Programs supply reusable operations.** [Visual-to-Executable](https://arxiv.org/abs/2611.03143) turns visual structure into executable rules.[Building New York City with Agents](https://arxiv.org/abs/2612.07444) generates site, massing, floors and façades hierarchically, and consolidates recurring components into parameterized skills. Program length, execution success, parameter validity and cross-building skill transfer reveal reuse beyond a single rendering.

### 2. Geometry and topology: representations define the structures available for generation and revision

- **The candidate space shapes failure modes.** [PolyFit](https://doi.org/10.1109/iccv.2017.258) selects candidate planes, PolyGNN selects candidate solids, and [PC2Mesh](https://doi.org/10.1016/j.isprsjprs.2026.09.022) jointly generates geometry/topology tokens. Report proposal recall, selection errors and final closure separately. Priors such as [Delaunay Canopy](https://doi.org/10.1007/978-3-032-37432-5_33) can also enter proposal generation and structural selection at different stages.

[![Axis-distributed coordinate tokens](assets/figures/bdc-perceptual-loop-lod2-2026-fig-04.png)](assets/figures/bdc-perceptual-loop-lod2-2026-fig-04.png)

**Axis-distributed coordinate tokens.** The x, y and z coordinates enter separate discrete spaces before autoregressive mesh construction. Compare quantization precision, sequence length and resulting mesh structure together.

Figure 4 · Lingfeng Liao et al. · [Paper](https://doi.org/10.5194/isprs-annals-XII-4-W1-2026-227-2026) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **Separate feedback granularity from supervision sources.** [BuildingGPT](https://openaccess.thecvf.com/content/CVPR2026/html/Liu_BuildingGPT_Auto-Regressive_Building_Wireframe_Reconstruction_Model_with_Reinforcement_Learning_CVPR_2026_paper.html) uses sequence preferences, GREO uses edge feedback, and BWFNet adds footprint-based weak labels. Under matched annotation and candidate budgets, missing edges, false edges and topological validity locate the gains more directly.
- **Connections must support building use.** [Building-GAN](https://openaccess.thecvf.com/content/ICCV2021/papers/Chang_Building-GAN_Graph-Conditioned_Architectural_Volumetric_Design_Generation_ICCV_2021_paper.pdf), Building-Diffusion and MANSION connect functional graphs, voxels and scenes. Multi-storey tests should retain floor correspondence, stairs, door/wall and isolated-space checks. Parametric roofs and mesh-to-CAD workflows also require executable operations and valid solids after editing.

### 3. Observation and completion: retain the provenance of visible and inferred structure

- **Object extent supplies prior information.** The [open-boundary completion study](https://doi.org/10.1016/j.autcon.2026.107052) distinguishes complete-object, partial-observation and detected boxes.[OccuPoint2Roof](https://doi.org/10.1016/j.jfranklin.2026.109128) detects visible corners, completes missing ones and determines connections; synthetic-occlusion vertex/edge F1 scores are 0.933/0.913. Evaluate missing regions, previously visible regions, closure and erroneous connections across holes separately.
- **Multimodal gains depend on registration and scale.** [LoD2-Former](https://doi.org/10.5194/isprs-annals-XI-2-2026-187-2026) fuses aerial images and height maps;[dual-view reconstruction](https://doi.org/10.1016/j.autcon.2026.107138) uses epipolar sampling.[Multi-source LoD2 fusion](https://doi.org/10.5194/isprs-annals-XI-2-2026-127-2026) reports 0.445-metre roof-surface RMSE over 1000 buildings, with a separate street-view texture branch. Measure geometry, registration and texture coverage individually.

[![Height-map comparison on a shared sample](assets/figures/cityzen-monocular-roof-models-2026-fig-03.png)](assets/figures/cityzen-monocular-roof-models-2026-fig-03.png)

**Height-map comparison on a shared sample.** The same Bologna sample shows reference nDSM alongside DSMNet, HTC-DC-Net and TSE-Net predictions. Use building edges, local detail, pixel errors and per-building errors to trace height priors into downstream geometry.

Figure 3 · Mehmet Büyükdemircioğlu et al. · [Paper](https://isprs-archives.copernicus.org/articles/XLIX-B2-2026/351/2026/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **Additional observations have acquisition costs.** Extra captures,[UAV trajectory planning](https://doi.org/10.1016/j.autcon.2026.106775) and [manual image corners](https://doi.org/10.14358/PERS.25-00218R3) all change available information. Record actual viewpoints, visible coverage, manual correction time and acquisition costs when comparing them with stronger priors or synthetic training data.

### 4. Façades and detail: measure openings, surfaces and asset information separately

- **Window semantics must connect to dimensions.** [SAAF](https://conf.dap.tuwien.ac.at/preprints/ecaade2025/ecaade2025_129.pdf) supplies wall/window masks, and window-conditioned methods add window-to-wall-ratio control. Segmentation IoU, rendered ratios, 3D opening area and field dimensions describe different objects; camera, orientation and occlusion errors propagate through conversion.[GT-LOD3](https://doi.org/10.5194/isprs-annals-XI-2-2026-293-2026) supplies 32 paired building instances for roof, opening and semantic-hierarchy checks.
- **Trace image-edge gains into the mesh.** [SharpSplat](https://arxiv.org/abs/2607.03872) supervises RGB edges;[SF-Recon](https://doi.org/10.5194/isprs-annals-XI-2-2026-303-2026) combines normal gradients, cross-view filtering and depth constraints. Retain edge maps, Gaussians, depth and meshes, and evaluate image quality, plane errors, seams and solid validity separately.
- **Allocate detail for the intended task.** [REUrbanGS](https://openaccess.thecvf.com/content/ICCV2025/html/Yuan_Robust_and_Efficient_3D_Gaussian_Splatting_for_Urban_Scene_Reconstruction_ICCV_2025_paper.html) controls LoD density;[DGE-GS](https://doi.org/10.1016/j.jobe.2026.116976) densifies along defect boundaries. Pair Gaussian/face counts and local-revision costs with inspection, measurement or simulation accuracy. Texture, exposure and HBIM object identity each require their own checks.


[![Building detail as an explicit target](assets/figures/bdc-perceptual-loop-lod2-2026-fig-01.png)](assets/figures/bdc-perceptual-loop-lod2-2026-fig-01.png)

**Building detail as an explicit target.** The side-by-side LoD2.0 and LoD2.1/2.2 examples make roof composition, subsidiary components and geometric detail separate evaluation targets.

Figure 1 · Lingfeng Liao et al. · [Paper](https://doi.org/10.5194/isprs-annals-XII-4-W1-2026-227-2026) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

### 5. City generation: evaluate control, continued expansion and geographic transfer

- **Separate geographic alignment from appearance.** [Sat2City v2](https://arxiv.org/abs/2606.24138) extends v1 synthetic height maps/random appearance to real imagery and weakly aligned textured meshes, anchoring materials to generated geometry. Retain geometry, texture, geographic alignment and held-out-city results separately.

[![Locating low-scoring instances across a city area](assets/figures/bdc-perceptual-loop-lod2-2026-fig-07.png)](assets/figures/bdc-perceptual-loop-lod2-2026-fig-07.png)

**Locating low-scoring instances across a city area.** Generated buildings in the Kyoto area are highlighted by BMQI quality. Retain instance scores and spatial locations to aggregate errors by roof type and neighbourhood conditions.

Figure 7 · Lingfeng Liao et al. · [Paper](https://doi.org/10.5194/isprs-annals-XII-4-W1-2026-227-2026) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **Expansion can alter existing regions.** [SynCity](https://openaccess.thecvf.com/content/ICCV2025/html/Engstler_SynCity_Training-Free_Generation_of_3D_Worlds_ICCV_2025_paper.html) fuses successive blocks; Yo’City uses hierarchical planning and scene graphs. Track drift in existing regions, seams, repeated instances and constraint satisfaction after each expansion to assess continued generation beyond its final rendering.
- **Control conditions and transfer difficulty jointly define the task.** [RoBus](https://doi.org/10.3390/computers15080488) aligns roads, heights, imagery and text, and groups overlapping tiles by spatial connectivity;[ArchWorld](https://neurips.cc/virtual/2026/poster/149360) examines geographic errors. Stratify by city, building type, occlusion and height provenance, and report condition satisfaction, diversity and cross-city errors separately.

[![Matching building contours to 3D assets](assets/figures/robus-multimodal-height-layouts-2026-fig-09.png)](assets/figures/robus-multimodal-height-layouts-2026-fig-09.png)

**Matching building contours to 3D assets.** Contour matching and 3D feature similarity retrieve candidate building assets for perceptible urban scenes.

Figure 9 · Tao Li et al. · [Paper](https://www.mdpi.com/2073-431X/15/8/488) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

### 6. Evaluation: report surfaces, relations and coverage over all inputs

- **Surface proximity and engineering validity can rank systems differently.** In [S2Bench](https://arxiv.org/abs/2611.28197), Sol achieves 95.6% coverage at 5 centimetres, 63.2% mIoU and 27.3% full-scene engineering pass rate; Opus reaches 37.5% engineering pass rate. Evaluate door/window hosts, wall seams, support paths and component identity alongside surface error.

[![Decomposing mesh quality into structural factors](assets/figures/bdc-perceptual-loop-lod2-2026-fig-03.png)](assets/figures/bdc-perceptual-loop-lod2-2026-fig-03.png)

**Decomposing mesh quality into structural factors.** BMQI combines roof adjacency and abundance, façade verticality and overall enclosure. Pair geometric distance with these structural components to locate instances with similar surfaces and different connectivity quality.

Figure 3 · Lingfeng Liao et al. · [Paper](https://doi.org/10.5194/isprs-annals-XII-4-W1-2026-227-2026) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **Every validity rate needs a denominator.** In [APM’s RPLAN experiment](https://arxiv.org/abs/2611.40922), 1000 inputs yield 859 returned layouts and 732 valid ones: 85.2% validity among returns and 73.2% coverage over all inputs. List inputs, returns, completions, valid outputs and failure types together; the complete-home comparison uses a separate shared-brief setting.
- **Scale and search budget are result conditions.** [AstraLOD3](https://arxiv.org/abs/2609.28061) computes point-cloud metrics at each building’s SfM scale;[mesh-to-CAD](https://doi.org/10.1016/j.jag.2026.105583) compares 10, 20 and 100 candidate sequences. Align metric scale, cameras and sampling, and report candidates, revisions and total time. Provenance recognition, shape similarity and functional assessment also need distinct labels.


[![Vector evaluation across positions, boundaries and instances](assets/figures/roofvip-vector-image-benchmark-2026-fig-09.png)](assets/figures/roofvip-vector-image-benchmark-2026-fig-09.png)

**Vector evaluation across positions, boundaries and instances.** The four complete panels explain positional accuracy, line distance, reconstruction score and count completeness. Position errors, building and roof F1, and instance counts each retain an explicit evaluation target.

Figure 9 · Chaikal Amrullah et al. · [Paper](https://isprs-annals.copernicus.org/articles/XI-2-2026/207/2026/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

### 7. Physical interfaces: trace geometry conversion into energy, wind and daylight errors

- **Identify observed, inferred and manually supplied information.** [Vector2BEM](https://doi.org/10.1016/j.autcon.2026.106882) requires manually supplied vertical dimensions;[GEMA](https://doi.org/10.1016/j.autcon.2026.106981) evaluates reconstruction and simulation use. Record geometry, spatial topology, envelope and HVAC information separately, including system assumptions such as Ideal Loads.
- **Evaluate repairs through a common physical task.** [LoD2 graph repair](https://doi.org/10.5194/isprs-annals-XII-4-W1-2026-293-2026) addresses watertightness and manifold consistency; the [satellite-to-wind workflow](https://doi.org/10.1016/j.buildenv.2026.114811) sends regularized footprints to CFD. Retain original, repaired and reference models, and compare solver success, physical error and repair extent under shared weather, materials, equipment and schedules.
- **Selection, training feedback and guidance act at different stages.** [Thermal-comfort diffusion](https://doi.org/10.1016/j.buildenv.2026.115368) feeds better simulated samples back into training;[Text2BIM](https://doi.org/10.1061/JCCEE5.CPENG-6386) applies domain rules;[Sketch-to-Energy](https://doi.org/10.1016/j.enbuild.2026.117387) connects geometry to hourly loads. Match generation/solver budgets when comparing best-of-N, data feedback and conditional guidance, and independently verify selected designs.


[![Comparing recurrent quality filtering under a shared budget](assets/figures/bdc-perceptual-loop-lod2-2026-fig-05.png)](assets/figures/bdc-perceptual-loop-lod2-2026-fig-05.png)

**Comparing recurrent quality filtering under a shared budget.** Four independent sequences show shape changes during BMQI-threshold recurrent generation. When connecting this process to physical evaluation, account separately for score-based acceptance, geometric repair and simulation costs.

Figure 5 · Lingfeng Liao et al. · [Paper](https://doi.org/10.5194/isprs-annals-XII-4-W1-2026-227-2026) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

### 8. Cost and design coverage: include preparation, repeated outputs and failures

- **Candidate counts in descriptor space can overstate design choice.** The [block-descriptor projection study](https://doi.org/10.1016/j.apenergy.2026.128733) maps 2000 NSGA-II descriptor candidates to 51 unique feasible blocks. Report unique geometry, feasible coverage and independent physical ranking before choosing between more sampling and a better inverse mapping.
- **Reuse gains depend on production scale.** [APM](https://arxiv.org/abs/2611.40922) reuses agent-developed programs;[SemLite-GS](https://arxiv.org/abs/2611.19773) shares initialization and selectively updates instances. Cumulative costs should include development, SfM, segmentation, initialization, execution and manual revision. Compare average costs at different production scales under matched valid coverage and quality.


[![Carrying input provenance into city-model comparisons](assets/figures/cityzen-monocular-roof-models-2026-fig-05.png)](assets/figures/cityzen-monocular-roof-models-2026-fig-05.png)

**Carrying input provenance into city-model comparisons.** For the same Bologna tile and viewpoint, the upper model uses CityZen-predicted heights and the lower model uses LiDAR heights with Roofer. Record acquisition, training, inference and revision costs, and align building matching and height datums.

Figure 5 · Mehmet Büyükdemircioğlu et al. · [Paper](https://isprs-archives.copernicus.org/articles/XLIX-B2-2026/351/2026/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

## Papers

### Reviews

- **[2026-12] [Computer-aided architectural design for building façades: Systematic literature review](https://doi.org/10.1016/j.autcon.2026.107227)** · *Automation in Construction*

  [Paper](https://doi.org/10.1016/j.autcon.2026.107227)

  Rule-based, parametric/hybrid, and generative-learning approaches organize the review.

- **[2026-10-01] [Generative artificial intelligence in building facade design: Models, applications, and future directions](https://doi.org/10.1016/j.buildenv.2026.115041)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.115041)

  The review organizes models, inputs, outputs, evaluation, design, reconstruction, performance, human factors, and heritage applications.

- **[2026-10] [Artificial intelligence for generative urban design: A systematic literature review and multi-dimensional framework using large language models](https://doi.org/10.1016/j.scs.2026.107864)** · *Sustainable Cities and Society*

  [Paper](https://doi.org/10.1016/j.scs.2026.107864)

  LLM-assisted screening with human cross-checks supports a five-dimensional literature synthesis.

- **[2026-03-23] [From representation to foresight? How 3D urban simulations and deep learning are reshaping theoretical and quantitative geography](https://doi.org/10.1016/j.cities.2026.107547)** · *Cities*

  [Paper](https://doi.org/10.1016/j.cities.2026.107547) · [Project](https://ssrn.com/abstract=6459436)

  The synthesis organizes volumetric representation, spatial experiments, algorithmic foresight, and governance.

- **[2026-02] [Indoor scan-to-BIM automation: From mobile perception to 3D building modelling](https://doi.org/10.1016/j.autcon.2025.106731)** · *Automation in Construction*

  [Paper](https://doi.org/10.1016/j.autcon.2025.106731)

  The review connects perception, semantic segmentation, component modeling, devices, datasets, and evaluation.

- **[2025-11-01] [A systematic review of artificial intelligence for capturing real-world structures into building information modelling](https://doi.org/10.1016/j.jobe.2025.114093)** · *Journal of Building Engineering*

  [Paper](https://doi.org/10.1016/j.jobe.2025.114093)

  Research questions, selection, statistics, and synthesis organize segmentation and model-generation studies.

- **[2025-05-08] [3D Scene Generation: A Survey](https://doi.org/10.1007/s11263-026-02999-6)** · *International Journal of Computer Vision*

  [Paper](https://doi.org/10.1007/s11263-026-02999-6) · [PDF](https://arxiv.org/pdf/2505.05474) · [Project](https://github.com/hzxie/Awesome-3D-Scene-Generation)

  The survey connects representation, conditioning, data, evaluation, and applications across scene-generation families.

- **[2024-10-10] [A Survey on Deep Learning for Design and Generation of Virtual Architecture](https://doi.org/10.1145/3688569)** · *ACM Computing Surveys*

  [Paper](https://doi.org/10.1145/3688569)

  The review organizes data, multimodal methods, designer interaction, and generative frameworks for virtual architecture.

### Images and point clouds to building form

- **[2026-11-26] [ARCH3D: Agentic Reconstruction of hierarCHical 3D building models](https://arxiv.org/abs/2611.36220)** · *arXiv*

  [Paper](https://arxiv.org/abs/2611.36220) · [PDF](https://arxiv.org/pdf/2611.36220)

  An agent combines image semantics, segmentation masks and dense COLMAP measurements to construct and iteratively refine a hierarchy. Object identity makes attachments and components explicit editing targets.

- **[2026-11-17] [Any2Building: Unifying Point Clouds and Images for Building Reconstruction via Shared Spatial Queries](https://arxiv.org/abs/2611.23187)** · *arXiv*

  [Paper](https://arxiv.org/abs/2611.23187) · [PDF](https://arxiv.org/pdf/2611.23187) · [Project](https://henryhoou.github.io/Any2Building/) · [Code](https://github.com/HenryHoou/Any2Building)

  Occupancy-supervised spatial queries align observation modalities before surface flow and low-polygon reconstruction produce LoD2.

- **[2026-11-15] [SemLite-GS: Semantic-Selective Parallel Gaussian Splatting for Lightweight Building Reconstruction from UAV Oblique Imagery](https://arxiv.org/abs/2611.19773)** · *arXiv*

  [Paper](https://arxiv.org/abs/2611.19773) · [PDF](https://arxiv.org/pdf/2611.19773v1)

  An orthographic reference propagates building identities to oblique views.Parallel PGSR updates target Gaussians while fixed context preserves visibility; architectural planes guide SDF optimization and adaptive polygon allocation.

- **[2026-11] [Automatic scan-to-BIM framework for building structures with incomplete point cloud data](https://doi.org/10.1016/j.autcon.2026.107161)** · *Automation in Construction*

  [Paper](https://doi.org/10.1016/j.autcon.2026.107161)

  Axis-aligned slicing analyzes column and beam point sets and reconstructs frame components.

  Controlled reinforced-concrete frame experiments define the evaluation setting. Comparisons can vary missing regions, occlusion and point density independently, reporting member detection, sections, axes and connections, followed by external building tests.

- **[2026-11] [Automated dimension-aware BIM reconstruction from annotated floorplans through optimization-based text–geometry matching](https://doi.org/10.1016/j.autcon.2026.107204)** · *Automation in Construction*

  [Paper](https://doi.org/10.1016/j.autcon.2026.107204) · [Project](https://research.chalmers.se/publication/554882/file/554882_Fulltext.pdf)

  Optimization matches dimension text with geometry to reconstruct metrically informed BIM.

  Input drawings contain some usable dimension annotations, providing scale observations for text–geometry matching. A fixed annotation budget supports separate evaluation of text recognition, matching, dimensional error and final BIM geometry.

- **[2026-11] [A multi-task network for building massing reconstruction based on a single image in early-stage design](https://doi.org/10.1016/j.aei.2026.105054)** · *Advanced Engineering Informatics*

  [Paper](https://doi.org/10.1016/j.aei.2026.105054)

  Opening semantics support instance segmentation, followed by boundary correction, geometric extraction, and Revit parameters.

  Single-image massing and opening recognition use instance and semantic metrics. Comparisons can connect AP50, boundary error, scale recovery and Revit geometry, with separate visible-face, occluded-face and opening-type groups.

- **[2026-10] [2 views to 3D: Spatially aligned structure reconstruction using large generative models](https://doi.org/10.1016/j.autcon.2026.107138)** · *Automation in Construction*

  [Paper](https://doi.org/10.1016/j.autcon.2026.107138)

  An image-to-triplane Transformer connects to hybrid triplane–NeRF rendering, using epipolar-guided sampling and attention aggregation for cross-view correspondence.

  Objaverse and Building 3D evaluations distinguish interpolated and extrapolated views, with separate ablations for epipolar sampling and aggregation. Fix two images and cameras while sweeping baseline and shared visibility. Measure novel-view quality, surface error, scale and completeness to locate alignment gains in geometry and appearance.

- **[2026-10] [Region-aware neural radiance fields for three-dimensional building reconstruction and facade detail preservation](https://www.sciencedirect.com/science/article/pii/S2666165926001778)** · *Developments in the Built Environment*

  [Paper](https://www.sciencedirect.com/science/article/pii/S2666165926001778)

  A3D spatial attention field increases sampling in complex-texture regions. Learned SDFs produce meshes separately from texture synthesis; region-guided refinement retains critical facade geometry.

  UAV-building experiments use ROI metrics and local-detail indicators for mesh regularity and texture clarity, with photogrammetric and neural comparators. Fix views, total samples and training budgets while crossing regional sampling, SDF decoupling and local refinement. Report global surfaces, critical-region detail and texture metrics together.

- **[2026-09-23] [AstraLOD3: Zero-shot multimodal agentic reconstruction of LOD3 building models](https://arxiv.org/abs/2609.28061)** · *arXiv*

  [Paper](https://arxiv.org/abs/2609.28061) · [PDF](https://arxiv.org/pdf/2609.28061)

  Images, calibrated cameras, filtered sparse SfM points and a language specification guide Python/Blender operations. Ablations vary guidance, modalities, configuration and repeated runs.

- **[2026-09] [LCSR: Low-cost surface reconstruction for outdoor monolithic buildings based on Gaussian splatting](https://doi.org/10.1016/j.displa.2026.103478)** · *Displays*

  [Paper](https://doi.org/10.1016/j.displa.2026.103478)

  Dense Gaussians preserve detail; dual filtering uses the initial cloud to remove surrounding floaters; planar constraints align primitives with building surfaces before meshing.

  Low-memory and high-quality settings separately evaluate CPU memory and reconstruction quality, with image counts and optimization iterations forming comparison conditions. Fix views, iterations and meshing resolution; add densification, filtering and planar constraints separately. Record peak memory, time, geometry F1 and detail retention as Pareto curves.

- **[2026-08-30] [SVI2LoD3: Agent-Driven Reconstruction of LoD3 Façade Openings in Semantic 3D City Models from Volunteered Street View Imagery using Large Language and Visual Models](https://doi.org/10.5194/isprs-annals-XII-4-W1-2026-203-2026)** · *ISPRS Annals of the Photogrammetry, Remote Sensing and Spatial Information Sciences*

  [Paper](https://doi.org/10.5194/isprs-annals-XII-4-W1-2026-203-2026) · [PDF](https://arxiv.org/pdf/2608.29992v1) · [Code](https://github.com/hcu-cml/citydb-SVI2LoD3-ai)

  Zero-shot segmentation, LLM refinement and expert programs generate openings with CityGML part hierarchies.FFD averages global and patch visual-feature cosine distances.

  Raw segmentation mIoU0.7221, refined FRDS0.7654 and FFD0.4945 remain separate.Counts and annotation differences are analyzed at opening level;2D appearance and 3D validity have distinct interfaces. Use matched masks to ablate segmentation,language refinement and rule projection with building/source holdouts;report instance precision/recall,FFD,3D placement error and CityGML checks.

- **[2026-08] [LLM-enabled multi-agent framework for automated Scan-to-BIM and Scan-to-Graph reconstruction](https://doi.org/10.1016/j.autcon.2026.107003)** · *Automation in Construction*

  [Paper](https://doi.org/10.1016/j.autcon.2026.107003)

  Agents connect query interpretation, point reasoning, topology-aware IFC, semantic graphs, and staged validation of wall-wall and wall-slab connections.

  Three observation modalities receive separate evaluations, including wall–wall and wall–slab connections. Fixed tools, model calls and manual budgets support separate room-area, component-geometry, IFC-semantic and graph metrics, plus validation/repair ablations.

- **[2026-07-23] [CityZen: LOD2 building reconstruction with a point cloud-free model-driven approach](https://isprs-archives.copernicus.org/articles/XLIX-B2-2026/351/2026/)** · *ISPRS Archives 2026*

  [Paper](https://isprs-archives.copernicus.org/articles/XLIX-B2-2026/351/2026/) · [PDF](https://isprs-archives.copernicus.org/articles/XLIX-B2-2026/351/2026/isprs-archives-XLIX-B2-2026-351-2026.pdf)

  Monocular height estimation, roof classification and model-driven construction form a pipeline. DSMNet, HTC-DC-Net and TSE-Net are compared; footprints bound geometry while height and semantics drive 3D instances.

  Inputs comprise RGB orthophotos and building footprints, with inferred heights, roof classes and final models forming successive evaluation stages. Cross reference/predicted heights and roof classes to decompose 3D errors. Hold out districts and types, recording height error, roof matching, volume and valid solids.


[![From orthophotos to LoD2 buildings](assets/figures/cityzen-monocular-roof-models-2026-fig-01.png)](assets/figures/cityzen-monocular-roof-models-2026-fig-01.png)

**From orthophotos to LoD2 buildings.** CityZen connects building footprints, monocular height prediction, roof classification and parametric reconstruction, then exports CityJSON and visualization models. Inspect predicted heights, footprint-level statistics and terrain alignment separately.

Figure 1 · Mehmet Büyükdemircioğlu et al. · [Paper](https://isprs-archives.copernicus.org/articles/XLIX-B2-2026/351/2026/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **[2026-07-15] [An integrated damage-fidelity and geometry-enhancing Gaussian Splatting framework for post-earthquake building reconstruction](https://www.sciencedirect.com/science/article/pii/S2352710226017985)** · *Journal of Building Engineering*

  [Paper](https://www.sciencedirect.com/science/article/pii/S2352710226017985)

  SfM initializes coarse geometry. Curvature/boundary rates guide densification; hierarchical color clustering and gated residual/view attention fuse defect evidence under photometric, perceptual and geometric losses.

  Two real damaged-masonry cases and ETH3D benchmarks retain separate evaluation groups; defect appearance and geometric accuracy are distinct outcomes. Fix Gaussian count, images and optimization steps across densification, color-initialization and view-fusion ablations. Stratify by crack width, occlusion and view count.

- **[2026-07-04] [SharpSplat: Edge-Regularized 3D Gaussian Splatting for High Fidelity Urban Building Reconstruction from UAV images](https://arxiv.org/abs/2607.03872)** · *arXiv*

  [Paper](https://arxiv.org/abs/2607.03872) · [PDF](https://arxiv.org/pdf/2607.03872v1)

  SAM3 building masks and Sobel edges supervise rendered RGB gradients at architectural boundaries, studying image-edge quality within the existing 3DGS architecture.

- **[2026-07-03] [Multi-Source Fusion of Roof Skeletons, LiDAR and Street-View Imagery for Semi-Automated LoD-2 Building Modelling](https://isprs-annals.copernicus.org/articles/XI-2-2026/127/2026/)** · *ISPRS Annals 2026*

  [Paper](https://isprs-annals.copernicus.org/articles/XI-2-2026/127/2026/) · [PDF](https://isprs-annals.copernicus.org/articles/XI-2-2026/127/2026/isprs-annals-XI-2-2026-127-2026.pdf)

  Georeferenced HEAT roof skeletons undergo two-stage LiDAR fusion and ground initialization. Panorama selection, segmentation and homography supply façade textures.

  Geometry evaluation covers 1000 buildings, reporting 0.445 m roof-surface RMSE against LiDAR. Texture availability depends on panorama coverage and occlusion. Match roof skeletons and LiDAR; compare simple height assignment, two-stage fusion and ground initialization through roof error, complete models, texture coverage and manual edits.

- **[2026-07] [Automated BIM generation from inconsistent multi-view raster architectural drawings with missing dimensions](https://doi.org/10.1016/j.autcon.2026.106971)** · *Automation in Construction*

  [Paper](https://doi.org/10.1016/j.autcon.2026.106971)

  Cost matrices and Hungarian assignment connect objects across orientation, scale, and projection discrepancies before BIM generation.

  Object-matching F1 concerns multi-view correspondence. Fixing views, scale anchors and manual inputs allows separate tests of orientation, projection and missing dimensions, tracing correspondence errors into building geometry and component metrics.

- **[2026-06-10] [Pano2Cloud: enhancing street-view based point cloud by a dual-layer deep matching for 3D building façade reconstruction](https://doi.org/10.1080/13658816.2026.2682959)** · *International Journal of Geographical Information Science*

  [Paper](https://doi.org/10.1080/13658816.2026.2682959)

  Semantic/spatial clustering matches attention boxes across adjacent street views; attention-constrained deep matching links feature points. Contour-driven enrichment improves facade completeness.

  Mean C2C is 1.85 m. Facade reconstruction completeness FRC95.96% and post-enrichment contour completeness 93.16% describe different targets. Fix panorama counts and pose conditions across box matching, point matching and contour enrichment. Hold out baselines, repeated textures and occlusion; report metric geometry and both completeness definitions.

- **[2026-06] [GeoPriorPC: Nadir-view to 3D Point Cloud Reconstruction for buildings via Two-Stage Diffusion Priors](https://elib.dlr.de/227279/)** · *CVPR 2026 Workshops · USM3D*

  [Paper](https://elib.dlr.de/227279/)

  A first stage predicts latent oblique surface normals from nadir imagery.A DiPT stage injects the prior through adaLN-Zero and local cross-attention to connect global shape with spatial detail.

- **[2026-05-20] [A unified framework for 3D building surface reconstruction from fused LiDAR and photogrammetric data](https://link.springer.com/article/10.1007/s12518-026-00748-5)** · *Applied Geomatics*

  [Paper](https://link.springer.com/article/10.1007/s12518-026-00748-5)

  ICP alignment, hole extraction and Laplacian supplementation are followed by cloud-distance/completeness assessment before Marching Cubes meshing, providing an observation baseline for learned reconstruction.

- **[2026-03-01] [Automating graph-based geometric digital model generation for building digital twin applications from point cloud and image data](https://doi.org/10.1016/j.buildenv.2026.114211)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.114211)

  Multi-detector and multi-view results project into point clouds and merge instances into object-space-geometry-time graphs.

- **[2026-03] [Efficient UAV trajectory optimization for fine-detailed 3D building reconstruction](https://www.sciencedirect.com/science/article/pii/S0926580526000166)** · *Automation in Construction*

  [Paper](https://www.sciencedirect.com/science/article/pii/S0926580526000166)

  A reconstructability-aware front end plans observations, an intermediate stage creates spatial constraints, and optimal control produces continuous trajectories satisfying dynamics and safety.

- **[2026-02-02] [UrbanGS: Efficient and Scalable Architecture for Geometrically Accurate Large-Scene Reconstruction](https://proceedings.iclr.cc/paper_files/paper/2026/hash/108030643e640ac050e0ed5e6aace48f-Abstract-Conference.html)** · *ICLR 2026*

  [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/108030643e640ac050e0ed5e6aace48f-Abstract-Conference.html) · [PDF](https://arxiv.org/pdf/2602.02089)

  Depth supervision, D-Normal regularization, adaptive confidence, pruning, and view allocation improve cross-view geometry and scale.

- **[2026-01] [Enhancing 3D building reconstruction quality using UAV multi-view photogrammetry and multi-modal large models](https://doi.org/10.1016/j.autcon.2025.106664)** · *Automation in Construction*

  [Paper](https://doi.org/10.1016/j.autcon.2025.106664)

  Surface partitioning and multimodal defect detection guide five-direction photography and GA-A* flight planning.

- **[2026-01] [An automated framework for converting point cloud data to building information modeling with segmentation and refinement](https://doi.org/10.1016/j.engappai.2025.112915)** · *Engineering Applications of Artificial Intelligence*

  [Paper](https://doi.org/10.1016/j.engappai.2025.112915)

  Semantic segmentation, instance clustering, parameters, and corner refinement produce IFC objects.

  The evaluation domain contains 145 residential indoor scenes and 15 room categories. Semantic segmentation, instance clustering, parameter extraction and IFC refinement receive stage-wise metrics. Fixed scan density supports noise, voxel-size, geometry and topology comparisons.

- **[2026] [Urban-GS: A Unified 3D Gaussian Splatting Framework for Compact and High-Fidelity Aerial-to-Street Reconstruction](https://openaccess.thecvf.com/content/CVPR2026/html/Wang_Urban-GS_A_Unified_3D_Gaussian_Splatting_Framework_for_Compact_and_CVPR_2026_paper.html)** · *CVPR 2026*

  [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Wang_Urban-GS_A_Unified_3D_Gaussian_Splatting_Framework_for_Compact_and_CVPR_2026_paper.html) · [Code](https://github.com/wangm-buaa/Urban-GS)

  Adaptive densification, contribution-aware anchor pruning, and global-to-local optimization address cross-scale view imbalance.

- **[2026] [P2GS: Physical Prior-guided Gaussian Splatting for Photometrically Consistent Urban Reconstruction](https://openaccess.thecvf.com/content/CVPR2026/html/Shimomura_P2GS_Physical_Prior-guided_Gaussian_Splatting_for_Photometrically_Consistent_Urban_Reconstruction_CVPR_2026_paper.html)** · *CVPR 2026*

  [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Shimomura_P2GS_Physical_Prior-guided_Gaussian_Splatting_for_Photometrically_Consistent_Urban_Reconstruction_CVPR_2026_paper.html) · [PDF](https://arxiv.org/pdf/2605.16925)

  Joint estimation of linear HDR radiance, per-view exposure, and tone mapping uses relative-exposure constraints.

- **[2025-12-08] [From Orbit to Ground: Generative City Photogrammetry from Extreme Off-Nadir Satellite Images](https://openaccess.thecvf.com/content/CVPR2026F/html/Yu_From_Orbit_to_Ground_Generative_City_Photogrammetry_from_Extreme_Off-Nadir_CVPRF_2026_paper.html)** · *CVPR 2026 Findings*

  [Paper](https://openaccess.thecvf.com/content/CVPR2026F/html/Yu_From_Orbit_to_Ground_Generative_City_Photogrammetry_from_Extreme_Off-Nadir_CVPRF_2026_paper.html)

  A Z-monotone SDF stabilizes a 2.5D heightfield and generative texture improves facade appearance.

  Z-monotone height fields and vertical facades define the geometry representation. Height, silhouette, visible-face texture and generated completion receive separate evaluations, grouped by off-nadir angle, image count and lateral-structure complexity.

- **[2025-11-17] [SF-Recon: Simplification-Free Lightweight Building Reconstruction via 3D Gaussian Splatting](https://doi.org/10.5194/isprs-annals-XI-2-2026-303-2026)** · *ISPRS Annals of the Photogrammetry, Remote Sensing and Spatial Information Sciences*

  [Paper](https://doi.org/10.5194/isprs-annals-XI-2-2026-303-2026) · [PDF](https://arxiv.org/pdf/2511.13278v2) · [Code](https://github.com/lzh282140127-cell/SF-Recon)

  Normal-gradient guidance optimizes structural Gaussians, multi-view edge consistency prunes primitives, and depth-constrained tracks feed Delaunay meshing for lightweight surfaces.

  The November 2025 preprint and July 2026 publication are one record.Gaussian training, pruning, track generation and surface construction have separate roles, with faces, vertices and geometry error reported together. Fix images,cameras and face budgets while ablating edge guidance,pruning and depth constraints;plot geometry error,face count and total runtime and check closedness.

- **[2025-07-30] [Robust and Efficient 3D Gaussian Splatting for Urban Scene Reconstruction](https://openaccess.thecvf.com/content/ICCV2025/html/Yuan_Robust_and_Efficient_3D_Gaussian_Splatting_for_Urban_Scene_Reconstruction_ICCV_2025_paper.html)** · *ICCV 2025*

  [Paper](https://openaccess.thecvf.com/content/ICCV2025/html/Yuan_Robust_and_Efficient_3D_Gaussian_Splatting_for_Urban_Scene_Reconstruction_ICCV_2025_paper.html) · [PDF](https://arxiv.org/pdf/2507.23006) · [Project](https://yzslab.github.io/REUrbanGS/)

  Visibility partitioning, image selection, density budgets, appearance adaptation, and depth/scale regularization organize reconstruction.

- **[2025-06-09] [Segment Any Architectural Facades (SAAF): An automatic segmentation model for building facades, walls and windows based on multimodal semantics guidance](https://conf.dap.tuwien.ac.at/preprints/ecaade2025/ecaade2025_129.pdf)** · *eCAADe 2025*

  [Paper](https://conf.dap.tuwien.ac.at/preprints/ecaade2025/ecaade2025_129.pdf) · [PDF](https://arxiv.org/pdf/2506.09071)

  Multimodal semantic guidance predicts facade, wall, and window masks for downstream opening analysis.

- **[2025-06] [ArchiDiff: Interactive design of 3D architectural forms generated from a single image](https://doi.org/10.1016/j.compind.2025.104275)** · *Computers in Industry*

  [Paper](https://doi.org/10.1016/j.compind.2025.104275)

  Conditional point-cloud diffusion and SAM connect complex image inputs with 2D dragging and updated 3D form.

- **[2025-04-23] [HUG: Hierarchical Urban Gaussian Splatting with Block-Based Reconstruction for Large-Scale Aerial Scenes](https://openaccess.thecvf.com/content/ICCV2025/html/Su_HUG_Hierarchical_Urban_Gaussian_Splatting_with_Block-Based_Reconstruction_for_Large-Scale_ICCV_2025_paper.html)** · *ICCV 2025*

  [Paper](https://openaccess.thecvf.com/content/ICCV2025/html/Su_HUG_Hierarchical_Urban_Gaussian_Splatting_with_Block-Based_Reconstruction_for_Large-Scale_ICCV_2025_paper.html) · [PDF](https://arxiv.org/pdf/2504.16606)

  Visibility blocks, hierarchical neural Gaussians, and weighted training support large aerial scenes.

- **[2023-11-01] [Generating BIM model from structural and architectural plans using Artificial Intelligence](https://doi.org/10.1016/j.jobe.2023.107672)** · *Journal of Building Engineering*

  [Paper](https://doi.org/10.1016/j.jobe.2023.107672)

  Mask R-CNN recognition, drawing semantics, and IfcOpenShell form object-level IFC models.

### Wireframes and structured geometry

- **[2026-12] [From roof structure to 3D building models: A RoofStructNet-Based framework for roof extraction towards multi-level 3D reconstruction](https://doi.org/10.1016/j.eswa.2026.133391)** · *Expert Systems with Applications*

  [Paper](https://doi.org/10.1016/j.eswa.2026.133391)

  Direction-consistent dynamic convolution extracts roof lines and nodes before graph merging, structural separation, and DSM-based height assignment.

  Roof nodes, lines and graph merging form the planar-structure stage; DSM heights produce LoD1/LoD2 models. Stage-wise comparisons can report node/line detection, roof topology, height error and face closure while fixing the DSM version.

- **[2026-12] [PC2Mesh: Reconstruction of building polygonal meshes from airborne LiDAR point clouds](https://doi.org/10.1016/j.isprsjprs.2026.09.022)** · *ISPRS Journal of Photogrammetry and Remote Sensing*

  [Paper](https://doi.org/10.1016/j.isprsjprs.2026.09.022) · [Code](https://github.com/BestyHon/PC2Mesh)

  Arbitrary-sided polygons are encoded as unified token sequences, with a Transformer learning geometry and topology jointly through autoregression to produce compact building meshes.

  The implementation reports 28415 buildings, with 25574 for training and 2841 for testing.Edge precision/recall and MDE, HD, CD are evaluated for Zurich and Tallinn. Match point density,mesh-token budget and postprocessing across joint-token and vertex/face-stage generation;report distances,edge recall,solid validity and complexity-stratified outcomes.

- **[2026-11] [3D building wireframe reconstruction via edge point regression](https://doi.org/10.1016/j.jag.2026.105645)** · *International Journal of Applied Earth Observation and Geoinformation*

  [Paper](https://doi.org/10.1016/j.jag.2026.105645)

  Self-supervised pretraining precedes edge-point and parameter regression. Point-to-line and projection constraints, edge matching and NMS produce structured roof wireframes.

  Evaluation covers Dense, Building 3D and Tallinn, varying annotation availability and scoring corner and edge precision, recall and F1 separately. Fix point counts and annotation budgets; ablate pretraining, projection loss and NMS. Stratify density, missing corners and roof complexity, reporting geometry, connectivity and memory.

- **[2026-11] [Three-dimensional Building Reconstruction from Airborne Lidar and Optical Imagery with Optimized Energy Weighting](https://doi.org/10.14358/PERS.25-00218R3)** · *Photogrammetric Engineering & Remote Sensing*

  [Paper](https://doi.org/10.14358/PERS.25-00218R3)

  Region growing and iterative voting refine plane segmentation. Manually annotated image corners are back-projected to infer facades; binary linear programming selects polyhedra and Bayesian optimization tunes energy weights.

  Published in November 2026, PERS92(11):969–980, with two city datasets. Manual corner annotation belongs to the input budget; energy terms belong to the reconstruction objective. Fix point density, images and annotated-corner counts across fixed and Bayesian-tuned weights. Hold out shape/occlusion conditions and report geometry, closure, complexity and annotation time.

- **[2026-10-06] [OccuPoint2Roof: A progressive joint completion and reconstruction framework for 3D building roofs from occluded LiDAR point clouds](https://doi.org/10.1016/j.jfranklin.2026.109128)** · *Journal of the Franklin Institute*

  [Paper](https://doi.org/10.1016/j.jfranklin.2026.109128)

  Channel attention detects visible corners, a Transformer infers missing corners from global context, and point support near edge midpoints guides connections across the combined vertex set.

  On synthetic occlusions, vertex F1 is 0.933 and edge F1 is 0.913. Observed corners, generated corners and connections form separate evaluation stages. Apply matched occlusions to complete roofs and score visible/missing corners separately. Vary occlusion shape, density and generation budget, tracking closure and erroneous cross-hole connections.

- **[2026-09-28] [Robust and Detailed 3D Building Model Generation from Airborne Laser Scanning Point Clouds via Piecewise Affine-Linear Mumford-Shah Segmentation](https://doi.org/10.5194/isprs-annals-XII-4-W1-2026-285-2026)** · *ISPRS Annals of the Photogrammetry, Remote Sensing and Spatial Information Sciences*

  [Paper](https://doi.org/10.5194/isprs-annals-XII-4-W1-2026-285-2026)

  Piecewise-affine Mumford–Shah segmentation, graph-cut polygon regularization and global plane estimation convert public LiDAR and cadastral footprints into detailed roofs, providing a geometric baseline.

- **[2026-09] [Adapting occlusion completion methods for scan-to-BIM automation](https://doi.org/10.1016/j.autcon.2026.107052)** · *Automation in Construction*

  [Paper](https://doi.org/10.1016/j.autcon.2026.107052) · [Project](https://www.repository.cam.ac.uk/items/98958304-1013-47cc-a6e6-66a121a23e55)

  Unbounded completion replaces complete-object normalization with partial-input processing and learns object extent and point confidence.

  Normalization uses partial observations and the model infers object extent. Matched point counts and occlusion patterns support joint EMD/CD, extent, confidence and connectivity evaluation, with observable information specified at each stage.

- **[2026-07-03] [Point2WSS: Reconstructing LoD2 Buildings from Aerial LiDAR Data using Multimodal Learning and Weighted Straight Skeleton](https://doi.org/10.5194/isprs-annals-XI-2-2026-331-2026)** · *ISPRS Annals 2026*

  [Paper](https://doi.org/10.5194/isprs-annals-XI-2-2026-331-2026) · [PDF](https://isprs-annals.copernicus.org/articles/XI-2-2026/331/2026/isprs-annals-XI-2-2026-331-2026.pdf) · [Code](https://github.com/KWIKERRR/point2wss)

  Predicts a variable number of continuous parameters from point clouds. Footprints, heights and slopes drive Weighted Straight Skeleton roof construction and extrusion, connecting learned estimates with regularized geometry.

  The paper uses 2048-point inputs and 500000 additional HD LiDAR clouds for dVAE pretraining. dVAE and Point2WSS train for 300 and 200 epochs on two RTX 4090 GPUs. Extra self-supervised clouds are distinct from labeled examples. Hold out survey areas and roof complexities. Measure footprint, slope, height and solid validity; vary sparsity and occlusion at fixed point counts to trace error propagation into meshes and simulation inputs.

- **[2026-07-03] [LoD2-Former: Multi-Modal Transformer-Based 3D Building Wireframe Reconstruction](https://isprs-annals.copernicus.org/articles/XI-2-2026/187/2026/)** · *ISPRS Annals 2026*

  [Paper](https://isprs-annals.copernicus.org/articles/XI-2-2026/187/2026/) · [PDF](https://isprs-annals.copernicus.org/articles/XI-2-2026/187/2026/isprs-annals-XI-2-2026-187-2026.pdf) · [Project](https://08youssef08.github.io/LoD2-Former/)

  A dual-stream Transformer fuses LiDAR height maps and aerial features before 2D corner detection,3D lifting and edge prediction. Shared building identifiers align images, clouds and roof labels.

  Two datasets retain separate organization. Tallinn includes roof wireframes; paired data also contain height maps, clouds and pixel-level plane labels, under version 1.0.0.0. Fix training buildings and labels; compare height maps, imagery and fusion. Vary registration shifts and LiDAR sparsity, reporting corners, edges, closure and cross-dataset results.

- **[2026-07-03] [From Pixels to Polylines: Extracting City-scale Vectorized Roof Structures with Line Segment Detection Networks](https://isprs-annals.copernicus.org/articles/XI-2-2026/439/2026/)** · *ISPRS Annals 2026*

  [Paper](https://isprs-annals.copernicus.org/articles/XI-2-2026/439/2026/) · [PDF](https://isprs-annals.copernicus.org/articles/XI-2-2026/439/2026/isprs-annals-XI-2-2026-439-2026.pdf) · [Code](https://github.com/3DOM-FBK/pix2poly/)

  ULSD, HAWP, F-Clip and L-CNN roof-line workflows align image tiles with GeoJSON labels and convert predicted segments into geospatial vectors.

- **[2026-06] [Edges Compete for Trust: Group Relative Edge Optimization for Building Reconstruction from Point Clouds](https://openaccess.thecvf.com/content/CVPR2026/html/Liu_Edges_Compete_for_Trust_Group_Relative_Edge_Optimization_for_Building_CVPR_2026_paper.html)** · *CVPR 2026 Main Conference*

  [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Liu_Edges_Compete_for_Trust_Group_Relative_Edge_Optimization_for_Building_CVPR_2026_paper.html)

  Geometric alignment rewards become group-relative confidence targets with cross-entropy and entropy regularization.

  The training strategy operates within a base reconstructor’s edge proposals. Fixed proposals, data and compute support ablations of geometric rewards, group normalization and entropy regularization, followed by separate corner/edge, wireframe-topology and surface-construction metrics.

- **[2026-06] [BuildingGPT: Auto-Regressive Building Wireframe Reconstruction Model with Reinforcement Learning](https://openaccess.thecvf.com/content/CVPR2026/html/Liu_BuildingGPT_Auto-Regressive_Building_Wireframe_Reconstruction_Model_with_Reinforcement_Learning_CVPR_2026_paper.html)** · *CVPR 2026 Main Conference*

  [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Liu_BuildingGPT_Auto-Regressive_Building_Wireframe_Reconstruction_Model_with_Reinforcement_Learning_CVPR_2026_paper.html) · [Code](https://github.com/3dv-casia/BuildingGPT) · [Dataset](https://huggingface.co/datasets/zyl111/MunichWF)

  Footprint-to-roof sequencing is pretrained and then refined with PSF preference pairs, DPO, and positive-sample likelihood.

  PSF geometry scores construct preference pairs. Hierarchical sequencing and post-training receive separate evaluations. Fixed point clouds, proposals and preference budgets support edit-distance, corner/edge F1, topology and enclosure-closure comparisons.

- **[2026-05-29] [Graph-Based Deep Learning for Mesh-Based 3D Building Reconstruction](https://doi.org/10.5194/isprs-annals-X-4-W8-2025-861-2026)** · *ISPRS Annals of the Photogrammetry, Remote Sensing and Spatial Information Sciences*

  [Paper](https://doi.org/10.5194/isprs-annals-X-4-W8-2025-861-2026) · [PDF](https://isprs-annals.copernicus.org/articles/X-4-W8-2025/861/2026/isprs-annals-X-4-W8-2025-861-2026.pdf)

  Normals and connectivity isolate roofs.First- and second-ring face neighborhoods feed a multi-input U-shaped network for local-feature learning and corner detection toward simplified building representations.

  The event took place in December 2025 and publication is May 2026.Input units are triangle faces and adjacency relations; corner localization and final building surfaces are separate evaluation targets. Fix mesh and features to compare one-ring,two-ring and multiscale neighborhoods;vary triangle density and noise and score corner recall,ridge connectivity and surface distance.

- **[2026-05] [Efficient multi-objective dynamic programming for building mesh optimization with 3D lines](https://doi.org/10.1016/j.isprsjprs.2026.02.033)** · *ISPRS Journal of Photogrammetry and Remote Sensing*

  [Paper](https://doi.org/10.1016/j.isprsjprs.2026.02.033) · [Code](https://github.com/XiaotongLi123/mesh-optimization-with-3D-building-lines)

  Line-guided local submeshes undergo dynamic-programming retriangulation over perimeter and dihedral-angle objectives. Adaptive weights and probabilistic decisions reduce the search.

  Evaluation uses four synthetic datasets, two urban scenes and five complex buildings, checking local topology and line/surface geometry separately. Fix meshes and line constraints; cross adaptive weights with probabilistic pruning. Compare accuracy, edge retention, topology validity and time while varying line uncertainty.

- **[2026-04-25] [BWFNet: 3D building reconstruction via building wireframe from single off-nadir image with semi-weak supervision](https://doi.org/10.1016/j.eswa.2025.131047)** · *Expert Systems with Applications*

  [Paper](https://doi.org/10.1016/j.eswa.2025.131047) · [Project](https://shaoruizhe.github.io/BWFNet.github.io/) · [Code](https://github.com/ShaoRuizhe/BWFNet)

  Three footprint and four roof points support structure/corner decoders and consistency learning with weak and complete labels.

  The representation uses three footprint and four roof points. The 3% fully labeled subset and remaining weak labels have separate annotation budgets. Fixed total annotation cost supports occlusion, complex-roof, keypoint-error and downstream-geometry comparisons.

- **[2026-04-02] [Delaunay Canopy: Building Wireframe Reconstruction from Airborne LiDAR Point Clouds via Delaunay Graph](https://link.springer.com/chapter/10.1007/978-3-032-37432-5_33)** · *ECCV 2026*

  [Paper](https://link.springer.com/chapter/10.1007/978-3-032-37432-5_33) · [Project](https://dannyboy0103.github.io/delaunay-canopy/)

  Face normals yield edge dihedral angles; incident-edge aggregation scores corner candidates. Curvature narrows the corner search and shortest-path scores modulate wire queries.

  The ECCV2026 paper spans 582–599, following the 2026-04-02 preprint and 2026-09-11 formal online publication. The project illustrates corner-score sampling from 500 to 150 candidates. Fix point clouds and model budgets while crossing uniform sampling, corner scores, path priors and graph connectivity. Hold out noise, density, internal corners and roof complexity; score vertices, edges and topology separately.

- **[2026-04] [Para-Roof: High-quality parametric roof reconstruction via primitive proposal extraction from point cloud](https://doi.org/10.1016/j.eswa.2025.130760)** · *Expert Systems with Applications*

  [Paper](https://doi.org/10.1016/j.eswa.2025.130760)

  Plane-derived primitive proposals undergo statistical normal refinement and geometric consistency constraints.

  Primitives and plane assumptions define the roof representation. Fixed proposals and point clouds support independent normal-noise, density and occlusion tests, evaluating ridges, face connections, parameter stability and solid topology separately.

- **[2026-03-01] [A structure carved building mesh simplification](https://doi.org/10.1016/j.eswa.2025.129896)** · *Expert Systems with Applications*

  [Paper](https://doi.org/10.1016/j.eswa.2025.129896)

  A planar-primitive attribute graph and visual hull initialize depth-guided structure carving and edge collapses.

- **[2026-02-27] [BuildAnyPoint: 3D Building Structured Abstraction from Diverse Point Clouds](https://openaccess.thecvf.com/content/CVPR2026/html/Hua_BuildAnyPoint_3D_Building_Structured_Abstraction_from_Diverse_Point_Clouds_CVPR_2026_paper.html)** · *CVPR 2026 Main Conference*

  [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Hua_BuildAnyPoint_3D_Building_Structured_Abstraction_from_Diverse_Point_Clouds_CVPR_2026_paper.html) · [Project](https://ai4city-hkust.github.io/BuildAnyPoint/) · [Code](https://github.com/ai4city-hkust/BuildAnyPoint) · [Dataset](https://github.com/tudelft3d/Building-PCC-Building-Point-Cloud-Completion-Benchmarks)

  Loca-DiT restores sparse or uneven point distributions before autoregressive structured building-mesh generation.

  Completion and autoregressive meshing are evaluated separately. Matched sparsity, sampling and noise settings distinguish simulated SfM from real observations, alongside completion distance, face counts, mesh validity and complex-roof performance.

- **[2026-02-20] [Airborne LiDAR Point Cloud Building Reconstruction Based on Planar Optimal Combination and Feature Line Constraints](https://www.mdpi.com/2220-9964/15/2/92)** · *ISPRS International Journal of Geo-Information*

  [Paper](https://www.mdpi.com/2220-9964/15/2/92)

  Adaptive hypervoxels and global graph cuts extract roof planes. Projected contours and height changes infer vertical structures; ridge/valley constraints guide hypothesis selection over candidate planes.

  Three airborne datasets support separate plane-segmentation and reconstruction evaluation. Reconstruction RMSE measures input-point-to-model distances; plane completeness, correctness and quality retain label references. Match candidate-plane counts and solver budgets while crossing vertical-wall inference and line constraints. Report point/surface fit, independent geometry, closure, face count and small-feature retention.

- **[2024-12] [PolyGNN: Polyhedron-based graph neural network for 3D building reconstruction from point clouds](https://doi.org/10.1016/j.isprsjprs.2024.09.031)** · *ISPRS Journal of Photogrammetry and Remote Sensing*

  [Paper](https://doi.org/10.1016/j.isprsjprs.2024.09.031) · [PDF](https://arxiv.org/pdf/2307.08636) · [Code](https://github.com/chenzhaiyu/polygnn) · [Dataset](https://github.com/chenzhaiyu/polygnn)

  Skeleton-sampled encodings and adjacency-graph node classification select and assemble watertight building models.

- **[2024-03-04] [Point2Building: Reconstructing buildings from airborne LiDAR point clouds](https://doi.org/10.1016/j.isprsjprs.2024.07.012)** · *ISPRS Journal of Photogrammetry and Remote Sensing*

  [Paper](https://doi.org/10.1016/j.isprsjprs.2024.07.012) · [PDF](https://arxiv.org/pdf/2403.02136) · [Code](https://github.com/prs-eth/point2building) · [Dataset](https://drive.google.com/file/d/1DJRQ6uwvFmM4fiaoeURsxSYjTvPcJIym/view?usp=share_link)

  An autoregressive sequence predicts vertices and faces with token rules, whole-mesh checks, and rejection sampling.

- **[2017-10] [PolyFit: Polygonal Surface Reconstruction from Point Clouds](https://doi.org/10.1109/iccv.2017.258)** · *ICCV 2017*

  [Paper](https://doi.org/10.1109/iccv.2017.258) · [Code](https://github.com/LiangliangNan/PolyFit)

  Detected planes produce candidate polygons selected through optimization for a compact surface.

### Interactive and controllable reconstruction

- **[2026-10-21] [CRAB: Cuboid-based Representation for As-built BIM from Point Clouds](https://doi.org/10.1145/3829340.3842245)** · *SIGGRAPH Asia 2026 Conference Papers*

  [Paper](https://doi.org/10.1145/3829340.3842245) · [PDF](https://arxiv.org/pdf/2610.29257) · [Project](https://vcc.tech/research/2026/CRAB)

  ProposalNet predicts semantic cuboids; relation-aware Flow Matching in AssemblyNet refines geometry and connections. Fixed flags support local edits, and opening–host relations guide IFC instantiation.

  CrabSet contains 6500 scenes: training uses 3000 Structured3D and 3000 procedural scenes, with 250 validation and 250 test scenes. Full-CrabSet ProposalNet reports 2.80 cm thickness MAE and 79.50% within 3 cm on matched interior walls. Beam/column evaluation uses procedural scenes. Fix component matching; compare Structured3D-only versus full-CrabSet training and automatic assembly versus coarse human initialization. After successive opening edits, measure host retention, thickness and adjacency.

- **[2026-04] [FACTS: Training-free zero-shot diffusion framework for facade texture restoration in 3D urban models](https://doi.org/10.1016/j.aei.2026.104385)** · *Advanced Engineering Informatics*

  [Paper](https://doi.org/10.1016/j.aei.2026.104385) · [Code](https://github.com/CVEO/FACTS)

  Pretrained diffusion combines occlusion repair, multiscale edge priors, and CIELAB harmonization for facade textures.

  Texture repair, edge preservation and illumination harmonization are evaluated on LoD1/LoD2 models. Fixed masks, prompts and geometry support texture-quality, line-organization and cross-face consistency comparisons, with separate tests for physical openings and component geometry.

- **[2026-02-25] [WeatherCity: Urban Scene Reconstruction with Controllable Multi-Weather Transformation](https://openaccess.thecvf.com/content/CVPR2026/html/Wu_WeatherCity_Urban_Scene_Reconstruction_with_Controllable_Multi-Weather_Transformation_CVPR_2026_paper.html)** · *CVPR 2026*

  [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Wu_WeatherCity_Urban_Scene_Reconstruction_with_Controllable_Multi-Weather_Transformation_CVPR_2026_paper.html) · [PDF](https://arxiv.org/pdf/2602.22096) · [Code](https://github.com/IRMVLab/WeatherCity)

  Text-guided weather editing, shared features, weather-specific Gaussian decoders, and particle motion support scene/object changes.

- **[2025-12] [Drag2Build++: A drag-based 3D architectural mesh editing workflow based on differentiable surface modeling](https://doi.org/10.1016/j.foar.2025.07.005)** · *Frontiers of Architectural Research*

  [Paper](https://doi.org/10.1016/j.foar.2025.07.005)

  Differentiable deformation, a 2D-3D supervision bridge, and GAN texture refinement connect dragging with a building mesh.

- **[2025-10-19] [ArchiSet: Benchmarking Editable and Consistent Single-View 3D Reconstruction of Buildings with Specific Window-to-Wall Ratios](https://openaccess.thecvf.com/content/ICCV2025/html/Yin_ArchiSet_Benchmarking_Editable_and_Consistent_Single-View_3D_Reconstruction_of_Buildings_ICCV_2025_paper.html)** · *ICCV 2025*

  [Paper](https://openaccess.thecvf.com/content/ICCV2025/html/Yin_ArchiSet_Benchmarking_Editable_and_Consistent_Single-View_3D_Reconstruction_of_Buildings_ICCV_2025_paper.html)

  BuildingMesh links multi-view generation, cross-view editing, and mesh reconstruction to window-ratio conditions.

- **[2025-06-27] [BezierGS: Dynamic Urban Scene Reconstruction with Bezier Curve Gaussian Splatting](https://openaccess.thecvf.com/content/ICCV2025/html/Ma_BezierGS_Dynamic_Urban_Scene_Reconstruction_with_Bezier_Curve_Gaussian_Splatting_ICCV_2025_paper.html)** · *ICCV 2025*

  [Paper](https://openaccess.thecvf.com/content/ICCV2025/html/Ma_BezierGS_Dynamic_Urban_Scene_Reconstruction_with_Bezier_Curve_Gaussian_Splatting_ICCV_2025_paper.html) · [PDF](https://arxiv.org/pdf/2506.22099) · [Code](https://github.com/LogosIntelligenceLab/BezierGS)

  Learned Bezier trajectories, dynamic rendering, and curve consistency refine motion and pose estimates.

- **[2024] [Drag2build: Interactive Point-Based Manipulation of 3D Architectural Point Clouds Generated From a Single Image](https://doi.org/10.52842/conf.caadria.2024.1.169)** · *CAADRIA 2024*

  [Paper](https://doi.org/10.52842/conf.caadria.2024.1.169)

  Interactive target points guide changes to a generated architectural point cloud.

### Components and executable programs

- **[2026-12-03] [Building New York City with Agents](https://arxiv.org/abs/2612.07444)** · *arXiv*

  [Paper](https://arxiv.org/abs/2612.07444) · [PDF](https://arxiv.org/pdf/2612.07444) · [Project](https://kyleleey.github.io/city_agent_web/)

  Maps, street/aerial views and web facts ground a coarse specification. Agents program facade systems, elements and shapes through a hierarchical SDK and geometry/visual checks. Recurring structures from strong runs become skills reused by lower-cost agents.

- **[2026-11-02] [Visual-to-Executable Procedural Reconstruction of Buildings](https://arxiv.org/abs/2611.03143)** · *NeurIPS 2026 Poster*

  [Paper](https://arxiv.org/abs/2611.03143) · [Project](https://neurips.cc/virtual/2026/poster/155329)

  A global layout tree and local component parameters are corrected through rendering feedback and deterministically compiled.

  The visible main facade and simplified massing define reconstruction scope. Global layout trees, local parameters, rendering fit and CGA execution can be checked separately, followed by structural preservation and scale consistency under new views and edits.

- **[2026-09-20] [ProxyBuild: Text-Guided Structured 3D Building Generation with Mesh-Anchored Procedural Proxies](https://arxiv.org/abs/2609.23386)** · *arXiv*

  [Paper](https://arxiv.org/abs/2609.23386) · [PDF](https://arxiv.org/pdf/2609.23386)

  A face-edge graph predicts proxy roles before language attributes, retrieval, and hard-constrained assembly create editable components.

- **[2026-09-18] [Automated conversion of unstructured mesh models to structured parametric CAD models for architectural applications](https://doi.org/10.1016/j.jag.2026.105583)** · *International Journal of Applied Earth Observation and Geoinformation*

  [Paper](https://doi.org/10.1016/j.jag.2026.105583) · [PDF](https://www.sciencedirect.com/science/article/pii/S1569843226004991/pdf)

  GCNMOPNet predicts plausible CAD operation sequences. Implicit profiles become explicit lines, arcs and circles before solid operations, producing editable parameters and construction history.

  End-to-end IoU is 0.956 on Fusion360 and 0.975 on Rotterdam. Separate experiments vary sequence candidate budgets of 10, 20 and 100. Exact recovery and volumetric overlap are distinct; first online is September 18 and the issue is November 2026. Match candidate budgets and compare overlap, operation validity and edit success. Apply matched changes to openings, roof slopes and component heights, recording rebuild success and local preservation.

- **[2026-08-08] [Ready to Sim? Inverse Parametric Building Modeling via Universal Anchor Representation for Urban Simulation](https://doi.org/10.1145/3770855.3819045)** · *KDD 2026 — AI for Sciences*

  [Paper](https://doi.org/10.1145/3770855.3819045)

  Normalized hierarchical anchors constrain parameters; a DSL/compiler creates an editable program graph, with VLM overlay feedback.

  Top-view imagery and a bounded parametric representation define the inputs. Comparisons can test anchor constraints, compilation, connectivity, edit preservation and simulator-input completeness in sequence, recording manual prompts and render-feedback budgets.

- **[2026-07-15] [A Performance-Driven framework for building form generation based on 3D shape Grammar: A case study in BIPV performance](https://doi.org/10.1016/j.enbuild.2026.117584)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2026.117584)

  Six basic additive rule families and derived rules combine parameter constraints with multi-objective form search.

- **[2026-06] [BIMVLM: A vision-language model for iterative generation of component BIM models](https://doi.org/10.1016/j.eswa.2026.131765)** · *Expert Systems with Applications*

  [Paper](https://doi.org/10.1016/j.eswa.2026.131765)

  A vision-language planner converts modeling actions to executable code and refines the result through feedback.

  The task unit is a building component. Language, multi-view images and execution feedback each contribute to the input budget. Fixed action APIs support execution, parameter-error, component-semantic and iteration metrics, followed by assembly-relation checks.

- **[2026-04] [Enabling AI-driven modular building design: an auto-decoder approach for IFC 3D geometry representation](https://doi.org/10.1016/j.aei.2026.104326)** · *Advanced Engineering Informatics*

  [Paper](https://doi.org/10.1016/j.aei.2026.104326)

  Surface-distance samples train component latent vectors and a shared decoder; octrees recover surfaces and interpolated variants.

- **[2026-02] [Synthetic learning for primitive-based building model reconstruction from point clouds](https://doi.org/10.1016/j.isprsjprs.2025.12.012)** · *ISPRS Journal of Photogrammetry and Remote Sensing*

  [Paper](https://doi.org/10.1016/j.isprsjprs.2025.12.012)

  Ten roof-primitive classes generate 100000 synthetic buildings with interior, edge and corner sampling.Two lightweight Transformers classify primitives and estimate parameters before transfer to measured point clouds.

  Six measured datasets evaluate cross-platform robustness.Parameter errors are normalized by point ground spacing; the reported approximately 50%→6% change retains that normalization. Compare uniform,edge/corner-enriched and noisy sampling at equal budgets;hold out roof combinations,densities and sensor platforms,and score classes,parameters and assembled validity separately.

- **[2024-12-10] [Proc-GS: Procedural Building Generation for City Assembly with 3D Gaussians](https://openaccess.thecvf.com/content/CVPR2025W/USM3D/html/Li_Proc-GS_Procedural_Building_Generation_for_City_Assembly_with_3D_Gaussians_CVPRW_2025_paper.html)** · *CVPR 2025 Workshops — USM3D*

  [Paper](https://openaccess.thecvf.com/content/CVPR2025W/USM3D/html/Li_Proc-GS_Procedural_Building_Generation_for_City_Assembly_with_3D_Gaussians_CVPRW_2025_paper.html) · [PDF](https://arxiv.org/pdf/2412.07660) · [Project](https://city-super.github.io/procgs/)

  Procedural constraints guide 3DGS asset extraction and variation, then repeat/scale/assembly operations generate buildings.

- **[2024-08-15] [Text2BIM: Generating Building Models Using a Large Language Model-Based Multiagent Framework](https://doi.org/10.1061/JCCEE5.CPENG-6386)** · *Journal of Computing in Civil Engineering*

  [Paper](https://doi.org/10.1061/JCCEE5.CPENG-6386) · [PDF](https://arxiv.org/pdf/2408.08054) · [Code](https://github.com/dcy0577/Text2BIM)

  Multiple agents translate design intentions into programs calling modeling APIs. Domain-rule checks feed revisions, and a Vectorworks prototype supports conversational authoring with internal layouts.

  The formal citation is JCCE 40(2), 04025142 (2026); arXiv v1 is August 15, 2024 and v2 July 11, 2025. Four experts assess 75 IFC models from 25 prompts and three LLMs, separating prompt adherence and design evaluation. Fix tasks and rules across a single agent, multiple roles and checking feedback. Score storeys, dimensions, materials and openings, then measure human interventions and preservation through successive edits.

- **[2013-08-02] [Inverse procedural modeling of facade layouts](https://doi.org/10.1145/2601097.2601162)** · *ACM Transactions on Graphics*

  [Paper](https://doi.org/10.1145/2601097.2601162) · [PDF](https://arxiv.org/pdf/1308.0419)

  Description length and approximate dynamic programming recover compact, interpretable split rules for comparison with expert grammars.

- **[2007-07-29] [Image-based procedural modeling of facades](https://doi.org/10.1145/1276377.1276484)** · *ACM Transactions on Graphics*

  [Paper](https://doi.org/10.1145/1276377.1276484) · [Project](https://experts.azregents.edu/en/publications/image-based-procedural-modeling-of-facades-2/)

  Image analysis and shape grammar recover hierarchical facade divisions and reusable 3D facade structure.

- **[2006-07-01] [Procedural modeling of buildings](https://doi.org/10.1145/1141911.1141931)** · *ACM Transactions on Graphics — SIGGRAPH 2006*

  [Paper](https://doi.org/10.1145/1141911.1141931)

  CGA shape links contextual rules with oriented massing to generate detailed architectural shells.

- **[2003-07] [Instant architecture](https://doi.org/10.1145/882262.882324)** · *ACM Transactions on Graphics — SIGGRAPH 2003*

  [Paper](https://doi.org/10.1145/882262.882324)

  Shared split rules generate varied architectural forms and facade details.

- **[2001-08] [Procedural modeling of cities](https://doi.org/10.1145/383259.383292)** · *SIGGRAPH 2001*

  [Paper](https://doi.org/10.1145/383259.383292) · [Project](https://people.eecs.berkeley.edu/~sequin/CS285/PAPERS/Parish_Muller01.pdf)

  Extended L-systems combine global goals and local constraints in roads, parcels, and building geometry.

### Building groups and cities

- **[2026-12-01] [Outdoor thermal comfort-guided automatic generation of 3D urban building layouts: A Classifier-free conditional diffusion model](https://doi.org/10.1016/j.buildenv.2026.115368)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.115368)

  Conditional diffusion uses wind/UTCI simulation to select layouts, feeds selected examples back into training, and applies classifier-free guidance.

  Data from three cities and eight test cases support the proof of concept. Fixing climate, solver and sampling budgets allows separate tests of simulation filtering, sample recycling and CFG strength, alongside layout validity, UTCI distributions and diversity.

- **[2026-12] [Surrogate-conditioned optimizer ranking in block-scale urban energy design: A comparison of policy learning and Pareto search](https://doi.org/10.1016/j.apenergy.2026.128733)** · *Applied Energy*

  [Paper](https://doi.org/10.1016/j.apenergy.2026.128733)

  DDPG and NSGA-II share a DNN surrogate and query budget; twelve-descriptor candidates are projected into feasible blocks and compared across models and climates.

- **[2026-11-01] [Coupling urban morphology with non-geometric building-stock attributes for joint optimization of building energy and rooftop–facade photovoltaic potential: A Helsinki urban-block case study](https://doi.org/10.1016/j.scs.2026.108037)** · *Sustainable Cities and Society*

  [Paper](https://doi.org/10.1016/j.scs.2026.108037)

  XGBoost learns morphology and stock attributes from 1,373 blocks; 3-by-3 parametric scenarios and NSGA-II explore EUI and PV objectives.

- **[2026-10-23] [CityLift: Compositional 3D Urban Generation from a Single Image](https://arxiv.org/abs/2610.32728)** · *arXiv*

  [Paper](https://arxiv.org/abs/2610.32728) · [PDF](https://arxiv.org/pdf/2610.32728) · [Project](https://ranhaogong.github.io/CityLift/) · [Dataset](https://ranhaogong.github.io/CityLift/#dataset)

  Joint scene skeletons and building instances share coordinates with local flow models, producing separate textured meshes.

- **[2026-09] [Automated generation and surrogate modeling of 3D urban wind simulation based on physics-informed graph neural networks: a two-stage framework](https://doi.org/10.1016/j.aei.2026.104835)** · *Advanced Engineering Informatics*

  [Paper](https://doi.org/10.1016/j.aei.2026.104835)

  Enhanced DDPM layouts feed automated CFD labels and T-shaped sampling for a priority-based physical graph network predicting wind and pressure.

- **[2026-08-15] [Interpretable multimodal generative design of three-dimensional urban hub morphology for resilient and sustainable planning](https://doi.org/10.1016/j.scs.2026.107497)** · *Sustainable Cities and Society*

  [Paper](https://doi.org/10.1016/j.scs.2026.107497) · [Project](https://portal.fis.tum.de/en/publications/interpretable-multimodal-generative-design-of-three-dimensional-u/)

  Accessibility, prices, and activity condition a GAN producing 2D morphology and reconstructed 3D massing, with single-variable response analysis.

  Six Guangzhou hub categories provide conditional-generation cases. Single-variable perturbations characterize model response. Condition agreement, planar morphology, 3D reconstruction and cross-city transfer can be evaluated separately using independent city data.

- **[2026-07-30] [RoBus: A Multimodal Dataset for Controllable Road Networks and Building Layout Generation](https://www.mdpi.com/2073-431X/15/8/488)** · *Computers*

  [Paper](https://www.mdpi.com/2073-431X/15/8/488) · [PDF](https://www.mdpi.com/2073-431X/15/8/488/pdf)

  Six-channel images, road graphs, height-bearing buildings and template text support conditional layouts. Overlapping tiles are grouped spatially before splitting.

  The paper reports 72400 paired samples:256×256 tiles,5 m pixels and 20% overlap, with an 8:1:1 group split. Observed and neighborhood-imputed heights have distinct origins. Fix spatial splits and training budgets; compare image, graph and text conditioning through road connectivity, building validity, density/height distributions, control satisfaction and diversity.

[![From multimodal urban tiles to 3D applications](assets/figures/robus-multimodal-height-layouts-2026-fig-01.png)](assets/figures/robus-multimodal-height-layouts-2026-fig-01.png)

**From multimodal urban tiles to 3D applications.** Raster tiles, road graphs, building vectors and text describe urban conditions, including building height and density for downstream 3D scenes.

Figure 1 · Tao Li et al. · [Paper](https://www.mdpi.com/2073-431X/15/8/488) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)


- **[2026-06-27] [A surrogate-assisted framework for district-scale urban morphology optimization toward reduced building energy demand](https://doi.org/10.1016/j.apenergy.2026.128294)** · *Applied Energy*

  [Paper](https://doi.org/10.1016/j.apenergy.2026.128294) · [Code](https://github.com/haolinwang1313/Co-Opt-of-UM-and-ED-via-GA) · [Dataset](https://github.com/haolinwang1313/Co-Opt-of-UM-and-ED-via-GA/tree/main/data)

  Planning genes decode morphology indicators for an EnergyPlus-trained surrogate and development-intensity search.

- **[2026-06-23] [Sat2City v2: Native 3D City Asset Generation from a Single Satellite Image](https://arxiv.org/abs/2606.24138)** · *arXiv*

  [Paper](https://arxiv.org/abs/2606.24138) · [PDF](https://arxiv.org/pdf/2606.24138) · [Project](https://ai4city-hkust.github.io/Sat2City-v2/)

  Structured 3D priors adapt to real satellite/texture pairs, with geometry-anchored material generation for explicit assets.

- **[2026-05-14] [Sat3DGen: Comprehensive Street-Level 3D Scene Generation from Single Satellite Image](https://proceedings.iclr.cc/paper_files/paper/2026/hash/7edc4f114647cea088db4e27ff330d03-Abstract-Conference.html)** · *ICLR 2026 Main Conference*

  [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/7edc4f114647cea088db4e27ff330d03-Abstract-Conference.html) · [PDF](https://arxiv.org/pdf/2605.14984) · [Project](https://qianmingduowan.github.io/Sat3DGen_project_page/) · [Code](https://github.com/qianmingduowan/Sat3DGen) · [Dataset](https://huggingface.co/datasets/qian43/VIGOR_SAT3DGEN_add_skymask_DSM_satdepth)

  Gravity-density loss, boundary tokens, relative depth, and perspective training improve generated scene geometry.

- **[2026-01-21] [ScenDi: 3D-to-2D Scene Diffusion Cascades for Urban Generation](https://openaccess.thecvf.com/content/CVPR2026/html/Guo_ScenDi_3D-to-2D_Scene_Diffusion_Cascades_for_Urban_Generation_CVPR_2026_paper.html)** · *CVPR 2026*

  [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Guo_ScenDi_3D-to-2D_Scene_Diffusion_Cascades_for_Urban_Generation_CVPR_2026_paper.html) · [Project](https://xdimlab.github.io/ScenDi_website/)

  3D latent diffusion generates Gaussian scenes before video diffusion improves rendered appearance.

  The 3D Gaussian field, original renders and enhanced video form separate evaluation objects. Fixed camera trajectories and road/box/text conditions support geometry consistency, temporal stability, condition agreement and visual-quality comparisons.

- **[2025-11-25] [MajutsuCity: Language-driven Aesthetic-adaptive City Generation with Controllable 3D Assets and Layouts](https://openaccess.thecvf.com/content/CVPR2026/html/Huang_MajutsuCity_Language-driven_Aesthetic-adaptive_City_Generation_with_Controllable_3D_Assets_and_CVPR_2026_paper.html)** · *CVPR 2026 Main Conference*

  [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Huang_MajutsuCity_Language-driven_Aesthetic-adaptive_City_Generation_with_Controllable_3D_Assets_and_CVPR_2026_paper.html) · [Project](https://longhz140516.github.io/MajutsuCity/) · [Code](https://github.com/LongHZ140516/MajutsuCity)

  Four stages organize scene planning, layout/height, building assets, and assembly, with object-level editing through MajutsuAgent.

  The four planning, layout, asset and assembly stages each specify conditions and outputs. City-to-building comparisons can inspect style agreement, visual floor scale, object editing and assembly connections while tracking contradiction propagation and model-call cost.

- **[2025-11-24] [Yo'City: Personalized and Boundless 3D Realistic City Scene Generation via Self-Critic Expansion](https://openaccess.thecvf.com/content/CVPR2026/html/Lu_YoCity_Personalized_and_Boundless_3D_Realistic_City_Scene_Generation_via_CVPR_2026_paper.html)** · *CVPR 2026*

  [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Lu_YoCity_Personalized_and_Boundless_3D_Realistic_City_Scene_Generation_via_CVPR_2026_paper.html)

  Agents iteratively create isometric images, convert them to 3D, and use scene-graph relationships to guide expansion.

  City, region and grid planning are evaluated alongside preservation of existing regions. Fixed expansion, model-call and image budgets support visual continuity, scene-graph relations, object duplication and existing-region drift metrics.

- **[2025-10] [Sat2City: 3D City Generation from A Single Satellite Image with Cascaded Latent Diffusion](https://openaccess.thecvf.com/content/ICCV2025/papers/Hua_Sat2City_3D_City_Generation_from_A_Single_Satellite_Image_with_ICCV_2025_paper.pdf)** · *ICCV 2025 Main Conference*

  [Paper](https://openaccess.thecvf.com/content/ICCV2025/papers/Hua_Sat2City_3D_City_Generation_from_A_Single_Satellite_Image_with_ICCV_2025_paper.pdf) · [PDF](https://openaccess.thecvf.com/content/ICCV2025/papers/Hua_Sat2City_3D_City_Generation_from_A_Single_Satellite_Image_with_ICCV_2025_paper.pdf) · [Project](https://ai4city-hkust.github.io/Sat2City/)

  Sparse voxels and cascaded latent diffusion connect geometry with multiscale appearance through re-hashing and inverse sampling.

- **[2025-06-23] [PrITTI: Primitive-based Generation of Controllable and Editable 3D Semantic Urban Scenes](https://openaccess.thecvf.com/content/CVPR2026/html/Tze_PrITTI_Primitive-based_Generation_of_Controllable_and_Editable_3D_Semantic_Urban_CVPR_2026_paper.html)** · *CVPR 2026*

  [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Tze_PrITTI_Primitive-based_Generation_of_Controllable_and_Editable_3D_Semantic_Urban_CVPR_2026_paper.html) · [Project](https://raniatze.github.io/pritti/) · [Code](https://github.com/autonomousvision/pritti)

  Vector object primitives and raster ground form a hybrid latent-diffusion representation supporting composition and editing.

  Vector object primitives and raster ground are evaluated within the KITTI-360 street-scene domain. Fixed object classes and edit budgets support primitive-parameter, semantic-distribution, scale, contact and local-preservation checks.

- **[2025-03-20] [SynCity: Training-Free Generation of 3D Worlds](https://openaccess.thecvf.com/content/ICCV2025/html/Engstler_SynCity_Training-Free_Generation_of_3D_Worlds_ICCV_2025_paper.html)** · *ICCV 2025*

  [Paper](https://openaccess.thecvf.com/content/ICCV2025/html/Engstler_SynCity_Training-Free_Generation_of_3D_Worlds_ICCV_2025_paper.html) · [PDF](https://arxiv.org/pdf/2503.16420) · [Project](https://research.paulengstler.com/syncity/) · [Code](https://github.com/paulengstler/syncity)

  Existing 2D and 3D generators use neighboring context to create and merge new blocks.

- **[2025] [MagicCity: Geometry-Aware 3D City Generation from Satellite Imagery with Multi-View Consistency](https://openaccess.thecvf.com/content/ICCV2025/html/Yao_MagicCity_Geometry-Aware_3D_City_Generation_from_Satellite_Imagery_with_Multi-View_ICCV_2025_paper.html)** · *ICCV 2025*

  [Paper](https://openaccess.thecvf.com/content/ICCV2025/html/Yao_MagicCity_Geometry-Aware_3D_City_Generation_from_Satellite_Imagery_with_Multi-View_ICCV_2025_paper.html)

  Geometry and texture encoders guide multi-branch diffusion before reconstruction from consistent views.

- **[2024-12-20] [Bi-directional mapping of morphology metrics and 3D city blocks for enhanced characterisation and generation of urban form](https://doi.org/10.1016/j.scs.2025.106441)** · *Sustainable Cities and Society*

  [Paper](https://doi.org/10.1016/j.scs.2025.106441) · [PDF](https://arxiv.org/pdf/2412.15801) · [Project](https://ual.sg/publication/2025-scs-bidirectional/)

  SOM encodes morphology indicators and retrieves corresponding 3D blocks, linking descriptors with complex urban forms.

- **[2024-06-10] [Generative Gaussian Splatting for Unbounded 3D City Generation](https://openaccess.thecvf.com/content/CVPR2025/html/Xie_Generative_Gaussian_Splatting_for_Unbounded_3D_City_Generation_CVPR_2025_paper.html)** · *CVPR 2025 Main Conference*

  [Paper](https://openaccess.thecvf.com/content/CVPR2025/html/Xie_Generative_Gaussian_Splatting_for_Unbounded_3D_City_Generation_CVPR_2025_paper.html) · [PDF](https://arxiv.org/pdf/2406.06526) · [Project](https://www.infinitescript.com/project/gaussian-city/) · [Code](https://github.com/hzxie/GaussianCity) · [Dataset](https://gateway.infinitescript.com/?f=OSM)

  A spatial decoder generates Gaussian attributes for visible BEV points, controlling the generated point budget.

- **[2023-09-01] [CityDreamer: Compositional Generative Model of Unbounded 3D Cities](https://openaccess.thecvf.com/content/CVPR2024/html/Xie_CityDreamer_Compositional_Generative_Model_of_Unbounded_3D_Cities_CVPR_2024_paper.html)** · *CVPR 2024 Main Conference*

  [Paper](https://openaccess.thecvf.com/content/CVPR2024/html/Xie_CityDreamer_Compositional_Generative_Model_of_Unbounded_3D_Cities_CVPR_2024_paper.html) · [PDF](https://arxiv.org/pdf/2309.00610) · [Project](https://haozhexie.com/project/city-dreamer) · [Code](https://github.com/hzxie/CityDreamer) · [Dataset](https://gateway.infinitescript.com/?f=OSM)

  Separate building and background neural fields combine through volume rendering for local editing and city expansion.

### Multi-storey buildings and scenes

- **[2026-11-30] [Adversarial Procedural Modeling: Learning Programs for Building Interiors](https://arxiv.org/abs/2611.40922)** · *arXiv*

  [Paper](https://arxiv.org/abs/2611.40922) · [PDF](https://arxiv.org/pdf/2611.40922v1)

  A generator agent writes probabilistic programs and a discriminator writes batch constraint checks.Provenance traces failures to source lines; the resulting program samples briefs, room graphs, layouts, furniture and assets in stages.

- **[2026-06] [Building-Diffusion: Graph Discrete Diffusion Model For Architectural Volumetric Design Generation](https://openaccess.thecvf.com/content/CVPR2026W/CV4AEC/html/Sehaba_Building-Diffusion_Graph_Discrete_Diffusion_Model_For_Architectural_Volumetric_Design_Generation_CVPRW_2026_paper.html)** · *CVPR 2026 Workshops — CV4AEC*

  [Paper](https://openaccess.thecvf.com/content/CVPR2026W/CV4AEC/html/Sehaba_Building-Diffusion_Graph_Discrete_Diffusion_Model_For_Architectural_Volumetric_Design_Generation_CVPRW_2026_paper.html) · [Project](https://hal.science/hal-05630881v1) · [Dataset](https://github.com/AutodeskAILab/Building-GAN#data)

  A self-supervised functional graph conditions discrete denoising of voxel-node classes on a fixed computational graph.

- **[2026-03-12] [MANSION: Multi-floor lANguage-to-3D Scene generatIOn for loNg-horizon tasks](https://openaccess.thecvf.com/content/CVPR2026/html/Che_MANSION_Multi-floor_lANguage-to-3D_Scene_generatIOn_for_loNg-horizon_tasks_CVPR_2026_paper.html)** · *CVPR 2026*

  [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Che_MANSION_Multi-floor_lANguage-to-3D_Scene_generatIOn_for_loNg-horizon_tasks_CVPR_2026_paper.html) · [Project](https://agibotgeneral.github.io/mansion-site/) · [Code](https://github.com/AgibotGeneral/MANSION) · [Dataset](https://huggingface.co/datasets/superbigsaw/MansionWorld)

  Whole-building and floor-level planning combine vertically aligned cores, constrained growth, and interactive scene/task instantiation.

  Evaluation distinguishes multi-floor layouts, vertical alignment, navigation and long-horizon tasks. Aligned doorway, stair and scene-transition settings support separate checks of continuous geometry, task success and reachability, with dedicated protocols for engineering uses.

- **[2021-04-27] [Building-GAN: Graph-Conditioned Architectural Volumetric Design Generation](https://openaccess.thecvf.com/content/ICCV2021/papers/Chang_Building-GAN_Graph-Conditioned_Architectural_Volumetric_Design_Generation_ICCV_2021_paper.pdf)** · *ICCV 2021 Main Conference*

  [Paper](https://openaccess.thecvf.com/content/ICCV2021/papers/Chang_Building-GAN_Graph-Conditioned_Architectural_Volumetric_Design_Generation_ICCV_2021_paper.pdf) · [PDF](https://arxiv.org/pdf/2104.13316) · [Code](https://github.com/AutodeskAILab/Building-GAN) · [Dataset](https://github.com/AutodeskAILab/Building-GAN#data)

  Hierarchical functional and nonuniform voxel graphs connect through cross-graph pointers to assign spatial functions.

### Shape representations and evaluation

- **[2026-11-20] [From Point Clouds to Engineering Models: Benchmarking Agentic 3D Reconstruction in the Built Environment](https://arxiv.org/abs/2611.28197)** · *arXiv*

  [Paper](https://arxiv.org/abs/2611.28197) · [PDF](https://arxiv.org/pdf/2611.28197) · [Project](https://tumcms.github.io/S2Bench.github.io/)

  S2Bench lets coding agents measure scans and build class-labeled components in a CAD/BIM kernel. Teams exchange revision-bound tasks and proposals. Evaluation covers surface fit, semantics and engineering relations.

- **[2026-11] [Towards the architectural heritage information infrastructure: a UML-based information model linking HBIM, smart point clouds, and 3D Gaussian splatting](https://doi.org/10.1016/j.aei.2026.105042)** · *Advanced Engineering Informatics*

  [Paper](https://doi.org/10.1016/j.aei.2026.105042) · [Project](https://repository.tudelft.nl/record/uuid%3A6f59a68d-9163-481a-84c4-7624259cfbae)

  A UML information model links object identity, semantics, and representations for architectural heritage.

- **[2026-11] [Toward generalizable foundation models for 3D BIM geometry using a joint embedding predictive architecture](https://doi.org/10.1016/j.autcon.2026.107169)** · *Automation in Construction*

  [Paper](https://doi.org/10.1016/j.autcon.2026.107169) · [Project](https://jackswl.github.io/bim-jepa-fm/) · [Code](https://github.com/jackswl/bim-jepa-fm) · [Dataset](https://github.com/jackswl/bim-jepa-fm/blob/main/DATASET.md)

  Multi-view latent prediction pretrains a joint-embedding model for classification, segmentation, retrieval, and anomaly detection.

- **[2026-10-15] [Towards Reconstructing Geographically Diverse Architecture with 3D Foundation Models](https://neurips.cc/virtual/2026/poster/149360)** · *NeurIPS 2026*

  [Paper](https://neurips.cc/virtual/2026/poster/149360) · [PDF](https://arxiv.org/pdf/2610.22514) · [Project](https://arch-world.github.io/)

  ArchWorld benchmarks 3D foundation models across regions and analyzes scale, architecture, and background effects.

- **[2026-09-28] [Closing the Loop: Perceptually-Guided Iterative Generation of LoD2.0 3D Building Meshes for Building Digital Cousin development](https://doi.org/10.5194/isprs-annals-XII-4-W1-2026-227-2026)** · *ISPRS Annals 2026*

  [Paper](https://doi.org/10.5194/isprs-annals-XII-4-W1-2026-227-2026) · [PDF](https://isprs-annals.copernicus.org/articles/XII-4-W1-2026/227/2026/isprs-annals-XII-4-W1-2026-227-2026.pdf)

  Extends an autoregressive BDC generator with a larger vertex vocabulary, latent image conditioning and a Building Mesh Quality Index for iterative feedback.

  LoD2.0 experiments report a 13% average improvement in geometric proximity and BMQI near 0.99 on PLATEAU. Results use the authors’ perceptual protocol; solid validity, openings and physical interfaces form additional evaluation layers. Match candidate counts and rounds across one-shot generation, BMQI selection and feedback. Retain similarity, unique geometry counts and independent solid checks by building type.


[![Perceptual scoring in the generation loop](assets/figures/bdc-perceptual-loop-lod2-2026-fig-02.png)](assets/figures/bdc-perceptual-loop-lod2-2026-fig-02.png)

**Perceptual scoring in the generation loop.** Image conditioning, the building generator and a quality threshold form a feedback loop. Retain candidate meshes and BMQI at each round, and compare against one-pass generation with the same candidate budget.

Figure 2 · Lingfeng Liao et al. · [Paper](https://doi.org/10.5194/isprs-annals-XII-4-W1-2026-227-2026) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **[2026-09-28] [Towards AI-Generated 3D City Models: Bridging Research and Practice](https://doi.org/10.5194/isprs-archives-L-4-W2-2026-87-2026)** · *ISPRS Archives 2026*

  [Paper](https://doi.org/10.5194/isprs-archives-L-4-W2-2026-87-2026) · [PDF](https://isprs-archives.copernicus.org/articles/L-4-W2-2026/87/2026/isprs-archives-L-4-W2-2026-87-2026.pdf)

  Compares BWFormer wireframes and Point2Building meshes on their original tests and an independent Vaihingen site. Hard planarity converts wireframes to solids; val3dity evaluates polygons and solids under ISO 19107, including the references.

  Wireframe post-processing yields 69.8% valid solids versus 0.6% for direct meshes. The comparison includes representation and post-processing choices. Computational cost complements geometry accuracy and validity. Evaluate native and commonly repaired outputs with fixed tolerances and explicit denominators. Report reference validity, repair time, volume change and simulation import success together.

- **[2026-07-03] [GT-LOD3: LOD3 Semantic 3D Building Reconstruction Benchmark Dataset](https://doi.org/10.5194/isprs-annals-XI-2-2026-293-2026)** · *ISPRS Annals of the Photogrammetry, Remote Sensing and Spatial Information Sciences*

  [Paper](https://doi.org/10.5194/isprs-annals-XI-2-2026-293-2026) · [Code](https://github.com/gdslab/GT-LOD3-Benchmark) · [Dataset](https://github.com/gdslab/GT-LOD3-Benchmark)

  Thirty-two LoD3 building instances pair UAS clouds, images, point labels and manually reconstructed models, with evaluation of opening detection, projected geometry and semantic completeness.

  Two countries and two subsets form a high-fidelity evaluation set.Buildings, openings and projected façade masks use distinct units; the paper also shows variation across six test façades. Hold out buildings and locations with fixed registration and projection rules;report opening-instance F1,surface error,semantic completeness and watertight/topological validity together.

- **[2026-07-03] [RoofVIP Benchmark Dataset: 2D Roof Planar Polygons and Very High-Resolution Digital Orthophotos Pairs for Building Roof Reconstruction](https://isprs-annals.copernicus.org/articles/XI-2-2026/207/2026/)** · *ISPRS Annals 2026*

  [Paper](https://isprs-annals.copernicus.org/articles/XI-2-2026/207/2026/) · [PDF](https://isprs-annals.copernicus.org/articles/XI-2-2026/207/2026/isprs-annals-XI-2-2026-207-2026.pdf)

  High-resolution RGB orthophotos are paired with 2D roof vectors and predefined train/validation/test splits for geometry-aware roof parsing.


[![Checking splits across roof complexity](assets/figures/roofvip-vector-image-benchmark-2026-fig-08.png)](assets/figures/roofvip-vector-image-benchmark-2026-fig-08.png)

**Checking splits across roof complexity.** RoofVIP plots training, validation and test samples in geometric-complexity bins. Aggregate boundary, corner and roof-instance results by complexity within the fixed split.

Figure 8 · Chaikal Amrullah et al. · [Paper](https://isprs-annals.copernicus.org/articles/XI-2-2026/207/2026/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **[2026-04-24] [ArchSym: Detecting 3D-Grounded Architectural Symmetries in the Wild](https://openaccess.thecvf.com/content/CVPR2026/html/Chen_ArchSym_Detecting_3D-Grounded_Architectural_Symmetries_in_the_Wild_CVPR_2026_paper.html)** · *CVPR 2026*

  [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Chen_ArchSym_Detecting_3D-Grounded_Architectural_Symmetries_in_the_Wild_CVPR_2026_paper.html) · [PDF](https://arxiv.org/pdf/2604.22202) · [Project](https://hanyuc.com/archsym/) · [Code](https://github.com/hanyucc/archsym_code) · [Dataset](https://github.com/hanyucc/archsym_code#data-and-checkpoints)

  SfM and cross-view matching support symmetry labels, with signed distances relative to predicted geometry for single-image inference.

- **[2026-04-09] [Fast vision-based 3D reconstruction and damage detection of building structures based on visual geometry grounded transformer](https://doi.org/10.1016/j.jobe.2026.116066)** · *Journal of Building Engineering*

  [Paper](https://doi.org/10.1016/j.jobe.2026.116066) · [Project](https://researchportal.hkust.edu.hk/en/publications/fast-vision-based-3d-reconstruction-and-damage-detection-of-build/)

  VGGT predicts RGB point clouds for damage localization while view count, pixel density, lighting, and confidence are varied.

- **[2026-03-24] [OccAny: Generalized Unconstrained Urban 3D Occupancy](https://openaccess.thecvf.com/content/CVPR2026/html/Cao_OccAny_Generalized_Unconstrained_Urban_3D_Occupancy_CVPR_2026_paper.html)** · *CVPR 2026*

  [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Cao_OccAny_Generalized_Unconstrained_Urban_3D_Occupancy_CVPR_2026_paper.html) · [PDF](https://arxiv.org/pdf/2603.23502) · [Project](https://valeoai.github.io/OccAny/) · [Code](https://github.com/valeoai/OccAny)

  Segmentation forcing and novel-view geometric augmentation support metric occupancy with segmentation features.

- **[2026-01] [Weakly supervised learning for interpretable 3D shape similarity metrics on automated design compliance in building morphology management](https://doi.org/10.1016/j.aei.2025.104104)** · *Advanced Engineering Informatics*

  [Paper](https://doi.org/10.1016/j.aei.2025.104104)

  WL graph-kernel weak supervision trains graph convolution and neural tensors for global similarity and local correspondence.

- **[2025-06-14] [ArchShapeNet: An interpretable 3D-CNN framework for evaluating architectural shapes](https://doi.org/10.1177/14780771251352965)** · *International Journal of Architectural Computing*

  [Paper](https://doi.org/10.1177/14780771251352965) · [PDF](https://arxiv.org/pdf/2506.14832)

  A 3D CNN and saliency module analyze shape-origin differences in balanced source groups.

### Reconstruction to physical simulation

- **[2026-12-01] [Automated BIM-to-BEM reconstruction for EnergyPlus thermal load simulation using BIM-derived room boundary data](https://doi.org/10.1016/j.enbuild.2026.118264)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2026.118264)

  Room floor boundaries and ownership feed 2D topology parsing and rule-based semantic completion for EnergyPlus zones.

- **[2026-12] [Rethinking level of detail (LoD) for BIM-BEM workflows: Geometry, envelope and HVAC effects on interoperability and energy simulation](https://doi.org/10.1016/j.jobe.2026.117719)** · *Journal of Building Engineering*

  [Paper](https://doi.org/10.1016/j.jobe.2026.117719)

  Revit-gbXML-DesignBuilder export scenarios separately examine geometry, envelope properties, and HVAC information.

- **[2026-09-28] [Assessing and fixing LOD2 building models for Urban Energy Digital Twin](https://isprs-annals.copernicus.org/articles/XII-4-W1-2026/293/2026/)** · *ISPRS Annals 2026*

  [Paper](https://isprs-annals.copernicus.org/articles/XII-4-W1-2026/293/2026/) · [PDF](https://isprs-annals.copernicus.org/articles/XII-4-W1-2026/293/2026/isprs-annals-XII-4-W1-2026-293-2026.pdf)

  Mesh connectivity becomes a graph whose boundary, adjacency and local geometry locate defects. Geometry-constrained repairs restore watertightness and 2-manifold consistency.

  Repair addresses open boundaries, non-manifold configurations, face orientation and degeneracy, connecting model quality with simulation and semantic analysis. Retain original/repaired models and use shared tolerances for defects, volume, area and import success. Compare simulation changes and repair costs under common weather and thermal parameters.

- **[2026-08] [A novel framework for urban geometry rapid reconstruction utilizing high-resolution stereo satellite imagery for wind environment assessment](https://doi.org/10.1016/j.buildenv.2026.114811)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.114811)

  GF-7 stereo images, RS-Mamba footprints, DSM-Net heights, RDP, and regularization produce LoD1 city geometry.

- **[2026-06-01] [Sketch-to-Energy model automation with multimodal LLMs and retrieval-augmented generation](https://doi.org/10.1016/j.enbuild.2026.117387)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2026.117387)

  A multimodal model cleans sketches and identifies functions and dimensions; vision extracts wall/window coordinates. RAG retrieves thermal properties and schedules from EnergyPlus cases in the same climate zone.

- **[2026-05-09] [Video-driven Gaussian splatting for as-built building geometry with energy simulation](https://doi.org/10.1016/j.autcon.2026.106981)** · *Automation in Construction*

  [Paper](https://doi.org/10.1016/j.autcon.2026.106981)

  Drone video, SfM, and 2DGS produce exterior geometry, followed by planarization and closed-envelope preparation for energy simulation.

- **[2026-05] [Semi-automated reconstruction and editing of building energy models from vector floor plans](https://doi.org/10.1016/j.autcon.2026.106882)** · *Automation in Construction*

  [Paper](https://doi.org/10.1016/j.autcon.2026.106882)

  Rule-based wall extension and closure form a topology representation, supplemented with vertical dimensions before gbXML generation and language editing.

- **[2026-05] [Automated generation of building energy model geometry from BIM-derived space and opening volumes](https://doi.org/10.1016/j.autcon.2026.106840)** · *Automation in Construction*

  [Paper](https://doi.org/10.1016/j.autcon.2026.106840)

  Space and opening solids produce second-level space boundaries for heat-exchange geometry.

- **[2026-04] [Street view imagery-based method for reconstructing 3D building façade openings](https://doi.org/10.1016/j.autcon.2026.106842)** · *Automation in Construction*

  [Paper](https://doi.org/10.1016/j.autcon.2026.106842)

  Panorama-derived intrinsics map opening pixels into 3D and refine low-LoD buildings.

- **[2026-03] [BIM geometric error detection for building energy model generation](https://doi.org/10.1016/j.jobe.2026.115667)** · *Journal of Building Engineering*

  [Paper](https://doi.org/10.1016/j.jobe.2026.115667)

  Computational-solid-geometry algorithms locate three classes of errors affecting BIM-to-BEM conversion.

- **[2026-02-15] [3D reconstruction and building energy modeling for existing buildings via image and masked Gaussian Splatting](https://doi.org/10.1016/j.jobe.2026.115418)** · *Journal of Building Engineering*

  [Paper](https://doi.org/10.1016/j.jobe.2026.115418)

  Masked multi-view images yield building points, outline, height, and window ratio, combined with weather and code-based assumptions in Ladybug.

- **[2026-02] [Accurate urban solar potential estimation empowered by multimodal 3-D building reconstruction: a case study in Landshut, Germany](https://doi.org/10.1016/j.apenergy.2025.127231)** · *Applied Energy*

  [Paper](https://doi.org/10.1016/j.apenergy.2025.127231)

  RGB, DSM, and points support reconstruction, solar calculations, PV placement, and uncertainty analysis.

- **[2026-01-23] [A fully automated DM-BIM-BEM pipeline enabling graph-based intelligence, interoperability, and performance-driven early design](https://doi.org/10.1016/j.aei.2026.104824)** · *Advanced Engineering Informatics*

  [Paper](https://doi.org/10.1016/j.aei.2026.104824) · [PDF](https://arxiv.org/pdf/2601.16813)

  Geometry cleaning, space generation, and topology graphs produce ontology-aligned BIM with reversible EnergyPlus conversion.

- **[2026-01-01] [Automated building geometry modeling using UAV imagery and deep learning for energy simulation](https://doi.org/10.1016/j.jobe.2025.114949)** · *Journal of Building Engineering*

  [Paper](https://doi.org/10.1016/j.jobe.2025.114949)

  UAV, LiDAR clustering, geography, and YOLOv5 recover height, storeys, and directional WWR for LoD3 energy models.

- **[2025-04-01] [A novel framework utilizing 3D Gaussian Splatting to construct building geometry for urban wind simulations](https://doi.org/10.1016/j.scs.2025.106237)** · *Sustainable Cities and Society*

  [Paper](https://doi.org/10.1016/j.scs.2025.106237)

  Improved GaussianPro produces dense points before geometry construction and cleaning for CFD.

- **[2024-02] [UAV-based automated 3D modeling framework using deep learning for building energy modeling](https://doi.org/10.1016/j.scs.2023.105169)** · *Sustainable Cities and Society*

  [Paper](https://doi.org/10.1016/j.scs.2023.105169)

  Image observations and geographic information yield building/opening vectors and SketchUp API models.

### Historical interactive modeling


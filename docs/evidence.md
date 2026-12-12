# Study comparisons

Reported methods and settings are paired with concrete follow-up comparisons. The comparison column describes experimental designs for further study.

## Outdoor thermal comfort-guided automatic generation of 3D urban building layouts: A Classifier-free conditional diffusion model

[Paper](https://doi.org/10.1016/j.buildenv.2026.115368) · Publication / issue: 2026-12-01

Conditional diffusion uses wind/UTCI simulation to select layouts, feeds selected examples back into training, and applies classifier-free guidance.

**Study setting:** Simulation-selected samples, data feedback, and classifier-free guidance each change the generation process.

**Comparison:** Fix candidate count and solver calls; vary sample selection, data updates, and guidance strength independently.

## Automated BIM-to-BEM reconstruction for EnergyPlus thermal load simulation using BIM-derived room boundary data

[Paper](https://doi.org/10.1016/j.enbuild.2026.118264) · Publication / issue: 2026-12-01

Room floor boundaries and ownership feed 2D topology parsing and rule-based semantic completion for EnergyPlus zones.

**Study setting:** Office and metro cases; IdealLoads settings belong to the load-model definition.

**Comparison:** Substitute reference and predicted room boundaries while holding envelope, schedules, and load assumptions fixed.

## Surrogate-conditioned optimizer ranking in block-scale urban energy design: A comparison of policy learning and Pareto search

[Paper](https://doi.org/10.1016/j.apenergy.2026.128733) · Publication / issue: 2026-12

DDPG and NSGA-II share a DNN surrogate and query budget; twelve-descriptor candidates are projected into feasible blocks and compared across models and climates.

**Study setting:** DDPG and NSGA-II use a shared DNN response surface; realization maps descriptor candidates to geometry.

**Comparison:** Match surrogate calls, then score unique feasible blocks with an independent physical evaluator.

## Rethinking level of detail (LoD) for BIM-BEM workflows: Geometry, envelope and HVAC effects on interoperability and energy simulation

[Paper](https://doi.org/10.1016/j.jobe.2026.117719) · Publication / issue: 2026-12

Revit-gbXML-DesignBuilder export scenarios separately examine geometry, envelope properties, and HVAC information.

**Study setting:** University Revit/gbXML/DesignBuilder workflow; geometry, envelope, and HVAC detail are distinct factors. The source reports 36–59% overestimation under simplified HVAC information in this case.

**Comparison:** Vary geometry, envelope, and HVAC information independently and retain measured-reference conditions.

## Coupling urban morphology with non-geometric building-stock attributes for joint optimization of building energy and rooftop–facade photovoltaic potential: A Helsinki urban-block case study

[Paper](https://doi.org/10.1016/j.scs.2026.108037) · Publication / issue: 2026-11-01

XGBoost learns morphology and stock attributes from 1,373 blocks; 3-by-3 parametric scenarios and NSGA-II explore EUI and PV objectives.

**Study setting:** Helsinki block morphology with a three-by-three scenario design and NSGA-II.

**Comparison:** Report feasible forms and roof/facade contributions by scenario under a fixed parameter domain.

## A surrogate-assisted framework for district-scale urban morphology optimization toward reduced building energy demand

[Paper](https://doi.org/10.1016/j.apenergy.2026.128294) · First online: 2026-06-27 · Publication / issue: 2026-11-01

Planning genes decode morphology indicators for an EnergyPlus-trained surrogate and development-intensity search.

**Study setting:** Gene-based district configurations evaluated through an EnergyPlus-linked surrogate.

**Comparison:** Hold out complete districts and compare cell-level prediction with district-level aggregation.

## Automated dimension-aware BIM reconstruction from annotated floorplans through optimization-based text–geometry matching

[Paper](https://doi.org/10.1016/j.autcon.2026.107204) · Publication / issue: 2026-11

Optimization matches dimension text with geometry to reconstruct metrically informed BIM.

**Study setting:** Partial dimension text supplies scale and geometry constraints in plan-to-BIM reconstruction.

**Comparison:** Pair complete, partial, noisy, and absent dimension inputs with the same drawing set.

## A fully automated DM-BIM-BEM pipeline enabling graph-based intelligence, interoperability, and performance-driven early design

[Paper](https://doi.org/10.1016/j.aei.2026.104824) · First arXiv: 2026-01-23 · Publication / issue: 2026-10

Geometry cleaning, space generation, and topology graphs produce ontology-aligned BIM with reversible EnergyPlus conversion.

**Study setting:** Brep cleaning, spatial reconstruction, ontology-linked BIM, and reversible EnergyPlus conversion.

**Comparison:** Retain objects and boundary graphs before and after each conversion to measure information transfer.

## Automated generation and surrogate modeling of 3D urban wind simulation based on physics-informed graph neural networks: a two-stage framework

[Paper](https://doi.org/10.1016/j.aei.2026.104835) · Publication / issue: 2026-09

Enhanced DDPM layouts feed automated CFD labels and T-shaped sampling for a priority-based physical graph network predicting wind and pressure.

**Study setting:** DDPM layouts and temperature-based spatial sampling feed a physics-informed graph model.

**Comparison:** Fix CFD calls and compare spatial sampling, field accuracy, and selected-design performance separately.

## Adapting occlusion completion methods for scan-to-BIM automation

[Paper](https://doi.org/10.1016/j.autcon.2026.107052) · Publication / issue: 2026-09

Unbounded completion replaces complete-object normalization with partial-input processing and learns object extent and point confidence.

**Study setting:** Bounding-box normalization changes the extent information available to the completion model.

**Comparison:** Compare partial-input, perturbed estimated, and full-reference boxes under identical observed points.

## Ready to Sim? Inverse Parametric Building Modeling via Universal Anchor Representation for Urban Simulation

[Paper](https://doi.org/10.1145/3770855.3819045) · First online: 2026-08-08 · Publication / issue: 2026-08-08

Normalized hierarchical anchors constrain parameters; a DSL/compiler creates an editable program graph, with VLM overlay feedback.

**Study setting:** Hierarchical anchors, an urban representation, a DSL/compiler, and top-view visual feedback.

**Comparison:** Match feedback iterations and manual inputs; inspect compiled geometry and transferred parameters.

## Video-driven Gaussian splatting for as-built building geometry with energy simulation

[Paper](https://doi.org/10.1016/j.autcon.2026.106981) · First online: 2026-05-09 · Publication / issue: 2026-08

Drone video, SfM, and 2DGS produce exterior geometry, followed by planarization and closed-envelope preparation for energy simulation.

**Study setting:** GEMA uses reconstructed envelopes and manual window repair. Building 1: PSSIM 0.84 with simulation N/A versus 0.68 and 20,268 kWh with densification; model-based reference.

**Comparison:** Pair image settings with envelope closure, repair time, solver success, and reference-model energy deviation.

## Automated BIM generation from inconsistent multi-view raster architectural drawings with missing dimensions

[Paper](https://doi.org/10.1016/j.autcon.2026.106971) · Publication / issue: 2026-07

Cost matrices and Hungarian assignment connect objects across orientation, scale, and projection discrepancies before BIM generation.

**Study setting:** Cost-matrix assignment and Hungarian matching; reported matching F1 is around 0.93 in its source task.

**Comparison:** Track matching, scale anchors, component geometry, and complete-model conversion as separate stages.

## MANSION: Multi-floor lANguage-to-3D Scene generatIOn for loNg-horizon tasks

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Che_MANSION_Multi-floor_lANguage-to-3D_Scene_generatIOn_for_loNg-horizon_tasks_CVPR_2026_paper.html) · First arXiv: 2026-03-12 · Publication / issue: 2026-06

Whole-building and floor-level planning combine vertically aligned cores, constrained growth, and interactive scene/task instantiation.

**Study setting:** MansionWorld card describes 1,000 buildings, two to ten floors, and over 10,000 rooms; runtime floor switching has its own interface.

**Comparison:** Group templates before splitting; evaluate vertical geometry, navmesh paths, and executed transitions.

## Edges Compete for Trust: Group Relative Edge Optimization for Building Reconstruction from Point Clouds

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Liu_Edges_Compete_for_Trust_Group_Relative_Edge_Optimization_for_Building_CVPR_2026_paper.html) · Publication / issue: 2026-06

Geometric alignment rewards become group-relative confidence targets with cross-entropy and entropy regularization.

**Study setting:** GREO uses edge alignment rewards, group-relative confidence learning, cross-entropy, and entropy terms.

**Comparison:** Fix candidate edges, annotations, and compute before comparing reward granularity.

## BuildingGPT: Auto-Regressive Building Wireframe Reconstruction Model with Reinforcement Learning

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Liu_BuildingGPT_Auto-Regressive_Building_Wireframe_Reconstruction_Model_with_Reinforcement_Learning_CVPR_2026_paper.html) · Publication / issue: 2026-06

Footprint-to-roof sequencing is pretrained and then refined with PSF preference pairs, DPO, and positive-sample likelihood.

**Study setting:** Hierarchical autoregressive pretraining followed by preference optimization with positive-sample likelihood.

**Comparison:** Inspect sequence quality and final geometry under the same observation and preference-pair budget.

## Building-Diffusion: Graph Discrete Diffusion Model For Architectural Volumetric Design Generation

[Paper](https://openaccess.thecvf.com/content/CVPR2026W/CV4AEC/html/Sehaba_Building-Diffusion_Graph_Discrete_Diffusion_Model_For_Architectural_Volumetric_Design_Generation_CVPRW_2026_paper.html) · Publication / issue: 2026-06

A self-supervised functional graph conditions discrete denoising of voxel-node classes on a fixed computational graph.

**Study setting:** CVPR 2026 CV4AEC workshop study; fixed message-passing carrier and generated occupancy have separate connectivity definitions.

**Comparison:** Hold the requested functional graph fixed and inspect voxel, opening, and path-level connectivity.

## BuildAnyPoint: 3D Building Structured Abstraction from Diverse Point Clouds

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Hua_BuildAnyPoint_3D_Building_Structured_Abstraction_from_Diverse_Point_Clouds_CVPR_2026_paper.html) · First arXiv: 2026-02-27 · Publication / issue: 2026-06

Loca-DiT restores sparse or uneven point distributions before autoregressive structured building-mesh generation.

**Study setting:** AHN and LoD2BuildingPCC observations; simulated SfM/Sparse and real ALS conditions remain separate.

**Comparison:** Keep building-level splits and paired point budgets through completion and mesh generation.

## Semi-automated reconstruction and editing of building energy models from vector floor plans

[Paper](https://doi.org/10.1016/j.autcon.2026.106882) · Publication / issue: 2026-05

Rule-based wall extension and closure form a topology representation, supplemented with vertical dimensions before gbXML generation and language editing.

**Study setting:** Vector drawings provide planar information; vertical dimensions and model edits are explicit additional inputs.

**Comparison:** Record dimension input and repair time alongside space closure and downstream model error.

## Automated generation of building energy model geometry from BIM-derived space and opening volumes

[Paper](https://doi.org/10.1016/j.autcon.2026.106840) · Publication / issue: 2026-05

Space and opening solids produce second-level space boundaries for heat-exchange geometry.

**Study setting:** Space and opening volumes assume consistent coordinates, wall thickness, and intersection treatment.

**Comparison:** Perturb coordinates, thickness, and intersections one factor at a time and inspect boundary graphs.

## BWFNet: 3D building reconstruction via building wireframe from single off-nadir image with semi-weak supervision

[Paper](https://doi.org/10.1016/j.eswa.2025.131047) · Publication / issue: 2026-04-25

Three footprint and four roof points support structure/corner decoders and consistency learning with weak and complete labels.

**Study setting:** BWFNet combines a small fully labeled subset with weak labels and geometric keypoint priors.

**Comparison:** Match full and weak annotation effort and measure candidate recall before final wireframe quality.

## Street view imagery-based method for reconstructing 3D building façade openings

[Paper](https://doi.org/10.1016/j.autcon.2026.106842) · Publication / issue: 2026-04

Panorama-derived intrinsics map opening pixels into 3D and refine low-LoD buildings.

**Study setting:** Street-view panoramas, camera geometry, and facade/opening correspondence in Amsterdam.

**Comparison:** Pair masks, camera estimates, and oriented opening areas to attribute window-ratio errors.

## BIM geometric error detection for building energy model generation

[Paper](https://doi.org/10.1016/j.jobe.2026.115667) · Publication / issue: 2026-03

Computational-solid-geometry algorithms locate three classes of errors affecting BIM-to-BEM conversion.

**Study setting:** Constructive-solid geometry supports explicit identification of simulation-relevant BIM errors.

**Comparison:** Inject one geometric error class at a time while holding physical assumptions fixed.

## Accurate urban solar potential estimation empowered by multimodal 3-D building reconstruction: a case study in Landshut, Germany

[Paper](https://doi.org/10.1016/j.apenergy.2025.127231) · Publication / issue: 2026-02

RGB, DSM, and points support reconstruction, solar calculations, PV placement, and uncertainty analysis.

**Study setting:** Landshut multimodal images, DSM, and point observations with a manually prepared geometry reference.

**Comparison:** Match weather and solar settings and inspect roof/facade contributions after geometry substitution.

## An automated framework for converting point cloud data to building information modeling with segmentation and refinement

[Paper](https://doi.org/10.1016/j.engappai.2025.112915) · Publication / issue: 2026-01

Semantic segmentation, instance clustering, parameters, and corner refinement produce IFC objects.

**Study setting:** High-density residential interior scans define the acquisition setting.

**Comparison:** Split by source interior and pair density degradation with component refinement quality.

## Visual-to-Executable Procedural Reconstruction of Buildings

[Paper](https://arxiv.org/abs/2611.03143) · First arXiv: 2026-11-02 · Publication / issue: 2026

A global layout tree and local component parameters are corrected through rendering feedback and deterministically compiled.

**Study setting:** Layout trees, local parameters, and visual feedback compile to executable CGA buildings.

**Comparison:** Fix the grammar inventory and compare manual, retrieval, and learned programs under identical edits.

## Sat3DGen: Comprehensive Street-Level 3D Scene Generation from Single Satellite Image

[Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/7edc4f114647cea088db4e27ff330d03-Abstract-Conference.html) · First arXiv: 2026-05-14 · Publication / issue: 2026

Gravity-density loss, boundary tokens, relative depth, and perspective training improve generated scene geometry.

**Study setting:** Sat3DGen VIGOR out-of-domain comparison reports height RMSE 6.76 m versus 5.20 m; orthographic input, level panorama, and terrain assumptions retained.

**Comparison:** Stratify by terrain, camera tilt, and held-out region under the same reference height source.

## ArchSym: Detecting 3D-Grounded Architectural Symmetries in the Wild

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Chen_ArchSym_Detecting_3D-Grounded_Architectural_Symmetries_in_the_Wild_CVPR_2026_paper.html) · First arXiv: 2026-04-24 · Publication / issue: 2026

SfM and cross-view matching support symmetry labels, with signed distances relative to predicted geometry for single-image inference.

**Study setting:** ArchSym grounds architectural symmetry in reconstructed geometry.

**Comparison:** Cross region, view count, occlusion, and background difficulty in the test matrix.

## ProxyBuild: Text-Guided Structured 3D Building Generation with Mesh-Anchored Procedural Proxies

[Paper](https://arxiv.org/abs/2609.23386) · First arXiv: 2026-09-20

A face-edge graph predicts proxy roles before language attributes, retrieval, and hard-constrained assembly create editable components.

**Study setting:** ProxyBuild: full ACC 91.5%, NCR 95.7%; removing hard constraints keeps ACC 91.5% and changes NCR to 73.6%.

**Comparison:** Fix semantic labels and vary subdivision, retrieval, and solver constraints independently.

## CityLift: Compositional 3D Urban Generation from a Single Image

[Paper](https://arxiv.org/abs/2610.32728) · First arXiv: 2026-10-23

Joint scene skeletons and building instances share coordinates with local flow models, producing separate textured meshes.

**Study setting:** CityLift uses scene and instance scales; F-score thresholds use grid units.

**Comparison:** Compare reference and estimated cameras/masks while preserving asset and scene holdouts.

## Any2Building: Unifying Point Clouds and Images for Building Reconstruction via Shared Spatial Queries

[Paper](https://arxiv.org/abs/2611.23187) · First arXiv: 2026-11-17

Occupancy-supervised spatial queries align observation modalities before surface flow and low-polygon reconstruction produce LoD2.

**Study setting:** Any2Building uses four observation modalities and separates occupancy, surface, and simplified geometry.

**Comparison:** Pair observation budgets within each modality and report city groups and output stages separately.

## Proc-GS: Procedural Building Generation for City Assembly with 3D Gaussians

[Paper](https://openaccess.thecvf.com/content/CVPR2025W/USM3D/html/Li_Proc-GS_Procedural_Building_Generation_for_City_Assembly_with_3D_Gaussians_CVPRW_2025_paper.html) · First arXiv: 2024-12-10 · Publication / issue: 2025-06

Procedural constraints guide 3DGS asset extraction and variation, then repeat/scale/assembly operations generate buildings.

**Study setting:** ProcGS CVPR 2025 USM3D workshop study; multi-view observations and manually specified facade rules.

**Comparison:** Count rule authoring and editing time alongside render quality under a fixed rule inventory.

## Generative Gaussian Splatting for Unbounded 3D City Generation

[Paper](https://openaccess.thecvf.com/content/CVPR2025/html/Xie_Generative_Gaussian_Splatting_for_Unbounded_3D_City_Generation_CVPR_2025_paper.html) · First arXiv: 2024-06-10 · Publication / issue: 2025-06

A spatial decoder generates Gaussian attributes for visible BEV points, controlling the generated point budget.

**Study setting:** GaussianCity uses BEV points and visible views; CPU/GPU and rendering configurations affect timing.

**Comparison:** Use matched view, hardware, and density settings for timing and image/geometry comparisons.

## Point2Building: Reconstructing buildings from airborne LiDAR point clouds

[Paper](https://doi.org/10.1016/j.isprsjprs.2024.07.012) · First arXiv: 2024-03-04 · First online: 2024-07-26 · Publication / issue: 2024-09

An autoregressive sequence predicts vertices and faces with token rules, whole-mesh checks, and rejection sampling.

**Study setting:** Point2Building uses Berlin/Tallinn building observations, retraining, rejection, and mesh validity checks.

**Comparison:** Include rejected candidates and validation cost in the same generation budget.

## Building-GAN: Graph-Conditioned Architectural Volumetric Design Generation

[Paper](https://openaccess.thecvf.com/content/ICCV2021/papers/Chang_Building-GAN_Graph-Conditioned_Architectural_Volumetric_Design_Generation_ICCV_2021_paper.pdf) · First arXiv: 2021-04-27 · Publication / issue: 2021-10

Hierarchical functional and nonuniform voxel graphs connect through cross-graph pointers to assign spatial functions.

**Study setting:** Building-GAN links functional and voxel graphs through cross-graph pointers.

**Comparison:** Fix the functional graph and evaluate shared boundaries, openings, and navigable paths after conversion.


## Components, editing and verification

| Study | Representation and mechanism | Controlled comparison |
| --- | --- | --- |
| [CRAB: Cuboid-based Representation for As-built BIM from Point Clouds](https://doi.org/10.1145/3829340.3842245) | ProposalNet predicts semantic cuboids; relation-aware Flow Matching in AssemblyNet refines geometry and connections. Fixed flags support local edits, and opening–host relations guide IFC instantiation. | Fix component matching; compare Structured3D-only versus full-CrabSet training and automatic assembly versus coarse human initialization. After successive opening edits, measure host retention, thickness and adjacency. |
| [ARCH3D: Agentic Reconstruction of hierarCHical 3D building models](https://arxiv.org/abs/2611.36220) | An agent combines image semantics, segmentation masks and dense COLMAP measurements to construct and iteratively refine a hierarchy. Object identity makes attachments and components explicit editing targets. | Apply successive edits to temporary fixtures, openings and façades. Retain object identity and intermediate renders; use shared cameras and scale to score target changes, neighboring-component preservation and time. |
| [From Point Clouds to Engineering Models: Benchmarking Agentic 3D Reconstruction in the Built Environment](https://arxiv.org/abs/2611.28197) | S2Bench lets coding agents measure scans and build class-labeled components in a CAD/BIM kernel. Teams exchange revision-bound tasks and proposals. Evaluation covers surface fit, semantics and engineering relations. | Report interior and façade subsets separately, stratified by extent and component count. Compare residual feedback, independent relation checks and collaboration under matched budgets, recording revision conflicts. |
| [AstraLOD3: Zero-shot multimodal agentic reconstruction of LOD3 building models](https://arxiv.org/abs/2609.28061) | Images, calibrated cameras, filtered sparse SfM points and a language specification guide Python/Blender operations. Ablations vary guidance, modalities, configuration and repeated runs. | Align scale and cameras within each building, then repeat modality ablations. Report projection agreement, openings, metric-scale error and time separately, including between-building variation. |
| [Point2WSS: Reconstructing LoD2 Buildings from Aerial LiDAR Data using Multimodal Learning and Weighted Straight Skeleton](https://doi.org/10.5194/isprs-annals-XI-2-2026-331-2026) | Predicts a variable number of continuous parameters from point clouds. Footprints, heights and slopes drive Weighted Straight Skeleton roof construction and extrusion, connecting learned estimates with regularized geometry. | Hold out survey areas and roof complexities. Measure footprint, slope, height and solid validity; vary sparsity and occlusion at fixed point counts to trace error propagation into meshes and simulation inputs. |
| [Automated conversion of unstructured mesh models to structured parametric CAD models for architectural applications](https://doi.org/10.1016/j.jag.2026.105583) | GCNMOPNet predicts plausible CAD operation sequences. Implicit profiles become explicit lines, arcs and circles before solid operations, producing editable parameters and construction history. | Match candidate budgets and compare overlap, operation validity and edit success. Apply matched changes to openings, roof slopes and component heights, recording rebuild success and local preservation. |
| [Closing the Loop: Perceptually-Guided Iterative Generation of LoD2.0 3D Building Meshes for Building Digital Cousin development](https://doi.org/10.5194/isprs-annals-XII-4-W1-2026-227-2026) | Extends an autoregressive BDC generator with a larger vertex vocabulary, latent image conditioning and a Building Mesh Quality Index for iterative feedback. | Match candidate counts and rounds across one-shot generation, BMQI selection and feedback. Retain similarity, unique geometry counts and independent solid checks by building type. |
| [Towards AI-Generated 3D City Models: Bridging Research and Practice](https://doi.org/10.5194/isprs-archives-L-4-W2-2026-87-2026) | Compares BWFormer wireframes and Point2Building meshes on their original tests and an independent Vaihingen site. Hard planarity converts wireframes to solids; val3dity evaluates polygons and solids under ISO 19107, including the references. | Evaluate native and commonly repaired outputs with fixed tolerances and explicit denominators. Report reference validity, repair time, volume change and simulation import success together. |
| [Text2BIM: Generating Building Models Using a Large Language Model-Based Multiagent Framework](https://doi.org/10.1061/JCCEE5.CPENG-6386) | Multiple agents translate design intentions into programs calling modeling APIs. Domain-rule checks feed revisions, and a Vectorworks prototype supports conversational authoring with internal layouts. | Fix tasks and rules across a single agent, multiple roles and checking feedback. Score storeys, dimensions, materials and openings, then measure human interventions and preservation through successive edits. |
| [Sketch-to-Energy model automation with multimodal LLMs and retrieval-augmented generation](https://doi.org/10.1016/j.enbuild.2026.117387) | A multimodal model cleans sketches and identifies functions and dimensions; vision extracts wall/window coordinates. RAG retrieves thermal properties and schedules from EnergyPlus cases in the same climate zone. | Cross reference/predicted geometry with reference/retrieved parameters to decompose load errors. Hold out source projects and climates, then compare opening edits under common weather and schedules. |


## Representations,observations and usable outputs

| Study | Mechanism | Suggested comparison |
| --- | --- | --- |
| [PC2Mesh: Reconstruction of building polygonal meshes from airborne LiDAR point clouds](https://doi.org/10.1016/j.isprsjprs.2026.09.022) | Arbitrary-sided polygons are encoded as unified token sequences, with a Transformer learning geometry and topology jointly through autoregression to produce compact building meshes. | Match point density, mesh-token budget and postprocessing across joint-token and vertex/face-stage generation; report distances, edge recall, solid validity and complexity-stratified outcomes. |
| [Synthetic learning for primitive-based building model reconstruction from point clouds](https://doi.org/10.1016/j.isprsjprs.2025.12.012) | Ten roof-primitive classes generate 100000 synthetic buildings with interior, edge and corner sampling.Two lightweight Transformers classify primitives and estimate parameters before transfer to measured point clouds. | Compare uniform, edge/corner-enriched and noisy sampling at equal budgets; hold out roof combinations, densities and sensor platforms, and score classes, parameters and assembled validity separately. |
| [GT-LOD3: LOD3 Semantic 3D Building Reconstruction Benchmark Dataset](https://doi.org/10.5194/isprs-annals-XI-2-2026-293-2026) | Thirty-two LoD3 building instances pair UAS clouds, images, point labels and manually reconstructed models, with evaluation of opening detection, projected geometry and semantic completeness. | Hold out buildings and locations with fixed registration and projection rules; report opening-instance F1, surface error, semantic completeness and watertight/topological validity together. |
| [SF-Recon: Simplification-Free Lightweight Building Reconstruction via 3D Gaussian Splatting](https://doi.org/10.5194/isprs-annals-XI-2-2026-303-2026) | Normal-gradient guidance optimizes structural Gaussians, multi-view edge consistency prunes primitives, and depth-constrained tracks feed Delaunay meshing for lightweight surfaces. | Fix images, cameras and face budgets while ablating edge guidance, pruning and depth constraints; plot geometry error, face count and total runtime and check closedness. |
| [SVI2LoD3: Agent-Driven Reconstruction of LoD3 Façade Openings in Semantic 3D City Models from Volunteered Street View Imagery using Large Language and Visual Models](https://doi.org/10.5194/isprs-annals-XII-4-W1-2026-203-2026) | Zero-shot segmentation, LLM refinement and expert programs generate openings with CityGML part hierarchies.FFD averages global and patch visual-feature cosine distances. | Use matched masks to ablate segmentation, language refinement and rule projection with building/source holdouts; report instance precision/recall, FFD,3D placement error and CityGML checks. |
| [Graph-Based Deep Learning for Mesh-Based 3D Building Reconstruction](https://doi.org/10.5194/isprs-annals-X-4-W8-2025-861-2026) | Normals and connectivity isolate roofs.First- and second-ring face neighborhoods feed a multi-input U-shaped network for local-feature learning and corner detection toward simplified building representations. | Fix mesh and features to compare one-ring, two-ring and multiscale neighborhoods; vary triangle density and noise and score corner recall, ridge connectivity and surface distance. |
| [Robust and Detailed 3D Building Model Generation from Airborne Laser Scanning Point Clouds via Piecewise Affine-Linear Mumford-Shah Segmentation](https://doi.org/10.5194/isprs-annals-XII-4-W1-2026-285-2026) | Piecewise-affine Mumford–Shah segmentation, graph-cut polygon regularization and global plane estimation convert public LiDAR and cadastral footprints into detailed roofs, providing a geometric baseline. | Match cadastral footprints and clouds across learned meshes, primitive fitting and this geometric baseline; stratify roof complexity, footprint error, seams and watertightness. |
| [A unified framework for 3D building surface reconstruction from fused LiDAR and photogrammetric data](https://link.springer.com/article/10.1007/s12518-026-00748-5) | ICP alignment, hole extraction and Laplacian supplementation are followed by cloud-distance/completeness assessment before Marching Cubes meshing, providing an observation baseline for learned reconstruction. | Fix cameras and reference coordinates across single-source, direct-fusion and hole-enhanced data, then apply one mesher; measure coverage, registration, substitute-point bias and final surface error separately. |
| [GeoPriorPC: Nadir-view to 3D Point Cloud Reconstruction for buildings via Two-Stage Diffusion Priors](https://elib.dlr.de/227279/) | A first stage predicts latent oblique surface normals from nadir imagery.A DiPT stage injects the prior through adaLN-Zero and local cross-attention to connect global shape with spatial detail. | Fix point count and training budget across pixel normals, latent normals and conditioning branches; evaluate CD, EMD and fixed-threshold F1 by roof class, viewpoint and held-out location. |
| [Adversarial Procedural Modeling: Learning Programs for Building Interiors](https://arxiv.org/abs/2611.40922) | A generator agent writes probabilistic programs and a discriminator writes batch constraint checks.Provenance traces failures to source lines; the resulting program samples briefs, room graphs, layouts, furniture and assets in stages. | Fix briefs, seeds and asset libraries across per-scene agents and reusable programs; report valid-input coverage, door connectivity, furniture passage, edit preservation and amortized development cost. |
| [SharpSplat: Edge-Regularized 3D Gaussian Splatting for High Fidelity Urban Building Reconstruction from UAV images](https://arxiv.org/abs/2607.03872) | SAM3 building masks and Sobel edges supervise rendered RGB gradients at architectural boundaries, studying image-edge quality within the existing 3DGS architecture. | Fix cameras, masks and iterations while varying edge-loss weight and segmentation error; add depth, plane and mesh measurements to study propagation from image quality to geometry. |
| [SemLite-GS: Semantic-Selective Parallel Gaussian Splatting for Lightweight Building Reconstruction from UAV Oblique Imagery](https://arxiv.org/abs/2611.19773) | An orthographic reference propagates building identities to oblique views.Parallel PGSR updates target Gaussians while fixed context preserves visibility; architectural planes guide SDF optimization and adaptive polygon allocation. | Match resolution, cameras and target count across full-scene, sequential-instance and selective-parallel training; plot total time, memory, boundary and surface error against instance count, including shared initialization. |


## Structural recovery, alignment and model use

| Study | Mechanism | Comparison design |
| --- | --- | --- |
| [3D building wireframe reconstruction via edge point regression](https://doi.org/10.1016/j.jag.2026.105645) | Self-supervised pretraining precedes edge-point and parameter regression. Point-to-line and projection constraints, edge matching and NMS produce structured roof wireframes. | Fix point counts and annotation budgets; ablate pretraining, projection loss and NMS. Stratify density, missing corners and roof complexity, reporting geometry, connectivity and memory. |
| [OccuPoint2Roof: A progressive joint completion and reconstruction framework for 3D building roofs from occluded LiDAR point clouds](https://doi.org/10.1016/j.jfranklin.2026.109128) | Channel attention detects visible corners, a Transformer infers missing corners from global context, and point support near edge midpoints guides connections across the combined vertex set. | Apply matched occlusions to complete roofs and score visible/missing corners separately. Vary occlusion shape, density and generation budget, tracking closure and erroneous cross-hole connections. |
| [LCSR: Low-cost surface reconstruction for outdoor monolithic buildings based on Gaussian splatting](https://doi.org/10.1016/j.displa.2026.103478) | Dense Gaussians preserve detail; dual filtering uses the initial cloud to remove surrounding floaters; planar constraints align primitives with building surfaces before meshing. | Fix views, iterations and meshing resolution; add densification, filtering and planar constraints separately. Record peak memory, time, geometry F1 and detail retention as Pareto curves. |
| [2 views to 3D: Spatially aligned structure reconstruction using large generative models](https://doi.org/10.1016/j.autcon.2026.107138) | An image-to-triplane Transformer connects to hybrid triplane–NeRF rendering, using epipolar-guided sampling and attention aggregation for cross-view correspondence. | Fix two images and cameras while sweeping baseline and shared visibility. Measure novel-view quality, surface error, scale and completeness to locate alignment gains in geometry and appearance. |
| [Efficient multi-objective dynamic programming for building mesh optimization with 3D lines](https://doi.org/10.1016/j.isprsjprs.2026.02.033) | Line-guided local submeshes undergo dynamic-programming retriangulation over perimeter and dihedral-angle objectives. Adaptive weights and probabilistic decisions reduce the search. | Fix meshes and line constraints; cross adaptive weights with probabilistic pruning. Compare accuracy, edge retention, topology validity and time while varying line uncertainty. |
| [CityZen: LOD2 building reconstruction with a point cloud-free model-driven approach](https://isprs-archives.copernicus.org/articles/XLIX-B2-2026/351/2026/) | Monocular height estimation, roof classification and model-driven construction form a pipeline. DSMNet, HTC-DC-Net and TSE-Net are compared; footprints bound geometry while height and semantics drive 3D instances. | Cross reference/predicted heights and roof classes to decompose 3D errors. Hold out districts and types, recording height error, roof matching, volume and valid solids. |
| [Assessing and fixing LOD2 building models for Urban Energy Digital Twin](https://isprs-annals.copernicus.org/articles/XII-4-W1-2026/293/2026/) | Mesh connectivity becomes a graph whose boundary, adjacency and local geometry locate defects. Geometry-constrained repairs restore watertightness and 2-manifold consistency. | Retain original/repaired models and use shared tolerances for defects, volume, area and import success. Compare simulation changes and repair costs under common weather and thermal parameters. |
| [Multi-Source Fusion of Roof Skeletons, LiDAR and Street-View Imagery for Semi-Automated LoD-2 Building Modelling](https://isprs-annals.copernicus.org/articles/XI-2-2026/127/2026/) | Georeferenced HEAT roof skeletons undergo two-stage LiDAR fusion and ground initialization. Panorama selection, segmentation and homography supply façade textures. | Match roof skeletons and LiDAR; compare simple height assignment, two-stage fusion and ground initialization through roof error, complete models, texture coverage and manual edits. |
| [RoBus: A Multimodal Dataset for Controllable Road Networks and Building Layout Generation](https://www.mdpi.com/2073-431X/15/8/488) | Six-channel images, road graphs, height-bearing buildings and template text support conditional layouts. Overlapping tiles are grouped spatially before splitting. | Fix spatial splits and training budgets; compare image, graph and text conditioning through road connectivity, building validity, density/height distributions, control satisfaction and diversity. |
| [LoD2-Former: Multi-Modal Transformer-Based 3D Building Wireframe Reconstruction](https://isprs-annals.copernicus.org/articles/XI-2-2026/187/2026/) | A dual-stream Transformer fuses LiDAR height maps and aerial features before 2D corner detection,3D lifting and edge prediction. Shared building identifiers align images, clouds and roof labels. | Fix training buildings and labels; compare height maps, imagery and fusion. Vary registration shifts and LiDAR sparsity, reporting corners, edges, closure and cross-dataset results. |
| [RoofVIP Benchmark Dataset: 2D Roof Planar Polygons and Very High-Resolution Digital Orthophotos Pairs for Building Roof Reconstruction](https://isprs-annals.copernicus.org/articles/XI-2-2026/207/2026/) | High-resolution RGB orthophotos are paired with 2D roof vectors and predefined train/validation/test splits for geometry-aware roof parsing. | Fix splits and resolution; compare segmentation and vector generation through region IoU, boundaries/corners and polygon validity by complexity, then use common height lifting to evaluate 3D error propagation. |
| [From Pixels to Polylines: Extracting City-scale Vectorized Roof Structures with Line Segment Detection Networks](https://isprs-annals.copernicus.org/articles/XI-2-2026/439/2026/) | ULSD, HAWP, F-Clip and L-CNN roof-line workflows align image tiles with GeoJSON labels and convert predicted segments into geospatial vectors. | Match splits, pixel scale and post-processing; retain segment/junction metrics and vector validity, separating prediction gains from stitching/cleaning gains and cost. |


## Geometry priors, observations and executable structures

| Study | Mechanism | Controlled comparison |
| --- | --- | --- |
| [Delaunay Canopy: Building Wireframe Reconstruction from Airborne LiDAR Point Clouds via Delaunay Graph](https://link.springer.com/chapter/10.1007/978-3-032-37432-5_33) | Face normals yield edge dihedral angles; incident-edge aggregation scores corner candidates. Curvature narrows the corner search and shortest-path scores modulate wire queries. | Fix point clouds and model budgets while crossing uniform sampling, corner scores, path priors and graph connectivity. Hold out noise, density, internal corners and roof complexity; score vertices, edges and topology separately. |
| [Airborne LiDAR Point Cloud Building Reconstruction Based on Planar Optimal Combination and Feature Line Constraints](https://www.mdpi.com/2220-9964/15/2/92) | Adaptive hypervoxels and global graph cuts extract roof planes. Projected contours and height changes infer vertical structures; ridge/valley constraints guide hypothesis selection over candidate planes. | Match candidate-plane counts and solver budgets while crossing vertical-wall inference and line constraints. Report point/surface fit, independent geometry, closure, face count and small-feature retention. |
| [Three-dimensional Building Reconstruction from Airborne Lidar and Optical Imagery with Optimized Energy Weighting](https://doi.org/10.14358/PERS.25-00218R3) | Region growing and iterative voting refine plane segmentation. Manually annotated image corners are back-projected to infer facades; binary linear programming selects polyhedra and Bayesian optimization tunes energy weights. | Fix point density, images and annotated-corner counts across fixed and Bayesian-tuned weights. Hold out shape/occlusion conditions and report geometry, closure, complexity and annotation time. |
| [Region-aware neural radiance fields for three-dimensional building reconstruction and facade detail preservation](https://www.sciencedirect.com/science/article/pii/S2666165926001778) | A3D spatial attention field increases sampling in complex-texture regions. Learned SDFs produce meshes separately from texture synthesis; region-guided refinement retains critical facade geometry. | Fix views, total samples and training budgets while crossing regional sampling, SDF decoupling and local refinement. Report global surfaces, critical-region detail and texture metrics together. |
| [An integrated damage-fidelity and geometry-enhancing Gaussian Splatting framework for post-earthquake building reconstruction](https://www.sciencedirect.com/science/article/pii/S2352710226017985) | SfM initializes coarse geometry. Curvature/boundary rates guide densification; hierarchical color clustering and gated residual/view attention fuse defect evidence under photometric, perceptual and geometric losses. | Fix Gaussian count, images and optimization steps across densification, color-initialization and view-fusion ablations. Stratify by crack width, occlusion and view count. |
| [Pano2Cloud: enhancing street-view based point cloud by a dual-layer deep matching for 3D building façade reconstruction](https://doi.org/10.1080/13658816.2026.2682959) | Semantic/spatial clustering matches attention boxes across adjacent street views; attention-constrained deep matching links feature points. Contour-driven enrichment improves facade completeness. | Fix panorama counts and pose conditions across box matching, point matching and contour enrichment. Hold out baselines, repeated textures and occlusion; report metric geometry and both completeness definitions. |
| [Efficient UAV trajectory optimization for fine-detailed 3D building reconstruction](https://www.sciencedirect.com/science/article/pii/S0926580526000166) | A reconstructability-aware front end plans observations, an intermediate stage creates spatial constraints, and optimal control produces continuous trajectories satisfying dynamics and safety. | Fix the reconstructor and flight region under matched image budgets across geometric paths and executable trajectories. Report coverage, reconstruction errors, distance, time and turning cost. |
| [Building New York City with Agents](https://arxiv.org/abs/2612.07444) | Maps, street/aerial views and web facts ground a coarse specification. Agents program facade systems, elements and shapes through a hierarchical SDK and geometry/visual checks. Recurring structures from strong runs become skills reused by lower-cost agents. | Fix building evidence and agent budgets across base SDKs, strong-model demonstrations and skill libraries. Hold out buildings and component families; score geometric consistency, joint validity, skill reuse and generation cost. |

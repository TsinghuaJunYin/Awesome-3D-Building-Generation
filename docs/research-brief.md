# 3D building generation: representations, editing, and engineering interfaces

Architectural 3D research now connects three workflows: producing new spatial configurations, recovering existing buildings from observations, and translating geometry into executable engineering models. Each workflow exposes a different unit of success. A generated building offers a design state to edit; a reconstruction estimates observed structure; an engineering interface supplies spaces, boundaries, and parameters to a downstream solver. Keeping these outputs visible makes combined systems easier to compare. [Paper notes](papers.md) · [Study comparisons](evidence.md) · [Data and metrics](benchmarks.md).

## Development from explicit rules to learned structured representations

[Procedural Cities](https://doi.org/10.1145/383259.383292) connects roads, parcels, and buildings through extended L-systems. [Instant Architecture](https://doi.org/10.1145/882262.882324) adds reusable split rules, and [CGA](https://doi.org/10.1145/1141911.1141931) organizes context-sensitive shape operations hierarchically. These systems supply useful controls for rule authoring effort, repeatability, and local variation. Their editable state is an explicit program with a defined representation range.

[Image-based Procedural Facades](https://doi.org/10.1145/1276377.1276484) links facade observations to hierarchical rules. [Inverse Procedural Modeling of Facade Layouts](https://doi.org/10.1145/2601097.2601162) optimizes a compact grammar for a supplied layout. Together they establish three separately measurable qualities: fit to observations, program compactness, and behavior after editing. A modern visual-to-program system can retain all three when comparing generated scripts with manually authored rules.

[Building-GAN](https://arxiv.org/abs/2104.13316) introduces learned volumetric organization conditioned on functional graphs, using 120,000 synthetic commercial volumes. [Point2Building](https://doi.org/10.1016/j.isprsjprs.2024.07.012) learns mesh sequences from building point clouds. Recent wireframe, primitive, and program methods move supervision toward explicit architectural structure. A chronological comparison should track both the learning objective and the structure that survives conversion into the final asset.

## A common comparison unit: the editable building state

An editing experiment can store the initial model, instruction, intermediate states, and final model. Requested displacement, untouched-region stability, element identity, and editing time then describe complementary properties. Repeated edits reveal accumulated drift; reversing an instruction tests whether the state supports meaningful undo. These quantities make an editing benchmark resemble an architectural workflow.

[Drag2Build](https://doi.org/10.52842/conf.caadria.2024.1.169) explores point-based interaction, [ArchiDiff](https://doi.org/10.1016/j.compind.2025.104275) connects single-view conditional diffusion and image interaction, and [Drag2Build++](https://doi.org/10.1016/j.foar.2025.07.005) connects mesh geometry with rendering supervision. A useful paired experiment fixes the starting geometry and instruction sequence, then measures geometric displacement and identity retention at every step. Occluded surfaces deserve their own observation group because their reference information differs from visible facades.

## Openings connect image semantics with physical parameters

Window control passes through several representations: image mask, facade plane, oriented opening polygon, and thermal surface. The area and orientation associated with each stage determine what a window-to-wall ratio means. [Facade opening recovery from street-view images](https://doi.org/10.1016/j.autcon.2026.106842) supplies a geometric reprojection interface; [I2BNet](https://doi.org/10.1016/j.aei.2026.105054) links building and opening recognition to parametric modeling.

A controlled comparison can hold materials and weather fixed while substituting predicted masks, reconstructed openings, and reference geometry one stage at a time. This exposes how segmentation, camera recovery, surface assignment, and opening area affect the final daylight or energy quantity. Reporting directional window ratios also preserves the information used by facade-specific solar calculations.

## Connectivity across graphs, solids, and execution

[MANSION](https://openaccess.thecvf.com/content/CVPR2026/papers/Che_MANSION_Multi-floor_lANguage-to-3D_Scene_generatIOn_for_loNg-horizon_tasks_CVPR_2026_paper.pdf) combines whole-building planning, floor planning, vertical cores, and simulator instantiation. Its runtime floor-switching interfaces form a distinct part of the task. A comparison can therefore report functional graph edges, shared boundaries, door and stair openings, geometric paths, and successful agent transitions as separate outputs.

For [Building Diffusion](https://openaccess.thecvf.com/content/CVPR2026W/CV4AEC/html/Sehaba_Building-Diffusion_Graph_Discrete_Diffusion_Model_For_Architectural_Volumetric_Design_Generation_CVPRW_2026_paper.html), the fixed computation graph describes how the model exchanges information during generation. Occupied voxel adjacency and navigable building routes describe spatial properties of its output. Holding the requested functional graph constant and checking each converted representation localizes where a spatial requirement is preserved or lost. The same test can compare graph-conditioned volumetric generation with programmatic floor assembly.

## Structured asset assembly and intermediate supervision

[ProxyBuild](https://arxiv.org/abs/2609.23386) organizes 1,000 buildings into twelve roles, with 126K face slots and 168K edge slots. Its constraint ablation keeps role accuracy at 91.5% while the reported non-collision rate changes from 95.7% to 73.6%. The 22.1 percentage-point difference makes placement feasibility a useful companion to role classification. An assembly experiment can fix semantic labels and vary shell subdivision, asset retrieval, and the constraint solver independently.

[CityLift](https://arxiv.org/abs/2610.32728) combines scene-scale and instance-scale modeling. Its 4,997 synthetic scenes use a 4,497/250/250 train/validation/test split with held-out building assets. Paired reference and estimated cameras or masks can locate errors in pose, scale, visibility, and final scene assembly. Keeping these intermediate outputs makes a city-level score interpretable at the building level.

## Observation budgets and normalized geometry

[Any2Building](https://arxiv.org/abs/2611.23187) connects four input modalities to structured building outputs. BuildingWorld-Image contains 1,011,196 pairs before splitting across eighteen cities, with 2,000 test buildings. A useful comparison fixes image resolution, point count, and prior accuracy within each modality, then reports occupancy, surface, and final simplified geometry separately.

The [unbounded occlusion-completion study](https://doi.org/10.1016/j.autcon.2026.107052) highlights the information carried by a normalization box. A full-reference box reveals object extent that a partial observation may leave unknown. Comparing partial-input normalization, noisy estimated boxes, and full-reference boxes under the same partial cloud makes this information budget measurable. The treatment also helps interpret cross-city geometry scores where building size distributions differ.

## Reward granularity for wireframe learning

[GREO](https://openaccess.thecvf.com/content/CVPR2026/html/Liu_Edges_Compete_for_Trust_Group_Relative_Edge_Optimization_for_Building_CVPR_2026_paper.html) uses relative edge quality to shape confidence learning, whereas [BuildingGPT](https://openaccess.thecvf.com/content/CVPR2026/html/Liu_BuildingGPT_Auto-Regressive_Building_Wireframe_Reconstruction_Model_with_Reinforcement_Learning_CVPR_2026_paper.html) organizes autoregressive wireframe generation and preference learning at the sequence level. These objectives act on different prediction units. A paired comparison can fix the point observations, candidate construction, annotation amount, and training budget before varying reward granularity.

[BWFNet](https://doi.org/10.1016/j.eswa.2025.131047) provides a useful supervision-budget comparison through sparse full annotation and weak labels. Roof keypoints, footprint vertices, plane proposals, and candidate edges also create priors before learning starts. Reporting the candidate recall and geometry quality before refinement reveals the contribution of this construction stage.

## Executable programs and the representation range

The [visual executable CGA study](https://arxiv.org/abs/2611.03143) connects layout trees, local parameters, rendering feedback, and grammar execution. A program can be evaluated through compilation, generated geometry, local edit propagation, and rule reuse. A fixed grammar inventory gives a common representation range for manual, retrieval-based, and learned program construction.

[Ready2Sim](https://doi.org/10.1145/3770855.3819045) uses hierarchical anchors, a structured urban representation, compilation, and visual feedback for 110 buildings across eleven types. Its simulation-oriented output suggests checking geometry and parameter transfer together. Rule authoring, external tools, and feedback iterations belong in the resource budget alongside model inference.

## Urban morphology: realizable geometry and physical feedback

The [descriptor projection study](https://doi.org/10.1016/j.apenergy.2026.128733) provides a concrete reason to inspect realization. Its 2,000 NSGA-II descriptor candidates project to 51 unique feasible blocks. Descriptor-space coverage, unique geometry, and independent physics ranking therefore quantify different stages. Comparing reinforcement learning and evolutionary search under the same surrogate and query budget gives each stage a visible denominator.

[Helsinki morphology and photovoltaics](https://doi.org/10.1016/j.scs.2026.108037) studies 1,373 blocks, nine parametric scenarios, and 96 Pareto solutions. [Gene-based district morphology](https://doi.org/10.1016/j.apenergy.2026.128294) uses a 1 km² district partitioned into sixteen 250 m cells with twenty descriptors. These settings support comparisons that track feasible form count, surrogate domain, energy response, and solar opportunity at the source study's spatial unit.

The [comfort-guided diffusion study](https://doi.org/10.1016/j.buildenv.2026.115368) combines simulation-based selection, training-data feedback, and classifier-free guidance across three cities and eight test cases. Holding candidate count and simulator calls fixed while varying these three interventions gives a direct route to attributing performance changes. The [physics-informed graph wind study](https://doi.org/10.1016/j.aei.2026.104835) adds a complementary comparison of spatial sampling, field accuracy, and selected-layout quality.

## Reconstruction quality at the simulation interface

[GEMA](https://doi.org/10.1016/j.autcon.2026.106981) turns drone observations into an envelope for energy modeling through reconstruction, planarization, and repair. Its Building 1 experiment at 480×270 resolution reports PSSIM 0.84 for a setting with simulation marked N/A, and PSSIM 0.68 for a densified setting with a simulation result of 20,268 kWh. Keeping the availability of a closed simulation model beside the image score makes the conversion outcome visible. Those values describe model-based reference comparisons.

[Vector2BEM](https://doi.org/10.1016/j.autcon.2026.106882), [room-boundary load modeling](https://doi.org/10.1016/j.enbuild.2026.118264), and [DM-BIM-BEM](https://doi.org/10.1016/j.aei.2026.104824) expose different engineering inputs: vector geometry, room topology, and boundary/semantic graphs. A useful audit stores space volumes, matched surfaces, openings, coordinate systems, and assigned thermal boundaries before solver execution. Intermediate model validity can then be compared with downstream load error.

## Detail as geometry, information, and rendering density

Gaussian representations allocate density for reconstruction and rendering. BIM-to-energy workflows allocate geometric, envelope, and HVAC information. These are separate experimental factors. [The university BIM-to-BEM LoD study](https://doi.org/10.1016/j.jobe.2026.117719) separates geometry, envelope, and system information in one engineering workflow. The retained LoD comparison reports a case-specific 36–59% thermal-energy overestimate under simplified HVAC information relative to measurement. Geometry, envelope properties, and system assumptions should be varied independently when interpreting that result.

[Space and opening volumes for second-level boundaries](https://doi.org/10.1016/j.autcon.2026.106840) makes coordinate consistency, wall thickness, intersections, and opening volumes explicit. [BIM geometric error evaluation](https://doi.org/10.1016/j.jobe.2026.115667) provides a complementary route through surface, collision, and space errors. For solar, airflow, and thermal simulation, a detail ablation can refine the particular boundary feature used by the solver while holding other inputs fixed.

## Geography, sensing, and complementary urban representations

[Sat2City](https://openaccess.thecvf.com/content/ICCV2025/papers/Hua_Sat2City_3D_City_Generation_from_A_Single_Satellite_Image_with_ICCV_2025_paper.pdf) and its [second-generation study](https://arxiv.org/abs/2606.24138) change observation conditions as they move from synthetic height-oriented inputs toward real satellite RGB and textured assets. Geographic holdout, camera uncertainty, and source-asset reuse should accompany the image and geometry scores. [Sat3DGen](https://proceedings.iclr.cc/paper_files/paper/2026/hash/7edc4f114647cea088db4e27ff330d03-Abstract-Conference.html) reports a VIGOR out-of-domain height comparison of 6.76 m versus 5.20 m RMSE under its source protocol; its orthographic-satellite, level-panorama, and terrain assumptions define that comparison.

[UrbanGS](https://proceedings.iclr.cc/paper_files/paper/2026/hash/108030643e640ac050e0ed5e6aace48f-Abstract-Conference.html) and [Urban-GS](https://github.com/wangm-buaa/Urban-GS) have similar names and distinct source identities. Partitioning, confidence, view scale, densification, and pruning should be attached to the correct method. [ArchSym](https://hanyuc.com/archsym/) grounds architectural symmetry in predicted geometry, with 93 landmarks and nineteen held out. Region, viewpoint, occlusion, background, and scale together form a more informative generalization matrix than a single geographic label.

Appearance restoration, photometric calibration, and dynamic driving reconstruction add complementary outputs. Texture color consistency, relative exposure, motion, structural geometry, and editable component semantics each retain their own reference quantities. A combined architectural asset can expose these layers through stable object identifiers, drawing on [heritage multi-representation links](https://doi.org/10.1016/j.aei.2026.105042) and [object-level BIM representation learning](https://doi.org/10.1016/j.autcon.2026.107169).

## Source labels and independent architectural quality

The [shape-origin classification study](https://doi.org/10.1177/14780771251352965) associates geometric features with the process that produced a form. Such labels support provenance analysis and comparisons of feature distributions. Architectural quality can receive its own labels through a blinded assessment with explicit spatial, functional, and design criteria.

A paired experiment can cross source process with independently rated design quality, balance shape complexity, and control voxel density, tool traces, and export settings. The resulting matrix reveals how much a classifier follows geometric content and how much it follows the production pipeline. Regional and designer-level holdouts give these findings a clear generalization unit. This reading connects provenance modeling with a directly testable architectural evaluation task.

## A practical evaluation sequence

1. Fix the architectural task, observation budget, output representation, and reference unit.
2. Retain intermediate geometry, semantics, program state, and conversion diagnostics.
3. Split by source building, design family, scene, or region before generating derived views.
4. Report geometry, edit response, connectivity, and physical quantities with their own units and thresholds.
5. Compare complete workflows under matched model, tool, simulation, and manual-input budgets.

These comparisons connect editable design states with measurable engineering outputs. The catalogue groups preprints beside related methods and keeps first public dates, formal publication dates, and study-specific conditions visible.


## From object hierarchies to buildings that support continued design

A group of 2026 studies moves building reconstruction toward objects and operations. CRAB jointly models volumetric components and relations; ARCH3D organizes photographic measurements into hierarchical geometry; Text2BIM calls authoring APIs to create buildings with layouts and semantics. These approaches support shared tasks involving openings, walls and attachments, connecting observed evidence with editable design objects.

Parametric methods supply another control interface. Point2WSS uses footprints, heights and slopes for roof construction, while mesh-to-CAD recovers operations and explicit profiles. Evaluation can pair initial geometry errors with subsequent editing costs: target satisfaction, propagation through connections, neighboring-component retention and repair time. Curved surfaces, multi-storey connectivity and material attributes can progressively increase task difficulty.

Evaluation follows intended use. S2Bench separates scan coverage, semantic classes and engineering relations. City-model validation checks both predictions and references under ISO 19107. Combined with feasible projection, unique geometry counts and simulation interfaces, these measures support an observation–component–connection–solid–simulation chain.

Feedback can be decomposed by stage. BDC uses perceptual quality, Text2BIM domain rules, and Sketch-to-Energy retrieved parameters and hourly loads. Cross geometry and thermal-parameter sources under shared budgets, retaining performance after successive edits. Version chronology also matters: Text2BIM first appeared in 2024 and has a 2026 formal issue; CRAB first appeared in October before its December SIGGRAPH Asia conference. Each contributes one research record.


## Comparing the path from observations to usable building models

### Match inputs across primitives, tokens and mesh neighborhoods

PC2Mesh, synthetic roof learning and mesh-neighborhood networks offer arbitrary-sided polygon sequences, class-parameter primitives and local face-adjacency features.A comparison can fix buildings, point counts and noise before matching face or component budgets.Results can track surface error, ridges/corners, topological validity and component ownership separately.Holdouts for roof combinations, sparse sampling and occlusion expose effects of representation choice.

### Align detail targets with annotation units

GT-LOD3 pairs 32 building instances with sensing and manual semantic models for joint geometry/opening evaluation.SVI2LoD3 exposes segmentation, refinement, CityGML hierarchy and feature-distance interfaces.With shared coordinates and projection rules, an experiment can retain raw masks, regularized openings and 3D parts, and aggregate precision, recall, placement and semantic completeness by building.The roof regularization baseline additionally receives cadastral footprints, whose information budget can be recorded explicitly.

### Use common intermediates for visual guidance and geometric validity

SharpSplat targets image boundaries, SF-Recon maps Gaussians to compact meshes, and SemLite-GS targets instance selection and parallel training.A shared interface can retain images, masks, Gaussians, depth/normals, planes and meshes.At each stage, add edge guidance, multi-view pruning, context visibility or planes separately and record image quality, geometry, faces and total time.Multi-sensor fusion supplies coverage/registration baselines for comparison with learned priors against the same reference surface.

### Put reusable programs into complete batch-generation budgets

APM treats an agent-developed program as a repeatable sampler and checks rooms, doors, furniture and assets with discriminator code.A batch study can record development, sampling, rejection/resampling and later-edit costs alongside valid-input coverage and completed scenes.RPLAN inputs and matched-brief homes have different protocols; validity among returns and across inputs retain separate denominators.These counts and edit preservation make program generation comparable with per-scene agents.


## From observations and structural recovery to reusable models

### Recovery retains the provenance of observations and inferences

Roof reconstruction offers detection, conditional completion and edge-parameter regression paths. Completion can score visible corners, generated corners and connections separately; regression can measure candidate-to-line and projection errors. Shared complete references and grouped occlusions, with per-edge provenance and support, connect topology recovery, observation retention and erroneous links. Density, noise and annotation sweeps expose the operating conditions of each structural prior.

### Alignment and geometric construction share intermediate objects

Building identities pair imagery, height maps and clouds; epipolar geometry and common coordinates constrain correspondence. Skeletons, roof classes and heights become intermediate objects in image-to-LoD2 pipelines. Hold out buildings and districts, then cross reference/predicted intermediates to decompose surface, volume and roof-plane errors. The 2D polygon and line benchmarks supply parsing interfaces, while height lifting, closure and semantic construction retain independent metrics.

### Budgets and physical tasks describe continued-use value

Gaussian filtering and local retriangulation offer distinct computational investments, comparable through memory–quality curves under shared views and geometric complexity. Graph-guided repair connects watertightness, manifolds and face adjacency to simulation entry points. Retain original, repaired and edited models, fix physical parameters and report import success, energy differences, repair time and editing stability together. At city scale, road conditions and height-bearing buildings support multimodal control, with spatial grouping and height provenance connecting geographic transfer, validity and subsequent simulations.


## Structured comparisons from observations to executable buildings

### Control proposal spaces and geometric constraints separately

Delaunay graphs, roof planes and image corners supply explicit structural priors. Fix observations, proposal counts and solver budgets while moving priors among sampling, encoding and combinatorial selection. Score corners/edges, segmentation, point/surface fit, closure and complexity separately; hold out complete buildings, densities and occlusions. Shared proposal spaces clarify representation and search contributions.

### Allocate computation across local detail and global structure

Regional NeRF and defect-aware Gaussians concentrate effort on selected areas. Match total samples or Gaussians across texture, curvature and defect-boundary allocation, retaining regional visibility and coverage. Report global surface error, ROI image fidelity and local geometry together. Observation distance and view count connect representational detail to inspection and measurement needs.

### Include human information and acquisition costs

Manual image corners, box-level/point-level street-view matching and contour enrichment supply distinct information. Retain annotations and correction time, with facade coverage separate from contour completeness. UAV acquisition connects reconstructability paths, navigation spaces and dynamic trajectories. Fix the downstream reconstructor while comparing flight distance/time, image count and worst-region geometry for end-to-end cost.

### Organize generation and editing through six-level specifications

City agents separate site, massing, storeys, facade systems, elements and shapes. Evidence grounds the first three levels; programs construct the remaining levels and export semantic parts, openings and joints. Define local edits by level, retaining constraints, matched-view references and inter-level relations. Score dimensions, closure, joint range, program execution and visual similarity independently as structured simulation interfaces.

### Validate skill accumulation across buildings and component families

Successful strong-model programs provide candidate skills that can merge into parameterized functions for lower-cost agents. Separate extraction buildings from test buildings and hold out cities/families under matched demonstration, token and runtime budgets. Evaluate skill retrieval, parameter filling, composition and geometric checks independently. Base SDKs, demonstration retrieval and callable functions form parallel conditions for transfer quality and cost.

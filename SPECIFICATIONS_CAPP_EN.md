# PROJECT SPECIFICATIONS: GENERATIVE CAPP PLATFORM FOR PRECISION ENGINEERING

[Français](SPECIFICATIONS_CAPP.md) · Proposed system and recommended technology for future development.

## 1. SYSTEM OBJECTIVE

Develop a full-stack web application for generative computer-aided process planning (CAPP), intended for manufacturing engineering offices in precision engineering: turning, milling, electrical discharge machining (EDM), grinding, heat and surface treatment, and dimensional inspection.

The system aims to compete with advanced industrial solutions such as aPriori, Paperless Parts and SecturaFAB through the following workflow:

1. **Inputs:** Import a 3D CAD file (.step / .stp) and a 2D engineering drawing (PDF).
2. **Analysis and recognition:** Extract geometry, machining features (automatic feature recognition, AFR) and raw dimensions, as well as dimensional and geometric tolerances, surface roughness Ra, material and treatments from the PDF.
3. **Automatic process-plan generation:** Using a comprehensive machine-park database and its capabilities, a rule engine generates an optimal sequence of operations (OP10, OP20, OP30…), selects suitable machines, calculates setup time Tr and unit cycle time Tu, and inserts subcontracting and treatment operations at the appropriate point.
4. **Interactive editing and approval:** Display the 3D model, drawing and process-plan graph side by side. Let the user change each choice manually through drag-and-drop, machine changes, splitting or merging stages and adding inspections, with immediate recalculation of time and cost.

## 2. RECOMMENDED TECHNICAL STACK

- **Frontend:** React 18+, TypeScript, Vite, Tailwind CSS, Shadcn/UI.
  - Node-based process-plan editor: @xyflow/react (React Flow), plus a synchronized table view using @tanstack/react-table and @dnd-kit/core.
  - 3D CAD viewer: three, @react-three/fiber and occt-import-js (OpenCASCADE WebAssembly) for STEP files and selection of faces and edges.
  - PDF viewer: react-pdf / pdfjs-dist, with extracted regions highlighted.
  - Interactive Gantt chart for schedule and machine load.
- **Backend:** Python 3.11+ (FastAPI), plus Celery/Redis for heavy geometry-analysis jobs.
  - CAD analysis / AFR: cadquery or pythonocc-core (OpenCASCADE).
  - PDF extraction / OCR / vision: PyMuPDF (fitz), PaddleOCR for rotated drawing text, and a structured vision LLM API with strict JSON Schema for title-block and GD&T tolerance extraction.
- **Database:** PostgreSQL with Prisma or SQLAlchemy.

## 3. DOMAIN DATA MODEL

Implement the following entities with strict typing.

### A. Machine park (Machine and WorkCenter)

Each registered machine contains:

- id, name, code (e.g. CU-5AX-01), and sector: TURNING, MILLING, TURN_MILL, EDM_WIRE, EDM_SINK, GRINDING, HEAT_TREATMENT, SURFACE_TREATMENT, METROLOGY or SUBCONTRACTING.
- kinematics: 2_AXIS, 3_AXIS, 3_PLUS_2_AXIS, 5_AXIS_SIMULTANEOUS or MULTI_SPINDLE_Y_AXIS.
- work_envelope: max_x_mm, max_y_mm, max_z_mm, max_turning_diameter_mm, max_turning_length_mm, bar_feeder_capacity_mm and max_part_weight_kg.
- spindle_specs: max_rpm, power_kw, torque_nm and tool_magazine_capacity.
- capabilities: min_linear_tolerance_mm (e.g. 0.01 for standard milling, 0.002 for grinding), min_surface_roughness_ra (e.g. 0.8 for machining, 0.1 for grinding/lapping), and supported_materials with machinability factors (steel, stainless steel, titanium, aluminium, Inconel and engineering plastics).
- economics: hourly_rate_eur, setup_hourly_rate_eur and average_setup_time_min.

### B. Extracted entities (PartAnalysis)

- bounding_box: x, y, z, is_cylindrical_dominant (Boolean and rotational ratio).
- volumes: raw_stock_volume_cm3, finished_part_volume_cm3 and material_removal_ratio.
- features: recognized HOLE, THREADED_HOLE, POCKET, SLOT, PLANAR_FACE, UNDERCUT, THIN_WALL, CHAMFER and FILLET features, with dimensions, depth and normal orientation for determining required axes (3-axis, 3+2 or 5-axis).
- pdf_specs: normalized material grade; raw_form (blank, bar, sheet or casting); heat_treatment (e.g. hardening to 58 HRC, tempering or case hardening); surface_treatment (e.g. hard anodizing, zinc plating or passivation); tight_tolerances (e.g. Ø20 H7, ±0.005 mm) and GD&T symbols (⊥, //, ◎, ⌖); critical_roughness values Ra ≤ 0.8 µm.

### C. Process plan (ProcessPlan and OperationNode)

- plan_id, part_number, revision and quantity_batch.
- Ordered operations or graph nodes (OP10, OP20, OP30…): op_number, title and type (MACHINING, TREATMENT, SUBCONTRACT, INSPECTION or DEBURRING); sector, selected_machine_id and alternative_machine_ids.
- ai_justification: a clear explanation of the machine/process choice, e.g. a twin-spindle Y-axis lathe selected for a rotational part with radial holes to avoid a separate milling setup.
- confidence_score (0–100%); setup_time_min (Tr), cycle_time_min (Tu), external_lead_time_days; workholding_suggestion (e.g. soft jaws, five-axis vise or collet chuck) and critical_checkpoints.

## 4. HYBRID CAPP DECISION ENGINE

Implement a modular pipeline in backend/app/capp_engine/:

1. **Stock selection:** Determine suitable stock: round bar for a rotational part, otherwise a prismatic block with 2–5 mm machining allowance per face. Add OP10 cutting/sawing where needed.
2. **Machine capability filter:** Exclude machines whose work envelope cannot accommodate the stock or that do not support the material.
3. **Sequence and heat treatment:** If heat treatment is detected (e.g. hardness >45 HRC) and tight dimensions (< ±0.02 mm) or Ra <0.8 are present, generate roughing/semi-finishing with 0.3 mm grinding allowance → heat treatment (subcontracted) → grinding or hard machining → final CMM inspection.
4. **Kinematics and setups:** Prioritize TURN_MILL (Y/B-axis mill-turn machine) in one or two setups for a rotational part with off-axis milling. Analyze face and hole normal vectors: one direction → 3_AXIS; up to five orthogonal directions → 3_PLUS_2_AXIS (or 3-axis with multiple setups for small batches); freeform surfaces or arbitrary angles → 5_AXIS_SIMULTANEOUS.
5. **Final surface treatment:** Insert anodizing, passivation, etc. after finishing; allow for masking when H7 tolerances or threads are critical.
6. **Metrology:** Add CMM/metrology inspection when complex GD&T or IT6/IT7 tolerances are detected in the PDF.

## 5. USER INTERFACE REQUIREMENTS

Build three synchronized panels and a schedule:

1. **Left: library and machine park.** Draggable operation blocks for machining, heat treatment, surface treatment, subcontracting, inspection and assembly/rework. Machine list with status, availability, hourly rate and capabilities. Full modal form to add/edit machines.
2. **Centre: intelligent process-plan editor.** Switch between interactive graph (React Flow, sector-coloured nodes, dependency arrows and AI-confidence badges) and a conventional methods table with inline editing. Quick actions: choose a compatible alternative machine, edit Tr/Tu, split an operation, add workholding instructions and read AI justification.
3. **Right: STEP + PDF inspector and validation.** Interactive 3D STEP rendering in Three.js/OpenCASCADE with detected holes, pockets and critical faces highlighted. A PDF drawing tab lists extracted critical dimensions, GD&T and treatments. Summary and costing show total batch time, lead time including subcontracting, estimated cost, and a button to validate and export the process sheet as PDF / JSON.
4. **Bottom: Gantt timeline.** Display operations, setup versus cycle times and external subcontracting lead times.

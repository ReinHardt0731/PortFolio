# Project Roadmap

A summary of every project discussed: portfolio upgrades, job-targeted builds, and the long-term aircraft design / research track. Time estimates are rough, part-time.

---

## 1. Master List

| # | Project | Serves | Tools | Time | Priority |
|---|---|---|---|---|---|
| 0 | Portfolio fixes + resume skills lines | All applications | Website, resume | 1 day | Do now |
| 1 | Agitated stainless mixing tank (fabrication package) | Mechanical design (Davao), Collins, CAD instructor | SolidWorks, FreeCAD, Python | 1-2 weeks | High |
| 2 | CNC toolpaths for existing Mounting bracket and Connecting link | CNC / manufacturing roles | FreeCAD CAM, CAMotics | 3-5 days | High |
| 3 | Belt or screw conveyor with mild steel frame | Mechanical design (Davao), Collins | SolidWorks or FreeCAD | 1-2 weeks | Medium |
| 4 | Wing spar sizing check for GANNET-T731 | Aircraft design / structures track | Python, VSPAERO, later FEA | 1-2 weeks | High (long-term) |
| 5 | Gear reducer with machined aluminum housing | CAD, Research and Design, CNC | CAD, Python, FreeCAD CAM | 2-3 weeks | Medium |
| 6 | FEA study (bracket or wing box) with mesh convergence | Structures gap, grad school | Open-source or commercial FEA | 1 week | Medium |
| 7 | Wedge water-entry (slamming) validation case | MS/PhD, research roles | OpenFOAM interFoam, Python | 2-4 weeks | Medium (long-term) |
| 8 | MDAO series (wing FSI, nose slamming, OpenMDAO capstone) | Defense / research design roles, MS | OpenMDAO, OpenVSP, OpenFOAM | Months | Long-term |
| 9 | Mini product catalogue (3 items, Blender) | CAD renderer job | Blender, Python | 1-2 weeks | Optional |
| 10 | Topology optimization for structures | Structures / aircraft design track, MS, MDAO link | Python (SIMP), CalculiX or similar FEA, CAD, ParaView | 2-3 weeks | High (long-term) |

---

## 2. Project Details

### 0. Portfolio fixes + resume skills lines

**Why:** Small edits with the best return. A reviewer sees placeholders before they see your strengths.

- Replace placeholder text in drawing title blocks ("Designed by Name", "Subtitle", "Drawing number") with real names, drawing numbers, and weights
- Move original designs above the practice "Exercise" part studies in the drawings section
- Add to resume skills: *V-n (flight envelope) diagrams and operating speed limits; aircraft materials fundamentals (alloy designation systems)*
- Mention the speed limits (VS, VNO, VD, VNE) on the excess power figure caption
- Keep wording at the level you actually have (basic alloy designation, not materials selection)

---

### 1. Agitated stainless mixing tank

**Goal:** Show fabrication-level design, the biggest gap for industrial mechanical design roles.

**Model:** Shell, dished head, agitator shaft and impeller, motor and gearbox mount, nozzles, support legs.

**Deliverables:**

- General assembly drawing with balloons and bill of materials
- Part and weldment drawings with weld symbols, tolerances, surface finish notes
- Material specs (SS304 for the tank, A36 for the frame)
- Standard stock sizes: sheet thickness, pipe and tube, off-the-shelf motor, gearbox, bearings, fasteners
- Python calc sheet: agitator shaft sizing, motor power estimate, support leg or frame load check
- One-page write-up with renders and design decisions
- For Collins: one-page fabrication sequence or work instruction for a single weldment

---

### 2. CNC toolpaths for existing parts

**Goal:** Add CNC evidence quickly by reusing parts you already modelled and drew.

- Create CAM jobs for the Mounting bracket and Connecting link: facing, pockets, contours, drilling
- Include a flip setup (two operations) on at least one part
- Simulate in CAMotics and capture toolpath screenshots
- Produce a **setup sheet** (stock, work offsets, tool list, feeds and speeds, operation order)
- Export G-code and link it from the portfolio

---

### 3. Conveyor with mild steel frame

**Goal:** Second industrial equipment package, showing range beyond tanks.

- Frame (tube or angle), rollers or screw, drive, guards, hopper
- Same documentation standard as the mixing tank: GA drawing, weldment drawings, BOM, weld symbols, tolerances
- Python check for belt tension or screw torque and frame loading
- Skip a third or fourth industrial project; two strong packages are enough

---

### 4. Wing spar sizing check (GANNET-T731)

**Goal:** Connect your V-n diagram to structural sizing. This closes the loads and materials gaps for aircraft design teams.

1. Take the limit load factor from your V-n diagram and apply the ultimate factor of safety
2. Estimate the wing lift distribution (VSPAERO)
3. Compute shear force and bending moment along the span
4. Choose a spar material (for example 2024-T3 or 7075-T6, using published properties) and size the spar cap at the root
5. Verify with a simple beam model in Python, then with FEA once learned (project 6)

Reuses your existing model and leads into slamming loads, which are a load case on a structure of a chosen material.

---

### 5. Gear reducer with machined aluminum housing

**Goal:** One project covering CAD, Research and Design, and CNC.

| Part | Serves | Deliverable |
|---|---|---|
| Gear, shaft, bearing calcs in Python (bending and contact stress, bearing life, shaft deflection) | Research and Design | Short calc report with assumptions and checks |
| Full 3D assembly with fits (bearing seats, shaft tolerances), exploded view | CAD | Interactive GLB viewer, BOM |
| Drawing set with dimensions, tolerances, surface finish | CAD | Fully filled-in title blocks |
| CAM for housing and plates (two setups) | CNC | Toolpath screenshots, G-code, tool list, setup sheet |
| Feeds and speeds calculator | CNC, Python | Small tool in the style of your other calculators |

**Optional:** Have one small part machined at a local shop or makerspace and photograph it next to its drawing.

---

### 6. FEA study

**Goal:** Fill your biggest structures gap.

- Choose a bracket (a part you already have) or a simple wing box
- Run static analysis with defined loads and constraints
- Perform a **mesh convergence check** and report the result
- Compare against a hand calculation
- Present assumptions and limitations

---

### 7. Wedge water-entry (slamming) validation

**Goal:** Lowest-risk first step toward your slamming loads research interest.

- Compare an analytical impact-load estimate against an OpenFOAM `interFoam` simulation of a wedge entering water
- Write it up like a short paper: objective, method, validation, results, limitations
- Strong evidence of research ability for MS applications and R&D roles

---

### 8. MDAO series

**Goal:** Become a strong candidate for design engineer and research intern roles, including defense-related ones.

- **Wing FSI performance** project
- **Low-fidelity MDAO of nose geometry under slamming loads**
- Portfolio upgrade path: powerplant assembly, aircraft structure assembly, then structural and CFD cases (or static FSI)
- **OpenMDAO** as the final capstone

Suggested to follow projects 4, 6, 7, and 10, so the structural, slamming, and optimization pieces already exist.

---

### 9. Mini product catalogue (optional)

**Goal:** Target the CAD renderer job, or support any visualization-heavy application.

- Three products (for example the mixing tank, the conveyor, and one more)
- Consistent Blender studio setup: same lighting, background, camera angles
- Realistic materials (brushed stainless, painted steel, rubber)
- Per product: hero shot, three-quarter view, exploded view, short turntable
- One-page catalogue sheet per product
- Python script that imports a CAD export into the standard scene and renders it
- A mock quote or tender cover page using the renders
- Show the folder structure and naming convention

---

### 10. Topology optimization for structures

**Goal:** Show you can use optimization to design lightweight, load-carrying structures. It directly supports your interest in optimized geometry and material constraints, and it pairs naturally with the spar sizing, FEA, and MDAO projects.

**Do project 6 (FEA) first**, since you need to trust your FEA setup before optimizing on top of it.

**Suggested stages:**

1. **Learn and validate the method.** Implement or adapt a SIMP-based compliance minimization code in Python and reproduce a classic benchmark (for example the MBB beam or a cantilever). Check your result against published layouts.
2. **Apply it to a real aircraft part.** Choose a bracket (such as your Mounting bracket) or a wing rib or fitting, with realistic loads and boundary conditions.
3. **Add practical constraints.** Volume fraction target, minimum member size, symmetry, and a machining or casting direction if you want the result to be manufacturable.
4. **Rebuild the result in CAD.** Interpret the density plot into a clean, smooth solid model. Do not just export the raw mesh.
5. **Verify with FEA.** Compare the original and optimized parts for mass, stiffness (compliance), and peak stress, with a mesh convergence check.
6. **Discuss manufacturability.** Machined vs additive vs cast, and what you changed to make it buildable.

**Deliverables:**

- Baseline vs optimized comparison table (mass, stiffness, peak stress)
- Convergence history of the optimization and a mesh sensitivity check
- Density and final-geometry images from ParaView
- Rebuilt CAD model with a drawing, and optionally CAM toolpaths (ties into project 2)
- Short write-up in report style: method, validation benchmark, results, limitations

**Tools:** Python (NumPy/SciPy), CalculiX or another FEA solver, FreeCAD or SolidWorks, ParaView. Commercial options such as Altair Inspire or SolidWorks topology studies exist too, but check current student licensing terms before relying on them.

**Extensions that fit your goals:**

- Apply it to a **nose or hull frame under slamming pressure** as a static equivalent load, linking to projects 7 and 8
- Wrap the optimization in **OpenMDAO** as part of the MDAO series
- Compare materials (for example 7075-T6 vs 2024-T3) to show material constraints in the result

---

---

## 3. Suggested Sequence

| Phase | Projects | Aim |
|---|---|---|
| **Now (days)** | 0 | Clean up before applying |
| **Application-ready (weeks 1-4)** | 1, 2 | Fabrication and CNC evidence for Davao job, Collins, and manufacturing roles |
| **Build depth (weeks 4-12)** | 4, 3, 5, 6, then 10 | Structures, loads, machined-assembly, and optimization evidence |
| **Research track (ongoing)** | 7, then 8 | MS applications, slamming loads, MDAO |
| **Only if targeting the role** | 9 | Renderer application |

**Notes**

- Apply to open roles while building; do not wait for a perfect portfolio.
- Keep at least one aircraft-design result in progress so the resume always has recent aircraft work.
- If you can reach a CNC machine or local shop, make a physical part the centrepiece of project 5.
- If funding or a scholarship timeline moves faster than expected, move 7 and 8 earlier.

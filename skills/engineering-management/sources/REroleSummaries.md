# RE Role Summaries

Compact role definitions for each Responsible Engineer position. Intended for use in org structure tables and team overviews. Each role is summarized across design, analysis, manufacturing, and test.

---

## Combustion/Thermal Lead Reports

### Thrust Chamber RE

- **Design:** owns the combustion chamber; chamber geometry (contraction ratio, L*, characteristic length) sets residence time and combustion efficiency; regenerative cooling channel layout, chamber liner/coating, and injector-to-chamber and chamber-to-nozzle interface geometry
- **Analysis:** owns combustion stability and C* efficiency prediction; chamber wall heat flux (Bartz); structural integrity under pressure, thermal, and acceleration loads; regen cooling thermal-structural life and low-cycle fatigue
- **Manufacturing:** oversees channel-wall chamber fabrication (LPBF or brazed); dimensional inspection; CT scan for internal voids and channel integrity; proof-pressure and leak testing
- **Test:** hot-fire chamber pressure and wall-temperature characterization; post-test borescope and sectioning of chamber wall and cooling channels; correlates measured data to thermal-structural model

### Injector RE

- **Design:** owns oxidizer injection from manifold inlets to injector face; element type, sizing, and pattern; manifold geometry; acoustic cavities for stability; injector face thermal management and injector-to-chamber seal
- **Analysis:** combustion efficiency (C*), stability (acoustic modes, gain/phase, bomb test interpretation), mixture ratio distribution, manifold flow distribution, injector face thermal analysis
- **Manufacturing:** AM or machined injector body; element orifice tolerances; LOx cleaning; CT scan for AM parts; flow testing of each element for Cd verification
- **Test:** cold-flow testing; subscale element hot-fire tests; bomb testing for stability margins; full-scale hot-fire support; post-test borescope inspection of element orifices and face

### Nozzle RE

- **Design:** owns convergent section, throat, and divergent nozzle from grain exit to exit plane; contour design (Rao/MOC); regenerative cooling channel geometry; nozzle-to-TVC mechanical interface
- **Analysis:** thrust coefficient and Isp efficiency; Bartz correlation heat flux prediction; thermal-structural analysis, low-cycle fatigue life, buckling; flow separation and side load assessment
- **Manufacturing:** LPBF with integrated cooling channels; HIP and heat treatment; CT, proof pressure, and leak inspection; throat diameter tolerance (directly sets chamber pressure)
- **Test:** hot-fire instrumentation (thermocouples, strain gauges); throat erosion measurement; post-test borescope and cooling channel inspection; performance data reduction

### Igniter RE

- **Design:** ignition method selection (torch/ASI, TEA-TEB, pyrotechnic, laser); igniter hardware design; ignition timing sequence; hard start prevention strategy; igniter-to-injector interface geometry
- **Analysis:** flame energy output and ignition transient modeling; ignition reliability analysis; hard start risk; restart thermal soak-back; mixture ratio excursion during start transient
- **Manufacturing:** igniter body machining or AM; spark plug and exciter specification; TEA-TEB canister and burst disc fabrication; acceptance functional test and leak check
- **Test:** igniter-only testing before main engine tests; ignition sequence development tests; reliability testing across operating conditions; engine-level ignition transient monitoring

### TVC RE

- **Design:** mechanism selection (gimbal with flex bearing, flex seal, EMA, hydraulic); actuator sizing for required deflection range and bandwidth; control loop inner servo design (shared with GNC); flex element specification
- **Analysis:** actuator torque sizing under worst-case loads; structural analysis of gimbal and flex element fatigue life; control-structure interaction stability; thermal analysis of TVC hardware near nozzle
- **Manufacturing:** precision machining of gimbal ring/block; actuator procurement or in-house development; flex bearing/seal fabrication; alignment verification and acceptance functional test
- **Test:** actuator bench testing (force, stroke, bandwidth); gimbal proof loading; engine-level TVC during hot-fire; flex element life testing; post-test inspection for fretting and wear

### RCS RE

- **Design:** owns a complete miniature propulsion system: thruster, propellant storage, feed system, and valves; propellant type selection (cold gas, monoprop, biprop); thruster layout for 3-axis control
- **Analysis:** thruster performance (thrust, Isp, impulse bit); propellant budget across all mission phases; blowdown performance profile; plume impingement and contamination; fault-tolerant thruster configuration
- **Manufacturing:** thruster body machining or AM; propellant tank procurement; solenoid valve procurement and acceptance; cleanliness and integration procedures; hazardous propellant handling protocols
- **Test:** thruster acceptance testing (thrust, Isp, minimum impulse bit, duty cycle); RCS system-level testing; post-test catalyst bed and thruster chamber inspection

---

## Feed/Turbo Lead Reports

### Turbopump RE

- **Design:** pump (inducer, impeller, volute), turbine (nozzles, rotor), shaft, bearings, and seals; pump-turbine matching and performance map across the full throttle range; thrust balance system
- **Analysis:** rotordynamic analysis (critical speeds, stability, unbalance response); pump hydraulic analysis; turbine aerodynamic analysis; rotating component structural analysis; bearing and seal life prediction
- **Manufacturing:** 5-axis machining or investment casting for impellers and blades; precision shaft grinding; bearing procurement with lot acceptance; dynamic balancing; AM for complex housing geometry
- **Test:** water-flow pump testing; rotor spin testing for burst margin and dynamic balance; acceptance performance mapping; engine-level turbopump monitoring (speed, vibration, bearing temperatures); post-test teardown inspection

### Valves RE

- **Design:** all propellant valves (main shutoff, isolation, check, relief, control) and their actuators; valve architecture and type selection; engine start, shutdown, and abort sequencing
- **Analysis:** flow coefficient and pressure drop; valve response time; water hammer from closure events; seat and external seal leakage; thermal and cycle life analysis
- **Manufacturing:** procured valves: specifications, supplier qualification, receiving inspection; in-house valves: seat lapping, actuator assembly; LOx cleaning per ASTM G93; serial number traceability
- **Test:** acceptance testing (proof pressure, seat leakage, functional timing) for every valve; qualification testing across temperature extremes and cycle life; engine-level valve monitoring and post-test leak checks

### Feedlines RE

- **Design:** all propellant feedlines from tank outlet to engine interface; flex joints, bellows, and insulation; routing, sizing, and material selection; chill-down system design; TVC gimbal flex lines
- **Analysis:** system pressure drop budget; water hammer prediction and mitigation; two-phase flow and geysering prevention; thermal chill-down transient; structural stress from pressure, thermal contraction, and vibration; POGO analysis
- **Manufacturing:** tube bending, orbital welding, flex joint fabrication; LOx cleanliness per ASTM G93 with NVR and particulate verification; assembly torque procedures and post-assembly leak check
- **Test:** proof and leak testing of all feedlines and joints; chill-down verification testing with cryogenic propellant; vibration surveys during engine operation; engine-level pressure and temperature monitoring

### Pressurization RE

- **Design:** pressurant source (stored GHe/GN2 or autogenous engine tap), COPVs, regulators, distribution lines, and vent/relief system; pressurization schedule from ground loading through engine cutoff
- **Analysis:** pressurant mass budget via thermodynamic ullage model; tank pressure transient prediction; regulator performance across full inlet pressure range; COPV stress and damage tolerance; Joule-Thomson cooling at regulator
- **Manufacturing:** COPV procurement (specification, qualification data review, proof/burst witness); regulator procurement and acceptance; pressurant line fabrication; proof and leak testing of all components
- **Test:** regulator flow testing (regulation curve, droop, hysteresis); COPV proof and burst testing; pressurization system integration testing with simulated tank volumes; engine-level tank pressure monitoring and post-test model correlation

---

## Junior Propulsion Engineer

- Does not own a component; executes analysis, design, test, and manufacturing tasks under RE direction; role is rotational across sub-disciplines
- **Design support:** CAD modeling, engineering drawings with GD&T, design trade studies, mass budget maintenance, tolerance analysis
- **Analysis support:** builds and runs thermal, structural, and fluid models; performs hand calculations and sanity checks; post-processes simulation output for RE review
- **Test support:** hardware installation, instrumentation setup, data acquisition, post-test data reduction, test report writing
- **Manufacturing support:** hardware assembly, cleanliness operations, receiving inspection, quality documentation and build records
- **Growth path:** 2–5 years to RE designation based on demonstrated technical ownership, interface awareness, and test judgment

---

Written February 2026

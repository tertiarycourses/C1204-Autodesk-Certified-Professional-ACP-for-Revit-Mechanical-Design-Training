# Learner Guide: Compositing and Visual Effects with After Effects

**Course code:** TGS-2026065048  
**Version:** v1.0 · 21 August 2026  
**TSC:** Video Editing · MED-MPN-4005-1.1

This is the accessible Markdown mirror of the detailed Learner Guide. The slide deck remains concept-led; procedures, evidence and acceptance gates are documented here.

## Learning outcomes

- LO1: Review video scripts and footage, identify quality issues, and propose editing solutions in After Effects.
- LO2: Develop a post-production work plan, edit and composite content, and review the result against the creative brief.
- LO3: Apply advanced compositing, tracking, keying, 3D, correction, and export techniques to resolve quality issues.

## Knowledge and abilities

- **K1:** Types of quality issues in video content
- **K2:** Types of solutions to rectify quality issues
- **K3:** Parameters used to assess video quality
- **K4:** Industry quality, legal, accessibility, and broadcasting standards
- **K5:** Technologies that improve the efficiency and quality of video edits

- **A1:** Review scripts to conceptualise edits required to achieve the creative vision
- **A2:** Develop editing standards and guidelines aligned with legal and broadcasting requirements
- **A3:** Develop work plans covering post-production processes and timelines
- **A4:** Review edited footage and propose changes that strengthen story and emotion
- **A5:** Assess edited footage against technical parameters and delivery requirements
- **A6:** Develop remedial actions for issues that do not comply with standards
- **A7:** Facilitate adoption of technologies that improve efficiency and visual-output quality

## Project setup

1. Extract the complete lab folder before opening the project.
2. Keep the project beside its supplied `footage/` folder.
3. Relink missing footage to that local folder and save a new working copy.
4. Use versioned filenames and retain the untouched starter.
5. Preview the full work area before submission.

## Topic 01: Review Video Content for Editing

Script intent, quality diagnosis, standards, solutions and work planning

### From Script to Editing Intent

**A strong composite begins before the timeline opens.**

Translate story intent into visible decisions: shot purpose, continuity, emphasis, pace and evidence.

- **Creative objective:** What should the audience understand, feel or do?
- **Story beats:** Identify setup, development, turning point and resolution.
- **Shot function:** Classify establishing, action, reaction, insert and transition shots.
- **Edit implications:** Mark timing, graphics, VFX, audio and continuity needs.

### Shot and Sequence Analysis

**Every shot earns its place by adding information, emotion or rhythm.**

Review clips both individually and in sequence; a technically good shot can still break continuity.

- **Framing:** Subject placement, headroom, lead room and visual balance.
- **Continuity:** Screen direction, eyeline, action match and spatial logic.
- **Pacing:** Shot duration, cut frequency and relationship to audio.
- **Coverage:** Enough angles, inserts and cutaways to construct the story.

### Diagnosing Video Quality Issues

**Name the symptom, locate the cause, then choose the least destructive remedy.**

A diagnosis is stronger when it separates capture defects, editorial problems and delivery failures.

- **Stability:** Camera shake, rolling-shutter wobble and unintended motion.
- **Image:** Exposure, focus, noise, colour cast, compression and motion blur.
- **Sound:** Noise, clipping, inconsistent levels, sync and intelligibility.
- **Edit:** Jump cuts, weak pacing, continuity breaks and distracting transitions.

### Quality Triage and Remedial Choices

**Fix what threatens meaning first; polish what remains second.**

Prioritisation protects schedule and avoids spending time on defects the audience will not notice.

- **Critical:** Breaks story, compliance or technical delivery; must resolve.
- **Major:** Noticeably reduces quality; resolve if feasible within scope.
- **Minor:** Cosmetic issue with limited audience impact.
- **Accepted:** Known constraint documented and approved by the reviewer.

### Editing Standards and Guidelines

**Standards turn subjective taste into repeatable review decisions.**

A concise editing guide should cover picture, sound, accessibility, branding, rights and delivery.

- **Picture:** Resolution, frame rate, aspect ratio, colour and safe areas.
- **Sound:** Dialogue clarity, peak control, consistency and channel layout.
- **Accessibility:** Captions, readable graphics, flashing risk and pause control.
- **Rights:** Licensed footage, music, fonts, logos and talent consent.

### Technical Parameters and Deliverables

**A deliverable is correct only when content and technical parameters agree.**

Confirm target platform specifications before editing so composition and export choices remain coherent.

- **Raster:** Frame size, pixel aspect ratio and orientation.
- **Time:** Frame rate, duration, cadence and timecode.
- **Colour:** Working space, bit depth, transfer characteristic and levels.
- **Compression:** Codec, profile, bitrate, audio format and container.

### Post-Production Work Planning

**Plan milestones around approvals and dependencies, not just software tasks.**

A realistic plan identifies inputs, versions, review gates, rendering time, owners and fallbacks.

- **Inputs:** Script, footage, audio, artwork, brand rules and delivery spec.
- **Milestones:** Assembly, first composite, internal review, client review and master.
- **Dependencies:** Missing assets, approvals, plugins, fonts and render capacity.
- **Controls:** Naming, backups, change log, handoff and archive.

### Review Evidence and Sign-Off

**Feedback becomes actionable when it names the frame, issue, reason and expected outcome.**

Use objective review language and keep an audit trail from comment to verified resolution.

- **Specific:** Timecode, layer/composition and observable defect.
- **Relevant:** Explain impact on story, standard or delivery.
- **Actionable:** State the desired change without prescribing unnecessarily.
- **Verifiable:** Define what evidence proves the note is resolved.

## Topic 02: Video Editing and Compositing in After Effects

Projects, compositions, layers, animation, type, masks and review

### Projects, Footage and Compositions

**The project stores decisions; the source media remains external.**

Organise media and compositions so another editor can understand the file without explanation.

- **Project:** Contains compositions, footage references, folders and settings.
- **Footage:** Imported media interpreted by frame rate, alpha and colour rules.
- **Composition:** A timed frame with resolution, duration, layers and render context.
- **Collect:** Packages project and used footage for handoff or archive.

### Workspaces, Panels and Efficient Navigation

**A stable workspace reduces search time and protects attention.**

Arrange panels around the task: ingest, animation, compositing, tracking, review or export.

- **Core panels:** Project, Composition, Timeline and Effect Controls.
- **Task panels:** Tracker, Content-Aware Fill, Essential Graphics and Render Queue.
- **Views:** Composition, Layer, Footage and multiple viewers.
- **Workspace:** Save a repeatable arrangement and reset when panels drift.

### Layer Model and Render Order

**After Effects evaluates a stack of layers from source to final pixel.**

Understand render order before diagnosing why an effect, mask or blend does not behave as expected.

- **Layer types:** Footage, solids, shape, text, camera, light, null and adjustment.
- **Transform:** Anchor, position, scale, rotation and opacity.
- **Timing:** In/out points, stretch, remap and sequencing.
- **Order:** Masks, effects, transforms, blending and track mattes interact.

### Precomposing, Parenting and Essential Properties

**Group complexity only when the boundary clarifies intent.**

Precompositions, parenting and exposed properties create reusable motion systems when named well.

- **Precompose:** Move selected layers into a nested composition.
- **Parent:** Inherit transform motion from a controller or null.
- **Collapse:** Preserve vector/3D behaviour across composition boundaries.
- **Essential properties:** Expose controlled variations without duplicating the system.

### Keyframes and Interpolation

**Keyframes define states; interpolation defines the journey between them.**

Choose interpolation that supports physical credibility, emphasis and pacing.

- **Linear:** Constant rate between keyframes; useful for mechanical motion.
- **Bezier:** Adjustable influence and velocity for crafted motion.
- **Hold:** No interpolation until the next state; useful for switches and stop-motion.
- **Spatial path:** Shape and direction of movement through the frame.

### Graph Editor, Pacing and Motion Paths

**Smooth motion is not the same as meaningful motion.**

Use the Graph Editor to shape acceleration while reviewing the animation in the context of the edit.

- **Value graph:** Shows how a property value changes over time.
- **Speed graph:** Shows rate of change and keyframe influence.
- **Motion path:** Shows spatial trajectory and Bezier tangents.
- **Pacing:** Connects animation rhythm to shot length, music and narrative beat.

### Blending Modes and Track Mattes

**Transparency can come from pixels, masks, keys or another layer.**

Choose a compositing method by the shape of the problem and the control you need.

- **Alpha:** Uses stored transparency in a layer or matte.
- **Luma:** Uses brightness to define visibility.
- **Blend mode:** Combines colour values with layers beneath.
- **Mask:** Vector boundary attached to a layer and animatable over time.

### Text, Shape Layers and Motion Graphics

**Typography is footage with meaning, timing and hierarchy.**

Treat text animation as communication: establish reading order, pace and contrast before adding flourish.

- **Character:** Typeface, size, tracking, leading and colour.
- **Paragraph:** Alignment, width, breaks and reading flow.
- **Animator:** Range selectors drive per-character properties.
- **Shape layer:** Vector paths, fills, strokes, repeaters and path operators.

## Topic 03: Advanced Visual Effects and Delivery

Effects, keying, roto, tracking, 3D, correction, rendering and innovation

### Effects as a Non-Destructive Stack

**Every effect is a hypothesis about how to transform the image.**

Build effect chains deliberately, compare before/after, and preserve a path back to the source.

- **Order matters:** Earlier effects change the input received by later effects.
- **Mask reference:** Limit an effect spatially without duplicating the layer.
- **Adjustment layer:** Apply a shared stack to layers beneath.
- **Preset:** Reuse parameter sets, then validate in the new context.

### Keying and Edge Integration

**A clean key is not finished until the foreground belongs in the new scene.**

Evaluate screen balance, edge detail, spill, grain, light direction and colour relationship.

- **Screen matte:** Separate foreground from background while retaining detail.
- **Core matte:** Protect opaque subject regions from unwanted transparency.
- **Edge treatment:** Recover hair, soften chatter and suppress spill.
- **Integration:** Match blur, grain, colour, light wrap and shadow.

### Masks, Roto Brush and Rotoscoping

**Use the simplest isolation method that remains stable through the shot.**

Masks provide explicit control; Roto Brush accelerates propagation but still requires validation and correction.

- **Mask:** Best for geometric or slowly changing boundaries.
- **Roto Brush:** Best for organic subjects with separable foreground/background cues.
- **Refine Edge:** Improves hair, fur and soft boundaries.
- **Freeze:** Locks propagation after the segmentation is approved.

### Point, Planar and Camera Tracking

**Choose the tracker that matches the motion model.**

A good feature has contrast, persistence and motion that represents the surface being solved.

- **Point track:** Tracks one or more high-contrast features for position, rotation or scale.
- **Planar track:** Tracks a flat surface through perspective and partial occlusion.
- **3D camera track:** Solves camera motion from many scene features.
- **Stabilise:** Uses solved motion inversely to reduce unwanted camera movement.

### Warp Stabilizer and Motion Repair

**Stabilisation trades motion smoothness against crop, scale and geometric integrity.**

Use the least aggressive method that preserves the meaning and composition of the shot.

- **Result:** Smooth Motion retains intent; No Motion attempts a locked frame.
- **Method:** Position through Subspace Warp increases flexibility and risk.
- **Crop:** Stabilisation requires borders, scale or synthetic edge handling.
- **Review:** Watch for rubber-sheet distortion, edge pumping and reframing.

### 3D Layers, Cameras and Lights

**After Effects 3D layers are planes arranged in a three-dimensional scene.**

Use depth, camera perspective and lighting to support composition rather than to add complexity for its own sake.

- **3D transform:** Adds Z position, orientation and X/Y/Z rotation.
- **Camera:** Defines viewpoint, lens angle, depth of field and motion.
- **Light:** Controls illumination, falloff and shadows for supported renderers.
- **Renderer:** Classic 3D, Advanced 3D and Cinema 4D options differ by feature.

### Colour, Blur, Noise and Repair Effects

**Match the image before styling it.**

Correct exposure, contrast, colour, sharpness and noise in a controlled order so defects are not amplified.

- **Exposure/contrast:** Recover usable range without clipping important detail.
- **White balance:** Remove unwanted colour cast while protecting creative intent.
- **Blur/sharpen:** Match focus and guide attention; avoid halos and edge chatter.
- **Noise/grain:** Reduce distracting noise, then restore coherent texture if needed.

### Rendering, Encoding and Quality Control

**Render a master for quality; encode derivatives for distribution.**

Separate creative approval from delivery encoding so platform compression does not hide source defects.

- **Render Queue:** Direct control over render settings and output modules.
- **Media Encoder:** Queued background encoding and distribution presets.
- **Codec:** Compression/decompression method; affects quality, speed and compatibility.
- **Container:** File wrapper such as MOV or MP4 that carries streams and metadata.

### Technology and Plugin Adoption

**Adopt a tool only when the workflow gain exceeds the new dependency risk.**

Evaluate native features, plugins, scripts, templates and AI-assisted tools against quality, security and support.

- **Need:** Define the bottleneck or quality gap before selecting a tool.
- **Evidence:** Pilot on representative footage and compare time and output.
- **Risk:** Check compatibility, licensing, privacy, determinism and vendor support.
- **Control:** Document version, owner, fallback and training requirements.

## Detailed hands-on labs

### Lab 1: Script and Shot Quality Review

**Criteria:** K1 · K4 · A1 · A2  
**Duration:** 60 minutes  
**Starter:** `shot-quality-review.jpg`

Convert a short promotional brief and reference frame into an editing intent, quality log and standards checklist.

#### Detailed procedure

1. Read the airshow promotional brief in this guide and underline audience, message, tone, duration and delivery requirements.
2. Open shot-quality-review.jpg at 100% view and describe the shot's intended narrative function.
3. Record visible risks under framing, exposure, focus, motion, colour, background and continuity.
4. Classify each finding as critical, major, minor or accepted, and state its impact on story or compliance.
5. Propose the least destructive solution for every critical or major issue.
6. Create four house guidelines covering picture, sound, accessibility and rights/branding.
7. Sketch a three-beat edit structure: setup, flight/action and landing/resolution.
8. Export or save the annotated review as JPEG and complete the acceptance checklist.

#### Evidence

- Annotated JPEG or marked review copy
- Issue log with severity and impact
- Editing guideline checklist
- Proposed remedial actions

#### Acceptance gate

- At least five issues are specific and observable
- Every major issue has a feasible remedy
- Guidelines cover legal/accessibility and technical quality
- JPEG evidence is readable at normal zoom

### Lab 2: Project Organisation and Precomposition

**Criteria:** A1 · A3  
**Duration:** 75 minutes  
**Starter:** `lab-02-starter.aep`

Organise a supplied After Effects project, verify composition settings and create clear precomposition boundaries.

#### Detailed procedure

1. Open project/lab-02-starter.aep and relink any missing item to the adjacent footage folder.
2. Save a new version named lab-02-yourname-v01.aep before making changes.
3. Create folders named 01_Footage, 02_Comps, 03_Precomps, 04_Audio and 05_Exports.
4. Move project items into the matching folders without deleting source media.
5. Inspect the main composition's frame size, frame rate, duration and background transparency.
6. Rename ambiguous layers with role-based names and add a marker describing the story beat.
7. Precompose a logical group, move all attributes where appropriate, and rename the result descriptively.
8. Open the precomposition and confirm its content/timing, then return to the main composition.
9. Save v02, collect a project copy if available, and capture evidence for the checklist.

#### Evidence

- Saved .aep project
- Project-panel organisation screenshot
- Composition Settings screenshot
- Precomposition boundary explanation

#### Acceptance gate

- Project opens with no unresolved missing footage
- Folders and layers use descriptive names
- Main composition matches the declared delivery parameters
- Precomposition boundary is purposeful and documented

### Lab 3: Animation Timing with the Graph Editor

**Criteria:** K2 · K3 · A3 · A4  
**Duration:** 90 minutes  
**Starter:** `lab-03-starter.aep`

Improve a mechanical animation by shaping temporal easing and reviewing motion in context.

#### Detailed procedure

1. Open the starter and relink footage from the local footage folder if prompted.
2. Save a new working version and identify the animated property, keyframes and current interpolation.
3. Preview the work area and write a short diagnosis of the mechanical or uneven movement.
4. Apply Easy Ease, then open the Graph Editor and select the appropriate speed or value graph.
5. Adjust influence/handles to create a deliberate acceleration, peak and settle.
6. Check the spatial path for unintended corners or overshoot and refine only where needed.
7. Add a marker at the intended emphasis frame and compare timing with the shot/audio beat.
8. Preview at full frame rate and check for judder, unreadable holds or abrupt velocity changes.
9. Save the completed .aep and capture the final graph plus a brief timing rationale.

#### Evidence

- Saved .aep project
- Before/after motion preview notes
- Graph Editor screenshot
- Timing rationale

#### Acceptance gate

- Motion has a readable acceleration and settle
- Graph shape matches the written intent
- No unintended overshoot or timing jump
- Final evidence shows the relevant property and graph

### Lab 4: Masks, Track Mattes and Blend Modes

**Criteria:** K2 · A3 · A4  
**Duration:** 90 minutes  
**Starter:** `lab-04-starter.aep`

Build controlled transparency using an animated mask, a track matte and a justified blend mode.

#### Detailed procedure

1. Open the starter, relink the local footage, and save a versioned working copy.
2. Identify the foreground, background and intended reveal layer in the existing composition.
3. Create or refine a mask and set its mode, feather and expansion to avoid a hard or leaking edge.
4. Animate the mask path only on frames where the boundary must change.
5. Create an alpha or luma track matte and verify which layer supplies the matte.
6. Solo the matte to check its usable contrast and remove distracting noise or gaps.
7. Test Multiply, Screen/Add or another blend mode, then select one based on the visual goal.
8. Review the composite over a contrasting background to reveal edge problems.
9. Save the final project and capture a layer-stack screenshot showing the matte relationship.

#### Evidence

- Saved .aep project
- Layer-stack screenshot
- Matte edge close-up
- Blend-mode decision note

#### Acceptance gate

- Mask/matte reveals the intended region for the full duration
- Edges show no obvious holes or hard chatter
- Blend mode is justified by outcome
- Evidence identifies the source and matte layers

### Lab 5: Reusable Motion Graphics and Text

**Criteria:** K2 · K3 · A3 · A4  
**Duration:** 75 minutes  
**Starter:** `lab-05-starter.aep`

Create a readable animated title system using text animators, hierarchy and reusable controls.

#### Detailed procedure

1. Open the starter, relink the footage folder and save a new working version.
2. Replace the sample copy with a concise airshow title and supporting line.
3. Set typeface, size, tracking, leading, alignment and contrast to create a clear hierarchy.
4. Keep text inside title-safe margins and verify legibility at Fit and 100% view.
5. Add a text animator for position and opacity, then configure a Range Selector.
6. Shape the reveal timing so the message appears by phrase rather than as visual noise.
7. Add a readable hold and a controlled exit that supports the next edit.
8. Precompose the title system and expose only the properties another editor needs.
9. Save the final .aep and document why the motion supports reading order and tone.

#### Evidence

- Saved .aep project
- Typography hierarchy screenshot
- Text Animator screenshot
- Readability review

#### Acceptance gate

- Title is readable at normal presentation size
- Reveal/hold/exit timing is purposeful
- Hierarchy remains clear over the background
- Project contains a reusable named title precomposition

### Lab 6: Review Cycle and Remedial Action Plan

**Criteria:** K3 · K4 · A4 · A5 · A6  
**Duration:** 60 minutes  
**Starter:** `lab-06-starter.aep`

Review an edit systematically, translate notes into fixes and close the loop with evidence.

#### Detailed procedure

1. Open the starter, relink local proxies and save a new working version.
2. Watch the full work area once without editing and record story, continuity and technical notes by timecode.
3. Classify each note as creative, technical, compliance or delivery, and assign severity.
4. Choose one high-impact repair and state the expected visible outcome before changing the project.
5. Apply the repair using a non-destructive method such as masking, an effect, a fill layer or a replacement edit.
6. Compare before/after at the same frame and at full-speed playback.
7. Check whether the fix introduced new edge, colour, timing or performance problems.
8. Mark the item resolved only when the acceptance evidence is captured.
9. Save the final project and summarise any accepted residual risk.

#### Evidence

- Saved .aep project
- Timecoded review log
- Before/after frame pair
- Closed acceptance checklist

#### Acceptance gate

- Review log contains specific timecoded observations
- At least one high-impact issue is visibly improved
- No new critical issue is introduced
- Each resolved note has evidence and reviewer rationale

### Lab 7: Keying, Roto Brush and Edge Integration

**Criteria:** K5 · A5 · A6  
**Duration:** 120 minutes  
**Starter:** `lab-07-starter.aep`

Create a stable foreground isolation and integrate it into a replacement environment.

#### Detailed procedure

1. Open the starter, relink all local footage and save a new working version.
2. Choose whether keying, Roto Brush, masks or a combination best matches the supplied shot.
3. For a key, sample a representative screen colour and inspect the Screen Matte view.
4. Balance clip black/white or equivalent controls without erasing subject detail.
5. For Roto Brush, choose a representative base frame, define foreground/background strokes and propagate in short spans.
6. Refine problem edges, motion blur, hair or semi-transparent detail and freeze an approved propagation.
7. Suppress colour spill and compare the edge over black, white and the target background.
8. Match scale, perspective, blur, colour, grain and light direction to the background plate.
9. Preview the full duration for chatter or holes, then save the completed .aep and evidence frames.

#### Evidence

- Saved .aep project
- Screen/core matte screenshots
- Edge close-up
- Integrated final frame

#### Acceptance gate

- Foreground remains stable through the assessed span
- No major holes or opaque background regions
- Spill and edge chatter are controlled
- Foreground matches background sharpness, colour and grain

### Lab 8: Stabilisation and Planar Tracking

**Criteria:** K5 · A5 · A6  
**Duration:** 105 minutes  
**Starter:** `lab-08-starter.aep`

Stabilise unwanted camera motion and attach a graphic to a surface with controlled perspective.

#### Detailed procedure

1. Open the starter, relink the local footage and save a versioned working copy.
2. Preview the source and describe intended camera motion versus unwanted shake.
3. Apply stabilisation, choose Smooth Motion or No Motion, and begin with conservative smoothness.
4. Compare transform methods and select the simplest method that avoids visible distortion.
5. Review crop/scale and edge behaviour; reduce aggression when the subject or frame is compromised.
6. Select a planar surface with persistent texture and exclude independent motion or reflection where possible.
7. Track through the shot, correct drift frames and apply data to a corner-pin or supported insert.
8. Match blur, grain, colour and motion blur so the insert belongs to the surface.
9. Watch the full duration at normal speed and save evidence of both stabilisation and track quality.

#### Evidence

- Saved .aep project
- Before/after stabilisation frames
- Track surface screenshot
- Full-duration drift review

#### Acceptance gate

- Stabilisation preserves intended movement
- No unacceptable warp or crop pumping
- Tracked insert holds position and perspective
- Review covers the full assessed duration

### Lab 9: 3D Camera Track and Scene Integration

**Criteria:** K5 · A5 · A6  
**Duration:** 120 minutes  
**Starter:** `lab-09-starter.aep`

Solve camera movement and place a 3D-oriented element with coherent perspective, light and depth.

#### Detailed procedure

1. Open the starter, relink local footage and save a new working version.
2. Preview the shot and confirm it contains camera movement, static scene detail and useful parallax.
3. Analyse with the 3D Camera Tracker and review average error plus distribution of solved points.
4. Delete or ignore points on moving subjects, reflections or unreliable edges where possible.
5. Select a target plane and create a camera plus null or solid anchored to the scene.
6. Place the graphic or 3D layer at the solved plane and adjust scale/orientation without breaking perspective.
7. Add a light or shadow treatment consistent with the plate and enable motion blur where appropriate.
8. Scrub and preview the full duration to identify sliding, scale drift or depth mismatch.
9. Save the final project and capture evidence that explains why the chosen plane is credible.

#### Evidence

- Saved .aep project
- Track-point/target screenshot
- Camera and 3D layer screenshot
- Integrated final frame

#### Acceptance gate

- Camera solve remains stable across the usable shot
- Element stays anchored without visible slide
- Perspective and scale are credible
- Light/shadow/motion blur support integration

### Lab 10: Render, Delivery QC and Technology Adoption

**Criteria:** K3 · K4 · K5 · A5 · A6 · A7  
**Duration:** 120 minutes  
**Starter:** `lab-10-starter.aep`

Create master and distribution outputs, run technical QC and justify one workflow-technology recommendation.

#### Detailed procedure

1. Open the starter, relink local proxies and save a new final-project version.
2. Confirm the active composition's frame size, frame rate, duration, colour context and audio state.
3. Add the approved composition to the Render Queue and choose a high-quality master format suitable for review/archive.
4. Create a second distribution encode or Media Encoder job that matches the target platform specification.
5. Use clear filenames containing project, aspect/size, version and output purpose.
6. Watch the complete output and check first/last frame, overlays, edges, colour, audio sync and duration.
7. Verify file properties independently and compare them with the delivery specification.
8. Document any remedial action, re-render if needed and retain both the failed note and verified result.
9. Evaluate one plugin, script, template or AI-assisted tool using quality, time, compatibility, licensing and privacy criteria.
10. Recommend adopt, pilot further or reject, and name the fallback workflow.

#### Evidence

- Saved .aep project
- Render Queue/output settings screenshot
- QC checklist
- Technology pilot recommendation

#### Acceptance gate

- Master and distribution settings are distinct and justified
- QC covers full duration and target parameters
- Any failure is closed by verified re-render
- Technology recommendation includes evidence, risk and fallback

## Assessment readiness

- WA: 5 open-ended questions, K1-K5, 60 minutes.
- PP: 7 connected practical tasks, A1-A7, 90 minutes.
- Open book using approved course materials; individual work.
- No practice exam is included for this course.

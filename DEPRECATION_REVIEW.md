# Deprecation notices and remaining interface usage

## Plain-language summary

Several examples and performance checks still use old API names. This review confirms 11 accesses in six files, but does not prove that they are broken. Two benchmark entries keep old camera access on purpose so comparisons with older releases remain possible. Two examples have documented replacement names. Three other examples reach into the application's button panels or diagnostic widgets and need an API-design decision, not a blind rename. Do not just delete the old lines: they control zoom, rotation, visible guides, buttons, or memory diagnostics. The entries below explain what each access does, where it starts, and what to check before replacing or removing it. No code migrations or runtime tests have been performed.

## Metadata and scope

- **Repository:** [chirag-433/napari](https://github.com/chirag-433/napari); repository ID `1409101577`.
- **Review date:** 2026-11-19 (UTC).
- **Expanded-revision draft date:** 2026-11-19 (UTC); based on document commit `12113c77c98635dfb34239601e50c4d4cee6d8c7`.
- **Reviewed branch:** `main`.
- **Reviewed commit:** [`6b8d52f0128550b8eba90c2d5128dd60a7813c26`](https://github.com/chirag-433/napari/commit/6b8d52f0128550b8eba90c2d5128dd60a7813c26).
- **Commit date:** 2026-10-21T12:59:47Z.
- **Tree:** `f0d5325e60975c18f6be82c16d068c867400e1a1`.
- **Scope:** the connected fork at this snapshot, not current upstream `napari/napari` or deployed installations.
- **Document change scope:** documentation only; no code migrations have been applied.

All source links are immutable and refer to the reviewed commit. Line numbers do not refer to a moving branch. The branch head was rechecked during document preparation and still matched this snapshot.

## Executive summary

**Verified facts:** Four deprecated interfaces have **11 confirmed static access sites in six caller files**: one benchmark file and five example files. They are organized into seven individual candidate entries below. These totals describe the confirmed set, not an exhaustive guarantee covering dynamic or aliased access.

The camera benchmark access is **explicitly intentional for backward compatibility**. It is not automatically an accidental migration omission.

**Inference:** The examples are migration candidates because they demonstrate interfaces that the same source snapshot deprecates. Static references do not establish runtime failures, production execution, or warning visibility under every configuration.

## Evidence method and limitations

The prior read-only review retrieved the exact branch commit and an untruncated recursive tree, downloaded the commit archive, and checked the eight cited notice/caller files against their Git blob hashes. Source inspection and Python syntax-tree parsing confirmed the 11 access sites. Repository code was not executed. Definitions, warning strings, module imports, and compatibility forwarding properties are not counted as caller accesses.

This document does not establish runtime behavior, passing tests, downstream/plugin usage, deployed behavior, current upstream state, or every dynamic caller. It does not claim that tests or other deprecations are absent. The `0.9.0` notices specify versions, not calendar announcement dates; those announcement dates were not established. No calendar removal date is established for these interfaces.

## Verified notice register

| ID | Interface | Deprecated since | Notice-directed replacement | Removal timing | Evidence |
| --- | --- | --- | --- | --- | --- |
| N-01 | `ViewerModel.camera` | 0.9.0 | `viewer.scene.camera` | No planned removal date. | [`src/napari/components/viewer_model.py`:300, 314](https://github.com/chirag-433/napari/blob/6b8d52f0128550b8eba90c2d5128dd60a7813c26/src/napari/components/viewer_model.py#L300-L314) |
| N-02 | `ViewerModel.floating_axes` | 0.9.0 | `viewer.canvas.overlays.axes` | No planned removal date. | [`src/napari/components/viewer_model.py`:332, 346](https://github.com/chirag-433/napari/blob/6b8d52f0128550b8eba90c2d5128dd60a7813c26/src/napari/components/viewer_model.py#L332-L346) |
| N-03 | `ViewerModel.scale_bar` | 0.9.0 | `viewer.canvas.overlays.scale_bar` | No planned removal date. | [`src/napari/components/viewer_model.py`:348, 362](https://github.com/chirag-433/napari/blob/6b8d52f0128550b8eba90c2d5128dd60a7813c26/src/napari/components/viewer_model.py#L348-L362) |
| N-04 | `Window.qt_viewer` | Not established in this review | `No public replacement named` | Removal no earlier than v0.10.0; this is not a guaranteed removal release or a calendar deadline. | [`src/napari/_qt/qt_main_window.py`:858, 868](https://github.com/chirag-433/napari/blob/6b8d52f0128550b8eba90c2d5128dd60a7813c26/src/napari/_qt/qt_main_window.py#L858-L868) |

The three viewer-property notices explicitly retain compatibility accessors forwarding to the new paths. The `Window.qt_viewer` notice describes the property as an implementation detail, not part of the viewer model, and requests an issue to discuss use cases that require access.

### Verified dated postponement, not an original announcement date

Commit [`f9747da7e815dda219ab85f21989f990702c5654`](https://github.com/chirag-433/napari/commit/f9747da7e815dda219ab85f21989f990702c5654), committed **2026-08-21T08:03:56Z**, is titled **"Delay deprecation of qt_viewer and private access to 0.10.0 (#9433)"**. Its patch changes the `Window.qt_viewer` warning threshold from `v0.9.0` to `v0.10.0`. This verifies a postponement; it does not identify the original deprecation date or promise removal in a particular release.

## Individually enumerated migration candidates

These entries describe static source paths, not observed runtime call stacks. All eleven sites are accesses through deprecated properties; the work they enable happens through the camera, overlay, or Qt widget returned by the property.

**Two different removal decisions:** replacing a caller's old spelling is not the same as removing the library's compatibility getter. For every entry, the checklists are proposed maintainer work, not completed validation. Removing a public compatibility getter also requires a broader repository/downstream migration and release-policy decision; these seven entries do not establish that it is safe.

### C-01 - Camera zoom benchmark

**Verified - what the deprecated access does**

At lines **176, 177, and 179**, `self.viewer.camera` is a deprecated property lookup, not a separate zoom function. The compatibility getter returns the same camera exposed as `self.viewer.scene.camera` ([`src/napari/components/viewer_model.py:300-314`](https://github.com/chirag-433/napari/blob/6b8d52f0128550b8eba90c2d5128dd60a7813c26/src/napari/components/viewer_model.py#L300-L314)). The benchmark reads the starting zoom, writes half that value, processes Qt events, writes twice the starting value, and processes events again. It does **not** restore the initial zoom at the end ([`src/napari/benchmarks/benchmark_qt_viewer_labels.py:172-180`](https://github.com/chirag-433/napari/blob/6b8d52f0128550b8eba90c2d5128dd60a7813c26/src/napari/benchmarks/benchmark_qt_viewer_labels.py#L172-L180)).

```python
initial_zoom = self.viewer.camera.zoom
self.viewer.camera.zoom = 0.5 * initial_zoom
self.app.processEvents()
self.viewer.camera.zoom = 2 * initial_zoom
self.app.processEvents()
```

**Verified - where it is called from**

- **File:** `src/napari/benchmarks/benchmark_qt_viewer_labels.py`; **function:** `LabelRendering._time_zoom_change`; **3 access sites**; notice **N-01**.
- `LabelRendering.setup` constructs `ViewerModel`, its `QtViewer`, and the labels layer before the helper is used ([`src/napari/benchmarks/benchmark_qt_viewer_labels.py:140-158`](https://github.com/chirag-433/napari/blob/6b8d52f0128550b8eba90c2d5128dd60a7813c26/src/napari/benchmarks/benchmark_qt_viewer_labels.py#L140-L158)).
- `LabelRenderingSuite2D.time_zoom_change` calls the helper at **207-208** ([`src/napari/benchmarks/benchmark_qt_viewer_labels.py:207-208`](https://github.com/chirag-433/napari/blob/6b8d52f0128550b8eba90c2d5128dd60a7813c26/src/napari/benchmarks/benchmark_qt_viewer_labels.py#L207-L208)).
- `LabelRenderingSuite3D.time_zoom_change` calls the same helper at **228-229** ([`src/napari/benchmarks/benchmark_qt_viewer_labels.py:228-229`](https://github.com/chirag-433/napari/blob/6b8d52f0128550b8eba90c2d5128dd60a7813c26/src/napari/benchmarks/benchmark_qt_viewer_labels.py#L228-L229)). A change to this one helper therefore affects both suite wrappers.
- Comments **174-175** explicitly retain the old access for backward compatibility ([`src/napari/benchmarks/benchmark_qt_viewer_labels.py:174-175`](https://github.com/chirag-433/napari/blob/6b8d52f0128550b8eba90c2d5128dd60a7813c26/src/napari/benchmarks/benchmark_qt_viewer_labels.py#L174-L175)). That intent is verified; the actual supported historical-release range is not.

**Inference - risk of removing it without an equivalent path**

Deleting these accesses removes the measured zoom operations, not just a warning. A blind rename may make historical benchmark runs stop working; a compatibility adapter inside the timed path may also change what is being measured. Neither outcome was tested.

**Maintainer checks before removing or replacing it - proposed, not performed**

- [ ] Decide which historical napari releases these benchmarks must still run against; check that `scene.camera` exists on each supported release before making it unconditional.
- [ ] Preserve the exact starting-value read, `0.5 * initial_zoom` then `2 * initial_zoom` writes, event-processing order, and final zoom state unless deliberately changing the benchmark definition.
- [ ] Exercise **both** the 2D and 3D wrappers with the relevant label-data, dtype, and colormap configurations. Record behavior and timing separately.
- [ ] If an adapter is needed, decide whether resolving it outside the timed region is necessary for comparable historical measurements; record any benchmark discontinuity.
- [ ] If deleting the helper rather than renaming the property, update both callers. Do not treat this limited caller set as proof that the public compatibility getter can be removed for all downstream users.

**Candidate migration, not applied:** `self.viewer.scene.camera.zoom`, subject to the compatibility decision above.

### C-02 - Camera rotation benchmark

**Verified - what the deprecated access does**

At **222**, the legacy camera lookup is used to assign the orientation tuple `(0, i / 2, i)` to `angles`. The method loops over `range(0, self.steps * 20, 5)` and processes Qt events after each assignment ([`src/napari/benchmarks/benchmark_qt_viewer_labels.py:217-223`](https://github.com/chirag-433/napari/blob/6b8d52f0128550b8eba90c2d5128dd60a7813c26/src/napari/benchmarks/benchmark_qt_viewer_labels.py#L217-L223)). It changes the camera orientation; it is not rotating the labels data through a layer transform. The getter's forwarding implementation is the same as C-01 ([`src/napari/components/viewer_model.py:300-314`](https://github.com/chirag-433/napari/blob/6b8d52f0128550b8eba90c2d5128dd60a7813c26/src/napari/components/viewer_model.py#L300-L314)).

**Verified - where it is called from**

- **File:** `src/napari/benchmarks/benchmark_qt_viewer_labels.py`; **entry method:** `LabelRenderingSuite3D.time_rotate`; **1 access site**; notice **N-01**.
- The 3D suite calls base setup, then sets `viewer.dims.ndisplay = 3` before this benchmark method ([`src/napari/benchmarks/benchmark_qt_viewer_labels.py:211-215`](https://github.com/chirag-433/napari/blob/6b8d52f0128550b8eba90c2d5128dd60a7813c26/src/napari/benchmarks/benchmark_qt_viewer_labels.py#L211-L215)).
- Base setup sets `self.steps` to **4** when `GITHUB_ACTIONS` is present, otherwise **10**, and creates the viewer and labels layer ([`src/napari/benchmarks/benchmark_qt_viewer_labels.py:140-147`](https://github.com/chirag-433/napari/blob/6b8d52f0128550b8eba90c2d5128dd60a7813c26/src/napari/benchmarks/benchmark_qt_viewer_labels.py#L140-L147)).
- The file's script entry invokes `run_benchmark()` ([`src/napari/benchmarks/benchmark_qt_viewer_labels.py:232-235`](https://github.com/chirag-433/napari/blob/6b8d52f0128550b8eba90c2d5128dd60a7813c26/src/napari/benchmarks/benchmark_qt_viewer_labels.py#L232-L235)). The external runner's discovery/invocation of `time_rotate` was not traced; this is a source-defined benchmark entry point, not an observed runtime call stack.
- Comments **220-221** explicitly explain intentional historical-version compatibility ([`src/napari/benchmarks/benchmark_qt_viewer_labels.py:220-221`](https://github.com/chirag-433/napari/blob/6b8d52f0128550b8eba90c2d5128dd60a7813c26/src/napari/benchmarks/benchmark_qt_viewer_labels.py#L220-L221)).

**Inference - risk of removing it without an equivalent path**

Removing the assignment makes the loop stop exercising camera rotation. Changing the iteration sequence, event pumping, or compatibility behavior may invalidate comparison with older benchmark results even if the replacement renders successfully.

**Maintainer checks before removing or replacing it - proposed, not performed**

- [ ] Apply the same supported-release policy as C-01; do not migrate the two camera benchmark entries inconsistently.
- [ ] Preserve the orientation tuples, loop bounds, step size, 3D setup, and one event-processing call per iteration unless intentionally redefining the measurement.
- [ ] Check both CI and non-CI step counts and the relevant rendering/data configurations; verify visible orientation changes as well as timings.
- [ ] Keep any version negotiation from unintentionally adding work inside the measured loop, or explicitly document that measurement change.
- [ ] If retiring the benchmark, confirm runner discovery/configuration and historical results are handled rather than merely deleting the deprecated assignment.

**Candidate migration, not applied:** `self.viewer.scene.camera.angles`, conditional on retaining the required historical-version support.

### C-03 - Floating axes in the points-and-vectors example

**Verified - what the deprecated access does**

At **128**, `viewer.floating_axes.visible = True` requests a visible floating-axes overlay. The deprecated viewer property forwards to `viewer.canvas.overlays.axes`; this is the notice-directed replacement, not `viewer.scene.overlays.axes` ([`src/napari/components/viewer_model.py:332-346`](https://github.com/chirag-433/napari/blob/6b8d52f0128550b8eba90c2d5128dd60a7813c26/src/napari/components/viewer_model.py#L332-L346)). The line changes overlay visibility; it does not construct the molecular bonds or alter the points/vector coordinates ([`examples/connect_points_with_vectors.py:119-128`](https://github.com/chirag-433/napari/blob/6b8d52f0128550b8eba90c2d5128dd60a7813c26/examples/connect_points_with_vectors.py#L119-L128)).

**Verified - where it is called from**

- **File:** `examples/connect_points_with_vectors.py`; **module-level example initialization**; **1 access site**; notice **N-02**.
- The file creates `napari.Viewer(ndisplay=3)` and the points layer at **93-94** ([`examples/connect_points_with_vectors.py:93-99`](https://github.com/chirag-433/napari/blob/6b8d52f0128550b8eba90c2d5128dd60a7813c26/examples/connect_points_with_vectors.py#L93-L99)), computes bonds, adds the vectors layer at **120**, and sets axis labels at **127** before the old accessor is used ([`examples/connect_points_with_vectors.py:112-128`](https://github.com/chirag-433/napari/blob/6b8d52f0128550b8eba90c2d5128dd60a7813c26/examples/connect_points_with_vectors.py#L112-L128)).
- The access is outside `if __name__ == '__main__'`; only the later `napari.run()` is guarded at **130-131** ([`examples/connect_points_with_vectors.py:127-131`](https://github.com/chirag-433/napari/blob/6b8d52f0128550b8eba90c2d5128dd60a7813c26/examples/connect_points_with_vectors.py#L127-L131)). The source therefore places the lookup on module initialization, not in a mouse callback or a bond-generation function.

**Inference - risk of removing it without an equivalent path**

Simply deleting the line removes the explicit request to show floating axes. Replacing it with the scene-axes interface could select the wrong overlay. Actual visual equivalence and import-time warning behavior have not been tested.

**Maintainer checks before removing or replacing it - proposed, not performed**

- [ ] Use the **canvas/floating** axes replacement from N-02; do not substitute the scene-axes property just because both contain the word `axes`.
- [ ] Run the 3D molecule example and verify that the intended orientation guide is visible and useful alongside the `x`, `y`, `z` labels, without changing point/bond data or rendering settings.
- [ ] Check direct execution and the supported gallery/import path, because the access occurs before the guarded event-loop entry.
- [ ] If removing the feature rather than migrating it, explicitly decide whether the example should stop requesting a visible orientation guide; do not assume an unspecified default preserves the demonstration.
- [ ] Confirm the replacement exists across the example's supported release range and record any required minimum-version change.

**Candidate migration, not applied:** `viewer.canvas.overlays.axes.visible = True`.

### C-04 - Scale bar in the units/rendering example

**Verified - what the deprecated access does**

At **27**, `viewer.scale_bar.visible = True` makes an explicit request to show the scale-bar overlay. The compatibility property returns the overlay now exposed as `viewer.canvas.overlays.scale_bar` ([`src/napari/components/viewer_model.py:348-362`](https://github.com/chirag-433/napari/blob/6b8d52f0128550b8eba90c2d5128dd60a7813c26/src/napari/components/viewer_model.py#L348-L362)). This access changes visibility; it does not set a scale-bar unit or convert layer data. The example supplies units and scale on the image layers separately ([`examples/units_impact_rendering.py:26-42`](https://github.com/chirag-433/napari/blob/6b8d52f0128550b8eba90c2d5128dd60a7813c26/examples/units_impact_rendering.py#L26-L42)).

**Verified - where it is called from**

- **File:** `examples/units_impact_rendering.py`; **module-level example initialization**; **1 access site**; notice **N-03**.
- The file loads `skimage.data.cells3d()`, selects membrane/nuclei channels, and creates the viewer at **21-26**, then requests the scale bar **before** adding those images ([`examples/units_impact_rendering.py:21-28`](https://github.com/chirag-433/napari/blob/6b8d52f0128550b8eba90c2d5128dd60a7813c26/examples/units_impact_rendering.py#L21-L28)).
- One image uses nanometers with scale `(210, 70, 70)`; the other uses micrometers with scale `(0.210, 0.07, 0.07)` ([`examples/units_impact_rendering.py:28-42`](https://github.com/chirag-433/napari/blob/6b8d52f0128550b8eba90c2d5128dd60a7813c26/examples/units_impact_rendering.py#L28-L42)). The docstring describes a unit-aware physical-space demonstration ([`examples/units_impact_rendering.py:5-10`](https://github.com/chirag-433/napari/blob/6b8d52f0128550b8eba90c2d5128dd60a7813c26/examples/units_impact_rendering.py#L5-L10)); its rendered result was not checked.
- The script subsequently switches to 3D, sets camera angles, and fits the view at **44-46**. The old access is outside the guarded `napari.run()` at **48-49** ([`examples/units_impact_rendering.py:44-49`](https://github.com/chirag-433/napari/blob/6b8d52f0128550b8eba90c2d5128dd60a7813c26/examples/units_impact_rendering.py#L44-L49)).

**Inference - risk of removing it without an equivalent path**

Deleting the visibility request could change the example's teaching value even if it still loads images. Altering the layer units/scales while fixing this accessor would mix a narrow API migration with changes to the physical-space demonstration.

**Maintainer checks before removing or replacing it - proposed, not performed**

- [ ] Change only the accessor unless deliberately redesigning the example; preserve the visibility request and its position relative to layer creation.
- [ ] Verify that the scale bar is visible after both layers are added, after switching to 3D, and after fitting the view.
- [ ] Check the nanometer/micrometer labels and scale values against the intended equivalent physical sizes; do not add a deprecated scale-bar `unit` assignment as a workaround.
- [ ] Exercise the supported direct-run and gallery/import paths and confirm the replacement exists on the supported release range.
- [ ] If deleting the scale-bar demonstration entirely, update the example's explanatory text rather than silently removing an advertised feature.

**Candidate migration, not applied:** `viewer.canvas.overlays.scale_bar.visible = True`.

### C-05 - Button-panel access in the action-manager example

**Verified - what the deprecated access does**

At **44**, `viewer.window.qt_viewer` obtains the internal Qt viewer through a deprecated public property, and `.layerButtons` selects its button panel. The `Window.qt_viewer` getter returns `self._qt_window._qt_viewer` and warns that this is an implementation detail ([`src/napari/_qt/qt_main_window.py:858-868`](https://github.com/chirag-433/napari/blob/6b8d52f0128550b8eba90c2d5128dd60a7813c26/src/napari/_qt/qt_main_window.py#L858-L868)). The example stores the panel as `layer_buttons`, creates `rot_button`, and inserts it into that panel's layout at **49-50** ([`examples/action_manager.py:40-50`](https://github.com/chirag-433/napari/blob/6b8d52f0128550b8eba90c2d5128dd60a7813c26/examples/action_manager.py#L40-L50)). The lookup itself does not rotate an image or register an action.

**Verified - where it is called from**

- **File:** `examples/action_manager.py`; **module-level GUI initialization**; **1 access site**; notice **N-04**.
- Viewer and image creation at **41-42** precede the lookup. It is **not inside** the `rotate45` callback ([`examples/action_manager.py:18-44`](https://github.com/chirag-433/napari/blob/6b8d52f0128550b8eba90c2d5128dd60a7813c26/examples/action_manager.py#L18-L44)).
- `rotate45` updates the first layer's `rotate` matrix at **32-37**. `register_action` registers that callback as `napari:rotate45` at **62-67**, `bind_shortcut` binds `Control-R` at **70-74**, and `bind_button` connects the action to `rot_button` at **77-78** ([`examples/action_manager.py:53-78`](https://github.com/chirag-433/napari/blob/6b8d52f0128550b8eba90c2d5128dd60a7813c26/examples/action_manager.py#L53-L78)).
- The three setup callbacks are shuffled and executed at **83-88**. The final `napari.run()` is guarded, but the panel lookup and action setup are not ([`examples/action_manager.py:81-88`](https://github.com/chirag-433/napari/blob/6b8d52f0128550b8eba90c2d5128dd60a7813c26/examples/action_manager.py#L81-L88); [`examples/action_manager.py:116-117`](https://github.com/chirag-433/napari/blob/6b8d52f0128550b8eba90c2d5128dd60a7813c26/examples/action_manager.py#L116-L117)).

**Inference - risk of removing it without an equivalent path**

Deleting only line 44 leaves the later layout insertion dependent on a missing `layer_buttons` value. Removing the button altogether changes the action/button/shortcut demonstration. A private-attribute substitution may keep the example running but does not make it a supported public integration.

**Maintainer checks before removing or replacing it - proposed, not performed**

- [ ] Agree on a supported public extension route or explicitly classify the example as internal. N-04 supplies no public drop-in replacement; do not silently relabel `_qt_viewer` access as public API.
- [ ] Preserve an accessible button bound to `napari:rotate45`, or explicitly decide to retire that part of the example and update its text.
- [ ] Check that button activation and `Control-R` invoke the same intended first-layer rotation, not camera rotation or a different action.
- [ ] Re-test registration, button binding, shortcut reassignment, and tooltip behavior across the shuffled callback ordering that the example is designed to demonstrate.
- [ ] Check button ownership/lifetime, layout placement, and teardown of action-manager/shortcut state in the chosen integration. Avoid introducing duplicate registrations or stale widget references on repeated use.

**Candidate direction, not an approved API replacement:** redesign the integration with maintainers; neither a working public replacement nor runtime equivalence is established here.

### C-06 - Button-panel access in the threaded-notifications example

**Verified - what the deprecated access does**

At **22**, `viewer.window.qt_viewer.layerButtons` obtains the internal button panel through the same deprecated Qt-viewer getter as C-05 ([`src/napari/_qt/qt_main_window.py:858-868`](https://github.com/chirag-433/napari/blob/6b8d52f0128550b8eba90c2d5128dd60a7813c26/src/napari/_qt/qt_main_window.py#L858-L868)). The following lines construct two buttons with `make_error` and `make_warning`, then insert both into the panel layout ([`examples/dev/gui_notifications_threaded.py:21-26`](https://github.com/chirag-433/napari/blob/6b8d52f0128550b8eba90c2d5128dd60a7813c26/examples/dev/gui_notifications_threaded.py#L21-L26)). This accessor chooses a UI container; it is not itself the worker-thread or notification API.

**Verified - where it is called from**

- **File:** `examples/dev/gui_notifications_threaded.py`; **module-level development-example initialization**; **1 access site**; notice **N-04**.
- `make_warning` and `make_error` are separately decorated with `thread_worker(start_thread=True)`. Each sleeps for **0.05 seconds**; one calls `warnings.warn('Warning in another thread')`, the other raises `ValueError('Error in another thread')` ([`examples/dev/gui_notifications_threaded.py:9-18`](https://github.com/chirag-433/napari/blob/6b8d52f0128550b8eba90c2d5128dd60a7813c26/examples/dev/gui_notifications_threaded.py#L9-L18)).
- The deprecated lookup follows `viewer = napari.Viewer()` at **21**. It is **not inside either worker function**; the source passes those functions to the button constructors afterward ([`examples/dev/gui_notifications_threaded.py:21-26`](https://github.com/chirag-433/napari/blob/6b8d52f0128550b8eba90c2d5128dd60a7813c26/examples/dev/gui_notifications_threaded.py#L21-L26)).
- Only `napari.run()` is under the script guard at **28-29** ([`examples/dev/gui_notifications_threaded.py:28-29`](https://github.com/chirag-433/napari/blob/6b8d52f0128550b8eba90c2d5128dd60a7813c26/examples/dev/gui_notifications_threaded.py#L28-L29)). Button activation, worker execution, and delivery of notifications were not observed in this review.

**Inference - risk of removing it without an equivalent path**

Deleting the container lookup leaves the layout-insertion code without its target. Dropping the buttons or changing how their functions are invoked can stop the example from exercising threaded notifications even if the deprecated access disappears.

**Maintainer checks before removing or replacing it - proposed, not performed**

- [ ] Decide whether this is an internal developer diagnostic or a supported extension example, and choose/document the appropriate UI integration instead of assuming a private rename is sufficient.
- [ ] Keep both intended triggers available and verify that they still exercise the decorated worker paths, not synchronous work moved onto the GUI thread.
- [ ] Trigger each path in a controlled run and check warning/error delivery, GUI responsiveness, and the intended notification behavior after the worker delay.
- [ ] Distinguish the example's deliberate warning/exception from deprecation warnings, callback-signature errors, and actual regressions introduced by the migration.
- [ ] Check button lifetime, signal/callback connections, worker shutdown, and the supported script/import entry paths. Record results; no threading validation was done here.

**Candidate direction, not an approved API replacement:** maintain the warning/error demonstration using a maintainer-approved container or clearly documented internal-only access.

### C-07 - Control-widget access in the leak-check script

**Verified - what the deprecated accesses do**

At **26** and **39**, `viewer.window.qt_viewer.controls.widgets` is printed to inspect the controls/widget collection before and after layer removal and garbage collection. At **29**, the same collection is indexed with `li()` and the resulting control widget is wrapped in `weakref.ref`. These are three uses of the old Qt-viewer accessor, not three independent removal workflows ([`examples/dev/leaking_check.py:26-39`](https://github.com/chirag-433/napari/blob/6b8d52f0128550b8eba90c2d5128dd60a7813c26/examples/dev/leaking_check.py#L26-L39); getter: [`src/napari/_qt/qt_main_window.py:858-868`](https://github.com/chirag-433/napari/blob/6b8d52f0128550b8eba90c2d5128dd60a7813c26/src/napari/_qt/qt_main_window.py#L858-L868)).

**Verified - where it is called from**

- **File:** `examples/dev/leaking_check.py`; **module-level diagnostic workflow**; **3 access sites**; notice **N-04**.
- The script creates a viewer at **13**, adds two labels layers at **19-20**, and reaches the first controls lookup at **26** ([`examples/dev/leaking_check.py:12-29`](https://github.com/chirag-433/napari/blob/6b8d52f0128550b8eba90c2d5128dd60a7813c26/examples/dev/leaking_check.py#L12-L29)).
- `li` is a weak reference to `viewer.layers[0]` at **27**; `data_li` references that layer's `_data` at **28**; `controls` references its control widget at **29** ([`examples/dev/leaking_check.py:26-30`](https://github.com/chirag-433/napari/blob/6b8d52f0128550b8eba90c2d5128dd60a7813c26/examples/dev/leaking_check.py#L26-L30)).
- It records object back-references, deletes `viewer.layers[0]` at **31**, processes Qt events at **32**, runs `gc.collect()` twice at **33-34**, and then inspects the weak references and controls again ([`examples/dev/leaking_check.py:30-41`](https://github.com/chirag-433/napari/blob/6b8d52f0128550b8eba90c2d5128dd60a7813c26/examples/dev/leaking_check.py#L30-L41)).
- The script has no function or `__main__` guard around these accesses; `napari.run()` is commented out at **24** ([`examples/dev/leaking_check.py:12-26`](https://github.com/chirag-433/napari/blob/6b8d52f0128550b8eba90c2d5128dd60a7813c26/examples/dev/leaking_check.py#L12-L26)). This is diagnostic setup/inspection, not a verified user-facing callback or evidence that a leak exists.

**Inference - risk of removing it without an equivalent path**

Deleting the old accesses can remove the observations the script was written to collect. A replacement that holds extra strong references, points to a different widget, or changes Qt ownership can mask or create the retention being investigated. Memory-leak presence, widget collection, and safe handling of dead weak references were not tested.

**Maintainer checks before removing or replacing it - proposed, not performed**

- [ ] Decide whether to retain this as an internal diagnostic, convert it into a supported test, or retire it; do not infer an intentional compatibility exemption merely from its `dev` path.
- [ ] Verify that the replacement identifies the **same selected layer's control widget**, with the intended mapping keys and Qt parent/lifetime relationships.
- [ ] Preserve weak-reference semantics. Audit adapter caches, temporary locals, closures, logging, and new owners for strong references that could invalidate the leak measurement.
- [ ] Preserve or deliberately justify changes to layer deletion, event processing, and garbage-collection order; compare before/after observations under a controlled dataset and Qt/backend environment.
- [ ] Check for dead weak references before dereferencing `controls()` or layer/data references, and make any new safety handling explicit rather than interpreting a diagnostic crash as proof of a leak.
- [ ] Preserve the intended object-graph and collection observations, or document why they are no longer required. A passing run alone would not establish that the legacy public getter is safe to remove for downstream users.

**Candidate direction, not an approved API replacement:** choose an internal/test access strategy with maintainers and validate that the diagnostic still measures the same ownership/retention behavior.

## Confirmed-set reconciliation

| Interface | Entries | Static accesses | Distinct caller files |
| --- | --- | ---: | ---: |
| `ViewerModel.camera` | C-01, C-02 | 4 | 1 |
| `ViewerModel.floating_axes` | C-03 | 1 | 1 |
| `ViewerModel.scale_bar` | C-04 | 1 | 1 |
| `Window.qt_viewer` | C-05, C-06, C-07 | 5 | 3 |
| **Total** | **7 entries** | **11** | **6** |

## Suggested maintainer decisions and validation - not yet performed

These are recommendations, not verified outcomes:

1. Decide the supported release range and historical-comparability requirements for C-01/C-02 before changing the benchmark. Test any compatibility adapter across the agreed matrix.
2. Consider the explicit replacement accessors for C-03/C-04, then execute each example and inspect its intended overlay behavior.
3. Agree on a supported public extension strategy for C-05/C-06; explicitly classify C-07 as internal or public-facing before selecting a replacement. Do not assume a private attribute is a supported public API.
4. Exercise changed paths with deprecation and future warnings visible, then run relevant example and benchmark checks. Record actual commands, versions, and results separately from this static review.
5. Re-scan callers at the implementation-change commit and update the report, preserving pinned links for historical claims.

## Handoff checklist

- [ ] Agree on benchmark compatibility policy (C-01/C-02).
- [ ] Validate and, if approved, migrate the floating-axes example (C-03).
- [ ] Validate and, if approved, migrate the scale-bar example (C-04).
- [ ] Agree on the action-manager integration path (C-05).
- [ ] Agree on the threaded-notifications example's scope/API policy (C-06).
- [ ] Classify and validate leak-check implementation-detail coupling (C-07).
- [ ] Record runtime checks and supported-version results without presenting them as already completed.

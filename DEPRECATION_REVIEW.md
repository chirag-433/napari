# Deprecation notices and remaining interface usage

## Metadata and scope

- **Repository:** [chirag-433/napari](https://github.com/chirag-433/napari); repository ID `1409101577`.
- **Review date:** 2026-11-19 (UTC).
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

Each entry keeps observed code separate from interpretation. C-01 and C-02 require a compatibility decision, not an unconditional rewrite.

### C-01 - Camera zoom benchmark

**Verified facts**

- **Exact path:** `src/napari/benchmarks/benchmark_qt_viewer_labels.py`.
- **Exact access lines:** 176, 177, 179; **3 access site(s)**.
- **Context:** `LabelRendering._time_zoom_change`.
- **Observed code/access:** `self.viewer.camera.zoom`.
- **Related notice:** N-01.
- Lines 174-175 explicitly state that the old accessor is retained for backward compatibility and is eventually to be updated.
- **Source:** [`src/napari/benchmarks/benchmark_qt_viewer_labels.py`:176, 177, 179](https://github.com/chirag-433/napari/blob/6b8d52f0128550b8eba90c2d5128dd60a7813c26/src/napari/benchmarks/benchmark_qt_viewer_labels.py#L176-L179).
- **Compatibility note:** [`src/napari/benchmarks/benchmark_qt_viewer_labels.py`:174, 175](https://github.com/chirag-433/napari/blob/6b8d52f0128550b8eba90c2d5128dd60a7813c26/src/napari/benchmarks/benchmark_qt_viewer_labels.py#L174-L175).

**Inference / proposed action:** Do not treat this as an accidental omission. Retain it if historical-version benchmark coverage is required. If maintainers choose to migrate, use self.viewer.scene.camera.zoom only with an agreed version policy or a tested compatibility adapter.

### C-02 - Camera rotation benchmark

**Verified facts**

- **Exact path:** `src/napari/benchmarks/benchmark_qt_viewer_labels.py`.
- **Exact access lines:** 222; **1 access site(s)**.
- **Context:** `LabelRenderingSuite3D.time_rotate`.
- **Observed code/access:** `self.viewer.camera.angles = (0, i / 2, i)`.
- **Related notice:** N-01.
- Lines 220-221 explicitly repeat the backward-compatibility rationale.
- **Source:** [`src/napari/benchmarks/benchmark_qt_viewer_labels.py`:222](https://github.com/chirag-433/napari/blob/6b8d52f0128550b8eba90c2d5128dd60a7813c26/src/napari/benchmarks/benchmark_qt_viewer_labels.py#L222).
- **Compatibility note:** [`src/napari/benchmarks/benchmark_qt_viewer_labels.py`:220, 221](https://github.com/chirag-433/napari/blob/6b8d52f0128550b8eba90c2d5128dd60a7813c26/src/napari/benchmarks/benchmark_qt_viewer_labels.py#L220-L221).

**Inference / proposed action:** Apply the same compatibility decision as C-01. For a modern-version-only benchmark, self.viewer.scene.camera.angles is the notice-directed accessor. Do not silently discard historical-version support.

### C-03 - Floating axes example

**Verified facts**

- **Exact path:** `examples/connect_points_with_vectors.py`.
- **Exact access lines:** 128; **1 access site(s)**.
- **Context:** `Module-level example`.
- **Observed code/access:** `viewer.floating_axes.visible = True`.
- **Related notice:** N-02.
- This is an executable attribute access, not a quoted notice or a compatibility-property definition.
- **Source:** [`examples/connect_points_with_vectors.py`:128](https://github.com/chirag-433/napari/blob/6b8d52f0128550b8eba90c2d5128dd60a7813c26/examples/connect_points_with_vectors.py#L128).

**Inference / proposed action:** Candidate replacement: viewer.canvas.overlays.axes.visible = True. Run the example to verify its intended floating/canvas axes behavior; runtime equivalence has not been tested here.

### C-04 - Scale-bar units/rendering example

**Verified facts**

- **Exact path:** `examples/units_impact_rendering.py`.
- **Exact access lines:** 27; **1 access site(s)**.
- **Context:** `Module-level example`.
- **Observed code/access:** `viewer.scale_bar.visible = True`.
- **Related notice:** N-03.
- This is the deprecated viewer accessor, not evidence of use of the separate scale-bar unit interface.
- **Source:** [`examples/units_impact_rendering.py`:27](https://github.com/chirag-433/napari/blob/6b8d52f0128550b8eba90c2d5128dd60a7813c26/examples/units_impact_rendering.py#L27).

**Inference / proposed action:** Candidate replacement: viewer.canvas.overlays.scale_bar.visible = True. Validate scale-bar visibility and the example's intended unit behavior.

### C-05 - Action-manager example

**Verified facts**

- **Exact path:** `examples/action_manager.py`.
- **Exact access lines:** 44; **1 access site(s)**.
- **Context:** `Module-level example`.
- **Observed code/access:** `layer_buttons = viewer.window.qt_viewer.layerButtons`.
- **Related notice:** N-04.
- The example obtains the Qt layer-buttons widget through the deprecated public accessor.
- **Source:** [`examples/action_manager.py`:44](https://github.com/chirag-433/napari/blob/6b8d52f0128550b8eba90c2d5128dd60a7813c26/examples/action_manager.py#L44).

**Inference / proposed action:** Agree on a supported action/widget integration route before editing. No public drop-in replacement is supplied by the notice; switching to _qt_viewer would not establish supported public API usage.

### C-06 - Threaded-notifications development example

**Verified facts**

- **Exact path:** `examples/dev/gui_notifications_threaded.py`.
- **Exact access lines:** 22; **1 access site(s)**.
- **Context:** `Module-level development example`.
- **Observed code/access:** `layer_buttons = viewer.window.qt_viewer.layerButtons`.
- **Related notice:** N-04.
- The example obtains the Qt layer-buttons widget through the deprecated public accessor.
- **Source:** [`examples/dev/gui_notifications_threaded.py`:22](https://github.com/chirag-433/napari/blob/6b8d52f0128550b8eba90c2d5128dd60a7813c26/examples/dev/gui_notifications_threaded.py#L22).

**Inference / proposed action:** Review the button-insertion workflow against supported extension APIs, or explicitly classify this as an internal development example with accepted implementation-detail coupling. Neither an approved replacement nor that classification has been established.

### C-07 - Leak-check development script

**Verified facts**

- **Exact path:** `examples/dev/leaking_check.py`.
- **Exact access lines:** 26, 29, 39; **3 access site(s)**.
- **Context:** `Module-level diagnostic script`.
- **Observed code/access:** `viewer.window.qt_viewer.controls.widgets`.
- **Related notice:** N-04.
- The three accesses appear in diagnostic output and weak-reference setup.
- **Source:** [`examples/dev/leaking_check.py`:26, 29, 39](https://github.com/chirag-433/napari/blob/6b8d52f0128550b8eba90c2d5128dd60a7813c26/examples/dev/leaking_check.py#L26-L39).

**Inference / proposed action:** Decide whether this is intentionally an internal diagnostic. Document its coupling and supported versions if retained; otherwise agree on a supported access route. Preserve the objects being observed so an edit does not invalidate the leak investigation; this risk was not tested.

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

# Starlight experiment data model

## Purpose

The experiment receives **starlight** as an input stream and records as much measured information as possible as that stream passes through each optical, material, fiber, unknown-layer, and ionic-compute stage.

The output is not assumed in advance. It may include astronomy, physics, material, signal, timing, or instrument-state data. The first task is to preserve and classify the observations without prematurely deciding what they mean.

## Core record

Every observation record must contain these three top-level state groups:

```yaml
input_state:
  # The incoming starlight and the conditions under which it was observed.
ionic_compute_state:
  # The state of the ionic computation/control system while processing it.
output_state:
  # Everything measured or produced after processing.
```

If a state cannot be measured, preserve the field as `unknown`, not as zero, null-by-default, or an inferred value.

## First experiment: starlight to source-space reflection

The first button-created experiment uses:

```text
input:  starlight from a visible star/source marker
output: an image/reconstruction of another world or the source space where the light was generated
```

The output is a data product to compare against the input stream. The model visualizes it as an image from another world, but the experiment must not automatically treat that image as a confirmed other world or proof of the light's origin. It must preserve the input state, ionic compute state, output state, raw measurements, intermediate measurements, calibration, and uncertainty.

## Stream record

A minimum stream record should include:

```yaml
stream_id: unique identifier
experiment_id: destination experiment
observation_id: unique observation identifier
schema_version: version of this document

input_state:
  source_identity: unknown | catalog identifier | proposed sky coordinates
  acquisition_time_utc: timestamp
  exposure_start_utc: timestamp
  exposure_duration_s: number
  direction:
    right_ascension_deg: number | unknown
    declination_deg: number | unknown
    coordinate_frame: string | unknown
  arrival_geometry:
    incident_angle_deg: number | unknown
    aperture_position: value | unknown
    wavefront_shape: measured data | unknown
  spectral_data:
    wavelength_axis_nm: array | unknown
    intensity_by_wavelength: array | unknown
    spectral_resolution: number | unknown
    bandwidth_nm: number | unknown
    calibration_reference: string | unknown
  temporal_data:
    photon_arrival_times: array | unknown
    intensity_over_time: array | unknown
    pulse_or_variability_features: array | unknown
  spatial_data:
    image_or_field_data: array | unknown
    point_spread_function: data | unknown
    spatial_modes: data | unknown
  optical_state:
    total_intensity: number | unknown
    polarization: data | unknown
    phase: data | unknown
    coherence: data | unknown
    angular_distribution: data | unknown
    correlations: data | unknown
  environment:
    detector_temperature_k: number | unknown
    mirror_temperature_k: number | unknown
    atmospheric_conditions: data | unknown
    background_light: data | unknown
    vibration: data | unknown
  calibration:
    instrument_calibration_id: string | unknown
    dark_frame_id: string | unknown
    flat_field_id: string | unknown
    clock_reference: string | unknown

processing_stages:
  - stage_id: string
    stage_type: fabricated_elemental_layer | herbertsmithite_mirror | hollow_core_fiber | unknown_layer | ionic_chamber | experiment_interface | starlight_input | source_space_reflection_output | other
    timestamp_start_utc: timestamp
    timestamp_end_utc: timestamp
    measured_input: data | unknown
    control_parameters: data | unknown
    measured_output: data | unknown
    loss_or_noise: data | unknown
    calibration_id: string | unknown
    anomalies: array

ionic_compute_state:
  chamber_array_id: string | unknown
  logical_chamber_count: integer | unknown
  active_chamber_count: integer | unknown
  addressing_map: data | unknown
  ionic_species_or_device_type: string | unknown
  charge_state: data | unknown
  local_temperature_k: data | unknown
  pressure_or_vacuum: data | unknown
  applied_fields: data | unknown
  laser_control_state: data | unknown
  laser_readout_channels:
    channel_id: string
    laser_position: data | unknown
    pointing_direction: data | unknown
    wavelength_nm: number | unknown
    bandwidth_nm: number | unknown
    power: number | unknown
    pulse_shape: data | unknown
    phase: data | unknown
    polarization: data | unknown
    timing: data | unknown
    target_chamber_or_volume: data | unknown
    detector_geometry: data | unknown
    measured_response: data | unknown
    crosstalk_or_saturation: data | unknown
  control_waveforms: data | unknown
  gate_or_operation_sequence: data | unknown
  state_before_compute: data | unknown
  syndrome_or_health_data: data | unknown
  error_estimate: data | unknown
  state_after_compute: data | unknown
  dropped_or_unreadable_channels: array

output_state:
  output_time_utc: timestamp
  experiment_id: string
  output_signal: data | unknown
  transformed_spectrum: data | unknown
  transformed_temporal_signal: data | unknown
  transformed_spatial_signal: data | unknown
  transformed_polarization_or_phase: data | unknown
  classified_features: array
  candidate_interpretations: array
  confidence_or_uncertainty: data | unknown
  raw_artifact_references: array
  derived_artifact_references: array
  operator_notes: string
```

## Information to collect from light

The experiment should preserve raw measurements for as many of these dimensions as the hardware permits:

1. **Direction and geometry** — where the stream arrived from and how it crossed the input aperture.
2. **Time** — absolute arrival time, duration, periodicity, variability, and correlations.
3. **Wavelength/frequency** — spectrum, line structure, bandwidth, drift, and resolution.
4. **Intensity** — total power, photon counts, dynamic range, saturation, and noise.
5. **Polarization** — linear/circular state, orientation, changes, and depolarization.
6. **Phase/coherence** — phase where measurable, coherence time, coherence length, and interference data.
7. **Spatial structure** — image, wavefront, point-spread function, spatial modes, and speckle.
8. **Angular structure** — incidence angle, reflected angle, scattering, and acceptance cone.
9. **Correlation structure** — correlations between time, wavelength, polarization, spatial modes, detectors, and streams.
10. **Material interaction** — reflection, absorption, transmission, scattering, fluorescence, frequency conversion, and loss.
11. **Instrument state** — calibration, temperatures, fields, vibration, clock state, detector health, and missing data.
12. **Ionic computation** — the exact control state and operation history associated with every transformation.

The phrase **"data inside light"** should remain operational rather than metaphysical: record measurable degrees of freedom and their correlations first, then test which features carry stable, recoverable information.

## State transitions

For each stream, maintain a stage-by-stage chain:

```text
raw starlight
  → input measurement
  → herbertsmithite mirror measurement
  → Hollow Core Fiber measurement
  → unknown-layer measurement
  → ionic compute pre-state
  → ionic operations and health data
  → ionic compute post-state
  → experiment output measurement
  → derived interpretation
```

No derived interpretation may replace the raw or intermediate measurements. Every derived value must point to the raw records, calibration records, and processing version that produced it.

## First experiment stage operations

The first visible experiment uses these explicit operations:

1. **Acquire / read** — measure the incoming starlight.
2. **Interface / read** — measure interaction with the fabricated elemental layer.
3. **Reflect / angular transform** — measure reflection from the herbertsmithite mirror across angles and optical states.
4. **Guide / preserve** — measure what the Hollow Core Fiber carries, loses, delays, or changes.
5. **Unknown transform** — record before/after states around the unknown layers without assigning an invented function.
6. **Read / compute** — perform multi-angle laser readout and ionic operations, recording controls and errors.
7. **Capture / route** — capture light with crystals and couple it into fibers for separate experiments.
8. **Reconstruct / interpret** — produce the image/reflection output while retaining uncertainty and raw evidence.

Every operation must have a stage record, even when the operation is only a hypothesis or is explicitly unknown.

## Sorting outputs

Outputs should initially be sorted into broad, non-exclusive classes:

- spectral;
- temporal;
- spatial/image;
- polarization;
- phase/coherence;
- intensity/photon-count;
- angular/scattering;
- correlation/entanglement candidate;
- material-response;
- ionic-compute;
- instrument-health;
- anomaly/unknown.

A record may belong to multiple classes. `unknown` is a valid result when the signal is real but its interpretation is not established.

## Experiment discipline

- Preserve raw data before filtering, denoising, compression, or classification.
- Record every transformation and software version.
- Separate measured data, reconstructed data, hypotheses, and interpretations.
- Keep calibration and environmental data with the observation.
- Do not infer a source property from an uncorrected instrument artifact.
- Do not claim quantum behavior from a visually unusual signal alone.
- Retain unreadable, saturated, missing, and rejected channels as explicit states.
- Make the full input-state → ionic-compute-state → output-state chain queryable.

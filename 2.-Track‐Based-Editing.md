# Track-Based Editing
The **AudioRecorder** module provides a traditional track-based editing interface.

## AudioEditor Component
* **AudioEditor.jsx:**

  The main component managing tracks, handling import/record operations, and providing editing controls (play, pause, stop, fade effects, and merging tracks). It also integrates an audio context (via the Web Audio API) and displays instructional messages when no track is loaded.

## AudioTrack Component
* **AudioTrack.jsx:**
  
  Uses [WaveSurfer.js](https://wavesurfer-js.org/) (with the Regions plugin) to visualize the audio waveform and allow users to set a trim region by dragging and resizing. It exposes methods (using ```useImperativeHandle```) for playing, pausing, stopping, and retrieving the current trim region.
```bash
useImperativeHandle(ref, () => ({
  getTrimRegion: () => trimRegionRef.current,
  play: () => waveSurferRef.current.play(),
  pause: () => waveSurferRef.current.pause(),
  stop: () => waveSurferRef.current.stop(),
  setVolume: (val) => waveSurferRef.current.setVolume(val),
  setPlaybackRate: (val) => waveSurferRef.current.setPlaybackRate(val),
}));
```

## FileInput Component
* **FileInput.jsx:**

  A hidden file input component (using ```React.forwardRef```) that triggers file selection for importing audio files.

## TopNavigation Component
* **TopNavigation.jsx:**

  Provides the top navigation bar with dropdown menus for file actions (import, export, merge) and audio effects (fade in, fade out). It also includes the mode toggle button.

## TrackControls Component
* **TrackControls.jsx:**

  Offers playback controls (play, pause, stop), as well as sliders for volume and playback rate adjustments. Icons from ```react-icons``` are used for a better UI experience.

## Custom Buttons
Custom buttons are grouped under the **CustomButtons** folder:
* **AudioControls.jsx:**

  A side panel that aggregates buttons for recording, trimming, and exporting audio tracks.

* **ExportButton.jsx:**

  Triggers the upload of the current track via the ```audioService``` and provides a download link once completed.

* **RecordButton.jsx:**

  Handles recording from the microphone using the MediaRecorder API. The button toggles between “Rec” and “Stop” based on the recording state.

* **TrimButton.jsx:**

  Retrieves the selected trim region from the ```AudioTrack``` component and calls the utility function ```trimAudio``` to process the track accordingly.



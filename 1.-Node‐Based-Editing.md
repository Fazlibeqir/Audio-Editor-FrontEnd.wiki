# Node-Based Editing

The **AudioNodes** module implements the node-based (visual) audio editor.

### FlowEditor & Controls
* **FlowEditor.jsx:**
  
  Manages the React Flow canvas. It initializes the FFmpeg instance (using [FFmpeg.wasm](https://github.com/ffmpegwasm/ffmpeg.wasm)), handles node/edge updates, drag-and-drop events, and provides callbacks for adding nodes and processing the audio workflow.
 
  _Key features include:_
  * Dynamic addition of nodes (audio input, record, merge, trim, effect, output).
  * Integration with FFmpeg processing utilities.
  * Zooming, panning, and context menu actions for node/edge deletion.

* **Controls.jsx:**
  
  Renders the editor’s control buttons for zooming, fitting view, toggling interactivity, adding various nodes, and initiating audio processing.

```bash
<button className="btn btn-outline-light" onClick={zoomIn}>
  <ZoomIn size={16} />
</button>
```

## Header Component
* **Header.jsx:**

  Displays the application title and includes a toggle button (with a sun icon) to switch between editing modes.

```bash
<button className="btn btn-outline-light" onClick={toggleMode}>
  <FiSun className="me-1" /> Toggle Mode
</button>
```

## Custom Nodes
Each custom node is a React component that represents a specific audio operation:

* **Audio Input Node (AudioInputNode.jsx):**

  Allows users to upload an audio file via an input field.

* **Audio Record Node (AudioRecordNode.jsx):**

  Enables recording 5 seconds of audio using the MediaRecorder API.

* **Audio Merge Node (AudioMergeNode.jsx):**

  Provides multiple target handles to merge at least two audio sources.

* **Audio Trim Node (AudioTrimNode.jsx):**
  
  Lets users specify a start time and duration for trimming the audio.

* **Audio Effect Node (AudioEffectNode.jsx):**
 
  Offers a dropdown to select an effect (fade in, fade out, echo, reverb) and inputs for additional parameters (e.g., fade duration).

* **Audio Output Node (AudioOutputNode.jsx):**

  Displays an audio player, a preview button, and a download link for the processed audio file.

## Node Styling
* **ButtonStyle.js:**

  Contains custom styles for nodes and controls, ensuring a consistent visual appearance across the node-based editor.
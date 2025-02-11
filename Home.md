# Audio Editor App Wiki

Welcome to the **Audio Editor App**! This project provides two distinct audio editing modes:
1. **Node-Based Editing:** A visual, flow-based interface for processing audio using nodes that represent various audio operations (input, record, merge, trim, effect, and output). This mode leverages [React Flow](https://reactflow.dev/) for an interactive canvas and [FFmpeg.wasm](https://github.com/ffmpegwasm/ffmpeg.wasm) for in-browser audio processing.
2. **Track-Based Editing:** A traditional audio editor where users can import or record audio tracks, visualize them with WaveSurfer.js, apply effects (such as fade in/out and trimming), and merge tracks. This mode uses the Web Audio API, WaveSurfer.js (with Regions plugin), and various custom controls for playback and editing.


## Table of Contents
* [Project Overview](https://github.com/Fazlibeqir/Audio-Editor-FrontEnd/wiki#project-overview)
* [File Structure](https://github.com/Fazlibeqir/Audio-Editor-FrontEnd/wiki#file-structure)
* [Node-Based Editing (AudioNodes)](https://github.com/Fazlibeqir/Audio-Editor-FrontEnd/wiki/1.-Node%E2%80%90Based-Editing)
  * [FlowEditor & Controls](https://github.com/Fazlibeqir/Audio-Editor-FrontEnd/wiki/1.-Node%E2%80%90Based-Editing#floweditor--controls)
  * [Header Component](https://github.com/Fazlibeqir/Audio-Editor-FrontEnd/wiki/1.-Node%E2%80%90Based-Editing#header-component)
  * [Custom Nodes](https://github.com/Fazlibeqir/Audio-Editor-FrontEnd/wiki/1.-Node%E2%80%90Based-Editing#custom-nodes)
    * [Audio Input Node](https://github.com/Fazlibeqir/Audio-Editor-FrontEnd/blob/main/audio-editor-app/src/components/AudioNodes/CustomNodes/AudioInputNode.jsx)
    * [Audio Record Node](https://github.com/Fazlibeqir/Audio-Editor-FrontEnd/blob/main/audio-editor-app/src/components/AudioNodes/CustomNodes/AudioRecordNode.jsx)
    * [Audio Merge Node](https://github.com/Fazlibeqir/Audio-Editor-FrontEnd/blob/main/audio-editor-app/src/components/AudioNodes/CustomNodes/AudioMergeNode.jsx)
    * [Audio Trim Node](https://github.com/Fazlibeqir/Audio-Editor-FrontEnd/blob/main/audio-editor-app/src/components/AudioNodes/CustomNodes/AudioTrimNode.jsx)
    * [Audio Effect Node](https://github.com/Fazlibeqir/Audio-Editor-FrontEnd/blob/main/audio-editor-app/src/components/AudioNodes/CustomNodes/AudioEffectNode.jsx)
    * [Audio Output Node](https://github.com/Fazlibeqir/Audio-Editor-FrontEnd/blob/main/audio-editor-app/src/components/AudioNodes/CustomNodes/AudioOutputNode.jsx) 
    * [Styling](https://github.com/Fazlibeqir/Audio-Editor-FrontEnd/blob/main/audio-editor-app/src/components/AudioNodes/CustomNodes/ButtonStyle.js)
* [Track-Based Editing (AudioRecorder)](https://github.com/Fazlibeqir/Audio-Editor-FrontEnd/wiki/2.-Track%E2%80%90Based-Editing#track-based-editing)
  * [AudioEditor Component](https://github.com/Fazlibeqir/Audio-Editor-FrontEnd/wiki/2.-Track%E2%80%90Based-Editing#audioeditor-component)
  * [AudioTrack Component](https://github.com/Fazlibeqir/Audio-Editor-FrontEnd/wiki/2.-Track%E2%80%90Based-Editing#audiotrack-component)
  * [FileInput Component](https://github.com/Fazlibeqir/Audio-Editor-FrontEnd/wiki/2.-Track%E2%80%90Based-Editing#fileinput-component)
  * [TopNavigation Component](https://github.com/Fazlibeqir/Audio-Editor-FrontEnd/wiki/2.-Track%E2%80%90Based-Editing#topnavigation-component)
  * [TrackControls Component](https://github.com/Fazlibeqir/Audio-Editor-FrontEnd/wiki/2.-Track%E2%80%90Based-Editing#trackcontrols-component)
  * [Custom Buttons](https://github.com/Fazlibeqir/Audio-Editor-FrontEnd/wiki/2.-Track%E2%80%90Based-Editing#custom-buttons)
    * [AudioControls](https://github.com/Fazlibeqir/Audio-Editor-FrontEnd/blob/main/audio-editor-app/src/components/AudioRecorder/CustomButtons/AudioControls.jsx)
    * [ExportButton](https://github.com/Fazlibeqir/Audio-Editor-FrontEnd/blob/main/audio-editor-app/src/components/AudioRecorder/CustomButtons/ExportButton.jsx)
    * [RecordButton](https://github.com/Fazlibeqir/Audio-Editor-FrontEnd/blob/main/audio-editor-app/src/components/AudioRecorder/CustomButtons/RecordButton.jsx)
    * [TrimButton](https://github.com/Fazlibeqir/Audio-Editor-FrontEnd/blob/main/audio-editor-app/src/components/AudioRecorder/CustomButtons/TrimButton.jsx)
* [Models](https://github.com/Fazlibeqir/Audio-Editor-FrontEnd/wiki/3.-Models,-Services,-Utilities-&-FFmpeg#models)
* [Services](https://github.com/Fazlibeqir/Audio-Editor-FrontEnd/wiki/3.-Models,-Services,-Utilities-&-FFmpeg#services)
  * [audioService](https://github.com/Fazlibeqir/Audio-Editor-FrontEnd/wiki/3.-Models,-Services,-Utilities-&-FFmpeg#audioservice)
  * [axiosInstance](https://github.com/Fazlibeqir/Audio-Editor-FrontEnd/wiki/3.-Models,-Services,-Utilities-&-FFmpeg#axiosinstance)
* [Utilities](https://github.com/Fazlibeqir/Audio-Editor-FrontEnd/wiki/3.-Models,-Services,-Utilities-&-FFmpeg#utilities)
  * [Audio Effects & Trimming](https://github.com/Fazlibeqir/Audio-Editor-FrontEnd/wiki/3.-Models,-Services,-Utilities-&-FFmpeg#audio-effects--trimming)
  * [Audio Utils](https://github.com/Fazlibeqir/Audio-Editor-FrontEnd/wiki/3.-Models,-Services,-Utilities-&-FFmpeg#audio-utils)
  * [FFmpeg Processor](https://github.com/Fazlibeqir/Audio-Editor-FrontEnd/wiki/3.-Models,-Services,-Utilities-&-FFmpeg#ffmpeg-processor)
  * [Time Utils](https://github.com/Fazlibeqir/Audio-Editor-FrontEnd/wiki/3.-Models,-Services,-Utilities-&-FFmpeg#time-utils)
* [Configuration & Setup](https://github.com/Fazlibeqir/Audio-Editor-FrontEnd/wiki/4.-Configuration-&-Setup#configuration--setup)
  * [App.jsx](https://github.com/Fazlibeqir/Audio-Editor-FrontEnd/wiki/4.-Configuration-&-Setup#appjsx)
  * [Vercel & Vite Configurations](https://github.com/Fazlibeqir/Audio-Editor-FrontEnd/wiki/4.-Configuration-&-Setup#vercel--vite-configurations)
  * [package.json](https://github.com/Fazlibeqir/Audio-Editor-FrontEnd/wiki/4.-Configuration-&-Setup#packagejson)
* [Getting Started](https://github.com/Fazlibeqir/Audio-Editor-FrontEnd/wiki/4.-Configuration-&-Setup#getting-started)
* [Dependencies](https://github.com/Fazlibeqir/Audio-Editor-FrontEnd/wiki/4.-Configuration-&-Setup#dependencies)
* [Usage](https://github.com/Fazlibeqir/Audio-Editor-FrontEnd/wiki/4.-Configuration-&-Setup#usage)
* [Future Enhancements](https://github.com/Fazlibeqir/Audio-Editor-FrontEnd/wiki/4.-Configuration-&-Setup#future-enhancements)


## Project Overview
The **Audio Editor App** is a versatile audio editing solution that offers:
* **A node-based editor** where users build a workflow by connecting various audio nodes. This mode is ideal for visually designing complex audio processing pipelines.
* **A track-based editor** where users can import or record audio, visualize tracks using WaveSurfer.js, trim regions, apply fade effects, and merge tracks.

Both editing modes are integrated into a single React application, and users can easily switch between them using the provided toggle button.


## File Structure
Below is an overview of the repository’s structure:
```bash
.
├── assets/                      # Static assets (images, icons, etc.)
├── components/                  
│   ├── AudioNodes/              # Node-based editor components
│   │   ├── Controls.jsx         # Editor controls (zoom, add node, process workflow)
│   │   ├── FlowEditor.jsx       # Main React Flow editor component
│   │   ├── Header.jsx           # Header with mode toggle
│   │   ├── CustomNodes/         # Custom node implementations:
│   │       ├── AudioInputNode.jsx
│   │       ├── AudioRecordNode.jsx
│   │       ├── AudioMergeNode.jsx
│   │       ├── AudioTrimNode.jsx
│   │       ├── AudioEffectNode.jsx
│   │       ├── AudioOutputNode.jsx
│   │       └── ButtonStyle.js   # Custom styles
│   └── AudioRecorder/           # Track-based audio editor components
│       ├── AudioEditor.jsx      # Main track-based editor
│       ├── AudioTrack.jsx       # WaveSurfer-based audio track visualization & trimming
│       ├── FileInput.jsx        # Hidden file input for imports
│       ├── TopNavigation.jsx    # Top navigation bar with file and effects menus
│       ├── TrackControls.jsx    # Playback, volume, and rate controls
│       └── CustomButtons/       # Custom buttons for record, trim, export, etc.
│           ├── AudioControls.jsx
│           ├── ExportButton.jsx
│           ├── RecordButton.jsx
│           └── TrimButton.jsx
├── models/                      # Data models (e.g., AudioTrackModel.js)
├── service/                     # Service modules
│   ├── audioService.js         # API calls for uploading and merging tracks
│   └── axiosInstance.js        # Axios instance configuration
├── utils/                       # Utility functions
│   ├── audioEffects.js         # Functions to trim audio and apply fade effects
│   ├── audioUtils.js           # Functions to encode audio to WAV and convert buffers to Blobs
│   ├── ffmpegProcessor.js      # Workflow processing using FFmpeg (merging, trimming, effects)
│   └── timeUtils.js            # Utility to convert time string to seconds
├── App.jsx                      # Main application component with mode toggle
├── main.jsx                     # Application entry point
├── vercel.json                  # Vercel configuration for CORS headers
├── vite.config.js               # Vite configuration (with CORS headers)
└── package.json                 # Project metadata and dependencies
```
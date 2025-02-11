# Configuration & Setup
## App.jsx
* **App.jsx:**

   The main application component that toggles between the node-based editor and track-based editor modes.
```bash
function App() {
  const [mode, setMode] = useState('audio'); // 'audio' or 'flow'
  const toggleMode = () => setMode(prev => (prev === 'audio' ? 'flow' : 'audio'));

  return (
    <div className="bg-dark">
      {mode === 'audio' ? <AudioEditor toggleMode={toggleMode} /> : <FlowEditor toggleMode={toggleMode} />}
    </div>
  );
}
export default App;
```
## Vercel & Vite Configurations
* **vercel.json:**

   Sets custom HTTP headers to ensure proper cross-origin policies.

```bash
{
  "headers": [
    {
      "source": "/(.*)",
      "headers": [
        { "key": "Cross-Origin-Opener-Policy", "value": "same-origin" },
        { "key": "Cross-Origin-Embedder-Policy", "value": "require-corp" }
      ]
    }
  ]
}
```

* **vite.config.js:**

  Configures Vite for a React project and applies the same CORS headers for the development server.
```bash
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';

export default defineConfig({
  plugins: [react()],
  server: {
    headers: {
      'Cross-Origin-Opener-Policy': 'same-origin',
      'Cross-Origin-Embedder-Policy': 'require-corp'
    }
  }
});
```

## package.json
Contains project metadata, scripts, and dependencies:
```bash
{
  "name": "audio-editor-app",
  "private": true,
  "version": "0.0.0",
  "type": "module",
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "lint": "eslint .",
    "preview": "vite preview"
  },
  "dependencies": {
    "@ffmpeg/ffmpeg": "^0.11.0",
    "@xyflow/react": "^12.4.2",
    "axios": "^1.7.9",
    "bootstrap": "^5.3.3",
    "lucide-react": "^0.475.0",
    "react": "^19.0.0",
    "react-dom": "^19.0.0",
    "react-icons": "^5.4.0",
    "wavesurfer.js": "^7.9.0"
  },
  "devDependencies": {
    "@eslint/js": "^9.19.0",
    "@types/react": "^19.0.8",
    "@types/react-dom": "^19.0.3",
    "@vitejs/plugin-react": "^4.3.4",
    "eslint": "^9.19.0",
    "eslint-plugin-react": "^7.37.4",
    "eslint-plugin-react-hooks": "^5.1.0",
    "eslint-plugin-react-refresh": "^0.4.18",
    "globals": "^15.14.0",
    "vite": "^6.1.0"
  }
}
```
## Getting Started
**1. Clone the Repository:**
```bash
git clone https://github.com/yourusername/audio-editor-app.git
cd audio-editor-app
```
**2.Install Dependencies:**
  
  Ensure that you have [Node.js](https://nodejs.org/) installed, then run:
```bash
npm install
```
**Run the Development Server:**
```bash
npm run dev
```
**4.Open in Browser:**
  
  Visit http://localhost:3000 (or the port provided by Vite) to see the application in action.

## Dependencies
Some of the key libraries and tools used in this project include:

* **React & ReactDOM:** For building the UI.
* **React Flow (@xyflow/react):** For the node-based editor interface.
* **FFmpeg.wasm (@ffmpeg/ffmpeg):** For in-browser audio processing.
* **WaveSurfer.js:** For waveform visualization and region selection.
* **Axios:** For making HTTP requests.
* **Bootstrap:** For layout and styling.
* **Vite:** For a fast development build tool.
* **React Icons / Lucide React:** For iconography in the UI.

Refer to the ```package.json``` for the full list of dependencies.

## Usage
### Node-Based Editing Mode
* **Adding Nodes:**

  Use the bottom-center control panel to add nodes such as Input, Record, Merge, Trim, Effect, and Output.

* **Connecting Nodes:**

  Drag connection handles between nodes to establish an audio processing workflow.

* **Processing the Workflow:**

  Click the "Process Audio" button to trigger FFmpeg processing based on the configured nodes.

* **Zoom & Navigation:**

  Utilize zoom in/out buttons and the “Fit View” option to navigate the canvas.

### Track-Based Editing Mode
* **Import or Record:**

  Use the file import feature or the record button to add a track.

* **Visual Editing:**

  Tracks are visualized using WaveSurfer.js, which allows you to define a trim region by dragging/resizing.

* **Apply Effects:**

  Use the dropdown menus in the TopNavigation to apply fade in/out effects.

* **Merge & Export:**

  Merge multiple tracks using the merge functionality and export tracks via the Export button.


## Future Enhancements
* Enhanced Node Configuration:

  Expand node settings with more advanced parameters and validations.

* Real-Time Audio Processing:

  Consider implementing real-time previews while adjusting node parameters.

* Improved UI/UX:
  
  Refine styling and user interactions in both editing modes.

* Additional Audio Effects:

  Add more diverse audio effects and transitions to enrich the editing capabilities.
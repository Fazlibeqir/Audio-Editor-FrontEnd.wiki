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


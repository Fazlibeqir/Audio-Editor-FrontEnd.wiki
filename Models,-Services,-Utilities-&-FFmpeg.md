# Models
* **AudioTrackModel.js:**

  Defines the data model for an audio track. Each track has an ```id```, a ```blob``` (audio data), a ```type``` (e.g., ```"record"``` or ```"import"```), and an optional ```ref``` to the associated component.
```bash
export default class AudioTrackModel {
  constructor({ id, blob, type, ref = null }) {
    this.id = id;
    this.blob = blob;
    this.type = type;
    this.ref = ref;
  }
}
```

# Services
### audioService
* **audioService.js:**

   Provides API calls to the backend for uploading audio files and merging multiple tracks. It uses ```axiosInstance``` to handle HTTP requests.
```bash
const audioService = {
  uploadTrack: async (file) => {
    const response = await axiosInstance.post('/audio/uploadAudio', file, {
      headers: { 'Content-Type': 'multipart/form-data' },
    });
    return response;
  },
  mergeTracks: async (blobs) => {
    // Convert blobs to files if needed and append to form data.
    // ...
  },
};
export default audioService;
```
### axiosInstance
* **axiosInstance.js:**

   Configures Axios with a base URL and default headers for API requests.
```bash
import axios from 'axios';
const axiosInstance = axios.create({
  baseURL: 'https://audio-editor-backend.onrender.com',
  headers: {
    'Content-Type': 'application/json',
    'Access-Control-Allow-Origin': '*'
  },
});
export default axiosInstance;
```

# Utilities
### Audio Effects & Trimming
* **audioEffects.js:**

   Contains functions to trim an audio blob and apply fade-in/fade-out effects by manipulating audio buffers.
```bash
export async function trimAudio(blob, region, audioContext) {
  // Decode, slice, and re-encode the audio data based on region boundaries.
}
export async function applyFadeIn(blob, audioContext, fadeDuration = 1) {
  // Apply fade-in by scaling the initial samples.
}
export async function applyFadeOut(blob, audioContext, fadeDuration = 1) {
  // Apply fade-out by scaling the final samples.
}
```

### Audio Utils
* **audioUtils.js:**

    Provides helper functions to encode an AudioBuffer into WAV format and convert it into a Blob.
```bash
export const encodeWav = async (audioBuffer) => { /* ... */ };
export const bufferToBlob = async (audioBuffer, type = "audio/wav") => { /* ... */ };
```

### FFmpeg Processor
* **ffmpegProcessor.js:**

  Implements the processing workflow using FFmpeg. It handles:

   * Merging audio sources (via a merge node or single input/record node).
   * Trimming the audio if a trim node is present.
   * Applying audio effects (fade in, fade out, echo, reverb) as specified in an effect node.

```bash
export async function processWorkflow({ nodes, ffmpeg, ffmpegLoaded, timeStrToSeconds }) {
  // Validate FFmpeg state.
  // Identify merge, trim, effect, and output nodes.
  // Process merging, trimming, and applying effects sequentially.
  // Return the processed file and output node id.
}
```

### Time Utils
* **timeUtils.js:**

  Contains a helper function to convert time strings (formatted as ```hh:mm:ss```) into seconds.
```bash
export function timeStrToSeconds(timeStr) {
  const parts = timeStr.split(":").map(Number);
  return parts.length === 3 ? parts[0] * 3600 + parts[1] * 60 + parts[2] : 0;
}
```

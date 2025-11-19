# LiveKit Voice Interruption Handling Challenge

**Author:** [Your Name]  
**Branch:** feature/livekit-interrupt-handler-[yourname]

## [cite_start]Overview [cite: 3, 7]
This project enhances the LiveKit VoicePipelineAgent to intelligently distinguish between meaningful user interruptions and irrelevant filler words (e.g., "uh", "umm", "hmm"). This ensures the agent maintains a natural flow of conversation without awkward cutoffs caused by hesitation sounds.

## [cite_start]What Changed [cite: 43]
I implemented a scalable, language-agnostic interruption filtering layer that sits on top of the standard VAD/Transcription loop.

1.  **Configurable Ignored List:** Added a `IGNORED_WORDS` set containing `['uh', 'umm', 'hmm', 'haan']`.
2.  **Interruption Logic Layer:** Created a helper function `should_interrupt_agent` that evaluates incoming ASR transcriptions.
3.  **Logic Implementation:**
    * **Agent Speaking + Filler:** The system detects if the input consists *solely* of filler words. [cite_start]If so, the interruption signal is suppressed, and the agent continues speaking[cite: 16].
    * [cite_start]**Agent Speaking + Mixed/Real:** If the input contains any non-filler word (e.g., "umm stop"), the interruption is allowed[cite: 21].
    * [cite_start]**Agent Quiet:** All inputs are processed as valid speech[cite: 10].

## [cite_start]What Works [cite: 44]
* **Filler Isolation:** The agent successfully ignores "umm" and "hmm" while speaking.
* **Immediate Commands:** Commands like "Stop" or "Wait" trigger an immediate halt.
* **Mixed Sentences:** Sentences starting with fillers (e.g., "Umm, actually change that") correctly trigger an interruption.
* [cite_start]**Logging:** Distinguishes between `Interruption IGNORED` and `Interruption VALID` in console logs for debugging[cite: 28].

## Known Issues
* High latency in ASR transcription can sometimes delay the "ignore" decision slightly, depending on the STT provider speed.

## [cite_start]Steps to Test [cite: 45]
1.  **Setup Environment:** Ensure dependencies are installed:
    ```bash
    pip install -r requirements.txt
    python3 main.py start
    ```
2.  **Connect:** Join the LiveKit room using the client frontend.
3.  **Test Case A (Filler):** Wait for the agent to start a long sentence. Say "Umm" or "Hmm".
    * *Expected:* Agent continues speaking without pausing.
4.  **Test Case B (Interruption):** Wait for the agent to speak. Say "Stop".
    * *Expected:* Agent stops immediately.
5.  **Test Case C (Mixed):** Wait for the agent to speak. Say "Umm, wait".
    * *Expected:* Agent stops immediately.

## [cite_start]Environment Details [cite: 46]
* **Python Version:** 3.9+
* **LiveKit Agents SDK:** (Latest Version)
* **Dependencies:** `livekit-agents`, `livekit-plugins-openai` (or relevant STT provider).

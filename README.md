 IPL Highlight Generation System


Project Description

This project generates IPL-style cricket highlights from a full match video. It extracts key moments like sixes, fours, and wickets and compiles them into a 10-minute highlight video.


Workflow

1. Extract audio from video
2. Convert audio to text (commentary)
3. Detect key events (6, 4, wicket)
4. Generate highlight clips
5. Merge into final video


To Run

Step 1: Install dependencies

pip install -r requirements.txt


Step 2: Extract audio

python audio_extract.py


Step 3: Convert to commentary

python speech_to_text.py


Step 4: Generate events

python ipl_filter.py


Step 5: Create highlights

python ipl_highlight_generator.py

Output:

Final video:
ipl_final.mp4


Requirements

* Python 3.10+
* FFmpeg installed


 Features

* IPL-style highlights
* Team-wise segmentation
* Automatic event detection
* Video clipping and merging

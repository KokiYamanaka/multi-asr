# 

## Description 
- simple web app testing asr accuracy with two methods 
- a single mic record two person where mic placed in the middle of two 
- double mic where each mic closer to one person  

## Installation 
1. Clone 
```
https://github.com/KokiYamanaka/multi-asr-pb.git 
```
2. cd to project folder 
3. create virtual environment (mac os)
``` 
python3 -m venv venv
``` 
4. activate it 
``` 
source venv/bin/activate
```  
5. install packages 
``` 
pip install -r requirements.txt
``` 
6. run streamlit app 
``` 
streamlit run app.py
```  
 
## Usage
After starting the app 
1. Place your input files in the project folder:
   - One `.txt` file containing the ground truth transcript.
   - One `share.wav` file: a single-mic recording capturing all speakers.
   - Two `.wav` files named after the speakers (e.g., `alice.wav`, `bob.wav`): individual mic recordings closer to each person.
The app will show the basic statistics and visualization. Eventually, a table showing transcription comparison and wer.

## Sample View  
![Build](images/web-view.png) 
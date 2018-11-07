Welcome to the audio_analysis wiki!

This project will iteratively turn audio input from survey responses into transcribed text, translate the transcription if needed, and analyze the content of the output.

Version 1 
=========
* Limited to Google Cloud API
* Language support: [speech-to-text](https://cloud.google.com/speech-to-text/docs/languages) supports many more languages than [natural language](https://cloud.google.com/natural-language/docs/languages), which is used for analysis
* Accept an audio file, pass to Google API to transcribe it, pass transcription to analyze content and return transcribed text + analysis
* Google NLP techniques used: [classifyText](https://cloud.google.com/natural-language/docs/reference/rest/v1/documents/classifyText), [analyzeSentiment](https://cloud.google.com/natural-language/docs/reference/rest/v1/documents/analyzeSentiment), and [analyzeEntitySentiment](https://cloud.google.com/natural-language/docs/analyzing-entity-sentiment)
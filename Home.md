# Welcome to the HearculesAI wiki!

————————————
## Latest update - 4th October 2023

Most efficient workflow : 

- [x] Transcription sent to llm for reply 
- [x] Speech is generated in real time as the llm response is streaming parallely - elevenlabs - [ellevenlabs github api](https://github.com/elevenlabs/elevenlabs-python), [11labs, api websockets](https://docs.elevenlabs.io/api-reference/text-to-speech-websockets)(both input and output streaming), https://tts.readthedocs.io/en/dev/models/xtts.html#streaming-inference(only output streaming, check Deepspeed for xtts)
- [x] LLM response is streamed - https://gist.github.com/mortymike/70711b028311681e5f3c6511031d5d43
- [x] User speech —> transcribed to text in real time using Whisper streaming https://github.com/davabase/whisper_real_time

Note
* Use tiny STT models like Whisper-tiny - Use Faster-Whisper tiny version with quantization - https://github.com/guillaumekln/faster-whisper#installation
* Use a fast llm with streaming support 
* Use chunking and multiple threads to run a TTS on streamed text


Have to design like a frame work where whenever the user is speaking it is recording on a thread and doing real STT, then when there is no text (some threshold) we assume speaker has finished speaking, so then we send his transcription to llm which streams. A response that is spoken by TTS. So at any point if the user speaks, then the llm or tts process shall be stopped and user shall given precedence. We want to also maintain chat_history so would need a stack for that. Need to maintain threads as well. The incoming audio would be stored and shall be live transcribed as it is coming from the api. 



———————————
## Latest Update- 7th October 2023

So V1 is complete, you can talk to it at orchestrate.py

Areas to improve :
- [ ] Model loading every time in stt transcribe maybe slowing it down 
- [ ] Play around with silence threshold , phase timeout and record timeout to make it faster 
- [ ] Add threading, so when ai is speaking if I interrupt then it starts transcribing 
- [ ] Current llm used is openai, change it to langChain 
- [ ] Try coqui (but only audio output streaming)
- [ ] Experiment with voice 
- [ ] Adding RAG and tooling support 
- [ ] Try input audio streaming but send more then one chunk 
- [ ] Use gpu for stt 
- [x]  faster whisper - https://github.com/mldljyh/whisper_real_time_translation/tree/main
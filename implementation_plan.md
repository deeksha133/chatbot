# Implementation Plan - Llama-2 Tkinter Chatbot

## Goal
Build a desktop chatbot using the Llama-2-7b-Chat (GGML) model with a Tkinter-based GUI.

## Components
1. **Model Loader**: Initialize the `llama-cpp-python` library with the provided model path.
2. **GUI**: 
   - Use `customtkinter` for a modern look.
   - Scrollable chat window to display messages.
   - Input field for user queries.
   - Send button and loading indicator.
3. **Threading**: Use `threading` to run inference without blocking the UI.
4. **Message Handling**: Logic to format prompt for Llama-2-chat (using the correct template).

## Llama-2 Chat Template
```
[INST] <<SYS>>
You are a helpful assistant.
<</SYS>>
User message [/INST]
```

## Steps
1. Install dependencies (`llama-cpp-python`, `customtkinter`).
2. Create `app.py` with the GUI and model logic.
3. Implement a background thread for model generation.
4. Add visual polish (colors, padding, modern fonts).

# Project Instructions

This project is for setting up two separate local LLM architectures on one Windows gaming PC.

## Hardware
- AMD Ryzen gaming PC
- RTX 5060 Ti with 8GB VRAM
- Windows environment
- 32GB system RAM if available

## Goal
There are two separate model architectures:
1. KYC Analyst model
2. Existing chatbot model

Both must remain fully configured and available, but only one model should be actively used at a time.

## Rules
- Do not mix KYC model files, chatbot files, prompts, test data, or configs.
- Do not assume both models can remain loaded in GPU memory at the same time.
- Prefer one local model server, with separate named models and separate API routing.
- Keep all steps Windows-friendly and copy-paste ready.
- Before changing code or configs, explain what file will be changed and why.
- Keep setup simple, stable, and easy for colleagues to repeat.
- Avoid overengineering.

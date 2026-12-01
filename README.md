# Emotion-aware study assistant (SmolLM2-1.7B-Instruct)

My part: persona prompting vs LoRA fine-tuning on ESConv.

Versions: baseline, fixed persona A, adaptive persona B, LoRA fine-tuned, fine-tuned + persona B.
Test: 2 scenarios (calm, frustrated) x 2 messages x 3 seeds = 60 replies, scored by hand.

Files:
- LLM_Synchronised_Study_Aid.ipynb: training and test code (run in Google Colab, T4 GPU)
- results_final_3seeds.txt: all 60 replies and average word counts

Data: ESConv (Liu et al., 2021) is not included; download it from its original source.

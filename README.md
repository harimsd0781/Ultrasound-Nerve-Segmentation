# Ultrasound-Nerve-Segmentation
This project trains a U-Net with Monte Carlo dropout to outline nerves in ultrasound images and report its confidence. The model is then compressed for real-time use, and the project tests whether compression keeps that confidence trustworthy, using Dice, IoU and Expected Calibration Error on the Kaggle nerve dataset.

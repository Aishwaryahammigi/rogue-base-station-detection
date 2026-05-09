# Detection of Rogue Base Stations in Wireless Mobile Networks using Machine Learning

## Project Overview
This project detects fake mobile towers (Rogue Base Stations) 
in Wireless Mobile Networks using Machine Learning.

## Problem Statement
Rogue Base Stations are fake cell towers used by hackers to 
intercept mobile communications and steal sensitive data like 
OTPs and bank details.

## Solution
Trained two ML models to automatically detect rogue base 
stations using 6 signal parameters.

## Models Used
- Random Forest → 88.5% accuracy
- SVM → 93.0% accuracy

## Features Used
1. Signal Strength
2. Timing Advance
3. Frequency
4. Encryption Status
5. Location Variance
6. Handover Rate

## Technologies
- Python
- Scikit-learn
- Pandas
- NumPy
- Matplotlib
- Seaborn

## Domains Covered
- Wireless Mobile Networking
- Security in Wireless Networks
- AI/ML in Wireless Networks
- Signal Processing
- Simulation Based Project

## Results
- SVM achieved 93% accuracy
- AUC score of 0.95+
- Successfully detects rogue BS with minimal false alarms

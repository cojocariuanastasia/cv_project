# Computer Vision Project

cd e:/CV/ComputerVisionProject-main

python data_collector.py --output ./my_data --samples 100 -> to collect custom dataset

python verify_landmarks.py --dataset ./my_data2 --output ./verified2 -> to verify the gestures are found

python preprocessor.py --custom ./my_data2 --samples_per_class 500 

py trainer.py --data data/gestures_dataset.csv --model models/gesture_rf.joblib


py main.py --model models/gesture_rf.joblib --camera 0 --threshold 0.70 --window 5 --volume_cooldown 0.60 --play_pause_cooldown 2.00

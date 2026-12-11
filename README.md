
# Real-time conveyor belt counter

Counts parcels on a conveyor, estimates the speed of each parcel and of the belt,
and shows whether the belt is running or stopped.

## Plan of action

**Goal:** From a conveyor video, find three things: the number of parcels, the speed of each parcel and the speed of the belt.

**What I did**
1. I trained a small model, YOLO26n, on a public cardboard box dataset using Google Colab.
2. I tested it on a stock conveyor video from Pexels. It did badly and drew large, wrong boxes, because the video looked different from what it had learned.
3. I switched to YOLOE-26n, a small ready-made model that finds objects from text words like "parcel".
4. I used ByteTrack to give each parcel an ID, so it can be followed from frame to frame.
5. I marked four points on the belt to change pixels into centimetres.
6. A parcel is counted when it crosses a line. Its speed comes from how far it moves over time.
7. For belt speed, I tracked small details on an empty strip of the belt.

**Limits**
- I did not know the real belt size, so I assumed 120 x 60 cm. The speeds are only estimates.
- Some parcels are missed, especially when detection is weak, so the count can be wrong.
- I used a stock video and did not build my own belt.
- I did not properly test a stopped belt, a slow belt, touching parcels or changing light.

**What I would do next**
- Label frames from the real factory camera and train the small model on them.
- Measure the real belt once, so the speeds are correct.
- Record test videos with stops, touching parcels and different lighting.
- Run it on a real edge device and check the speed there.


## How it works
1. A nano detector finds parcels.
2. ByteTrack keeps an ID for each one.
3. A perspective transform converts pixels to cm.
4. A parcel is counted when it crosses a line.
5. Belt speed comes from optical flow on a strip of the belt.

## Models
| File | What it is |
|---|---|
| models/yoloe26n_parcels_demo.pt | Pretrained YOLOE-26n with text prompts. Used in the demo video. Not trained by me. |
| models/yolo26n_boxes_trained.pt | YOLO26n fine-tuned by me on cardboard boxes. |

**Finding:** the fine-tuned model produced wrong, oversized boxes on the demo footage,
so the demo uses YOLOE-26n.

Validation on the box dataset: precision 0.960, recall 0.978, mAP50 0.996, mAP50-95 0.855

These scores describe the dataset only, not the demo video.

## Demo run
- System count: 9
- Hand count: not measured
- Median belt speed: 24.3 cm/s (estimate)
- Processing: 13.9 FPS on Colab T4 GPU

Video: [demo/annotated.mp4](demo/annotated.mp4)

## Limitations
- Belt size was assumed (120 x 60 cm), so all speeds are estimates and not validated.
- Some parcels can be missed, which affects the count.
- Belt stopping, slowing and lighting changes were not tested on this footage.
- Calibration points are specific to this camera view.

## In my own words
WRITE A FEW LINES: what worked, what failed, what you would do next

## Credits and licence
- Demo footage: [Pexels, Erkan Avanoglu](https://www.pexels.com/video/packages-moving-on-a-conveyor-belt-5903898/)
- Training data: [Box detection, Ana Baltaretu](https://universe.roboflow.com/ana-baltaretu/box-detection-xciah), CC BY 4.0
- Models: Ultralytics, AGPL-3.0. Closed-source commercial use needs a different licence.
- AI tools were used to help build this project.

<!-- gallery -->
## Output video


[Open the video file](demo/annotated.mp4)

## Dataset, evaluation and run charts

### accuracy
![accuracy](results/plots/accuracy.png)

### belt states
![belt states](results/plots/belt_states.png)

### calibration
![calibration](results/plots/calibration.png)

### checkpoints
![checkpoints](results/plots/checkpoints.png)

### confidence choice
![confidence choice](results/plots/confidence_choice.png)

### count error
![count error](results/plots/count_error.png)

### dataset overview
![dataset overview](results/plots/dataset_overview.png)

### pred random
![pred random](results/plots/pred_random.png)

### pred worst
![pred worst](results/plots/pred_worst.png)

### robust examples
![robust examples](results/plots/robust_examples.png)

### robustness
![robustness](results/plots/robustness.png)

### run analysis
![run analysis](results/plots/run_analysis.png)

### samples test
![samples test](results/plots/samples_test.png)

### samples train
![samples train](results/plots/samples_train.png)

### samples valid
![samples valid](results/plots/samples_valid.png)

### speed benchmark
![speed benchmark](results/plots/speed_benchmark.png)

### test scores
![test scores](results/plots/test_scores.png)

### timeline
![timeline](results/plots/timeline.png)

## Training charts (fine-tuned YOLO26n)

### BoxF1 curve
![BoxF1 curve](results/training/BoxF1_curve.png)

### BoxPR curve
![BoxPR curve](results/training/BoxPR_curve.png)

### BoxP curve
![BoxP curve](results/training/BoxP_curve.png)

### BoxR curve
![BoxR curve](results/training/BoxR_curve.png)

### confusion matrix
![confusion matrix](results/training/confusion_matrix.png)

### confusion matrix normalized
![confusion matrix normalized](results/training/confusion_matrix_normalized.png)

### labels
![labels](results/training/labels.jpg)

### results
![results](results/training/results.png)

### train batch0
![train batch0](results/training/train_batch0.jpg)

### train batch1
![train batch1](results/training/train_batch1.jpg)

### train batch2
![train batch2](results/training/train_batch2.jpg)

### val batch0 labels
![val batch0 labels](results/training/val_batch0_labels.jpg)

### val batch0 pred
![val batch0 pred](results/training/val_batch0_pred.jpg)

### val batch1 labels
![val batch1 labels](results/training/val_batch1_labels.jpg)

### val batch1 pred
![val batch1 pred](results/training/val_batch1_pred.jpg)

### val batch2 labels
![val batch2 labels](results/training/val_batch2_labels.jpg)

### val batch2 pred
![val batch2 pred](results/training/val_batch2_pred.jpg)

## Test set charts (fine-tuned YOLO26n)

### BoxF1 curve
![BoxF1 curve](results/test/BoxF1_curve.png)

### BoxPR curve
![BoxPR curve](results/test/BoxPR_curve.png)

### BoxP curve
![BoxP curve](results/test/BoxP_curve.png)

### BoxR curve
![BoxR curve](results/test/BoxR_curve.png)

### confusion matrix
![confusion matrix](results/test/confusion_matrix.png)

### confusion matrix normalized
![confusion matrix normalized](results/test/confusion_matrix_normalized.png)

### val batch0 labels
![val batch0 labels](results/test/val_batch0_labels.jpg)

### val batch0 pred
![val batch0 pred](results/test/val_batch0_pred.jpg)

### val batch1 labels
![val batch1 labels](results/test/val_batch1_labels.jpg)

### val batch1 pred
![val batch1 pred](results/test/val_batch1_pred.jpg)

### val batch2 labels
![val batch2 labels](results/test/val_batch2_labels.jpg)

### val batch2 pred
![val batch2 pred](results/test/val_batch2_pred.jpg)

*Dataset, training, test, robustness and speed benchmark charts describe the fine-tuned YOLO26n, not the YOLOE model in the video. Sample images come from the Box detection dataset by Ana Baltaretu (CC BY 4.0).*

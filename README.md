[![MK 2040 Engineering Garage — Midnight in the wind tunnel. Open my portfolio.](garage.gif)](https://portfolio-khadir.vercel.app/)

# Mohammed Khadir Khadri JK

**AI & machine learning student** · Presidency University · Bengaluru, India

I build simulations and machine learning experiments to understand how vehicles communicate, see and make decisions.

[Portfolio](https://portfolio-khadir.vercel.app/) · [Project index](https://github.com/mohammedkhadirkhadrijk8-max/MOHAMMED-KHADIR-KHADRI-JK) · [LinkedIn](https://linkedin.com/in/mohammed-khadir-khadri-jk) · [Email](mailto:khadirkhadrijk@gmail.com)

## 01　/　Track data

### What happens at 180 km/h?

In [V2X Neural RX](https://github.com/mohammedkhadirkhadrijk8-max/v2x-neural-rx), I compared three receivers on the same 92,160 simulated transmissions using NVIDIA Sionna and PyTorch. At 180 km/h, linear interpolation made fewer errors overall. But the neural receiver decoded **418 of the 480 blocks** that linear interpolation missed.

That overlap led to my next question. Could a checksum trigger a second decoding pass before the vehicle needs to retransmit?

[Inspect the results](https://github.com/mohammedkhadirkhadrijk8-max/v2x-neural-rx/blob/main/overlap.csv) · [Open the notebook](https://colab.research.google.com/github/mohammedkhadirkhadrijk8-max/v2x-neural-rx/blob/main/V2X_paired.ipynb) · [BUILDFEST 2026 showcase](https://learnixlabs.in/projects.html?project=1f3c269b-c4b5-497a-be9e-42d6887633ae)

### Where does VGG16 get confused?

My CIFAR-10 classifier got **8,496 of 10,000 test images right** after five epochs on a Colab T4. Its most frequent mistake was calling a dog a cat. That happened for 228 of the 1,000 dog images.

**84.96% test accuracy**　·　**0.852 macro F1**　·　[Confusion matrix](https://github.com/mohammedkhadirkhadrijk8-max/CIFAR-10-image-classification-using-transfer-learning./blob/main/confusion.csv)　·　[Training log](https://github.com/mohammedkhadirkhadrijk8-max/CIFAR-10-image-classification-using-transfer-learning./blob/main/training.csv)

## 02　/　Six projects to explore

| Project | What you can try |
| --- | --- |
| [V2X Neural RX](https://github.com/mohammedkhadirkhadrijk8-max/v2x-neural-rx) | Compare receiver errors across simulated vehicle speeds. |
| [F1 Race Oracle](https://github.com/mohammedkhadirkhadrijk8-max/f1-race-oracle) | Change race conditions and compare simulated win probabilities. |
| [CIFAR-10](https://github.com/mohammedkhadirkhadrijk8-max/CIFAR-10-image-classification-using-transfer-learning./blob/main/DEEP_L12.ipynb) | Follow the transfer learning experiment from preprocessing to evaluation. |
| [ADAS Object Detection](https://github.com/mohammedkhadirkhadrijk8-max/ADAS-Object-Detection.-main) | Adjust the confidence threshold on a dashcam clip and inspect the detections. |
| [Connected Fleet](https://github.com/mohammedkhadirkhadrijk8-max/Connected-Fleet-Telematics-Predictive-Maintenance-Platform) | Trace a simulated sensor reading from the vehicle to a dashboard alert. |
| [Midnight](https://github.com/mohammedkhadirkhadrijk8-max/portfolio-khadir) | [Open the wind tunnel](https://portfolio-khadir.vercel.app/) and explore my portfolio. |

## 03　/　Tools and activity

![Python, PyTorch, OpenCV, TensorFlow, Sionna and JavaScript](tools.svg)

[![GitHub contributions from 14 December 2025 to 18 December 2026. Brighter lime means more contributions per day.](laps.svg)](https://github.com/mohammedkhadirkhadrijk8-max?tab=overview)

I’m open to internships and collaborations in machine learning, computer vision and vehicle systems.

[Get in touch](mailto:khadirkhadrijk@gmail.com)　·　[Browse all projects](https://github.com/mohammedkhadirkhadrijk8-max/MOHAMMED-KHADIR-KHADRI-JK)

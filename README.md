[![V2X Neural RX — 6G and AI for wireless communications. A vehicle exchanges signals with a roadside antenna.](v2x-cover.png)](https://github.com/mohammedkhadirkhadrijk8-max/v2x-neural-rx)

# Mohammed Khadir Khadri JK

**NVIDIA 6G Developer Program member** · B.Tech student at Presidency University Bangalore · Bengaluru, India

I build wireless simulations and computer vision models for vehicles. My current research asks whether a neural receiver can recover data that a conventional receiver misses at highway speeds.

[LinkedIn](https://www.linkedin.com/in/mohammed-khadir-khadri-jk-2a5156323/) · [Portfolio](https://portfolio-khadir.vercel.app/) · [Project index](https://github.com/mohammedkhadirkhadrijk8-max/MOHAMMED-KHADIR-KHADRI-JK) · [Email](mailto:khadirkhadrijk@gmail.com)

## [V2X Neural RX](https://github.com/mohammedkhadirkhadrijk8-max/v2x-neural-rx) · Independent research

At **180 km/h and 10 dB Eb/N₀**, a neural retry recovered **389 of 467 missed blocks** in a simulated vehicle-to-infrastructure link. I built the receiver with NVIDIA Sionna PHY and PyTorch. When the first decode fails a CRC16 checksum, the neural receiver takes a second pass over the same signal.

| Receiver | Errors in 30,720 blocks | Block error rate |
| --- | ---: | ---: |
| Conventional receiver with linear interpolation | 467 | 1.520% |
| Same receiver with a neural retry | 78 | 0.254% |

Only **1.52%** of blocks needed a retry at this setting. The next challenge is latency. A full retry took a median of **42.81 ms** on a Tesla T4, well above the 0.5 ms radio slot used as a reference.

[Read the v2 report](https://github.com/mohammedkhadirkhadrijk8-max/v2x-neural-rx/blob/main/v2/README.md) · [Run in Colab](https://colab.research.google.com/github/mohammedkhadirkhadrijk8-max/v2x-neural-rx/blob/main/v2/V2X_CRC.ipynb) · [Explore the data](https://github.com/mohammedkhadirkhadrijk8-max/v2x-neural-rx/blob/main/v2/trials.csv) · [NVIDIA Aerial Forum discussion](https://forums.developer.nvidia.com/t/sionna-phy-v2x-benchmark-at-180-km-h-would-a-crc-triggered-neural-retry-help/392642/2)

<details>
<summary>How the earlier experiment led to the retry</summary>

In the [first study](https://github.com/mohammedkhadirkhadrijk8-max/v2x-neural-rx/blob/main/V2X_paired.ipynb), the conventional receiver made fewer errors overall at 180 km/h, yet the neural receiver decoded 418 of the 480 blocks it missed. I used the transmitted bits to [measure that overlap](https://github.com/mohammedkhadirkhadrijk8-max/v2x-neural-rx/blob/main/overlap.csv). In v2, the checksum makes the retry decision without access to those bits. The two experiments used different payloads, model weights and trials.

[BUILDFEST 2026 showcase](https://learnixlabs.in/projects.html?project=1f3c269b-c4b5-497a-be9e-42d6887633ae)

</details>

## More projects

| Project | What you can explore |
| --- | --- |
| [F1 Race Oracle](https://github.com/mohammedkhadirkhadrijk8-max/f1-race-oracle) | Change race conditions and compare simulated win probabilities. |
| [CIFAR-10](https://github.com/mohammedkhadirkhadrijk8-max/CIFAR-10-image-classification-using-transfer-learning./blob/main/DEEP_L12.ipynb) | VGG16 reached **84.96%** test accuracy after five epochs. See which classes it confused in the [confusion matrix](https://github.com/mohammedkhadirkhadrijk8-max/CIFAR-10-image-classification-using-transfer-learning./blob/main/confusion.csv). |
| [ADAS Object Detection](https://github.com/mohammedkhadirkhadrijk8-max/ADAS-Object-Detection.-main) | Adjust the confidence threshold on a dashcam clip and inspect the detections. |
| [Connected Fleet](https://github.com/mohammedkhadirkhadrijk8-max/Connected-Fleet-Telematics-Predictive-Maintenance-Platform) | Trace a simulated sensor reading from the vehicle to a dashboard alert. |
| [Midnight](https://github.com/mohammedkhadirkhadrijk8-max/portfolio-khadir) | [Open the wind tunnel](https://portfolio-khadir.vercel.app/) and explore my portfolio. |

## Tools and collaboration

**Wireless and machine learning** · Python, PyTorch, NVIDIA Sionna PHY, TensorFlow, OpenCV

I’m open to internships and research collaborations in AI-RAN, low-latency inference, computer vision and vehicle systems. [Get in touch](mailto:khadirkhadrijk@gmail.com).

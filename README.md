<p align="center">
  <a href="https://play.google.com/store/apps/dev?id=7086930298279250852" target="_blank">
    <img alt="KBY-AI: face recognition, liveness detection, and ID verification SDKs" src="https://github-production-user-asset-6210df.s3.amazonaws.com/125717930/246971879-8ce757c3-90dc-438d-807f-3f3d29ddc064.png" width=500/>
  </a>  
</p>

# License Plate Recognition (ALPR/ANPR) Server SDK for Linux and Docker

This repository demonstrates the KBY-AI automatic license plate recognition (ALPR/ANPR) server SDK for Linux, packaged as a Docker image. It uses deep learning to detect license plates and returns each plate number and its coordinates in real time through a REST API.

The SDK can be customized to meet your specific requirements.

## Quick Start

Pull and run the prebuilt Docker image:

```bash
sudo docker pull kbyai/license-plate-recognition:latest
sudo docker run -v ./license.txt:/home/openvino/kby-ai-alpr/license.txt -p 8081:8080 -p 9001:9000 kbyai/license-plate-recognition:latest
```

## Resources

- 🆔 **ID Document Liveness Detection (Linux):** [Try Here](https://web.kby-ai.com)   <span><img src="https://github.com/kby-ai/.github/assets/125717930/bcf351c5-8b7a-496e-a8f9-c236eb8ad59e" alt="badge" width="36" height="20"></span>
- 🤗 **Hugging Face:** [Visit Here](https://huggingface.co/kby-ai)  
- 📚 **Products & Resources:** [Browse Here](https://github.com/kby-ai/Product)  
- 🛟 **Help Center:** [Read Here](https://docs.kby-ai.com)  
- 💼 **KYC Verification Demo (Android):** [Check It Out](https://github.com/kby-ai/KYC-Verification-Demo-Android)  
- 🙋‍♀️ **Docker Hub:** [Explore Here](https://hub.docker.com/r/kbyai/license-plate-recognition)  

## NIST FRTE Evaluation

KBY-AI's face recognition algorithm is ranked among the top performers in the NIST Face Recognition Technology Evaluation (FRTE) 1:1, formerly known as FRVT. See the [NIST FRTE 1:1 report](https://pages.nist.gov/frvt/html/frvt11.html).

![KBY-AI results in the NIST FRTE 1:1 evaluation, 2024-12-20](https://github.com/user-attachments/assets/16b4cee2-3a91-453f-94e0-9e81262393d7)

### License Plate Recognition SDK Repositories

  | No.      | Repository | SDK Details | Status |
  |------------------|------------------|------------------|------------------|
  | ➡️        | <b>[LPR - Linux](https://github.com/kby-ai/Automatic-License-Plate-Recognition-Docker)</b>    | <b>License Plate Recognition Linux SDK</b> | <b>Available</b> |
  | 2        | [LPR - Docker](https://hub.docker.com/r/kbyai/license-plate-recognition)    | License Plate Recognition Docker Image | Available |
  | 3        | [LPR - Flutter](https://github.com/kby-ai/Automatic-License-Plate-Recognition-Flutter)    | License Plate Recognition Flutter SDK | Available |
  | 4        | [LPR - C#](https://github.com/kby-ai/Automatic-License-Plate-Recognition-CSharp-.NET)    | License Plate Recognition C# SDK | Available |
  | 5        | [LPR - Android](https://github.com/kby-ai/Automatic-License-Plate-Recognition-Android)    | License Plate Recognition Android SDK | Available |
  | 6        | [LPR - iOS](https://github.com/kby-ai/Automatic-License-Plate-Recognition-iOS)    | License Plate Recognition iOS SDK | Available |

> Explore more KBY-AI SDKs in the [KBY-AI product catalog](https://github.com/kby-ai/Product).

## Try the API

### Online Demo

Try the KBY-AI ALPR SDK in the [online demo](https://web.kby-ai.com/).
> Select the **ALPR/ANPR** tab for this SDK.
  ![License plate recognition server example](https://github.com/user-attachments/assets/3e63c286-f3d6-4bf4-80b7-22139eaec003)

### Gradio Demo

To try the Gradio demo included in the Docker image, open [http://127.0.0.1:9001](http://127.0.0.1:9001) or [http://localhost:9001](http://localhost:9001).
![License plate recognition server example](https://github.com/user-attachments/assets/1acb8e19-4465-4e39-9529-9cd61cb04b8f)

### Postman

  You can test the API with Postman using these endpoints:
  - Image file: send a `POST` request to [http://127.0.0.1:8081/alpr](http://127.0.0.1:8081/alpr).
  - Base64-encoded image: send a `POST` request to [http://127.0.0.1:8081/alpr_base64](http://127.0.0.1:8081/alpr_base64).
  ![License plate recognition server example](https://github.com/user-attachments/assets/ad162193-f01b-4b85-b291-24ad9523252d)

## SDK License

This SDK requires a license for each machine it runs on.

This code shows how to activate the SDK with your license key:

https://github.com/kby-ai/Automatic-License-Plate-Recognition-Docker/blob/06a13d653646b9b123e5d164c18af9ae13351d53/app.py#L17-L28

To request a license, send us the machine code returned by the `getMachineCode` function:

🧙 **Email:** [contact@kby-ai.com](mailto:contact@kby-ai.com)</br>
🧙 **Telegram:** [@kbyaisupport](https://t.me/kbyaisupport)</br>
🧙 **WhatsApp:** [+1 (334) 840-2323](https://wa.me/+13348402323)</br>
🧙 **Discord:** [KBY-AI Community](https://discord.gg/dRQgmnEDR)</br>

## How to Run

### 1. System Requirements

  - CPU: 2 cores or more (Recommended: 2 cores)
  - RAM: 4 GB or more (Recommended: 8 GB)
  - HDD: 4 GB or more (Recommended: 8 GB)
  - OS: Ubuntu 20.04 or later
  - Dependencies: OpenVINO™ Runtime 2022.3

### 2. Setup and Test

  - Clone the repository:
    ```bash
    git clone https://github.com/kby-ai/Automatic-License-Plate-Recognition-Docker.git
    ```
    ```bash
    cd Automatic-License-Plate-Recognition-Docker
    ```
  - Build the Docker image:
    ```bash
    sudo docker build --pull --rm -f Dockerfile -t kby-ai-alpr:latest .
    ```
  - Get the machine code:
    ```
    sudo docker run -e LICENSE="xxxxx" kby-ai-alpr:latest
    ```
  - Send us the machine code to receive your license key.
    ![License plate recognition server example](https://github.com/user-attachments/assets/73861421-4ce8-4d01-a5df-73c14eb0626f)
  - Replace the contents of `license.txt` with the license key you received from KBY-AI.
  - Run the Docker container:
    ```bash
    sudo docker run -v ./license.txt:/home/openvino/kby-ai-alpr/license.txt -p 8081:8080 -p 9001:9000 kby-ai-alpr
    ```    
   ![License plate recognition server example](https://github.com/user-attachments/assets/cb2806e0-93be-4b0a-be9f-713559b89d35)

  - Test the API with Postman using these endpoints:
    Image file: send a `POST` request to `http://{xx.xx.xx.xx}:8081/alpr`.  
    Base64-encoded image: send a `POST` request to `http://{xx.xx.xx.xx}:8081/alpr_base64`.

## About SDK

### 1. Initializing the SDK

- Import the SDK Python module
  ```python
  from alprsdk import initSDK, getLicensePlate, getMachineCode, freeLicenseResults, setActivation
  ```
- Get the machine code and use it to request a license
  ```python
  machineCode = getMachineCode()
  print("\nmachineCode: ", machineCode.decode('utf-8'))
  ```
- Activate the SDK with the license key
  ```python
  ret = setActivation(license.encode('utf-8'))
  print("\nactivation: ", ret)
  ```
- Initialize the SDK
  ```python
  ret = initSDK()
  ```
  When `ret` is `0`, the SDK is ready to use.

### 2. APIs

  - Get License Plate Numbers and Coordinates

    A single function returns each license plate number and its coordinates (x, y, width, height).  
    Example:
    ```python
    recog_array = (c_int * 1024)()  # Assuming a maximum of 256 rectangles
    license_plate_ptr = POINTER(c_char_p)()
    cnt = getLicensePlate(img_byte, len(img_byte), byref(license_plate_ptr), recog_array)
    ```
    * `recog_array`: plate coordinates (`x`, `y`, `width`, `height`).
    * `img_byte`: image data in binary format.
    * `license_plate_ptr`: pointer to the license plate numbers.
  - Read the Results
    Read the results returned by the SDK as follows:
    ```python    
    license_plate = [license_plate_ptr[i].decode('utf-8') for i in range(cnt)]
    rectangles = [
    (recog_array[i * 4], recog_array[i * 4 + 1], recog_array[i * 4 + 2], recog_array[i * 4 + 3])
    for i in range(cnt)]

    freeLicenseResults(license_plate_ptr, cnt)
    
    print("number: ", cnt, rectangles, license_plate)
    ```
    * `cnt`: the number of detected license plates.
    * `rectangles`: a list of plate coordinates.
    * `license_plate`: a list of license plate numbers.
  - Free the Memory
    ```python
    freeLicenseResults(license_plate_ptr, cnt)
    ```

## Performance Video

Watch the [demo video on YouTube](https://www.youtube.com/watch?v=sLBYxgMdXlA) to see it in action.

[![License plate recognition server demo video](https://img.youtube.com/vi/sLBYxgMdXlA/0.jpg)](https://www.youtube.com/watch?v=sLBYxgMdXlA)

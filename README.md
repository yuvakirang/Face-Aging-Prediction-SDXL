<p align="center">
  <img src="assets/face-aging-banner.png" alt="Face Aging Prediction using Stable Diffusion XL" width="100%">
</p>

## Face Aging Prediction using Stable Diffusion XL

An AI-powered face aging application that uses a pretrained Stable Diffusion XL model to generate age-progressed versions of a facial image.

The project explores image-to-image generation and prompt engineering to visualize adult facial appearance at different age stages: **25, 45, and 65 years**.

<p align="center">
  <strong>Pretrained Generative AI | Stable Diffusion XL | Python | Google Colab</strong>
</p>

---

## Project Overview

Face Aging Prediction using Stable Diffusion XL is a Generative AI project that transforms an input facial photograph into age-progressed facial images.

The application uses the pretrained `stabilityai/stable-diffusion-xl-base-1.0` model through the `StableDiffusionXLImg2ImgPipeline` provided by Hugging Face Diffusers.

Instead of training a model from scratch, the project uses the capabilities of a pretrained diffusion model, image-to-image generation, and carefully designed text prompts to produce different adult age appearances.

The implementation is developed and executed in **Google Colab**, with GPU acceleration recommended for faster image generation.

## Project Objectives

- Explore the use of Generative AI for facial age progression.
- Use a pretrained Stable Diffusion XL model for image-to-image generation.
- Generate age-progressed facial images for adult age groups.
- Apply prompt engineering and negative prompting to guide image generation.
- Understand how diffusion models can transform input images while retaining visual characteristics.
- Provide an accessible implementation using Google Colab.

## Key Features

- **AI-Based Age Progression:** Uses a pretrained Stable Diffusion XL model to generate age-progressed facial images.
- **Multiple Age Outputs:** Generates images representing ages 25, 45, and 65.
- **Image-to-Image Generation:** Uses an input photograph as the starting point for image generation.
- **Prompt Engineering:** Uses age-specific prompts to guide the generated appearance.
- **Negative Prompting:** Helps discourage unwanted visual characteristics such as cartoon-like appearances, blurry images, and distorted faces.
- **GPU Acceleration:** Supports GPU execution through Google Colab.
- **Pretrained Model:** Uses Stable Diffusion XL without additional model training.

## Project Results

The following image shows the age progression results generated using Stable Diffusion XL.

<p align="center">
  <img src="assets/age-progression-results.png" alt="Face Aging Prediction Results - Original, Age 25, Age 45 and Age 65" width="100%">
</p>

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| Google Colab | Development and execution environment |
| PyTorch | Deep learning framework |
| Stable Diffusion XL | Pretrained image generation model |
| Hugging Face Diffusers | Diffusion pipeline implementation |
| Hugging Face Model Hub | Pretrained model access |
| PIL (Pillow) | Image loading and processing |
| Prompt Engineering | Guiding age-specific image generation |
| GPU / CUDA | Accelerating image generation |

## Model Details

The project uses the following pretrained model:

**Model:** `stabilityai/stable-diffusion-xl-base-1.0`

**Pipeline:** `StableDiffusionXLImg2ImgPipeline`

The model is loaded using the Hugging Face Diffusers library.

The image-to-image pipeline takes an input image and a text prompt, then generates a modified image guided by both.

No custom model training or dataset preparation is performed in this project.

### Generation Configuration

| Parameter | Value |
|---|---|
| Pretrained Model | Stable Diffusion XL Base 1.0 |
| Pipeline | StableDiffusionXLImg2ImgPipeline |
| Input Image Size | 768 × 768 |
| Image Strength | 0.65 |
| Guidance Scale | 6.5 |
| Inference Steps | 30 |
| Target Age Groups | 25, 45, 65 |
| Recommended Environment | Google Colab GPU |

These settings guide the image generation process and may be adjusted for experimentation.

## Project Workflow

1. **Upload Input Image:** Provide a facial photograph as the input.
2. **Image Preprocessing:** Load and resize the input image to 768 × 768 pixels.
3. **Load Pretrained Model:** Initialize the Stable Diffusion XL image-to-image pipeline.
4. **Prepare Age Prompts:** Create age-specific prompts for 25, 45, and 65 years.
5. **Apply Negative Prompting:** Provide negative prompts to discourage unwanted image characteristics.
6. **Generate Images:** Pass the input image and prompts to the diffusion pipeline.
7. **Display Results:** View the generated age-progressed images.

### Workflow Diagram

```text
        Input Facial Image
                 |
                 v
        Image Preprocessing
           (768 x 768)
                 |
                 v
       Load Pretrained SDXL
                 |
                 v
        Prepare Age Prompts
                 |
       +---------+---------+
       |         |         |
       v         v         v
    Age 25    Age 45    Age 65
       |         |         |
       v         v         v
    Image-to-Image Generation
       |         |         |
       +---------+---------+
                 |
                 v
       Generated Age Images
```

## Project Structure

The repository contains the Google Colab notebook, project images, and Python dependency list.

```text
Face-Aging-Prediction-SDXL/
│
├── assets/
│   ├── face-aging-banner.png
│   └── age-progression-results.png
│
├── Face Aging Prediction Notebook.ipynb
├── requirements.txt
└── README.md
```

- `assets/` – Contains the project banner and generated age progression results.
- `Face Aging Prediction Notebook.ipynb` – Contains the implementation and execution workflow.
- `requirements.txt` – Lists the Python dependencies required by the project.
- `README.md` – Project documentation.

## Getting Started

### Prerequisites

- A Google account.
- Access to Google Colab.
- Internet connection to download the pretrained model.
- A facial image for experimentation.
- GPU runtime recommended for faster generation.

### Install Dependencies

To install the required Python packages, download or clone the repository and run:

```bash
pip install -r requirements.txt
```

**Note:** If you are using Google Colab, execute the notebook's setup cells to install any required packages. The notebook may already contain its own installation commands.

### Run Using Google Colab

**Step 1: Clone or download the repository**

Open the GitHub repository:

https://github.com/yuvakirang/Face-Aging-Prediction-SDXL

**Step 2: Open the notebook**

Open `Face Aging Prediction Notebook.ipynb` using Google Colab.

You can also open Google Colab and upload the downloaded `.ipynb` file.

**Step 3: Enable GPU Runtime**

In Google Colab:

1. Open the Runtime menu.
2. Select Change runtime type.
3. Choose GPU as the hardware accelerator.
4. Save the configuration.

GPU availability depends on the current Google Colab account and resource availability.

**Step 4: Execute the Notebook**

Run the notebook cells sequentially.

The notebook will install or import the required libraries, load the pretrained model, process the input image, and generate the age-progressed outputs.

**Step 5: Provide an Input Image**

Upload a suitable facial photograph when prompted by the notebook.

**Step 6: Generate Age Progression**

Execute the generation cells to produce the adult age outputs:

- Age 25
- Age 45
- Age 65

**Step 7: View the Results**

Display and compare the generated images.

## Hardware Requirements

| Component | Recommendation |
|---|---|
| Environment | Google Colab |
| GPU | NVIDIA GPU recommended |
| RAM | 15 GB or more recommended |
| Storage | Sufficient space for pretrained model files |
| Internet | Required for model download |

### GPU and CPU Execution

GPU acceleration is recommended because Stable Diffusion XL is computationally intensive.

The project can also be explored on CPU-compatible environments, but image generation may take significantly longer and require substantial system memory.

For users without a suitable local GPU, Google Colab GPU runtime is a convenient option.

## Limitations

- Generated images are AI-created visual approximations, not scientifically accurate predictions of future appearance.
- Results can vary depending on the input image, prompts, and generation settings.
- Facial identity and fine details may not remain perfectly consistent across generated outputs.
- Lighting, image quality, facial expressions, and input preprocessing can influence the results.
- The project focuses on adult age progression at 25, 45, and 65 years.
- Generation performance depends on available hardware and memory.

## Responsible Use

This project is intended for educational, research, and creative experimentation with Generative AI.

- Use facial images only with appropriate permission.
- Do not present generated images as authentic photographs or verified predictions of a person's future appearance.
- Be aware that generated images may introduce visual inaccuracies or unintended changes.
- Respect personal privacy and applicable laws when processing photographs.

## Future Enhancements

Potential improvements include:

- Developing a user-friendly web interface.
- Adding more configurable age ranges.
- Improving prompt design for more consistent age progression.
- Exploring different image generation settings.
- Adding image comparison and download functionality.
- Evaluating different pretrained image generation models.

These are possible future improvements and are not claimed as implemented features.

## Author

**Yuva Kiran**

MCA Graduate | Python Developer | Full-Stack Developer | Generative AI Enthusiast

- GitHub: https://github.com/yuvakirang

## Repository

Source code and notebook:

https://github.com/yuvakirang/Face-Aging-Prediction-SDXL

---

⭐ If you find this project interesting, consider giving the repository a star!

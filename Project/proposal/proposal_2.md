# Digital Image Processing - Project Proposal (2)
- **Student Name:** Yosef Goren
- **ID:** 211515606
- **Email:** yosefgoren@campus.technion.ac.il

---

# Image Colorization: Failure Attribution

## Motivation
Many deep-learning solutions achieve very impressive performance in image colorization. Still, even the SoTA models often provide colorizations that differ from the original (though they may be consistent).
In some cases this is a hopeless task as the information regarding the original color was truly lost in the de-colorization process; but in other cases - the original color might still be inferred due to subtle semantic cues (e.g. a British double-decker bus is red).

## Idea
It is therefore interesting to ask:

**Q1: Which visual cues dictated the incorrect colorization of the model to a specific region in the image?**

Perhaps approximating the answer is a reasonable task;
After selecting the desired output image patch, it would be easy to define a loss that applies only to the hue d of this patch.
With the loss defined, we could proceed to compute the gradient of the input image, through the model (constant) as it leads to our loss value.

## Baseline paper
We consider the paper:

**P1: Palette: Image-to-Image Diffusion Models (2022).**

It provides a single diffusion-model solution for several image improvement tasks:

* Image colorization
* Inpainting
* Uncropping
* Super-resolution (JPEG restoration)

It boasts quite impressive results, even when disregarding the broadness of its capabilities; claiming SoTA performance in image colorization at the time of publishing.

The paper describes a U-net network architecture, multi-task training as well as an intricate methodology for evaluating the model's performance.

While the official implementation of the paper was not found (despite the claim at the end of the ABSTRACT); there is widely used [unofficial implementation on github](https://github.com/Janspiry/Palette-Image-to-Image-Diffusion-Models).

## Project Suggestion
In addition to surveying **P1** as required by the assignment, the project will examine the performance on the task of colorization, and attempt to answer **Q1** in particular.

The process may be summarized as follows:

1. Take a pre-trained model that is consistent with the paper's implementation in the found repo.
2. Reproduce the results of the original paper (or somewhat inferior ones depending on the available pre-trained models and hardware).
3. Formalize a technique for defining a colorization loss of a specific element and a method for extracting its gradient.
4. Experiment by applying the said technique to the results of the model on images; this will result in images that represent the gradient.
5. Visually inspect the gradient images and attempt to draw interesting conclusions.
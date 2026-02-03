# Digital Image Processing w25-26 - Project Proposal (2)
- **Student Name:** Yosef Goren
- **ID:** 211515606
- **Email:** yosefgoren@campus.technion.ac.il

---

# Image Colorization: Failure Attribution

## Motivation
Many deep-learning solutions achive very impressive performance in image colorization, but even the SOTA models often provide colorization that are consistent but still do not have the same colors assigned as in the original.
In some cases this is a hopeless task as the information regarding the original color was truely lost in the de-colorization process; but in other cases - the original color might still be infered due to subtle semantic cues (e.g. a red british double-decker bus).

## Idea
It is therefore interesting to ask:
**Q1: Which visual cues dictated the incorrect colorization of the model to a specific region in the image?**

While this question might sound quite abstract, it's possible that providing a deacent approximation to it's answer is not too hard.
After selecting the desigered output image patch, it would be easy to define a loss that applies only to the hue missmatch of this patch.
With the loss define, we could proceed to compute the gradient of the input image, through the model (constant) as it leads to our loss value.

## Baseline paper
We consider the paper:

**P1: Palette: Image-to-Image Diffusion Models (2022).**

It provides a single diffusion-model solution for several image improvement tasks:
* Image colorization
* Inpainting
* Uncroping
* Super resolution (JPEG restoration)

It boasts quite impressive results, even when disregarding the broadness of it's capabilities; claiming SoTA performance in image colorization at the time of publishing.

The paper describes a U-net network architecture, multi-task training as well as an intricate methodology for evaluating the model's performance.

While the official implementation of the paper was not found (despite the claim at the end of the ABSTRACT); there is widely used [unofficial implementation](https://github.com/Janspiry/Palette-Image-to-Image-Diffusion-Models) of it on github.

## Project Suggestion
In addition to survaying **P1** as required by the assignment, the project will examine the performance on the task of colorization, and attempt to answer **Q1** in particular.

The process may be summerized as follows:
1. Take a pre-trained model that is consistent with the paper's implementation in the found repo.
2. Reproduce the results of the original paper (or somewhat infirior ones depending on the available pre-trained models and hardware).
3. Formalize a technique for defining a colorization loss of specific element and a method for extracting it's gradient.
4. Experiment by applying the said technique to the results of the model on images; this will result in images that represent the gradient.
5. Visually inspect the gradient images and attempt to draw interesting conclusions.
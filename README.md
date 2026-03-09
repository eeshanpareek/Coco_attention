# Coco_attention
 Recent research (2020–2025) has quantitatively compared human gaze signals with
neural attention across vision transformers, saliency models, and multimodal systems
such as Visual Question Answering (VQA). These studies employ alignment metrics
including Normalized Scanpath Saliency (NSS), Area Under the Curve (AUC), Corre
lation Coefficient (CC), Jensen–Shannon divergence, Spearman correlation, and Earth
Mover’s Distance (EMD). While alignment has been linked to task accuracy in VQA
and gaze-supervised training has improved multimodal reasoning, the relationship be
tween attention misalignment and structured caption generation failures remains un
derexplored. This project investigates whether captioning errors—such as hallucina
tions, omissions, and relational mistakes—are systematically associated with reduced
alignment between human gaze and model attention in pretrained Vision–Language
Models (VLMs). Using MS COCO images paired with SALICON saliency maps, at
tention maps extracted from a pretrained BLIP model are quantitatively compared to
human gaze distributions. By statistically contrasting alignment scores for correct and
erroneous captions, this study proposes a cognitively grounded diagnostic framework
for evaluating reliability in generative vision–language systems.

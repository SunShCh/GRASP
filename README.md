# GRASP
GRASP: Generalization Error Reduction via Adaptive Style Quantization for Histopathology
---
In computational pathology, detecting microsatellite instability in cancers serves as a molecular fingerprint that informs clinical decision‑making by identifying patients with distinct prognoses or therapy responses. However, variations in staining protocols, scanners, and tissue preparation introduce domain noise that hinders the generalization of deep learning models to unseen datasets. While style‑transfer based data augmentation has shown promise in enhancing domain invariance, its ability to improve generalization remains limited due to a fundamental dilemma: mild perturbations yield limited benefit, while strong ones may generate unrealistic hues or artifacts that obscure diagnostically relevant structures.
We propose GRASP (Generalization‑error Reduction via Adaptive Style‑quantization for histoPathology), a style-complexity adaptation framework that enables more expressive and controllable augmentation representations by addressing the challenge of selecting augmentation strength.
In the first stage, diverse staining variations are generated through multi‑modality local augmentation to expose the model to broad domain shifts. In the second stage, an adaptive vector‑quantization module dynamically adjusts the bottleneck tightness to effectively absorb and regulate the influence of style variation. 
This design allows for control over both training error and the generalization gap.
Extensive experiments show that GRASP achieves superior manipulation fidelity, representation efficiency, and downstream task accuracy in genetic subtype classification.
---
Under Construction

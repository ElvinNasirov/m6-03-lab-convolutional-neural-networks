# AGENTS.md

## Goal

Complete this CNN fundamentals lab quickly and correctly.

Required submission file:

- m6-03-convolutional-neural-networks.ipynb

The notebook must run top-to-bottom without errors.

## Lab requirements

The notebook must include:

1. Task 1 — Convolution Mechanics: Filters and Shapes
   - Load one CIFAR-10 image.
   - Convert it to a tensor with shape (1, 3, 32, 32).
   - Create three handcrafted 3x3 filters:
     - vertical edge detector
     - horizontal edge detector
     - blur filter
   - Apply each filter using nn.Conv2d(3, 1, kernel_size=3, padding=1).
   - Visualize original + three filtered outputs in a 1x4 subplot.
   - Add markdown interpretation.
   - Build TinyCNN with conv1, pool1, conv2, pool2.
   - Pass dummy input x = torch.randn(8, 3, 32, 32) through each layer.
   - Print shapes after each step.
   - Add a markdown shape table.

2. Task 2 — Train a Small CNN on CIFAR-10
   - Define the CNN exactly as specified:
     - Block 1:
       Conv2d(3, 32, k=3, p=1) -> BatchNorm2d(32) -> ReLU ->
       Conv2d(32, 32, k=3, p=1) -> BatchNorm2d(32) -> ReLU ->
       MaxPool2d(2)
     - Block 2:
       Conv2d(32, 64, k=3, p=1) -> BatchNorm2d(64) -> ReLU ->
       Conv2d(64, 64, k=3, p=1) -> BatchNorm2d(64) -> ReLU ->
       MaxPool2d(2)
     - Classifier:
       Flatten -> Linear(64*8*8, 256) -> ReLU -> Dropout(0.3) -> Linear(256, 10)
   - Compute and report parameter count.
   - Train for 15 epochs.
   - Use Adam(lr=1e-3) and CrossEntropyLoss.
   - Use batch size 128.
   - Track train/validation loss and accuracy.
   - Plot curves.
   - Add markdown interpretation.

3. Task 3 — Data Augmentation
   - Use augmented training transform:
     RandomCrop(32, padding=4)
     RandomHorizontalFlip()
     ColorJitter(brightness=0.1, contrast=0.1)
     ToTensor()
     Normalize(mean=[0.5]*3, std=[0.5]*3)
   - Keep validation transform plain.
   - Retrain the same CNN for 15 epochs.
   - Compare baseline vs augmentation:
     - best validation accuracy
     - train/validation gap
   - Add results table.
   - Add markdown interpretation.

## Notebook style

- Use clear markdown headings.
- Use code cells that run in order.
- Keep code simple and readable.
- Use fixed random seed: torch.manual_seed(42).
- Use device = "cuda" if available else "cpu".
- Do not use hardcoded local paths.
- Do not overengineer.
- Add short markdown reflection after each task.
- Final cell should include a checklist confirming completion.

## Runtime note

Training CIFAR-10 twice for 15 epochs may take time on CPU. Keep the implementation correct and simple.

## Explanation style

Notebook markdown should be in English.
Code comments can be in English.
When explaining to the student in chat, use Russian.
# Computer Vision
**Persona:** Dr. Rd. Rohmat Saedudin, S.T., M.T.
**Mata Kuliah:** Kecerdasan Artifisial untuk Sains Data
**Code:** 01104
**SKS:** 3
**Semester:** 4
**Date:** 2025-12-20
**Level:** Intermediate
**Keywords:** computer vision, image classification, object detection, image segmentation, opencv, cnn, yolo

---

## 1. Pendahuluan

```
COMPUTER VISION

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  APA ITU COMPUTER VISION?                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "A field of AI that enables computers to INTERPRET and        │   │
│  │   UNDERSTAND visual information from images and videos"        │   │
│  │                                                                  │   │
│  │  ┌────────────────────────────────────────────────────────────┐│   │
│  │  │                                                            ││   │
│  │  │   📷 IMAGE                    COMPUTER                     ││   │
│  │  │   ┌─────────┐                ┌───────────────────┐        ││   │
│  │  │   │         │                │                   │        ││   │
│  │  │   │  🐱     │  ──► CV ──►   │  Class: Cat       │        ││   │
│  │  │   │         │                │  Confidence: 98%  │        ││   │
│  │  │   └─────────┘                └───────────────────┘        ││   │
│  │  │                                                            ││   │
│  │  └────────────────────────────────────────────────────────────┘│   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  COMPUTER VISION APPLICATIONS:                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  • Autonomous Vehicles (Tesla, Waymo)                         │   │
│  │  • Facial Recognition (Face ID, Security)                     │   │
│  │  • Medical Imaging (X-ray, CT scan analysis)                  │   │
│  │  • Quality Control (Manufacturing defects)                    │   │
│  │  • Surveillance & Security                                     │   │
│  │  • Augmented Reality (AR filters)                             │   │
│  │  • OCR (Optical Character Recognition)                        │   │
│  │  • Agriculture (Crop monitoring)                               │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  TUJUAN PEMBELAJARAN:                                                   │
│  • Memahami konsep dasar image processing                             │
│  • Menguasai Image Classification dengan CNN                          │
│  • Memahami Object Detection (YOLO, R-CNN)                            │
│  • Mengenal Image Segmentation                                        │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Image Fundamentals

```
IMAGE FUNDAMENTALS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DIGITAL IMAGE:                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  An image is a 2D/3D array of PIXEL values                    │   │
│  │                                                                  │   │
│  │  GRAYSCALE IMAGE (2D):                                         │   │
│  │  ┌─────────────────────────────────────────┐                   │   │
│  │  │  0   50  100  150  200  250            │ ← Pixel values    │   │
│  │  │  ┌───┬───┬───┬───┬───┬───┐             │   (0-255)        │   │
│  │  │  │░░░│▒▒▒│▓▓▓│███│███│███│             │                   │   │
│  │  │  ├───┼───┼───┼───┼───┼───┤             │                   │   │
│  │  │  │░░░│▒▒▒│▓▓▓│███│███│███│    Height   │                   │   │
│  │  │  ├───┼───┼───┼───┼───┼───┤             │                   │   │
│  │  │  │░░░│▒▒▒│▓▓▓│███│███│███│             │                   │   │
│  │  │  └───┴───┴───┴───┴───┴───┘             │                   │   │
│  │  │         Width                          │                   │   │
│  │  │                                         │                   │   │
│  │  │  Shape: (Height, Width)                │                   │   │
│  │  └─────────────────────────────────────────┘                   │   │
│  │                                                                  │   │
│  │  COLOR IMAGE (3D - RGB):                                       │   │
│  │  ┌─────────────────────────────────────────┐                   │   │
│  │  │                                         │                   │   │
│  │  │   ┌─────────────┐  R (Red)             │                   │   │
│  │  │   │  ┌─────────────┐  G (Green)        │                   │   │
│  │  │   │  │  ┌─────────────┐  B (Blue)      │                   │   │
│  │  │   │  │  │             │                │                   │   │
│  │  │   │  │  │             │                │                   │   │
│  │  │   └──│  │             │                │                   │   │
│  │  │      └──│             │                │                   │   │
│  │  │         └─────────────┘                │                   │   │
│  │  │                                         │                   │   │
│  │  │  Shape: (Height, Width, 3)             │                   │   │
│  │  │  Each pixel: [R, G, B] values (0-255) │                   │   │
│  │  └─────────────────────────────────────────┘                   │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  PYTHON - LOADING IMAGES:                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  import cv2                                                    │   │
│  │  import matplotlib.pyplot as plt                              │   │
│  │  from PIL import Image                                        │   │
│  │  import numpy as np                                            │   │
│  │                                                                  │   │
│  │  # Using OpenCV                                                │   │
│  │  img_cv = cv2.imread('image.jpg')       # BGR format         │   │
│  │  img_rgb = cv2.cvtColor(img_cv, cv2.COLOR_BGR2RGB)           │   │
│  │                                                                  │   │
│  │  # Using PIL                                                   │   │
│  │  img_pil = Image.open('image.jpg')                           │   │
│  │  img_array = np.array(img_pil)          # RGB format         │   │
│  │                                                                  │   │
│  │  # Image properties                                            │   │
│  │  print(f"Shape: {img_array.shape}")     # (H, W, 3)          │   │
│  │  print(f"Type: {img_array.dtype}")      # uint8              │   │
│  │  print(f"Range: {img_array.min()}-{img_array.max()}")        │   │
│  │                                                                  │   │
│  │  # Display image                                               │   │
│  │  plt.imshow(img_array)                                        │   │
│  │  plt.axis('off')                                              │   │
│  │  plt.show()                                                    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Image Preprocessing

```
IMAGE PREPROCESSING

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  COMMON PREPROCESSING OPERATIONS:                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. RESIZING                                                    │   │
│  │     ┌────────────────────────────────────────┐                 │   │
│  │     │                                        │                 │   │
│  │     │  ┌──────────┐      ┌────────┐         │                 │   │
│  │     │  │          │  →   │        │         │                 │   │
│  │     │  │  Original│      │ Resized│         │                 │   │
│  │     │  │  500×300 │      │ 224×224│         │                 │   │
│  │     │  │          │      │        │         │                 │   │
│  │     │  └──────────┘      └────────┘         │                 │   │
│  │     │                                        │                 │   │
│  │     │  # Resize for model input             │                 │   │
│  │     │  img_resized = cv2.resize(img, (224, 224))              │   │
│  │     └────────────────────────────────────────┘                 │   │
│  │                                                                  │   │
│  │  2. NORMALIZATION                                               │   │
│  │     ┌────────────────────────────────────────┐                 │   │
│  │     │                                        │                 │   │
│  │     │  # Scale to [0, 1]                    │                 │   │
│  │     │  img_norm = img / 255.0               │                 │   │
│  │     │                                        │                 │   │
│  │     │  # Standardize (mean=0, std=1)        │                 │   │
│  │     │  mean = [0.485, 0.456, 0.406]  # ImageNet              │   │
│  │     │  std = [0.229, 0.224, 0.225]                            │   │
│  │     │  img_std = (img/255 - mean) / std                       │   │
│  │     │                                        │                 │   │
│  │     └────────────────────────────────────────┘                 │   │
│  │                                                                  │   │
│  │  3. COLOR CONVERSION                                            │   │
│  │     ┌────────────────────────────────────────┐                 │   │
│  │     │                                        │                 │   │
│  │     │  # RGB to Grayscale                   │                 │   │
│  │     │  gray = cv2.cvtColor(img, cv2.COLOR_BGR2GRAY)           │   │
│  │     │                                        │                 │   │
│  │     │  # RGB to HSV                         │                 │   │
│  │     │  hsv = cv2.cvtColor(img, cv2.COLOR_BGR2HSV)             │   │
│  │     │                                        │                 │   │
│  │     └────────────────────────────────────────┘                 │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  DATA AUGMENTATION:                                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Create variations to INCREASE training data                  │   │
│  │                                                                  │   │
│  │  ┌─────┐  ┌─────┐  ┌─────┐  ┌─────┐  ┌─────┐                 │   │
│  │  │ 🐱  │  │ 🐱  │  │🐱   │  │  🐱 │  │░🐱░ │                 │   │
│  │  │     │  │(flipped)│ (rotated)│ (cropped)│(brightness)        │   │
│  │  └─────┘  └─────┘  └─────┘  └─────┘  └─────┘                 │   │
│  │  Original  Flip    Rotate    Crop    Brightness               │   │
│  │                                                                  │   │
│  │  from tensorflow.keras.preprocessing.image import ImageDataGenerator│
│  │                                                                  │   │
│  │  datagen = ImageDataGenerator(                                 │   │
│  │      rotation_range=20,                                        │   │
│  │      width_shift_range=0.2,                                   │   │
│  │      height_shift_range=0.2,                                  │   │
│  │      horizontal_flip=True,                                    │   │
│  │      zoom_range=0.2,                                          │   │
│  │      brightness_range=[0.8, 1.2]                              │   │
│  │  )                                                              │   │
│  │                                                                  │   │
│  │  # Generate augmented images                                   │   │
│  │  augmented = datagen.flow(images, labels, batch_size=32)      │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Computer Vision Tasks

```
COMPUTER VISION TASKS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  MAIN TASKS:                                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. IMAGE CLASSIFICATION                                        │   │
│  │     ┌────────────────────────────────────────┐                 │   │
│  │     │                                        │                 │   │
│  │     │     ┌─────────┐                        │                 │   │
│  │     │     │         │                        │                 │   │
│  │     │     │    🐱   │  ──►  "Cat" (98%)     │                 │   │
│  │     │     │         │                        │                 │   │
│  │     │     └─────────┘                        │                 │   │
│  │     │                                        │                 │   │
│  │     │  Output: Single label for ENTIRE image│                 │   │
│  │     └────────────────────────────────────────┘                 │   │
│  │                                                                  │   │
│  │  2. OBJECT DETECTION                                            │   │
│  │     ┌────────────────────────────────────────┐                 │   │
│  │     │                                        │                 │   │
│  │     │     ┌─────────────────┐               │                 │   │
│  │     │     │ ┌────┐  ┌────┐ │               │                 │   │
│  │     │     │ │ 🐱 │  │ 🐕 │ │  ──► Cat: bbox1│                │   │
│  │     │     │ └────┘  └────┘ │      Dog: bbox2│                │   │
│  │     │     │                 │               │                 │   │
│  │     │     └─────────────────┘               │                 │   │
│  │     │                                        │                 │   │
│  │     │  Output: Labels + BOUNDING BOXES      │                 │   │
│  │     └────────────────────────────────────────┘                 │   │
│  │                                                                  │   │
│  │  3. IMAGE SEGMENTATION                                          │   │
│  │     ┌────────────────────────────────────────┐                 │   │
│  │     │                                        │                 │   │
│  │     │     ┌─────────────────┐               │                 │   │
│  │     │     │▓▓▓▓▓▓░░░░░░░░░░│               │                 │   │
│  │     │     │▓▓🐱▓▓░░░🐕░░░░░│  ──► Pixel-wise│               │   │
│  │     │     │▓▓▓▓▓▓░░░░░░░░░░│      labels    │                 │   │
│  │     │     └─────────────────┘               │                 │   │
│  │     │      Cat    Dog    Background         │                 │   │
│  │     │                                        │                 │   │
│  │     │  Output: Label for EACH PIXEL         │                 │   │
│  │     └────────────────────────────────────────┘                 │   │
│  │                                                                  │   │
│  │  4. INSTANCE SEGMENTATION                                       │   │
│  │     ┌────────────────────────────────────────┐                 │   │
│  │     │                                        │                 │   │
│  │     │  Segmentation + Distinguish instances │                 │   │
│  │     │  Cat1 vs Cat2 (different colors)      │                 │   │
│  │     │                                        │                 │   │
│  │     └────────────────────────────────────────┘                 │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  COMPARISON:                                                            │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │  Task          │ Output              │ Example Use Case       │    │
│  │────────────────┼─────────────────────┼────────────────────────│    │
│  │  Classification│ Class label         │ Is this a cat?        │    │
│  │  Detection     │ Label + bbox        │ Where are the cars?   │    │
│  │  Segmentation  │ Pixel-wise label    │ Self-driving (road)   │    │
│  │  Instance Seg. │ Individual objects  │ Count people          │    │
│  └────────────────────────────────────────────────────────────────┘    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Image Classification

```
IMAGE CLASSIFICATION

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  CNN FOR CLASSIFICATION:                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Image → [Conv → Pool] × N → Flatten → Dense → Softmax         │   │
│  │                                                                  │   │
│  │  ┌─────┐  ┌────────────────────────┐  ┌─────────────┐          │   │
│  │  │     │  │ Conv Pool Conv Pool   │  │ Dense Dense │          │   │
│  │  │ 🐱  │→ │ ░░░░ ░░░ ▓▓▓▓ ▓▓▓    │→ │ [F] [Softmax]│→ Cat   │   │
│  │  │     │  │ Feature Extraction    │  │ Classification│         │   │
│  │  └─────┘  └────────────────────────┘  └─────────────┘          │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  BUILD CNN WITH KERAS:                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  import tensorflow as tf                                        │   │
│  │  from tensorflow.keras import layers, models                   │   │
│  │                                                                  │   │
│  │  model = models.Sequential([                                    │   │
│  │      # Input layer                                             │   │
│  │      layers.InputLayer(input_shape=(224, 224, 3)),            │   │
│  │                                                                  │   │
│  │      # Conv Block 1                                            │   │
│  │      layers.Conv2D(32, (3, 3), activation='relu'),            │   │
│  │      layers.MaxPooling2D((2, 2)),                             │   │
│  │                                                                  │   │
│  │      # Conv Block 2                                            │   │
│  │      layers.Conv2D(64, (3, 3), activation='relu'),            │   │
│  │      layers.MaxPooling2D((2, 2)),                             │   │
│  │                                                                  │   │
│  │      # Conv Block 3                                            │   │
│  │      layers.Conv2D(128, (3, 3), activation='relu'),           │   │
│  │      layers.MaxPooling2D((2, 2)),                             │   │
│  │                                                                  │   │
│  │      # Classifier                                              │   │
│  │      layers.Flatten(),                                         │   │
│  │      layers.Dense(256, activation='relu'),                    │   │
│  │      layers.Dropout(0.5),                                      │   │
│  │      layers.Dense(10, activation='softmax')  # 10 classes    │   │
│  │  ])                                                             │   │
│  │                                                                  │   │
│  │  model.compile(                                                 │   │
│  │      optimizer='adam',                                         │   │
│  │      loss='categorical_crossentropy',                         │   │
│  │      metrics=['accuracy']                                      │   │
│  │  )                                                              │   │
│  │                                                                  │   │
│  │  model.summary()                                               │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  TRAINING:                                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  # Load dataset (e.g., CIFAR-10)                               │   │
│  │  (X_train, y_train), (X_test, y_test) = \                      │   │
│  │      tf.keras.datasets.cifar10.load_data()                    │   │
│  │                                                                  │   │
│  │  # Preprocess                                                  │   │
│  │  X_train = X_train / 255.0                                    │   │
│  │  X_test = X_test / 255.0                                      │   │
│  │  y_train = tf.keras.utils.to_categorical(y_train, 10)        │   │
│  │  y_test = tf.keras.utils.to_categorical(y_test, 10)          │   │
│  │                                                                  │   │
│  │  # Train                                                        │   │
│  │  history = model.fit(                                          │   │
│  │      X_train, y_train,                                        │   │
│  │      epochs=20,                                                │   │
│  │      batch_size=32,                                            │   │
│  │      validation_split=0.2,                                    │   │
│  │      callbacks=[                                                │   │
│  │          tf.keras.callbacks.EarlyStopping(patience=3)        │   │
│  │      ]                                                          │   │
│  │  )                                                              │   │
│  │                                                                  │   │
│  │  # Evaluate                                                     │   │
│  │  loss, acc = model.evaluate(X_test, y_test)                   │   │
│  │  print(f"Test accuracy: {acc:.2%}")                           │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Transfer Learning for Vision

```
TRANSFER LEARNING FOR VISION

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  PRETRAINED MODELS:                                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Models pretrained on ImageNet (1.2M images, 1000 classes):   │   │
│  │                                                                  │   │
│  │  • VGG16, VGG19                                                │   │
│  │  • ResNet50, ResNet101, ResNet152                              │   │
│  │  • InceptionV3                                                  │   │
│  │  • MobileNetV2 (lightweight)                                   │   │
│  │  • EfficientNetB0-B7                                           │   │
│  │  • ViT (Vision Transformer)                                    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  USING PRETRAINED MODEL:                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  from tensorflow.keras.applications import ResNet50           │   │
│  │  from tensorflow.keras import layers, models                  │   │
│  │                                                                  │   │
│  │  # Load pretrained ResNet50 (without top layer)               │   │
│  │  base_model = ResNet50(                                        │   │
│  │      weights='imagenet',                                       │   │
│  │      include_top=False,                                        │   │
│  │      input_shape=(224, 224, 3)                                 │   │
│  │  )                                                              │   │
│  │                                                                  │   │
│  │  # Freeze base model                                           │   │
│  │  base_model.trainable = False                                  │   │
│  │                                                                  │   │
│  │  # Add custom classifier                                       │   │
│  │  model = models.Sequential([                                    │   │
│  │      base_model,                                                │   │
│  │      layers.GlobalAveragePooling2D(),                         │   │
│  │      layers.Dense(256, activation='relu'),                    │   │
│  │      layers.Dropout(0.5),                                      │   │
│  │      layers.Dense(2, activation='softmax')  # 2 classes      │   │
│  │  ])                                                             │   │
│  │                                                                  │   │
│  │  model.compile(                                                 │   │
│  │      optimizer='adam',                                         │   │
│  │      loss='categorical_crossentropy',                         │   │
│  │      metrics=['accuracy']                                      │   │
│  │  )                                                              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  FINE-TUNING:                                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  # After initial training, unfreeze some layers               │   │
│  │  base_model.trainable = True                                   │   │
│  │                                                                  │   │
│  │  # Freeze early layers, train later layers                    │   │
│  │  for layer in base_model.layers[:100]:                        │   │
│  │      layer.trainable = False                                   │   │
│  │                                                                  │   │
│  │  # Re-compile with lower learning rate                        │   │
│  │  model.compile(                                                 │   │
│  │      optimizer=tf.keras.optimizers.Adam(learning_rate=1e-5), │   │
│  │      loss='categorical_crossentropy',                         │   │
│  │      metrics=['accuracy']                                      │   │
│  │  )                                                              │   │
│  │                                                                  │   │
│  │  # Continue training                                           │   │
│  │  model.fit(X_train, y_train, epochs=10)                       │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  MOBILE-FRIENDLY MODEL:                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  from tensorflow.keras.applications import MobileNetV2        │   │
│  │                                                                  │   │
│  │  # Lightweight model for mobile/edge devices                  │   │
│  │  base_model = MobileNetV2(                                     │   │
│  │      weights='imagenet',                                       │   │
│  │      include_top=False,                                        │   │
│  │      input_shape=(224, 224, 3)                                 │   │
│  │  )                                                              │   │
│  │                                                                  │   │
│  │  # MobileNetV2: 3.4M params vs ResNet50: 25.6M params        │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Object Detection

```
OBJECT DETECTION

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  WHAT IS OBJECT DETECTION?                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Locate and classify MULTIPLE objects in an image"           │   │
│  │                                                                  │   │
│  │  Output per object:                                             │   │
│  │  • Bounding box: (x, y, width, height)                        │   │
│  │  • Class label                                                  │   │
│  │  • Confidence score                                             │   │
│  │                                                                  │   │
│  │  ┌──────────────────────────────────────────┐                  │   │
│  │  │                                          │                  │   │
│  │  │   ┌──────────┐     ┌──────────┐        │                  │   │
│  │  │   │ Person   │     │  Car     │        │                  │   │
│  │  │   │ (0.95)   │     │ (0.88)   │        │                  │   │
│  │  │   │ 👤       │     │ 🚗       │        │                  │   │
│  │  │   └──────────┘     └──────────┘        │                  │   │
│  │  │                                          │                  │   │
│  │  └──────────────────────────────────────────┘                  │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  APPROACHES:                                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. TWO-STAGE DETECTORS:                                       │   │
│  │     ┌────────────────────────────────────────┐                 │   │
│  │     │                                        │                 │   │
│  │     │  Stage 1: Generate Region Proposals   │                 │   │
│  │     │  Stage 2: Classify each region        │                 │   │
│  │     │                                        │                 │   │
│  │     │  Examples: R-CNN, Fast R-CNN, Faster R-CNN              │   │
│  │     │  Pros: Accurate                       │                 │   │
│  │     │  Cons: Slow                           │                 │   │
│  │     │                                        │                 │   │
│  │     └────────────────────────────────────────┘                 │   │
│  │                                                                  │   │
│  │  2. ONE-STAGE DETECTORS:                                       │   │
│  │     ┌────────────────────────────────────────┐                 │   │
│  │     │                                        │                 │   │
│  │     │  Single pass: Detect + Classify       │                 │   │
│  │     │                                        │                 │   │
│  │     │  Examples: YOLO, SSD, RetinaNet       │                 │   │
│  │     │  Pros: Fast (real-time)               │                 │   │
│  │     │  Cons: Slightly less accurate         │                 │   │
│  │     │                                        │                 │   │
│  │     └────────────────────────────────────────┘                 │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  YOLO (You Only Look Once):                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ┌──────────────────────────────────────────────────────────┐  │   │
│  │  │                                                          │  │   │
│  │  │  Image ──► CNN ──► Grid ──► Predictions                  │  │   │
│  │  │                      │                                    │  │   │
│  │  │           ┌─┬─┬─┬─┬─┐     Each cell predicts:           │  │   │
│  │  │           ├─┼─┼─┼─┼─┤     • Bounding boxes              │  │   │
│  │  │           ├─┼─┼─┼─┼─┤     • Objectness score            │  │   │
│  │  │           ├─┼─┼─┼─┼─┤     • Class probabilities         │  │   │
│  │  │           ├─┼─┼─┼─┼─┤                                    │  │   │
│  │  │           └─┴─┴─┴─┴─┘                                    │  │   │
│  │  │                                                          │  │   │
│  │  └──────────────────────────────────────────────────────────┘  │   │
│  │                                                                  │   │
│  │  Versions: YOLOv1 → YOLOv5 → YOLOv8 (latest)                  │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. YOLO Implementation

```
YOLO IMPLEMENTATION

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  YOLOv8 WITH ULTRALYTICS:                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  # Install: pip install ultralytics                            │   │
│  │                                                                  │   │
│  │  from ultralytics import YOLO                                  │   │
│  │                                                                  │   │
│  │  # Load pretrained model                                       │   │
│  │  model = YOLO('yolov8n.pt')  # n=nano, s=small, m=medium      │   │
│  │                                                                  │   │
│  │  # Inference on image                                          │   │
│  │  results = model('image.jpg')                                  │   │
│  │                                                                  │   │
│  │  # Show results                                                 │   │
│  │  results[0].show()                                             │   │
│  │                                                                  │   │
│  │  # Access detections                                           │   │
│  │  for box in results[0].boxes:                                 │   │
│  │      xyxy = box.xyxy[0].tolist()   # Bounding box             │   │
│  │      conf = box.conf[0].item()      # Confidence              │   │
│  │      cls = int(box.cls[0].item())   # Class index             │   │
│  │      name = model.names[cls]        # Class name              │   │
│  │      print(f"{name}: {conf:.2f} at {xyxy}")                   │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  INFERENCE ON VIDEO:                                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  import cv2                                                    │   │
│  │  from ultralytics import YOLO                                  │   │
│  │                                                                  │   │
│  │  model = YOLO('yolov8n.pt')                                   │   │
│  │  cap = cv2.VideoCapture('video.mp4')                          │   │
│  │                                                                  │   │
│  │  while cap.isOpened():                                        │   │
│  │      ret, frame = cap.read()                                  │   │
│  │      if not ret:                                               │   │
│  │          break                                                  │   │
│  │                                                                  │   │
│  │      # Run detection                                           │   │
│  │      results = model(frame)                                   │   │
│  │                                                                  │   │
│  │      # Annotate frame                                          │   │
│  │      annotated = results[0].plot()                            │   │
│  │                                                                  │   │
│  │      cv2.imshow('Detection', annotated)                       │   │
│  │      if cv2.waitKey(1) == ord('q'):                          │   │
│  │          break                                                  │   │
│  │                                                                  │   │
│  │  cap.release()                                                 │   │
│  │  cv2.destroyAllWindows()                                      │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  TRAIN CUSTOM YOLO MODEL:                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  # Prepare dataset in YOLO format                             │   │
│  │  # data.yaml:                                                   │   │
│  │  # path: ./dataset                                             │   │
│  │  # train: images/train                                         │   │
│  │  # val: images/val                                             │   │
│  │  # names:                                                       │   │
│  │  #   0: cat                                                     │   │
│  │  #   1: dog                                                     │   │
│  │                                                                  │   │
│  │  model = YOLO('yolov8n.pt')                                   │   │
│  │                                                                  │   │
│  │  # Train                                                        │   │
│  │  results = model.train(                                        │   │
│  │      data='data.yaml',                                        │   │
│  │      epochs=50,                                                │   │
│  │      imgsz=640,                                               │   │
│  │      batch=16                                                  │   │
│  │  )                                                              │   │
│  │                                                                  │   │
│  │  # Validate                                                     │   │
│  │  metrics = model.val()                                        │   │
│  │                                                                  │   │
│  │  # Export                                                       │   │
│  │  model.export(format='onnx')                                  │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Image Segmentation

```
IMAGE SEGMENTATION

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  TYPES OF SEGMENTATION:                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. SEMANTIC SEGMENTATION                                       │   │
│  │     ┌────────────────────────────────────────┐                 │   │
│  │     │                                        │                 │   │
│  │     │  Label each pixel with a CLASS        │                 │   │
│  │     │                                        │                 │   │
│  │     │  ┌─────────┐    ┌─────────┐           │                 │   │
│  │     │  │ 🚗  🚗 │ →  │░░░░░░░░░│ Road     │                 │   │
│  │     │  │         │    │▓▓▓▓▓▓▓▓▓│ Car (all)│                 │   │
│  │     │  └─────────┘    └─────────┘           │                 │   │
│  │     │                                        │                 │   │
│  │     │  All cars = same class (no instance distinction)        │   │
│  │     │                                        │                 │   │
│  │     └────────────────────────────────────────┘                 │   │
│  │                                                                  │   │
│  │  2. INSTANCE SEGMENTATION                                       │   │
│  │     ┌────────────────────────────────────────┐                 │   │
│  │     │                                        │                 │   │
│  │     │  ┌─────────┐    ┌─────────┐           │                 │   │
│  │     │  │ 🚗  🚗 │ →  │▓▓▓▓░░░░│ Car 1    │                 │   │
│  │     │  │         │    │░░░░▒▒▒▒│ Car 2    │                 │   │
│  │     │  └─────────┘    └─────────┘           │                 │   │
│  │     │                                        │                 │   │
│  │     │  Each instance is distinct             │                 │   │
│  │     │                                        │                 │   │
│  │     └────────────────────────────────────────┘                 │   │
│  │                                                                  │   │
│  │  3. PANOPTIC SEGMENTATION                                       │   │
│  │     ┌────────────────────────────────────────┐                 │   │
│  │     │                                        │                 │   │
│  │     │  Semantic + Instance segmentation     │                 │   │
│  │     │  Background (semantic) + Objects (instance)              │   │
│  │     │                                        │                 │   │
│  │     └────────────────────────────────────────┘                 │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  U-NET ARCHITECTURE (Semantic Segmentation):                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │                    ENCODER     DECODER                          │   │
│  │                    (contract)  (expand)                         │   │
│  │                                                                  │   │
│  │      Input ──►  ┌──────────────────┐  ──► Mask                 │   │
│  │                 ╲                  ╱                            │   │
│  │                  ╲     ────►     ╱   (skip connection)         │   │
│  │                   ╲            ╱                               │   │
│  │                    ╲  ────►  ╱                                 │   │
│  │                     ╲      ╱                                   │   │
│  │                      └────┘                                    │   │
│  │                     Bottleneck                                 │   │
│  │                                                                  │   │
│  │  Skip connections preserve spatial information                │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  SEGMENT ANYTHING MODEL (SAM):                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  from segment_anything import sam_model_registry, SamPredictor│   │
│  │                                                                  │   │
│  │  # Load model                                                   │   │
│  │  sam = sam_model_registry["vit_h"](checkpoint="sam_vit_h.pth")│   │
│  │  predictor = SamPredictor(sam)                                │   │
│  │                                                                  │   │
│  │  # Set image                                                    │   │
│  │  predictor.set_image(image)                                   │   │
│  │                                                                  │   │
│  │  # Segment with point prompt                                   │   │
│  │  masks, scores, _ = predictor.predict(                        │   │
│  │      point_coords=np.array([[x, y]]),                         │   │
│  │      point_labels=np.array([1])  # 1 = foreground            │   │
│  │  )                                                              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 10. OpenCV Operations

```
OPENCV OPERATIONS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  COMMON OPERATIONS:                                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  import cv2                                                    │   │
│  │  import numpy as np                                            │   │
│  │                                                                  │   │
│  │  # Read/Write images                                           │   │
│  │  img = cv2.imread('image.jpg')                                │   │
│  │  cv2.imwrite('output.jpg', img)                               │   │
│  │                                                                  │   │
│  │  # Show image                                                   │   │
│  │  cv2.imshow('Window', img)                                    │   │
│  │  cv2.waitKey(0)                                               │   │
│  │  cv2.destroyAllWindows()                                      │   │
│  │                                                                  │   │
│  │  # Resize                                                       │   │
│  │  resized = cv2.resize(img, (width, height))                   │   │
│  │                                                                  │   │
│  │  # Crop                                                         │   │
│  │  cropped = img[y1:y2, x1:x2]                                  │   │
│  │                                                                  │   │
│  │  # Rotate                                                       │   │
│  │  center = (w // 2, h // 2)                                    │   │
│  │  matrix = cv2.getRotationMatrix2D(center, angle, scale)      │   │
│  │  rotated = cv2.warpAffine(img, matrix, (w, h))               │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  DRAWING:                                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  # Rectangle (for bounding boxes)                              │   │
│  │  cv2.rectangle(img, (x1, y1), (x2, y2), (0, 255, 0), 2)      │   │
│  │                                                                  │   │
│  │  # Circle                                                       │   │
│  │  cv2.circle(img, (cx, cy), radius, (255, 0, 0), -1)          │   │
│  │                                                                  │   │
│  │  # Text                                                         │   │
│  │  cv2.putText(img, 'Cat', (x, y), cv2.FONT_HERSHEY_SIMPLEX,   │   │
│  │              1, (0, 255, 0), 2)                                │   │
│  │                                                                  │   │
│  │  # Line                                                         │   │
│  │  cv2.line(img, (x1, y1), (x2, y2), (0, 0, 255), 2)           │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  IMAGE FILTERING:                                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  # Blur (reduce noise)                                         │   │
│  │  blur = cv2.GaussianBlur(img, (5, 5), 0)                      │   │
│  │                                                                  │   │
│  │  # Edge detection (Canny)                                      │   │
│  │  edges = cv2.Canny(img, 100, 200)                             │   │
│  │                                                                  │   │
│  │  # Thresholding                                                │   │
│  │  _, binary = cv2.threshold(gray, 127, 255, cv2.THRESH_BINARY)│   │
│  │                                                                  │   │
│  │  # Morphological operations                                    │   │
│  │  kernel = np.ones((5, 5), np.uint8)                           │   │
│  │  dilated = cv2.dilate(binary, kernel, iterations=1)          │   │
│  │  eroded = cv2.erode(binary, kernel, iterations=1)            │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  FACE DETECTION (Haar Cascade):                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  # Load cascade                                                 │   │
│  │  face_cascade = cv2.CascadeClassifier(                        │   │
│  │      cv2.data.haarcascades + 'haarcascade_frontalface_default.xml'│ │
│  │  )                                                              │   │
│  │                                                                  │   │
│  │  gray = cv2.cvtColor(img, cv2.COLOR_BGR2GRAY)                 │   │
│  │                                                                  │   │
│  │  # Detect faces                                                 │   │
│  │  faces = face_cascade.detectMultiScale(gray, 1.1, 4)          │   │
│  │                                                                  │   │
│  │  # Draw rectangles                                             │   │
│  │  for (x, y, w, h) in faces:                                   │   │
│  │      cv2.rectangle(img, (x, y), (x+w, y+h), (0, 255, 0), 2)  │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 11. Rangkuman

```
RANGKUMAN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  COMPUTER VISION:                                                       │
│  • AI untuk memahami visual (gambar, video)                           │
│  • Digital image: array of pixel values (H × W × C)                   │
│                                                                         │
│  PREPROCESSING:                                                         │
│  • Resize, Normalize, Color conversion                               │
│  • Data augmentation (flip, rotate, brightness)                      │
│                                                                         │
│  MAIN TASKS:                                                            │
│  • Classification: Label for entire image                            │
│  • Detection: Label + Bounding boxes                                 │
│  • Segmentation: Label for each pixel                                │
│                                                                         │
│  IMAGE CLASSIFICATION:                                                  │
│  • CNN: Conv → Pool → Dense → Softmax                                │
│  • Transfer learning: Use pretrained (ResNet, EfficientNet)          │
│                                                                         │
│  OBJECT DETECTION:                                                      │
│  • Two-stage: R-CNN family (accurate, slow)                          │
│  • One-stage: YOLO, SSD (fast, real-time)                            │
│  • YOLOv8: State-of-the-art, easy to use                             │
│                                                                         │
│  SEGMENTATION:                                                          │
│  • Semantic: All instances same class                                │
│  • Instance: Distinguish individual objects                          │
│  • U-Net: Encoder-decoder with skip connections                      │
│                                                                         │
│  TOOLS:                                                                 │
│  • OpenCV: Image processing operations                               │
│  • TensorFlow/Keras: Build and train models                          │
│  • Ultralytics: YOLOv8 implementation                                │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 12. Latihan

```
LATIHAN

1. Jelaskan representasi digital image dalam komputer!

2. Mengapa preprocessing penting dalam Computer Vision?

3. Apa perbedaan Classification, Detection, dan Segmentation?

4. Jelaskan arsitektur CNN untuk image classification!

5. Implementasikan transfer learning dengan MobileNetV2!

6. Apa perbedaan YOLO dengan R-CNN?

7. Lakukan object detection dengan YOLOv8 pada gambar!

8. Jelaskan cara kerja U-Net untuk segmentation!
```

---

## 13. Referensi

1. Goodfellow, I. - Deep Learning (Chapter 9: CNN)
2. Szeliski, R. - Computer Vision: Algorithms and Applications
3. Ultralytics YOLOv8 Documentation

---

## 14. Topik Selanjutnya

**Model Evaluation**
- Metrics for Classification
- Metrics for Regression
- Metrics for Object Detection
- Cross-Validation Strategies

# Canny Edge Detection
### Name: DEVI S
### Register Number: 212225100008

## i) Aim
To implement the Canny Edge Detection algorithm on a sample image using Python and OpenCV to detect edges and boundaries in the image.

## ii) Python program
The following program loads a sample image, converts it into grayscale, applies Gaussian Blur, and detects edges using the Canny algorithm.

## iii) Discussion of detected edges
The Canny algorithm detects the boundaries and sharp changes in intensity in an image.

The detected edges include:
1. Vehicle boundaries: The outer shape and body of the car are identified.
2. Number plate boundaries: The rectangular edges of the number plate can be detected.
3. Windows and lights: Edges around the windows, headlights and other components are highlighted.
4. Object boundaries: Different regions and objects are separated based on intensity changes.

## iv) Effect of different parameter settings
The Canny function uses two important threshold values.

## v) Result
Thus, the Canny Edge Detection algorithm was successfully implemented using Python and OpenCV. The edges of the sample car image were detected. Different threshold values produced different edge details and accuracy.


## PROGRAM

```
import cv2
import matplotlib.pyplot as plt

# Load sample image
img = cv2.imread(r"C:\Users\sdhan\Downloads\WhatsApp Image 2026-10-17 at 3.09.40 PM.jpeg")

if img is None:
    print("Image not loaded")
else:
    print("Image loaded successfully")

    # Convert image to grayscale
    gray = cv2.cvtColor(img, cv2.COLOR_BGR2GRAY)

    # Apply Gaussian Blur
    blurred = cv2.GaussianBlur(gray, (5, 5), 0)

    # Apply Canny Edge Detection
    edges = cv2.Canny(blurred, 100, 200)

    # Display results
    plt.figure(figsize=(12, 6))

    plt.subplot(1, 3, 1)
    plt.imshow(cv2.cvtColor(img, cv2.COLOR_BGR2RGB))
    plt.title("Original Image")
    plt.axis('off')

    plt.subplot(1, 3, 2)
    plt.imshow(gray, cmap='gray')
    plt.title("Grayscale Image")
    plt.axis('off')

    plt.subplot(1, 3, 3)
    plt.imshow(edges, cmap='gray')
    plt.title("Canny Edge Detection")
    plt.axis('off')

    plt.show()
```

## Output 

<img width="885" height="406" alt="image" src="https://github.com/user-attachments/assets/5e8ff459-2319-4aab-8b35-6ef9a5a51225" />


## vi) Conclusion
Canny Edge Detection is an effective technique for identifying object boundaries. Proper selection of threshold values and Gaussian blur improves edge detection and reduces unwanted noise.


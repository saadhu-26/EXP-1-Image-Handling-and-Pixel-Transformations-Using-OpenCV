# EXP-1-Image-Handling-and-Pixel-Transformations-Using-OpenCV

## AIM:

Write a Python program using OpenCV that performs the following tasks:

1 . Read and Display an Image.
2 . Adjust the brightness of an image.
3 . Modify the image contrast.
4 . Generate a third image using bitwise operations.

## Software Required:
- Anaconda - Python 3.7
- Jupyter Notebook (for interactive development and execution)

## Algorithm:
### Step 1:

Load an image from your local directory and display it.

### Step 2:

Create a matrix of ones (with data type float64) to adjust brightness.

### Step 3:

Create brighter and darker images by adding and subtracting the matrix from the original image.Display the original, brighter, and darker images.

### Step 4:

Modify the image contrast by creating two higher contrast images using scaling factors of 1.1 and 1.2 (without overflow fix).Display the original, lower contrast, and higher contrast images.

## Step 5:

Split the image (boy.jpg) into B, G, R components and display the channels

## Program Developed By:

- #### Name: SAADHANA A
- #### Register Number: 212225240126

   ### Ex. No. 01

### 1. Read the image ('Eagle_in_Flight.jpg') using OpenCV imread() as a grayscale image.
```
import cv2
import matplotlib.pyplot as plt
img = cv2.imread('pic .jpg', cv2.IMREAD_COLOR)
img_rgb = cv2.cvtColor(img, cv2.COLOR_BGR2RGB)
```
### 2. Print the image width, height & Channel.
```
h, w = img_rgb.shape[:2]
print(h, w)
```
### 3. Display the image using matplotlib imshow().
```
plt.imshow(img_rgb, cmap='viridis')
plt.title("Original Image")
plt.axis('off') 
plt.show()
```
### 4. Save the image as a PNG file using OpenCV imwrite().
```
img = cv2.imread('pic .jpg', cv2.IMREAD_GRAYSCALE)
```
## 5. Read the saved image above as a color image using cv2.cvtColor().
```
image = cv2.imread('pic .jpg')
img_rgb = cv2.cvtColor(img, cv2.COLOR_BGR2RGB)
```
### 6. Display the Colour image using matplotlib imshow() & Print the image width, height & channel.
```
img = cv2.imread('pic.png')
img_rgb = cv2.cvtColor(img, cv2.COLOR_BGR2RGB)
print("Width =", img_rgb.shape[1])
print("Height =", img_rgb.shape[0])
print("Channel =", img_rgb.shape[2])
plt.imshow(img_rgb)
plt.title("Color Image")
plt.axis('off')
plt.show()
```
### 7. Crop the image to extract any specific (Eagle alone) object from the image.
```
image = cv2.imread('pic .jpg')
image.shape
roi = image[50:350, 50:350]
roi_rgb = cv2.cvtColor(roi, cv2.COLOR_BGR2RGB)
plt.imshow(roi_rgb)
plt.title("Cropped Region of Interest (ROI)")
plt.axis("off")
plt.show()
```
### 8. Resize the image up by a factor of 2x.
```
image = cv2.imread('pic .jpg')
image.shape
resized_image = cv2.resize(image, (768 // 2, 600 // 2))
resized_image_rgb = cv2.cvtColor(resized_image, cv2.COLOR_BGR2RGB)
resized_image_rgb.shape
plt.imshow(resized_image_rgb)
plt.title("Resized Image (Half Size)")
plt.axis("off")
plt.show()
```
### 9. Flip the cropped/resized image horizontally.
```
image = cv2.imread('pic .jpg')
flipped_horizontally = cv2.flip(image, 1)
flipped_horizontally_rgb = cv2.cvtColor(flipped_horizontally, cv2.COLOR_BGR2RGB)
# Horizontal flip
plt.imshow(flipped_horizontally_rgb)
plt.title("Flipped Horizontally")
plt.axis("off")
```
```
flipped_vertically = cv2.flip(image, 0)
flipped_vertically_rgb = cv2.cvtColor(flipped_vertically, cv2.COLOR_BGR2RGB)
plt.imshow(flipped_vertically_rgb)
plt.title("Flipped Vertically")
plt.axis("off")
```
### 10. Read in the image ('Apollo-11-launch.jpg').
```
img = cv2.imread('pic .jpg', cv2.IMREAD_COLOR)
img_rgb = cv2.cvtColor(img, cv2.COLOR_BGR2RGB)
```
### 11. Add the following text to the dark area at the bottom of the image (centered on the image):
```
image = cv2.imread('pic .jpg')
img_rgb = cv2.cvtColor(img, cv2.COLOR_BGR2RGB)
_ = cv2.putText(img_rgb, "SAADHANA", (10,30),
                cv2.FONT_HERSHEY_SIMPLEX,
                1,
                (255,255,255),  
                2)
```
### 12. Draw a magenta rectangle that encompasses the launch tower and the rocket.
rect_color = magenta
```
image = cv2.imread('pic .jpg')
img_rgb = cv2.cvtColor(img, cv2.COLOR_BGR2RGB)
h, w = img_rgb.shape[:2]
plt.imshow(rect_img)
plt.title("Rectangle")
plt.axis('off')
plt.show()
```
### 13. Display the final annotated image.
```
img = cv2.imread('pic .jpg', cv2.IMREAD_COLOR)
img_rgb = cv2.cvtColor(img, cv2.COLOR_BGR2RGB)
h, w = img_rgb.shape[:2]
print(h, w)
plt.imshow(img_rgb, cmap='viridis')
plt.title("Annotated Image")
plt.axis('off')
plt.show()
```
### 14. Read the image ('Boy.jpg').
```
img = cv2.imread('pic .jpg', cv2.IMREAD_COLOR)
img_rgb = cv2.cvtColor(img, cv2.COLOR_BGR2RGB)
```
### 15. Adjust the brightness of the image.
```
m = np.ones(img_rgb.shape, dtype="uint8") * 50
```
### 16. Create brighter and darker images.
img_brighter = cv2.add(img, matrix)
img_darker = cv2.subtract(img, matrix)
```
img_brighter = cv2.add(img_rgb, m)  
img_darker = cv2.subtract(img_rgb, m)
```
### 17. Display the images (Original Image, Darker Image, Brighter Image).
```
plt.figure(figsize=(10,5))
plt.subplot(1,3,1), plt.imshow(img_rgb), plt.title("Original Image"), plt.axis("off")
plt.subplot(1,3,2), plt.imshow(img_brighter), plt.title("Brighter Image"), plt.axis("off")
plt.subplot(1,3,3), plt.imshow(img_darker), plt.title("Darker Image"), plt.axis("off")
plt.show()
```
### 18. Modify the image contrast.
```
matrix1 = np.ones(img_rgb.shape, dtype="float32") * 1.1
matrix2 = np.ones(img_rgb.shape, dtype="float32") * 1.2
img_higher1 = cv2.multiply(img.astype("float32"), matrix1).clip(0,255).astype("uint8")
img_higher2 = cv2.multiply(img.astype("float32"), matrix2).clip(0,255).astype("uint8")
```
### 19. Display the images (Original, Lower Contrast, Higher Contrast).
```
plt.figure(figsize=(10,5))
plt.subplot(1,3,1), plt.imshow(img), plt.title("Original Image"), plt.axis("off")
plt.subplot(1,3,2), plt.imshow(img_higher1), plt.title("Higher Contrast (1.1x)"), plt.axis("off")
plt.subplot(1,3,3), plt.imshow(img_higher2), plt.title("Higher Contrast (1.2x)"), plt.axis("off")
plt.show()
```
### 20. Split the image (boy.jpg) into the B,G,R components & Display the channels.
```
b, g, r = cv2.split(img)
plt.figure(figsize=(10,5))
plt.subplot(1,3,1), plt.imshow(b, cmap='gray'), plt.title("Blue Channel"), plt.axis("off")
plt.subplot(1,3,2), plt.imshow(g, cmap='gray'), plt.title("Green Channel"), plt.axis("off")
plt.subplot(1,3,3), plt.imshow(r, cmap='gray'), plt.title("Red Channel"), plt.axis("off")
plt.show()
```
### 21. Merged the R, G, B , displays along with the original image
```
merged_rgb = cv2.merge([r, g, b])
plt.figure(figsize=(5,5))
plt.imshow(merged_rgb)
plt.title("Merged RGB Image")
plt.axis("off")
plt.show()
```
### 22. Split the image into the H, S, V components & Display the channels.
```
hsv_img = cv2.cvtColor(img, cv2.COLOR_RGB2HSV)
h, s, v = cv2.split(hsv_img)
plt.figure(figsize=(10,5))
plt.subplot(1,3,1), plt.imshow(h, cmap='gray'), plt.title("Hue Channel"), plt.axis("off")
plt.subplot(1,3,2), plt.imshow(s, cmap='gray'), plt.title("Saturation Channel"), plt.axis("off")
plt.subplot(1,3,3), plt.imshow(v, cmap='gray'), plt.title("Value Channel"), plt.axis("off")
plt.show()
```
### 23. Merged the H, S, V, displays along with original image.
```
merged_hsv = cv2.cvtColor(cv2.merge([h, s, v]), cv2.COLOR_HSV2RGB)
combined = np.concatenate((img_rgb, merged_hsv), axis=1)
plt.figure(figsize=(10, 5))
plt.imshow(combined)
plt.title("Original Image  &  Merged HSV Image")
plt.axis("off")
plt.show()
```
## Output:

### i) Read and Display an Image.

<img width="433" height="244" alt="Screenshot 2026-07-26 145532" src="https://github.com/user-attachments/assets/7ecd1aca-4eac-4c0c-8744-8582641cd7d1" />

<img width="440" height="251" alt="Screenshot 2026-07-26 145549" src="https://github.com/user-attachments/assets/468f712b-9735-403b-9be9-3a60fa38778a" />

<img width="450" height="248" alt="Screenshot 2026-07-26 145600" src="https://github.com/user-attachments/assets/08435e82-537d-450f-af28-6b58a82674a3" />

<img width="433" height="244" alt="Screenshot 2026-07-26 145610" src="https://github.com/user-attachments/assets/77e6ca2a-debd-49a3-95fd-b9170e474b22" />

<img width="442" height="225" alt="Screenshot 2026-07-26 145622" src="https://github.com/user-attachments/assets/7098a1ec-f205-41e4-a502-76a254e17a85" />

### ii) Adjust Image Brightness.

<img width="426" height="236" alt="Screenshot 2026-07-26 145633" src="https://github.com/user-attachments/assets/4b78136b-b9b4-4a27-ba00-b9e3d8853296" />

<img width="426" height="242" alt="Screenshot 2026-07-26 145643" src="https://github.com/user-attachments/assets/4e871f09-199a-4666-adf8-728bf5694e3b" />


<img width="439" height="241" alt="Screenshot 2026-07-26 145658" src="https://github.com/user-attachments/assets/b4110afd-07aa-4e6c-893b-100c74a9bfb2" />

### iii) Modify Image Contrast.

<img width="440" height="237" alt="Screenshot 2026-07-26 145651" src="https://github.com/user-attachments/assets/e966534f-d205-4833-8ce8-466d6dd4959a" />

### iv) Generate Third Image Using Bitwise Operations.

<img width="434" height="240" alt="Screenshot 2026-07-26 145719" src="https://github.com/user-attachments/assets/1dbb6c79-fc98-422a-9623-5af1f5597342" />

<img width="429" height="347" alt="Screenshot 2026-07-26 145738" src="https://github.com/user-attachments/assets/cd20458d-e603-4870-9fef-b019c69c3dcd" />

<img width="363" height="349" alt="Screenshot 2026-07-26 145749" src="https://github.com/user-attachments/assets/15ef74ca-889f-4d82-b86c-554134204a76" />

<img width="424" height="241" alt="Screenshot 2026-07-26 145758" src="https://github.com/user-attachments/assets/32b38a70-7394-465d-9f92-0d5b1f2345ff" />

<img width="437" height="248" alt="Screenshot 2026-07-26 145808" src="https://github.com/user-attachments/assets/92803690-68f2-4adf-b30a-544f2fb801c2" />

## Result:

Thus, the images were read, displayed, brightness and contrast adjustments were made, and bitwise operations were performed successfully using the Python program.

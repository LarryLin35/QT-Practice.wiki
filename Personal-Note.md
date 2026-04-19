```sh
# Enters the default WSL environment or displays usage information
wsl

# Displays version information for both the Docker client and the Docker daemon
docker version

# Lists all available Docker contexts and identifies the currently active one
docker context ls

# Lists all currently running Docker containers
docker ps
```

```powershell
# 1. Create a Python virtual environment folder named .venv
python -m venv .venv

# 2. Activate the virtual environment
.\.venv\Scripts\Activate.ps1

# 3. Install the OpenCV library into the virtual environment
pip install opencv-python

# 4. Use a here-string to execute Python code directly without creating a file
@"
import cv2
cap = cv2.VideoCapture(0)
if not cap.isOpened():
    print('Cannot open camera')
    exit()
print('Press q to close the window')
while True:
    ret, frame = cap.read()
    if not ret: break
    cv2.imshow('Camera Feed', frame)
    if cv2.waitKey(1) == ord('q'): break
cap.release()
cv2.destroyAllWindows()
"@ | python

# 5. Deactivate the virtual environment to return to the global scope
deactivate

# 6. Remove the virtual environment directory to clean up
Remove-Item -Recurse -Force .venv
```
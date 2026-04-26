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

```sh
python3 -m venv myenv

source myenv/bin/activate

pip install opencv-python

deactivate

rm -rf myenv
```

```py
import cv2

def process_video(input_path, output_path, target_width=1440, target_height=1080, target_fps=30, target_seconds=30):
    """
    將影片處理為指定的尺寸、FPS 與總時長。
    
    :param input_path: 輸入影片路徑
    :param output_path: 輸出影片路徑
    :param target_width: 目標寬度
    :param target_height: 目標高度
    :param target_fps: 目標幀率
    :param target_seconds: 目標總秒數
    """
    target_total_frames = target_fps * target_seconds
    
    # 開啟影片
    cap = cv2.VideoCapture(input_path)
    if not cap.isOpened():
        print(f"錯誤：無法讀取影片 {input_path}")
        return

    # 讀取所有幀並進行裁切
    frames = []
    print("正在讀取並處理影片...")
    while True:
        ret, frame = cap.read()
        if not ret:
            break
        # 直接裁切：保留左側 target_width 寬度，移除右側部分，不進行縮放
        # frame 是 numpy array，shape 為 (height, width, channels)
        cropped_frame = frame[:, :target_width]
        frames.append(cropped_frame)
    
    cap.release()
    
    source_total_frames = len(frames)
    if source_total_frames == 0:
        print("錯誤：影片沒有影格")
        return

    print(f"原始總幀數: {source_total_frames}")
    print(f"目標總幀數: {target_total_frames} (FPS: {target_fps}, Sec: {target_seconds})")

    # 建立輸出物件
    fourcc = cv2.VideoWriter_fourcc(*'mp4v')
    out = cv2.VideoWriter(output_path, fourcc, target_fps, (target_width, target_height))

    # 幀重採樣 (Resampling)
    # 透過索引映射，自動達成補幀或跳幀的效果
    for i in range(target_total_frames):
        # 計算對應的原始幀索引
        source_idx = int(i * (source_total_frames / target_total_frames))
        # 確保索引不越界
        source_idx = min(source_idx, source_total_frames - 1)
        
        out.write(frames[source_idx])
    
    out.release()
    print(f"處理完成！已儲存至: {output_path}")

# ==========================================
# 呼叫範例
# ==========================================
if __name__ == "__main__":
    process_video(
        input_path="input.mp4", 
        output_path="output.mp4",
        target_width=1440,
        target_height=1080,
        target_fps=30,
        target_seconds=30
    )
```
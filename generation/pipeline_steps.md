# Pipeline for generating the GIRAFFE expressions
 
## Requirements
- [LivePortrait](https://github.com/KwaiVGI/LivePortrait)
- FFmpeg
- A driving video containing the target emotion expressions (e.g., a sequence of faces displaying expressions)

**Compute**: LivePortrait requires a GPU for inference. We ran this pipeline on a single GPU node with 4 CPU cores and 8GB memory. 


## Steps

### 1. Resize driver video to 512×512
```bash
ffmpeg -y -i driver_video.mp4 \
  -vf "scale=512:512:force_original_aspect_ratio=decrease,\
pad=512:512:(ow-iw)/2:(oh-ih)/2,setsar=1,fps=25" \
  -pix_fmt yuv420p driver_video_512.mp4
```
 
### 2. Generate cached driver representation
Run inference once with a single source image and the resized driver video.
 
```bash
python inference.py \
    -s any_source_image.png \
    -d driver_video_512.mp4 \
    --output-dir init/
```
 
### 3. Align all source images
Use the cached `.pkl` from Step 2 to align each source image.
 
```bash
python inference.py \
    -s source_image.png \
    -d driver.pkl \
    --output-dir aligned/
```
 
### 4. Transfer expressions
Run inference on the aligned image.
 
```bash
python inference.py \
    -s aligned_image.png \
    -d driver.pkl \
    --driving_multiplier 0.8 \
    --animation_region exp \
    --output-dir expressions/
```
 
### 5. Extract individual emotion frames
Extract frames corresponding to each emotion from the output video. The frame indices depend on the driving video used. Inspect the output to verify which frames match each expression.
 
```bash
ffmpeg -hide_banner -loglevel error -y -i output_video.mp4 \
  -vf "select='eq(n\,3)+eq(n\,7)+eq(n\,12)+eq(n\,16)+eq(n\,21)+eq(n\,25)+eq(n\,30)+eq(n\,35)'" \
  -vsync 0 output_dir/face_id_emo_%02d.png
```


* ### Decode video to JPEG frames

ffmpeg -i xxxx.mp4  -r 20 -q:v 1 -f image2 -start_number 0 .\frames\frame%05d.jpg
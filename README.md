# FaceSeeker

An offline Windows app for finding a target face in CCTV footage. You give it reference photos, it scans the video and lists the matches with timestamps, so you do not have to watch hours of footage by hand.

It runs fully offline. No video or face data leaves the computer.

## How it is built

- C# .NET 8 WPF desktop app
- Python vision engine using OpenCV YuNet and SFace
- The two talk over a local TCP socket

## Run it

```sh
git clone https://github.com/amshivang/FaceSeeker.git
cd FaceSeeker
pip install -r FaceSeeker.Engine/requirements.txt
dotnet build FaceSeeker.sln
dotnet run --project FaceSeeker.GUI
```

## License

[MIT](LICENSE)

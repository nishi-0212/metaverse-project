# 💄 Virtual Makeup Showroom

![A-Frame](https://img.shields.io/badge/A--Frame-EF2D5E?logo=aframe&logoColor=white)
![WebVR](https://img.shields.io/badge/WebVR-blueviolet)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)

A makeup showroom you can walk through in virtual reality, built for the browser with **A-Frame**.

---

## ✨ Features

- **3D showroom** with textured walls and floor, a reception desk and display racks
- **3D product models**: lipsticks, lotions, perfumes and a cream set
- **Project report room**: a second scene that presents the project
- **Runs in the browser**, on desktop or a VR headset

---

## 📁 Project Structure

```
metaverse-project/
├── makeup showroom      # the showroom scene (HTML, no file extension)
├── index.html           # project report room
├── report               # another version of the report room (HTML)
├── *.glb                # 3D models
├── optimer_bold.*       # font for the 3D lettering, with its license
└── *.jpg                # textures and images
```

---

## 🚀 Run Locally

```bash
git clone https://github.com/nishi-0212/metaverse-project.git
cd metaverse-project
cp "makeup showroom" showroom.html
python -m http.server 8000
```

- **Showroom:** http://localhost:8000/showroom.html
- **Project report room:** http://localhost:8000

Use a local server rather than opening the file directly, so that the 3D models can load. An internet connection is needed for A-Frame and some media.

---

## 🔧 Tech Stack

### 🎨 Frontend
![A-Frame](https://img.shields.io/badge/A--Frame-EF2D5E?logo=aframe&logoColor=white)
![WebVR](https://img.shields.io/badge/WebVR-blueviolet)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
